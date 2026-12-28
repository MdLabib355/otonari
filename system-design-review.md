# Otonari — System Design Q&A & Presentation Prep (`system-design-review.md`)

> Prepared for the **6-minute Final Presentation** (Thu, Nov 26 at BJIT Head Office — Socio Future, Daishin Giken, Nagasaki Prefecture).  
> Every answer below is verified directly against the implemented codebase (`System_Design.md`, `server/`, `client/`) and a live test run.

---

## 0. Your Core Product Idea (Feedback)

Your framing of the idea is **spot-on** and is actually your strongest differentiator for Japanese judges:

> *"People already declare what they want to share, rejection is handled politely, and you join to share idle items — not only when you need something."*

Why this works so well for the **TSUNAGU** theme:
- **Why LINE / group chats fail:** Cold-asking neighbors in a chat triggers **遠慮 (*enryo*)** — the borrower feels like a burden, and the owner feels guilty saying "no" if they actually need the tool that weekend.
- **How Otonari flips it:**
  1. **Supply-first (opt-in shelf):** You only see items neighbors *already offered* because they sit unused in a closet. Asking feels invited, not intrusive.
  2. **Zero-guilt polite decline:** Saying "No" takes one tap (`decline` / `declineBusy`) and renders in polite, natural keigo — no awkward excuses, no damaged neighbor relationship.
  3. **Fits TSUNAGU literally:** Connects **people ↔ idle things ↔ local community** across language barriers.

**1-liner for judges:** *"Otonari removes enryo from both sides: neighbors share idle items up front, and even saying 'no' is one polite tap in the other person's language."*

### ⚠️ Critical Cultural & Trust Red Flag (Read Before Presenting!)

**Why framing this as *"borrowing from Japanese people"* is a red flag:**
1. **Looks one-sided / extractive to Japanese judges:** Tomorrow's judges are Japanese company executives and Nagasaki Prefecture reps. Saying *"Japan is expensive, so newcomers borrow from elderly Japanese neighbors"* can trigger an uncomfortable reaction (*"Are strangers taking advantage of elderly residents?"*).
2. **Assumes Japan without living there:** Lecturing Japanese judges on Japanese culture sounds artificial when we haven't lived there.
3. **Misunderstands "high-trust" society:** Japan is high-trust for *public safety* (lost wallets), **not** for lending personal belongings to strangers. Elderly Japanese residents are heavily warned about scams, and apartment neighbors often don't know each other's names. Meanwhile, in Bangladesh people *do* share with neighbors they know, just not with unaccountable strangers.

**How to word it instead (Universal Problem — Bangladesh & Japan):**
- **Ground it in lived reality:** Start from our own everyday experience in apartments in Bangladesh — common items (a ladder, drill, suitcase, vacuum) sit unused 99% of the year in one flat while the next flat buys a brand-new one.
- **Connect naturally to moving abroad:** When someone relocates for the first time (e.g., a foreign engineer moving to Nagasaki), buying every household tool is expensive, apartments are small, and the language barrier makes that same universal problem 10× harder.
- **Always frame sharing as TWO-WAY, never one-way:** Everyone joins by offering idle items they are comfortable sharing (not just taking).
- **Turn low initial trust into our engineering flex:** Say *"Trust is never automatic between apartment neighbors — not in Dhaka, and not in Nagasaki. So we didn't assume trust; we engineered verifiable trust (closed building/dorm groups, public handover spots with no room numbers, GPS-stripped before/after photos, `trusted_only` locks, 1-tap polite declines, and zero free-text chat)."*

---

## 1. Tech Stack — What Does "HTTP Polling" Mean?

### Plain-English explanation
**HTTP Polling** means the browser asks the server *"anything new?"* on a repeating timer using regular `GET` requests — just like refreshing a page automatically in the background without reloading the screen.

In Otonari (`client/src/core/usePolling.ts`):
- **Shelf** (`GET /api/v1/items`): checked every **3 seconds** (so if Sato adds an item or a loan reserves it, you see it within 3 s).
- **Inbox & pinned notice** (`GET /api/v1/me/inbox`, `GET /api/v1/group/announcement`): checked every **5 seconds**.

### Smart details already built into Otonari's polling
- **Battery-friendly:** It pauses completely while the tab/phone is in the background (`document.visibilityState === 'visible'`), and refreshes immediately when you come back.
- **No request pile-up:** It uses `setTimeout` *after* the previous request finishes (not `setInterval`), so a slow connection never queues overlapping requests.

