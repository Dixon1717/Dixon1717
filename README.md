## Aaron Dixon

**Software engineer · Published iOS developer · I build AI into production systems.**

📍 Northern Virginia — open to relocation · [celestialsoftware.co](https://celestialsoftware.co)

---

> **Most of my repositories are private.** They hold company IP and the source of live, published products. I'm glad to walk through any of it on a call, or grant read access on request.

---

### What I build

I run **Celestial Software**, a software studio. The thing I'm proudest of isn't a repo — it's a pipeline. I designed and built an end-to-end, AI-orchestrated system that runs the client side of the business: it sources and qualifies leads, generates tailored production websites from a design-system library, drafts personalized outreach with screenshot previews, and tracks everything in a CRM.

Claude and Claude Code are the engine. The engineering is everything around them.

```mermaid
flowchart LR
    A[Lead discovery<br/>& qualification] --> B[Site generation<br/>design-system library]
    B --> C[Playwright<br/>screenshot + QA]
    C --> D{Human approval<br/>gate}
    D -->|approved| E[Build & deploy<br/>Vercel]
    D -->|rejected| B
    E --> F[Outreach<br/>Gmail API]
    F --> G[(CRM<br/>Prisma + Supabase)]
    G --> A

    style D fill:#f96,stroke:#333,color:#000
```

The interesting parts aren't the prompts:

- **A human-approval gate before anything reaches a client.** AI proposes; a person decides. Nothing deploys to production, and no outreach sends, without it.
- **Automated build verification** — Playwright drives each generated site and screenshots it before it's allowed forward.
- **A strict accuracy rule in the data layer.** The lead-scraping skill's instruction is literally *"blank beats wrong"* — a model's guess never becomes a fact in the CRM.

Knowing what *shouldn't* be automated yet is most of the job.

---

### Shipped

**iOS — three published App Store apps. Designed, built, and maintained solo.**

- **[Jask: Polls & Questions](https://apps.apple.com/us/app/jask-polls-and-questions/id6480005448)** — a live social app. Swift / SwiftUI, Firestore, Firebase Auth + Cloud Functions, a custom Reels-style vertical video player with scrubber, and an iMessage extension. Built an Appium-driven bot for automated UI testing. Currently on v2.4.
- **[Disc Zone](https://apps.apple.com/us/app/disc-zone/id6759934936)** — skill-based iOS game.
- **[Personal Fitness Log](https://apps.apple.com/us/app/personal-fitness-log/id6757195568)** — workout tracker.

**Web**

- **[celestialsoftware.co](https://celestialsoftware.co)** — Next.js 15 / React 19 / Tailwind, plus an internal admin dashboard, lead-intake system, and tokenized client preview portal.
- **[fragranceslimited.com](https://fragranceslimited.com)** · **[freshvacscents.com](https://freshvacscents.com)** — two production storefronts for an e-commerce client, alongside a full brand identity and packaging system.

---

### Stack

**AI** — Claude · Claude Code · LLM integration · agentic workflows · prompt engineering · human-in-the-loop design

**iOS** — Swift · SwiftUI · Firebase / Firestore

**Web** — TypeScript · Next.js · React · Node.js · Tailwind · Prisma · Supabase · PostgreSQL · Vercel

**Tooling** — Playwright · Appium · Git · Figma · REST & Google Workspace APIs

---

**B.S. Computer Science — James Madison University**
