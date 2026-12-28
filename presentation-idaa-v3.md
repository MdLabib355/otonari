# Otonari — 6-Minute Presentation Plan v3 (`presentation-idaa-v3.md`)

> **Event:** Thu, Nov 26 — BJIT Head Office (**6:00 hard limit** + Judge Q&A)  
> **Evaluators:** Socio Future Inc. · Daishin Giken Co., Ltd. · Nagasaki Prefecture  
> **Theme:** **TSUNAGU** — Update the Way We Connect  
> **Core Strategy:** Authentic universal problem (lived in Bangladesh → amplified when moving to Nagasaki) + working full-stack demo + **built-in 90-second "Hard Questions / Roast" segment** that steals the judges' toughest objections before they can ask them.

---

## 1. Golden Positioning Rules (Avoid the Red Flag!)

| ❌ NEVER Say (Red Flags) | ✅ SAY THIS Instead (Authentic & Senior) |
|---|---|
| *"In Japan people are lonely because of enryo..."* (sounds like guessing about a country we haven't lived in) | *"We feel this problem every day in our own apartments in Bangladesh — and when moving abroad for the first time, like to Nagasaki, language and cost make it 10× harder."* |
| *"Newcomers can't afford tools, so they borrow from elderly Japanese neighbors."* (sounds one-sided / unsafe) | *"Sharing is **two-way** inside a closed building or company dorm. You join by putting idle items you're comfortable sharing on the shelf."* |
| *"Japan is a high-trust society, so lending works easily."* (naive — Japanese neighbors protect personal privacy) | *"Neighbor trust is never automatic — not in Dhaka, and not in Nagasaki. So we didn't assume trust; we **engineered** verifiable trust into the software."* |
| *"It's an app to borrow free tools."* | *"Idle items are just the bridge (**TSUNAGU**) — a safe, low-pressure first step for neighbors across languages to connect."* |

---

## 2. Structure & Timing (`4:15 Build & Demo` + `1:30 Live Hard-Questions Roast` = `5:45`)

> **Why `4:15 + 1:30` instead of `3:00 + 3:00`?**  
> Judges grade **Technical Skill** and **Completeness (what actually works)** heavily. Keeping 4:15 for the authentic problem, working demo, and governance/architecture proves we built real production software — while the final 90-second live Q&A roast delivers high energy, self-awareness, and business clarity without starving the demo. (Leaves a **15-second safety buffer** under 6:00.)

| Time | Duration | Section | Speaker(s) | Goal |
|---|---|---|---|---|
| **0:00 – 0:45** | `0:45` | **1. Universal Problem (Dhaka → Nagasaki)** | **Mahinur** | Authentic lived hook + supply-first insight |
| **0:45 – 2:30** | `1:45` | **2. What We Built: Working Demo** | **Soikat** | Show live/video resident loop, 4 languages, Elder Mode, photos |
| **2:30 – 3:30** | `1:00` | **3. Engineered Trust & Governance** | **Asim (Leader)** | Two-way trust, Group Admin guardrails, Break-Glass, AI strategy |
| **3:30 – 4:15** | `0:45` | **4. Architecture & Security** | **Irfan** | Stack, `scrypt`/SHA-256, S3 + GPS strip, 13-table DB, 12/12 tests |
| **4:15 – 5:35** | `1:20` | **5. The Live Roast: "3 Hard Questions"** | **Mahmudur** *(Challenger)* → **Asim / Irfan / Mahmudur** | Preempt judges on WhatsApp/LINE, Trust/Safety, and Business Model |
| **5:35 – 5:45** | `0:10` | **6. Closing Line** | **Asim** | Memorable TSUNAGU punchline |

---

## 3. Slide-by-Slide Script & Wording

### Slide 1 — The Universal Problem (`0:00 – 0:45`, Mahinur)
- **Visual:** Split image: an apartment building shelf of common idle items (stepladder, power drill, suitcase, futon dryer) + Otonari logo.
- **Exact Wording:**
  > *"Look inside almost any apartment building right here in Dhaka. In Flat 4A, a stepladder and power drill sit in a closet 360 days a year. Next door in Flat 4B, a neighbor buys the exact same drill for a 10-minute job.*
  > *Now imagine moving abroad for the first time — say, a young engineer arriving in Nagasaki. Buying every household item is expensive, apartments are small, and you don't yet speak fluent Japanese. You'd never knock on a neighbor's door to ask.*
  > *That's why we built **Otonari** — not an app you open when you want to beg for something, but a private building shelf where neighbors **offer idle items up front**, and connect across languages with zero awkwardness."*

### Slide 2 — What We Built: Resident Flow Demo (`0:45 – 2:30`, Soikat)
- **Visual:** Clean 1:45 narrated screen recording (or live demo fallback) showing the real running app.
- **Must explicitly narrate these 5 moments:**
  1. **Join via Building QR Poster** (closed group — no random public strangers; works as an instant PWA, no App Store needed).
  2. **Supply-first Shelf (Two-way sharing):** *"Every member can list unused items they're comfortable lending — with their own rules: max days, `trusted_only` lock, and a public handover spot like the building entrance or mailbox. Never a room number."*
  3. **Zero-Typing 4-Language Messaging:** *"In this example, a newcomer requests a futon dryer in English — and the Japanese neighbor receives polite, verified **keigo** Japanese, with **Elder Mode** (22px text, 64px buttons) and **Read-Aloud** voice. Even saying 'No' is one polite tap."*
  4. **Photo Accountability:** *"Before handover and upon return, both sides snap a condition photo — our browser automatically redraws it to strip GPS location."*
  5. **Zero-Awkwardness Auto-Reminders:** *"If an item is due soon or overdue, the system sends the polite reminder automatically — so a lender never has to chase a neighbor."*

### Slide 3 — Engineered Trust, Governance & AI Strategy (`2:30 – 3:30`, Asim)
- **Visual:** 3-role diagram (`Resident` · `Group Admin` · `Super Admin`) + Break-Glass badge + AI Strategy box.
- **Exact Wording:**
  > *"We know neighbor trust isn't automatic — not in Bangladesh, and not in Japan. So instead of assuming a 'high-trust society,' we **engineered trust into the system**:*
  > - *First, **lenders stay in 100% control**: `trusted_only` locks require proven on-time returns first, and a return counts on time the moment the borrower uploads the return photo.*
  > - *Second, **Group Admins** — like a building manager or dorm leader — approve new members, approve custom items, pin 4-language notices, and mediate stuck loans, protected by our **Last-Admin Lock** and **Safe Remove** guardrails.*
  > - *Third, **Super Admin privacy**: platform admins cannot view private loan photos or messages by default — they get `403 Forbidden` unless they unlock a **15-minute audited Break-Glass** session with a mandatory reason.*
  > - *Finally, our **AI strategy**: we used AI heavily to engineer and test this full-stack platform in 3 days, while **deliberately keeping live AI out of neighbor chat** — zero keigo hallucination, zero privacy leakage, and zero per-message cost. In Phase 2, Human-in-the-Loop AI will auto-draft 4-language translations when a resident requests a custom item, for 1-click admin approval."*

### Slide 4 — Production Architecture & Security (`3:30 – 4:15`, Irfan)
- **Visual:** Simple 1-diagram architecture (`React PWA` → `Express 5 / Node TS` → `PostgreSQL (13 tables)` + `Private AWS S3`).
- **Key Proof Points (45 seconds, crisp):**
  - **Tech stack:** React 18 TypeScript PWA + Node.js/Express 5 modular monolith + PostgreSQL (13 tables) + private AWS S3 with 1-hour signed URLs.
  - **Security:** `scrypt` hashed passwords/OTPs, SHA-256 hashed session tokens, server-side RBAC on every route, allowlist-only inputs, browser `<canvas>` GPS stripping, and a PostgreSQL transactional write lock so two neighbors can never reserve the same item simultaneously.
  - **Verification:** `npm run typecheck` passes with 0 errors, **12/12 automated integration tests pass**, and **113/119 full API journey checks pass** (with the 6 edge-case gaps openly documented in `System_Design.md`).

---

## 4. Slide 5 — The Live Roast: "3 Hard Questions" (`4:15 – 5:35`, 80 seconds)

> **Stage direction:** Slide changes to a clean title: **"Wait — Does This Actually Work in Real Life?"**  
> **Mahmudur** steps forward as the *skeptical critic* and fires 3 blunt questions (no *"thank you for that question"* filler — jump straight into crisp answers!).

### Question 1 (`0:25`) — *Why build an app? Can't we just use a WhatsApp or LINE group?*
- **Mahmudur asks (5s):** *"Be honest — my apartment already has a WhatsApp group, and Japan has LINE. Why would anyone use a separate app just to borrow a drill?"*
- **Asim answers (20s):** *"Because group chats are **demand-first and awkward** — asking 40 neighbors for a tool feels intrusive, and saying 'no' feels rude. Otonari flips it: neighbors list idle items **up front**, saying 'no' is one polite tap, and every message renders in natural English, Japanese, Easy Japanese, or Bengali — zero spam, zero Google Translate mistakes."*

### Question 2 (`0:25`) — *Isn't trusting neighbors with your belongings unrealistic (both in Bangladesh and Japan)?*
- **Mahmudur asks (5s):** *"In Bangladesh people hesitate to lend to strangers, and in Japan people guard their privacy tightly. Isn't asking neighbors to lend personal items a red flag?"*
- **Asim answers (20s):** *"That's exactly why Otonari is **never open to the public internet**. It starts inside **closed, high-accountability communities** — like company dormitories for international engineers, university dorms, or managed apartments — where sharing is **two-way**, handovers happen only in shared spaces with before/after photos, and new members earn `trusted_only` access step by step."*

### Question 3 (`0:30`) — *Who actually pays for this? (Business Model)*
- **Mahmudur asks (5s):** *"Okay, if it's free for neighbors, who pays the server bill? What's the business model?"*
- **Mahmudur pivots and answers directly (or Irfan asks Q3 and Mahmudur answers — cleaner!)** *(25s)*:
  > **Tip:** Have **Irfan** ask Q3 (*"And what's the business model if residents use it for free?"*) so **Mahmudur** answers in his own Market/Business lane!
  - **Mahmudur answers (25s):** *"Residents never pay — that would kill adoption. We use a **B2B2C / B2G** model: **companies hiring international engineers** (for their employee dorms), **property management companies** (as a tenant-retention amenity), and **municipalities like Nagasaki Prefecture** (supporting foreign resident integration) pay a small monthly per-building fee. Because we use zero runtime LLM tokens, hosting costs stay tiny — under a few yen per resident per month."*

---

## 5. Slide 6 — Closing Punchline (`5:35 – 5:45`, Asim)
- **Visual:** Otonari logo + QR / GitHub link + `"From idle items to real neighbors."`
- **Exact Wording:**
  > *"Whether in an apartment in Dhaka or a dormitory in Nagasaki, a shared drill or futon dryer is never just about the object — it's the safest, politest first bridge (**TSUNAGU**) between two neighbors. Thank you — we're ready for your questions."*

---

## 6. Rehearsal Checklist for Tonight (15 Minutes)
1. **Run one timed dry-run with a phone stopwatch** — aim for **5:35–5:45** (never cross 6:00).
2. **Test the Roast handoff** (`Mahmudur → Asim → Asim → Irfan → Mahmudur`): zero awkward pauses, speak conversationally, make eye contact with the judges when answering!
3. **Demo safety rule:** Have a **recorded backup video** ready on Slide 2 in case venue Wi-Fi hiccups, and keep the live deployed app open in a second tab for Judge Q&A.
4. **Q&A Lane Discipline** (during real judge Q&A after 6:00):
   - Story / Cultural fit / Privacy basics → **Mahinur**
   - Resident UX / Elder Mode / Demo → **Soikat**
   - Admin panels / Guardrails / AI strategy / Traffic control → **Asim**
   - Architecture / DB / Security / Polling → **Irfan**
   - Business model / Cost / Market → **Mahmudur**
