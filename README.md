# Darwin Cardenas Florez

**Backend Software Engineer · AI agents & RAG · Medellín, Colombia (UTC-5)**

I build backend systems that stay correct when requests are retried, duplicated, or arrive out of order, and AI agents that propose, cite their source, and wait for a person to approve. I have delivered software for paying clients since 2022. I am looking for a full-time remote backend role and I am available immediately. I am also open to contract work and to relocation.

[Portfolio](https://darwin-cardenas.vercel.app) · [LinkedIn](https://www.linkedin.com/in/darwin-cardenas-florez-8a921a374/) · [Email](mailto:darwinflorezcardenas@gmail.com)

## What I focus on

I work on the part of a backend where bugs are expensive: the moment something fails halfway. I plan for retries, duplicate delivery, stale writes, and partial failure from the start, and I write down the limits of what I build.

- **AI with a person in the loop.** The model works through a closed set of tools, every proposal cites a source it actually retrieved, and nothing runs until a person approves. I measure it with evaluations, not demos.
- **Reliable background work.** I move slow or failure-prone steps off the HTTP request and give them retries and idempotency keys.
- **Consistent data.** I commit related changes together, so a record and its audit trail or notification cannot drift apart.
- **Safe multi-tenant APIs.** I scope access by tenant and reject stale updates instead of overwriting data.
- **Clear limits.** I say what a design does not handle, and I back the rest with tests.

## How I work

- I start from the failure: the same alert twice, two people saving the same row, a call that dies after I already responded, a document that tries to redirect the agent.
- I put the check in the database: a unique key, a version, and the job row in the same commit as the change.
- If something can fail after the response, I make it a job with a retry and an idempotency key.

## Selected systems

These are portfolio systems that I designed and built. Each has tests, CI, and written design decisions. They are not client production systems. The demos run on a free plan, so the first load can take about a minute.

| System | What I built | Stack | Links |
| --- | --- | --- | --- |
| **Triage** | An AI incident-response assistant. An agent investigates a signed alert, searches the runbooks with hybrid search (pgvector + full-text), and proposes an action citing its source. Nothing runs until a person approves. Evaluated on 43 questions and 20 alerts, including prompt-injection traps. | Python, FastAPI, PostgreSQL + pgvector, Celery, Gemini API, React | [Demo](https://triage-kmmm.onrender.com) · [Code](https://github.com/DARWINFLOREZ10/triage) · ![CI](https://github.com/DARWINFLOREZ10/triage/actions/workflows/ci.yml/badge.svg) |
| **Alertfold** | An incident intake API. It takes a signed alert and attaches a storm of alerts to one open incident. I commit the notification with the incident, and a stale update returns `409`. | Python, FastAPI, SQLite, Docker | [Demo](https://alertfold.onrender.com/docs) · [Code](https://github.com/DARWINFLOREZ10/Alertfold) · ![CI](https://github.com/DARWINFLOREZ10/Alertfold/actions/workflows/ci.yml/badge.svg) |
| **ReleasePilot** | A feature-flag control plane with percentage rollouts. A cohort is a hash, so raising the rollout never reshuffles the people already included. Each change commits together with its audit row. | Next.js, TypeScript, SQLite | [Demo](https://releasepilot-bj4q.onrender.com) · [Code](https://github.com/DARWINFLOREZ10/releasepilot) · ![CI](https://github.com/DARWINFLOREZ10/releasepilot/actions/workflows/ci.yml/badge.svg) |
| **Handoff** | A workflow API that runs one step off the request. I commit the run and its job together, and a worker sends the step with an idempotency key and a retry budget. Membership is a row, not a header. | Python, FastAPI, PostgreSQL, Redis, Celery | [Demo](https://handoff-api-e29h.onrender.com/docs) · [Code](https://github.com/DARWINFLOREZ10/Handoff) · ![CI](https://github.com/DARWINFLOREZ10/Handoff/actions/workflows/ci.yml/badge.svg?branch=main) |

The source of my portfolio site is in [darwin-cardenas](https://github.com/DARWINFLOREZ10/darwin-cardenas).

## Shipped

- **[MoneyPulse](https://apps.apple.com/app/id6822434910).** I wrote this personal-finance iPhone app entirely in Swift and published it on the App Store. It tracks income and expenses by category, budgets, savings goals, debts, and net worth, and it keeps the data on the device.
- **Website and Google Ads for an occupational health and safety company.** I built the site and set up its campaigns. Google Analytics for 2026 shows about 1,100 active users and 160 visitor contacts to the client.

## Experience

- **Freelance software engineer, 2022 to present.** I build websites, web applications, and REST APIs for small businesses with Node.js, TypeScript, Python, and PostgreSQL. The four systems above are my public backend work from this stretch.
- **Backend developer (contract), CESDE, Medellín, May 2025 to February 2026.** I spent ten months in a team of seven, working in C#/.NET on Azure. I built a staff-only module for scholarship lookups and wrote and optimized SQL Server queries, tables, and migrations.

## Education and languages

- **Systems Engineering**, Instituto Tecnológico Metropolitano (ITM), Medellín. I graduated in 2026.
- **Spanish:** native. **English:** B2 (EASI certified), working toward C1.

## Stack

**Languages:** Python · TypeScript · C# · Swift · SQL
**Backend:** FastAPI · Node.js · .NET · REST APIs
**AI and retrieval:** LLM agents with tool calling · RAG · pgvector hybrid search · Gemini API · LLM evaluation
**Data and async work:** PostgreSQL · SQL Server · SQLite · Redis · Celery
**Delivery:** Docker · GitHub Actions · Microsoft Azure
**Frontend:** React · Next.js

## Work with me

Two fixed-scope ways to start, both on one backend flow:

- **Reliability review: 600 USD, two to three days.** I review one flow for lost or duplicated work and send a written report: what fails, why, and the fixes ranked by risk and effort.
- **Move one step off the request: from 2,500 USD, about one week.** I deliver a retry, an idempotency key, tests, and a written limit. Half to start, half on delivery.

Scope and proof are on [darwin-cardenas.vercel.app](https://darwin-cardenas.vercel.app).

## Contact

I am available for backend and AI engineering roles and for the engagements above.

[Email](mailto:darwinflorezcardenas@gmail.com) · [LinkedIn](https://www.linkedin.com/in/darwin-cardenas-florez-8a921a374/) · [Portfolio](https://darwin-cardenas.vercel.app)
