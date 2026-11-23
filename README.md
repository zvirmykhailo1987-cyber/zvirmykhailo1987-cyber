### Mykhailo Zvir — AI-Native Delivery Engineer

I build production software by directing Claude Code agents under hard quality gates: per-repo
conventions, tests at the boundaries, injected bugs that the tests must catch, evals with a frozen
holdout, independent adversarial review, and a human sign-off for anything that leaves the repo.
Every number below comes from the repository's own CI or result files.

**Remote from Italy (CET)** · [mykhailo-zvir.pages.dev](https://mykhailo-zvir.pages.dev) ·
[LinkedIn](https://www.linkedin.com/in/mykhailo-zvir-76ab49340)

#### Recent, with live demos

| | What it does | Measured |
|---|---|---|
| [**flake-triage**](https://github.com/zvirmykhailo1987-cyber/flake-triage) · [demo](https://ci-triage-demo.159.195.219.73.sslip.io) | Should a failed CI job be re-run? Rules cite the log line, a model decides only where they are unsure. CLI, GitHub Action, console, MCP. | holdout on OpenAEV's CI: −72% minutes on retries that failed again, 95% of flakes kept · 65/65 injected bugs caught |
| [**cai-lens**](https://github.com/zvirmykhailo1987-cyber/cai-lens) · [demo](https://sinistri-demo.159.195.219.73.sslip.io) | Reads the Italian accident report form: OpenCV for crosses and signatures, a vision model for handwriting, code for rules and deadlines. | 0 silent errors in 3,991 holdout boxes · deadline 100% · 38/38 injected bugs caught |
| [**agevolazioni-radar**](https://github.com/zvirmykhailo1987-cyber/agevolazioni-radar) · [demo](https://incentivi-demo.159.195.219.73.sslip.io) | Italian hiring incentives from INPS circulars; a value survives only if its quote is in the cited paragraph. | Q&A 92% dev / 75% holdout, every miss a refusal · 46/46 injected bugs caught |

#### Systems

| | | |
|---|---|---|
| [**keel**](https://github.com/zvirmykhailo1987-cyber/keel) | Claude Code plugin: the conventions, skills and guard hooks I use daily, packaged for a team. | 268 tests · CI on Linux, Windows, macOS · 20/20 |
| [**garage-os**](https://github.com/zvirmykhailo1987-cyber/garage-os) · [demo](https://garage-os-demo.159.195.219.73.sslip.io) | Multi-tenant SaaS for car-service networks; app scoping plus Postgres row-level security. | 165 tests on Postgres · 33/33 · 200k orders → 2–14 ms pages |
| [**project-office-crm**](https://github.com/zvirmykhailo1987-cyber/project-office-crm) · [**hranty**](https://github.com/zvirmykhailo1987-cyber/hranty) | CRM with a GIS map for biogas sites and grain elevators; a grants portal with explained scoring. | 704 + 341 tests · 59/59 · PII scan = 0 |
| [**encore**](https://github.com/zvirmykhailo1987-cyber/encore) | Event-ticketing CRM migration MVP on Django, PostgreSQL, Celery and k3s. | 188 tests · 41/41 · 4,108 rows/s |

#### How I work

- Rules and code first; a model only where they cannot decide, held to a quote it cannot invent.
- A result counts when a test or an eval says so, and a mutation check proves the test would notice.
- Agents read freely and write only inside the repo; sending, publishing and paying stay with people.

Degree in information security (Lviv Polytechnic). Ukrainian, Italian, English.
