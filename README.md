# Darwin Cardenas Florez

**Backend Software Engineer · Medellín, Colombia**

I build backend systems that stay correct when requests are retried, duplicated, or arrive out of order. I have delivered software for paying clients since 2022, and I am open to international backend roles, including remote positions and relocation.

[Portfolio](https://darwin-cardenas.vercel.app) · [LinkedIn](https://www.linkedin.com/in/darwin-cardenas-florez-8a921a374/) · [Email](mailto:darwinflorezcardenas@gmail.com)

## What I do

I focus on the part of a backend where bugs are expensive: the moment something fails halfway. I design for retries, duplicate delivery, stale writes, and partial failure from the start, and I document the limits of every solution so the people who inherit it know exactly what it does and does not cover.

- **Reliable background work.** I move slow or failure-prone steps off the HTTP request, with retries and idempotency keys.
- **Consistent data.** I commit related changes together, so a record and its audit trail or notification cannot drift apart.
- **Safe multi-tenant APIs.** I scope access by tenant and reject stale updates explicitly instead of overwriting data.
- **Honest scope.** I write the limit down, tell the client what a design does not handle, and back it with tests.

## Fixed-scope engagement

I take one fixed engagement: I move a single workflow step off the HTTP request. The delivery includes a retry, an idempotency key, tests, and a written limit. It starts at 2,500 USD for one flow, with half paid to start. The offer, the scope, and the proof are on [darwin-cardenas.vercel.app](https://darwin-cardenas.vercel.app).

## Selected systems

These are portfolio systems that I designed and built. They are not client production systems.

| System | What it does | Design decisions I made |
| --- | --- | --- |
| [Alertfold](https://github.com/DARWINFLOREZ10/Alertfold) | Takes a signed alert and attaches a storm of alerts to one open incident. | The notification commits with the incident. Tokens are tenant-scoped. A stale update returns `409`. Dead letters are requeued on purpose. SQLite is the written limit: one host. |
| [ReleasePilot](https://github.com/DARWINFLOREZ10/releasepilot) | A feature-flag control plane with percentage rollouts. | A subject's cohort is a hash, so raising the rollout never reshuffles people who are already included. `enabled=false` beats the percentage. Each change commits together with its audit row. |
| [Handoff](https://github.com/DARWINFLOREZ10/Handoff) | Runs one workflow step off the request. | Membership is a row, not a header. The run and its job commit together. A worker POSTs the step with an idempotency key and a retry budget. |

The source of my portfolio site is in [darwin-cardenas](https://github.com/DARWINFLOREZ10/darwin-cardenas).

## Experience

- **Freelance backend engineer, 2022 to present.** I deliver software for paying clients. This work continued after my CESDE contract ended, and the three systems above are the public work from that stretch.
- **Contract at CESDE, May 2025 to February 2026.**

## Education

- **Systems Engineering**, Instituto Tecnológico Metropolitano (ITM), 2022–2026.

## Stack

**Python** · **FastAPI** · **TypeScript** · **Node.js** · **PostgreSQL** · **Redis** · **Docker** · Next.js (portfolio)

## Let's talk

I am available for backend roles and for the fixed-scope engagement above.

- [LinkedIn](https://www.linkedin.com/in/darwin-cardenas-florez-8a921a374/)
- [Email](mailto:darwinflorezcardenas@gmail.com)
- [Portfolio](https://darwin-cardenas.vercel.app)