### Polling vs. WebSocket (if a judge asks "Why no WebSocket?")
- **WebSocket** keeps a live, persistent two-way connection open (great for real-time chat/gaming, but drops when mobile phones sleep and is harder to scale across servers).
- **HTTP Polling** is stateless, simple, reliable on sleeping phones, and a 3–5 second delay is completely fine for borrowing a futon dryer.
- **Scale-up path:** At 10k+ users, swap polling for **SSE (Server-Sent Events) + Web Push notifications**.

---

## 2. Server Request Checks (Before the Controller Runs)

In Otonari (`server/core/http.ts`), every route is a pipeline of steps:
```ts
router.post('/loans/:id/accept', write(requireMember, loanRole('lender'), accept));
```
Each check runs **in order** before the controller (`accept`). The first check that returns a refusal (`401`, `403`, `404`) stops the request immediately — the controller never runs.

| Check | File | What it verifies | Failure code |
|---|---|---|---|
| **`requireUser`** | `server/core/auth.ts` | Reads `Authorization: Bearer <token>`, hashes it (SHA-256), verifies an unexpired row in `sessions` + non-deactivated account in `users`. Also blocks demo accounts if `DEMO_MODE !== true`. Sets `req.user`. | `401` |
| **`requireMember`** | `server/core/auth.ts` | Runs `requireUser`, then checks: user is in a group (`group_id !== null`), `member_status` is not `'pending'` or `'suspended'`, and the group's `lifecycle_status` is not `'suspended'` or `'archived'`. Sets `req.groupId`. *(Note: `'borrow_muted'` users and `'read_only'` groups still pass so they can browse and finish existing loans; new borrows are blocked in the controller.)* | `401` / `403` |
| **`requireGroupAdmin`** | `server/core/auth.ts` | Runs `requireMember`, then checks `member_status === 'active'` and `role` is `'group_admin'` or `'super_admin'`. | `403` |
| **`requireSuperAdmin`** | `server/core/auth.ts` | Runs `requireUser`, then checks `role === 'super_admin'`. | `403` |
| **`loanRole(role)`** | `server/modules/loan/loanRole.ts` | Loads loan `:id` from DB (`404` if missing), then checks `req.user.id` matches `lender_id`, `borrower_id`, or either (`'participant'`). Sets `req.loan`. | `404` / `403` |

**Bonus — Photo upload routes** (e.g., handover/return photo):  
They run `check(requireMember)` → `receivePhoto` (RAM buffer, ≤ 5 MB, checks real image magic bytes) → `check(...role & state checks)` → `storePhoto` (saves to S3 or disk *outside* the DB lock) → `write(...checks, controller)`.  
Why? Bad uploads never leave junk files behind, and slow S3 uploads don't hold up the database lock.

---

## 3. How Are Database Queries Performed?

In `server/core/database.ts`:
1. **Driver (No ORM):** Uses `pg` (`node-postgres`) with a connection pool (`new pg.Pool(...)`) and raw SQL.
2. **SQL-injection safe:** Every query goes through `query(sql, params)` or `queryOne(sql, params)` using **parameterized placeholders (`$1, $2, ...`)** — user input is never concatenated into SQL.
3. **Reads vs. Writes (`read()` vs `write()` in `server/core/http.ts`):**
   - **`read(...)`:** Runs queries straight on the pool concurrently (no lock, fast).
   - **`write(...)`:** Wraps all checks + controller + SQL inside `transaction()`:
     1. `BEGIN`
     2. `SELECT pg_advisory_xact_lock(2611)` — **one PostgreSQL advisory lock** across all writes.
     3. Stores the DB client in Node's `AsyncLocalStorage`, so any `query()` inside automatically shares that transaction.
     4. `COMMIT` on success, or `ROLLBACK` on any error.

**Why the single write lock is a smart hackathon design choice:**  
It guarantees **zero race conditions** — two neighbors can never reserve the same futon dryer at the exact same millisecond, and two Group Admins can never demote each other simultaneously to leave a group admin-less. *(Trade-off: great for 1 server; at large scale, replace the global lock with row-level locks like `SELECT ... FOR UPDATE`.)*

---

## 4. Database Concepts Explained

### Q1: What do these extra tables and rules mean?

#### The 3 extra tables (10 in the ER diagram + 3 below = 13 tables)
- **`email_codes`**: Stores the hashed 6-digit OTP sent to an email address (expires in 10 minutes, max 5 guesses).
- **`registrations` ("tickets")**: After you verify your 6-digit email code, the server issues a 15-minute, single-use "ticket" (stored as a SHA-256 hash). That ticket proves *"this user verified their email"* when they submit their chosen password in the next step.
- **`audit_logs`**: Records every sensitive admin action (who did what, target, reason, IP, timestamp).
  - *"the code only inserts and reads"* → **Append-only**: the server has no `UPDATE` or `DELETE` routes for audit logs, so admins cannot erase their own trail.
  - *"the migration rewrote old co-admin labels"* → Honest footnote: an earlier build had a `co_admin` role. When v4 simplified to 3 equal roles (`user`, `group_admin`, `super_admin`), the startup migration (`addNewColumns()`) ran one `UPDATE` converting old `co_admin` labels in `audit_logs` to `group_admin` so old databases wouldn't break.

