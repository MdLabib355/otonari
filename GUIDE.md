# Otonari: Presentation Prep Guide (Team BongoTatsu)

Presentation: **Thu Nov 26, BJIT Head Office, 6 minutes**, plus possible interview questions.
Evaluators: Socio Future Inc., Daishin Giken Co., Ltd., Nagasaki Prefecture.

**Goal for tonight:** every member can explain what the app does, how it works at a high level, why we chose it, and what we would improve. Nobody needs to be an expert. Everybody needs to be honest and clear.

---

## 0. Ground rules

1. **AI use is allowed and we stated it in the proposal.** Don't hide it. The best answer is: *"AI wrote most of the code. We chose the problem, scope and design, tested it, and we can explain how it works and what we would improve."*
2. **Always ask the AI for file names.** Open the file and look. This is how you catch AI mistakes.
3. **Say "I don't know, but here's how I would find out"** instead of bluffing.
4. **Don't read silently. Explain out loud** to teammates. That is the real test.

---

## 1. Area split (one owner each)

Everyone gets the top-level overview (Step 2). Then each person goes deep on one area and teaches it tonight.

| # | Area | Must be able to explain |
|---|------|-------------------------|
| 1 | Auth and security | scrypt password hashing, SHA-256 session tokens, role checks, audit-logged 15-minute photo access |
| 2 | Message keys / 4 languages | "one stored message, four languages", language files, why no translation API |
| 3 | Loan flow and reminders | transaction preventing double-booking, 30-second reminder job, polling vs sockets |
| 4 | Database, Docker, deploy | PostgreSQL, migrations, S3 vs disk, how Docker runs locally, **hosting cost** |
| 5 | Frontend, Elder Mode, PWA + business | React/Vite, read-aloud, photo shrinking and GPS removal, demo flow, **users and business model** |

---

## 2. Timeline (tonight to 10:00)

| Time | What |
|------|------|
| Now to 20:00 | Run the app locally. Read your area using the prompts below. |
| 20:00 to 21:30 | Team meeting: each person teaches their area for 15 to 20 min, others ask questions. |
| 21:30 to 23:00 | Mock interview with AI as evaluator. Take turns answering. |
| Evening | Draft the 6-minute slides (problem, live demo, originality, works vs planned, AI use, business). |
| Morning | Run through twice with a timer. Check the live app. Have a backup screen recording in case the internet fails. |

---

## 3. Prompts

Use in Claude Code or Antigravity opened on the repo. In a chat-only AI, paste the files you want explained.

### Step A: paste this first in every AI chat

```
You are a patient senior engineer teaching a junior team. We are 5 people with little software engineering experience. This repo (Otonari, a React + Node/Express + PostgreSQL web app) was mostly written with AI during a hackathon. Tomorrow we present it to evaluators and may be asked technical and business questions.

Rules:
- Explain in simple English. Define any technical term the first time you use it.
- Always name the exact file paths and function names you are talking about, so I can open them and verify.
- If you are not sure about something in the code, say so. Do not guess.
- Keep answers short, then ask if I want more detail.
```

### Step B: understand the whole project (everyone)

```
Look through this repo and give me a top-level overview: what the app does, the folder structure, and what each main folder is responsible for. Then draw a simple text diagram of how a request flows from the browser to the database and back.
```

```
List every user-facing feature of this app. For each one, tell me which files implement it (frontend and backend) and how it works in 2-3 sentences.
```

```
Walk me through what happens, step by step with file names, when a user borrows an item: from tapping the button to the neighbor seeing the message.
```

### Step C: run it locally (everyone)

```
Explain how to run this project on my laptop. Check the README, Dockerfile, docker-compose and .env files. Give me the exact commands, and tell me what each one does and what I should see when it works.
```

```
I got this error when running the project: [paste error]. Explain what it means and how to fix it.
```

```
Explain every file related to Docker in this repo. What does each service do, how do they talk to each other, and where is the data stored?
```

### Step D: tech stack and decisions

```
List every major library and tool in package.json (frontend and backend). For each one: what it does, why a project like this would use it, and one alternative. Then tell me honestly if any choice is weak or unusual.
```

```
Why might this project use a modular monolith, PostgreSQL, and polling instead of WebSockets? Explain the trade-offs in simple terms and how I would defend each choice to an evaluator.
```

```
Explain the "messages are keys, not text" design. Show me the code that does it. What are its advantages and its limits?
```

### Step E: security

```
Explain how security works in this project: password hashing, login sessions, role checks (resident, group admin, super admin), file upload checks, and S3 links. For each, show the file where it is implemented.
```

```
Act as a security reviewer. Look through this codebase for real security problems (missing permission checks, secrets in the repo, injection risks, weak validation, anything that exposes user data). List them by severity, with file names, in simple language. Then tell me what I should say if an evaluator asks about each one.
```

```
Can a user in one group see or change another group's data? Show me exactly where the code prevents it, and point out any route that might not check.
```

### Step F: testing and quality

```
Explain what tests exist in this repo. What do they actually check, and what is not tested? How do I run them?
```

```
Our proposal says "12 automated tests pass, and 113 of 119 API checks passed, with six known gaps". Find what those six gaps could be in the code and explain them simply.
```

### Step G: go deep on your own area

