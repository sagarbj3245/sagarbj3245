# Hi, I'm Sagar B J 👋

**Associate Full Stack Engineer at [Byldd](https://byldd.com) · TypeScript · Next.js · Node.js · MongoDB · AWS**
Bengaluru · building production apps since Sep 2025 (intern, then full-time)

[Portfolio](https://sagar-portfolio-flax.vercel.app) · [LinkedIn](https://www.linkedin.com/in/sagar-b-j-2855b3319/) · sagarbj001@gmail.com

---

## What I do

- 💼 **At work:** I build and run two AI hiring products used by US companies: AI phone screening interviews, applicant sync from Zoho Recruit, text messaging with consent, and interview scheduling.
- 🛠️ **Building:** [my portfolio](https://github.com/sagarbj3245/sagar-portfolio), a TypeScript monorepo (Next.js 16, Express 5, MongoDB) with one shared type contract for the frontend and backend.
- 🤖 **Exploring:** LLM features inside real products, evaluating AI agents (Terminal-Bench tasks), and backend performance.

---

## Highlights from my work

- Cut third-party API calls per sync run by **58% (2,079 → 868)** in an applicant-sync worker handling about 850 applicants across 4 client companies. It also no longer freezes when the API is slow or rate-limited: time limits, capped retries, one sync per client at a time.
- Moved a slow "Sync now" action into a background job that shows live progress, so users no longer wait on a spinning button.
- Built per-client SMS settings and consent capture for two products, so texting meets US carrier rules.
- Fixed AI phone interviews being marked "Interrupted" when a job had its own screening question.
- Raised 130+ reviewed pull requests in four months across four repos: two Node/Express backends and two Next.js frontends.

---

## Featured projects

| Project | What it does | Stack | Link |
| --- | --- | --- | --- |
| 🧑‍💻 [**Portfolio**](https://github.com/sagarbj3245/sagar-portfolio) | Full-stack portfolio with an admin panel; the frontend and backend share one set of TypeScript types and Zod schemas | Next.js 16, Express 5, MongoDB, TypeScript, Tailwind | [Live](https://sagar-portfolio-flax.vercel.app) |
| ⚡ [**PokeVault**](https://github.com/sagarbj3245/PokeVault) | Pokédex search with autocomplete, and an LRU cache with expiry in front of PokéAPI for fast repeat searches | Next.js, Express, TypeScript | [Code](https://github.com/sagarbj3245/PokeVault) |
| 🎨 [**SiteSculptor**](https://github.com/sagarbj3245/SiteSculptor) | Describe a website in plain English and AI builds the React components, with a live preview and real-time collaboration | Next.js 14, Tailwind, OpenAI, Convex | [Live](https://site-sculptor-jbcg.vercel.app/) |
| 💰 [**Expense Tracker**](https://github.com/sagarbj3245/ExpenseTracker) | Expense tracking with a paid premium plan through Cashfree, JWT login and password reset by email | Node, Express, Sequelize, MySQL, AWS EC2 | [Code](https://github.com/sagarbj3245/ExpenseTracker) |
| 🤖 [**AI Assistant – Sid**](https://github.com/sagarbj3245/AI-Assistant-Sid) | Chat app on Google Gemini with a typing effect | React, Gemini API | [Live](https://ai-assistant-sid-927s.vercel.app/) |

---

## Tech I work with

- **Frontend:** Next.js (App Router), React, TypeScript, Tailwind, React Query, React Hook Form + Zod
- **Backend:** Node.js, Express, REST APIs, background jobs, webhooks, Socket.IO, JWT auth
- **Data:** MongoDB (aggregation pipelines), MySQL
- **Cloud and tools:** AWS (EC2, S3), Docker, Vercel, Railway, Git and GitHub
- **Integrations:** OpenAI, Gemini, Telnyx (voice and SMS), Zoho Recruit, Calendly