#### The 3 data rules
1. **"No translated text is stored"**:  
   The `messages` table does **not** store `"May I borrow your futon dryer?"`. It stores `phrase_key = 'request'` + `params = { item: 'futon_dryer', spot: 'entrance', ... }`. Each user's browser renders the sentence in *their own language* on the fly — even if they switch languages later. *(The global catalog tables do store the 4 official labels for each item/category.)*
2. **"Removing an item is a soft delete, because loans point to it"**:  
   Removing an item sets `removed_at = now()` instead of `DELETE FROM items`. Because `loans.item_id` references `items.id`, hard-deleting an item would break loan history, trust counters, and dispute logs.
3. **"A return is on time if the return photo came before `end_at`, however slowly the lender confirms it"**:  
   When the borrower uploads the return photo, the server stamps `returned_at = now()` immediately (`loanModel.ts`). Trust stats check `returned_at <= end_at` (`userModel.ts`). Even if an elderly lender takes 2 days to tap *"I got it back"*, the borrower is **still fairly credited as on time**.

---

### Q2: What language is shown for custom items? Only English? Could AI translate them in the future?

- **Not only English — it is shown verbatim in whatever language the owner typed it in.**  
  If Maria types `"Karaoke set"` (English), Sato sees `"Karaoke set"` in Japanese. If Sato types `"たこ焼き器 (大)"` (Japanese), Rahim sees `"たこ焼き器 (大)"` in English/Bengali.
- **What does the fallback (`ja-easy → ja → en`, `bn → en`) apply to?**  
  UI text, system phrases, and catalog items if a translation key is ever missing in one language.
- **Future AI plan — YES! And this is a great talking point for judges:**
  - **Why NO runtime AI in chat:** Zero risk of rude/wrong Japanese *keigo* hallucination, zero privacy leakage to third-party APIs, and $0 per-message token cost.
  - **Phase-2 Human-in-the-Loop AI:** When a resident requests a custom item (or a Super Admin promotes a popular custom item to the global catalog), an LLM **auto-drafts** the 4-language labels (`en`, `ja`, `ja-easy`, `bn`) and suggests a category — then the admin verifies and approves in one click. You get AI convenience with 100% cultural safety!

---

## 5. Skipping Sections 6–10 (TODOs): What You MUST Know vs. What You Can Skip

For a **6-minute presentation** (where you as Team Leader present **Governance + AI Strategy** and route Q&A, while Irfan covers Architecture/Security and Soikat demos the Resident flow), **you do NOT need to memorize all the heavy Mermaid diagrams**.

Here is your exact triage:

| Section | Priority for Tomorrow | Why |
|---|---|---|
| **6. Data flow** | **MUST KNOW (100%)** | Takes 2 minutes. Japanese judges *always* ask about privacy ("Who can see my email/photos/messages?"). |
| **7.5 Group Admin & 7.6 Super Admin** | **MUST KNOW (100%)** | This is *your* presentation slide & Q&A lane. Know every guardrail cold. |
| **7.2 Borrower & 7.3 Lender (+ Elder Mode)** | **MUST KNOW (core flow)** | Don't memorize diagram boxes — just know the 5-step loan flow + Elder Mode features. |
| **9. State machines (Loan ONLY)** | **MUST KNOW (6 states)** | Just know the 6 loan states; skip memorizing Item/Member diagrams. |
| **7.4 Applicant/Muted/Suspended** | **1-sentence summary** | Enough to handle an edge-case question. |
| **7.7 The system itself** | **1-sentence summary** | Great empathy detail (elderly lender never has to chase overdue borrowers). |
| **8. Sequence diagrams (all 4)** | **SAFE TO SKIP** | Too low-level for a 6-min pitch. Pass deep HTTP sequence questions to Irfan. |
| **10. API route table** | **SAFE TO SKIP** | Never memorize 50 URLs. Just know it's REST under `/api/v1` with Bearer tokens. |

### 30-Second Cheat Sheets for the Skipped Sections