Replace `[AREA]` with your assigned area.

```
I need to deeply understand [AREA] to explain it to my team tonight. Teach me in stages: first the big picture, then each important file, then the tricky parts. After each stage, ask me one simple question to check I understood.
```

```
Quiz me on [AREA]. Ask one question at a time, wait for my answer, then tell me what was right, what was missing, and what I should say next time.
```

---

## 4. Business and cost (everyone must read this)

**Why it matters:** two of the three evaluators are a company (Socio Future, Daishin Giken) and one is a prefecture government. They are not only judging code. They are asking: *Is this a real problem? Who would use it? Who pays? Can it actually run and keep running?* A hackathon app that works but has no answer to "who pays for the server?" looks unfinished.

You do **not** need a full business plan. You need short, honest answers to these five questions:

| Question | What a good short answer covers |
|----------|---------------------------------|
| Who is the user? | Foreign residents and older residents in one apartment building or neighborhood |
| Who benefits or pays? | Possible payers: apartment management companies, city or prefecture offices, international exchange associations, community groups. Not individual residents. |
| What does it cost to run? | Server, database, photo storage (S3), email (SMTP), domain. Small for one building, grows with groups and photos. |
| How would it reach users? | The paper poster with QR code in the building, plus local government and community partners |
| What are the risks? | Privacy (photos, personal data), trust and disputes, who moderates, translation quality for new languages |

### Prompts for the business side

Do not trust any price the AI gives from memory. Ask it to **list the cost items from our code**, then check real prices on the provider pricing pages yourself.

```
Look at this repo and list every service it needs in production: hosting or server, database, photo storage, email (SMTP), domain, anything else. For each, say what it is used for and what usually drives its cost (users, storage, emails sent). Do not invent prices. Tell me where to check the real pricing.
```

```
Help me build a simple monthly cost estimate for running Otonari for 1 building (about 50 residents), 10 buildings, and 100 buildings. Show the assumptions clearly and mark which numbers I must verify on the provider's pricing page. Use simple language.
```

```
Who would pay for Otonari, and why? Give me 4 realistic customer or partner types in Japan (for example a local government, an apartment management company, an international association), the problem each one has, and one sentence I could say to each. Be honest about which ones are weak.
```

```
Act as a business evaluator from a Japanese local government. Ask me 8 questions about whether Otonari could really be used in Nagasaki: cost, privacy, who runs it, who is responsible if an item is damaged, how foreign and elderly residents would find it. Ask one at a time, then give feedback on my answer.
```

```
What are the privacy and legal risks of an app like this in Japan (photos of items, personal data, disputes over damaged items)? Explain simply, say what the app already does about each, and what is still missing. Mention what I should verify with a real expert.
```

### Business answers to prepare

- "How much does it cost to run?" Say which cost items exist and that one building is small. Do not quote a number you haven't checked.
- "Who would pay for it?" Pick one or two partners and say why.
- "How is this different from a Japanese flea market or lending app?" Answer: no common language needed, poster-based trust within one building, built for both foreign and elderly residents.
- "What would you do with another month?" Use the Planned list: push notifications, more languages reviewed by native speakers, stronger join verification, an "ask the admin for help" button.

---

## 5. Mock interview (tonight)

```
You are an evaluator from [Socio Future / Daishin Giken / Nagasaki Prefecture] watching our hackathon presentation of this app. Ask me questions one at a time, a mix of technical, business and non-technical. After I answer, give me feedback and a better version of my answer. Be fair but realistic. Start with easy questions and get harder.
```

```
Give me the 15 hardest questions an evaluator could ask about this project, covering technical decisions, security, scaling, cost, business model, limitations, and the use of AI. For each, give me a short honest answer that a beginner could say.
```

```
Ask me: "What did the AI write and what did you decide yourselves?" Then help me answer honestly and confidently.
```

### Likely questions to practice

- What happens if two people request the same item at once?
- How do you stop a user from seeing another group's data?
- What stops a stranger from joining? (poster code. Known gap: "Stronger join verification")
- Why polling instead of WebSockets? Why no translation API?
- Why a modular monolith? How would it scale to many buildings?
- What does it cost to run, and who pays?
- What did AI write, and what did you decide yourselves?
- What would you do with another month?

---

## 6. Presentation (6 minutes)

```
Our presentation is 6 minutes. Write a slide outline and speaking script for: the problem (Rahim and Sato), a live demo, what is original, what works vs. what is planned, how we used AI, and a 30-second business and cost slide. Give timing for each part and assign it across 5 speakers.
```

```
What could go wrong during a live demo of this app (login, internet, photo upload, reminder job)? Give me a checklist and a backup plan for each.
```

Suggested flow: **problem story (Rahim and Sato) → live demo → what is original → works now vs planned → business and cost → AI use.**

---

## 7. Before you sleep checklist

- [ ] I can run the app locally
- [ ] I can explain my area in 3 minutes without reading
- [ ] I know the 6 known gaps and the Planned list
- [ ] I can say who the user is, who might pay, and what the main costs are
- [ ] I did a timed 6-minute run-through
- [ ] Backup demo video downloaded on a laptop
- [ ] The live app works (check again in the morning)
- [ ] Super Admin password from the proposal changed after the event