- **6. Data Flow (Who sees what):**
  - **Neighbors:** nickname, profile photo, shelf items (NO emails, NO room numbers, NO GPS in photos).
  - **Loan participants (borrower + lender):** loan messages, handover/return photos (via 1-hr signed S3 URL), trust score.
  - **Group Admin:** members (NO emails), item approvals, all loans/photos *in their own group only* (for mediation).
  - **Super Admin:** emails, groups, global 4-locale catalog, audit logs. Private loan photos/messages are **blocked (`403`)** unless unlocked via **Break-Glass** (mandatory reason + audit log + 15-min token).
- **7.2 & 7.3 Borrower / Lender / Elder Mode:**
  - **5 steps:** Borrow Request (with preview in lender's language) → Lender Accepts (other pending requests auto-declined politely) → Lender uploads Handover Photo & Borrower taps *"I received it"* (`active`) → Auto-reminders if due soon/overdue → Borrower uploads Return Photo & Lender taps *"I got it back"* (`returned`, trust counted).
  - **Elder Mode:** 22 px text, 64 px tap targets, **Web Speech API read-aloud** on messages, plus **Easy Japanese (`ja-easy`)** as a dedicated language.
- **7.4 Applicant / Muted / Suspended:**
  - *Applicant (`pending`):* sees waiting page only, no shelf.
  - *Borrow-muted:* can browse, lend, and finish open loans, cannot send *new* borrow requests.
  - *Suspended:* blocked from accessing the group (`403`).
- **7.5 Group Admin (Your lane):**
  - Approve/decline neighbors & custom items, pin 4-language notices, rotate join code, print entrance QR poster.
  - Guardrails: **Equal Group Admins + Last-Admin Lock** (`409` if last admin tries to leave/demote/suspend), **Safe Remove** (`409` if member has an open loan), **No hiding lent items** (`409`), **Gentle check-in rate-limited once per 24 h** (`429`), **Force return** & **Escalate to Super Admin**.
- **7.6 Super Admin (Your lane):**
  - Platform health, create/suspend groups, rescue orphaned groups, deactivate accounts (immediately kills all sessions), manage 4-language categories & catalog, promote popular custom items, resolve escalated disputes via **audited 15-min Break-Glass**, export CSV audit logs.
- **7.7 The System Itself:**
  - Background job runs **every 30 seconds** on active loans without a return photo: sends a polite reminder **24 h before `end_at`** to the borrower, and once **overdue**, reminds the borrower *and* reassures the lender ("We reminded them for you") — each sent once.
- **9. Loan State Machine (6 states):**
  - `pending` → `declined` or `cancelled` (end)
  - `pending` → `accepted` (lender accepts; item = `reserved`) → `active` (handover photo + borrower confirms; item = `lent`) → `returned` (return photo + lender confirms; item = `available`)
  - Shortcut: Group Admin can **force-return** from `accepted` or `active` → `returned`.

---

## 6. Security & Privacy Table — Full Explanation (Section 11)

| Topic | How Otonari does it | Simple explanation (Why it matters) |
|---|---|---|
| **Passwords, codes** | `scrypt`; codes: 10 min, 5 attempts | Passwords and 6-digit email OTPs are never saved in plain text. They are hashed with **`scrypt`** (slow, memory-hard hashing with a random salt + constant-time comparison so timing doesn't reveal if an email exists). OTPs expire in 10 minutes and lock after 5 wrong tries. |
| **Sessions** | Random token, only SHA-256 stored, 30 days | On login, the server generates a 32-byte random Bearer token for the browser, but stores **only its SHA-256 hash** in `sessions` (expires in 30 days). Even if the DB leaked, attackers could not hijack active logins. *(SHA-256 is safe here because the token is 256 bits of pure randomness, unlike short user passwords.)* |
| **Attempts** | Limited per address & per IP (in memory) | `server/core/limiter.ts` tracks login/code attempts in RAM (e.g., max 10 login attempts per email+IP in 15 min; max 5 email codes per email per hour) to block brute-force attacks and email spam. *(Multi-server production would move this to Redis.)* |
| **Access** | Server checks every route; other groups get `403` or `404` | Security is never left to the frontend UI. Every API route verifies auth, role, and `group_id` on the server. Cross-group requests fail with `403` or `404` (`404` doesn't even leak whether that foreign ID exists). |
| **Input** | Allowlists; messages = known phrase keys only | Instead of filtering bad text, `server/core/allowedKeys.ts` only accepts pre-approved values (spots, durations, phrase keys). Because chat has zero free-text, harassment, spam links, XSS in chat, and accidental room-number leaks are structurally impossible. |
| **Photos** | Magic bytes checked, 5 MB, redrawn in browser (no GPS), random names, private S3 + signed URLs | 1) **Browser (`shrinkPhoto.ts`)** redraws every photo onto `<canvas>` as a fresh JPEG — shrinking large phone photos AND **stripping EXIF GPS coordinates** (home location privacy!). 2) **Server (`receivePhoto.ts`)** enforces ≤ 5 MB and inspects **file magic bytes** (JPEG/PNG/WebP header), not the filename. 3) **Storage (`s3.ts`)** uses random UUID filenames in a **private S3 bucket**, served via **1-hour presigned URLs**. *(Dev fallback: local `server/uploads` uses unguessable UUIDs, though anyone knowing the exact URL could open it.)* |
| **Loan details** | 2 participants; Group Admins (own group); Super Admins via audited Break-Glass | Strict need-to-know boundaries: neighbors can't see your loans; Group Admins can mediate loans in their own building; Super Admins get `403` by default until they unlock with a logged reason (15-min token tied to that session + loan). |
| **Emails** | Owner and Super Admins only | Neither neighbors nor Group Admins ever see anyone's email address — only nicknames and avatars. |
| **Demo accounts** | Public password, `DEMO_MODE=true` only | Demo users (like `sato@otonari.example` / `otonari2611`) are rejected at both login and session verification (`requireUser`) whenever `DEMO_MODE` is off in production. |

---

## 7. Completion Status & Tests (Section 12)

### Who added the automated tests?
**You (Asim Baidya)** added [admin.test.ts](file:///home/asim/final-project/otonari/server/tests/admin.test.ts) across 4 commits on Nov 24 (`5998426`, `166a1cc`, `ee533b8`, `c4fbb00`, with Claude Opus co-authoring Sprints A–C).

### Are the automated tests only for admin?
Mostly admin + security/item guardrails (12 integration tests total):
1. `scrypt` password hashing
2. Cross-group isolation (`404` on foreign group, `403` for non-admin)
3. Last-Admin Lock (`409` on self-leave / demote / self-remove)
4. 3-role enforcement (`co_admin` → `400`, equal group admins, DB constraint)
5. Idempotent `co_admin` → `group_admin` migration
6. 4-locale categories + catalog validation (Super Admin only)
7. Per-item photos (upload, replace, clear, bad file/5 MB rejection, orphan cleanup)
8. Custom item lifecycle (resident request → Group Admin approve/edit/reject → loan message `item_label` → Super Admin custom-items list)
9. Lent-item hide lock (`409`) & hide/restore available items
10. 24 h nudge rate limit (`429`) & Safe Remove active-loan lock (`409` → force-return → `204`)
11. Borrow-mute (`403` on new borrow) & `approval_required` join flow
12. Super Admin RBAC, Break-Glass token verification/expiry, 4-locale catalog, account deactivation + session revocation

*(Not in automated tests: standard resident borrow→handover→return happy path, Google OAuth, SMTP delivery, S3, and browser E2E — those were checked via API/manual testing.)*

### Do all 12 automated tests work right now?
**Yes — verified just now!** Running `DEMO_MODE=true node --test server/tests/*.test.ts` against the local Docker PostgreSQL DB:
- **12 / 12 passed, 0 failed** (4.1 seconds).

### What is "113 of 119" and which 6 checks failed / are missing?
When Kazi Irfan verified the API across every user journey on a fresh database for `System_Design.md` (commit `349a5df`), **113 passed** (including **27/27** borrow/handover/reminder/return, **22/22** Super Admin, **8/8** Auth, **3/3** Privacy) and **6 edge-case checks** did not pass (already documented as Known Gaps in `System_Design.md`):

| Journey | Score | Missing / Failed Check(s) |
|---|---|---|
| **Applicant** | 5 / 6 | **1.** Pending applicant cannot withdraw their own join request (must wait for admin decision). |
| **Muted & suspended** | 5 / 7 | **2 & 3.** A suspended resident cannot finish an open loan, and cannot leave the group. |
| **Group Admin** | 18 / 20 | **4.** The sole member of a group (also its only admin) cannot leave because of Last-Admin Lock.<br>**5.** Legacy group route(s) (`/me/group/members`, `/me/group/change-code`) do not write an audit log entry. |
| **Item requests** | 5 / 6 | **6.** When a custom item request is rejected, it disappears without sending a notification to the requester. |

*(Total: 1 + 2 + 2 + 1 = 6 missing → 113 / 119 passed.)*

**How to frame this if a judge asks:** *"100% of the core resident lending loop, Super Admin governance, and privacy boundaries pass. We deliberately documented 6 remaining edge cases — like allowing a suspended resident to finish an open return — as our Phase-2 backlog."*
