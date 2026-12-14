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

| [**entity-graph**](https://github.com/zvirmykhailo1987-cyber/entity-graph) · [demo](https://entity-graph.159.195.219.73.sslip.io/docs) | Posts in five languages become a Neo4j knowledge graph that answers with the source sentence attached. | NER F1 0.926 on a held-out set · 81 tests · 21/21 injected bugs caught |
| [**episode-forge**](https://github.com/zvirmykhailo1987-cyber/episode-forge) · [demo](https://episode-forge-demo.159.195.219.73.sslip.io) | A logline becomes a 30–60 s animated episode: writer, director and QC agents; a person sees only the shots QC could not pass. | QC judged 48 of 60 frames right on a blind set · 58 tests |
| [**flowpilot**](https://github.com/zvirmykhailo1987-cyber/flowpilot) | A Playwright agent for subscription flows: the model says what the page is, code decides what to click; a release gate picks what ships. | 0 false success, 0 bait in 72 visits on sites written after the freeze · 418 tests · 23/23 |

#### Checking documents and data

| | What it does | Measured |
|---|---|---|
| [**quote-desk**](https://github.com/zvirmykhailo1987-cyber/quote-desk) | Drafts quotes from customer e-mails; takes a line alone only when it read every word of it. | 954 tests · 184/184 injected bugs caught |
| [**factkeeper**](https://github.com/zvirmykhailo1987-cyber/factkeeper) | Finds knowledge-base statements that contracts and e-mails no longer support, with the proving quote. | 81 of 131 faults on a blind set · 1159 tests · 218/218 |
| [**totals-match**](https://github.com/zvirmykhailo1987-cyber/totals-match) | Reconciles orders, payouts, invoices and bank lines of a small business to the cent. | 0.70% wrong matches on a blind set · 569 tests · 255/255 |
| [**trackcheck**](https://github.com/zvirmykhailo1987-cyber/trackcheck) | Finds twelve kinds of faults in video annotation (CVAT, COCO, MOT) for a person to review. | 227 of 237 faults on a blind set · 1033 tests · 289/289 |
| [**pif-desk**](https://github.com/zvirmykhailo1987-cyber/pif-desk) | Drafts of the EU cosmetic Product Information File on open EU data; code decides what code can decide, a qualified assessor signs. | 418 tests · 125/125 injected bugs caught |

#### Systems

| | | |
|---|---|---|
| [**keel**](https://github.com/zvirmykhailo1987-cyber/keel) | Claude Code plugin: the conventions, skills and guard hooks I use daily, packaged for a team. | 268 tests · CI on Linux, Windows, macOS · 20/20 |
| [**codebrief**](https://github.com/zvirmykhailo1987-cyber/codebrief) | A code graph for Claude Code that says what an edit touches, with an MCP server and plugin, and measures how often it is right. | 162 tests · 32/32 injected bugs caught |
| [**garage-os**](https://github.com/zvirmykhailo1987-cyber/garage-os) · [demo](https://garage-os-demo.159.195.219.73.sslip.io) | Multi-tenant SaaS for car-service networks; app scoping plus Postgres row-level security. | 165 tests on Postgres · 33/33 · 200k orders → 2–14 ms pages |
| [**project-office-crm**](https://github.com/zvirmykhailo1987-cyber/project-office-crm) · [**hranty**](https://github.com/zvirmykhailo1987-cyber/hranty) | CRM with a GIS map for biogas sites and grain elevators; a grants portal with explained scoring. | 719 + 356 tests · 59/59 · PII scan = 0 |
| [**encore**](https://github.com/zvirmykhailo1987-cyber/encore) | Event-ticketing CRM migration MVP on Django, PostgreSQL, Celery and k3s. | 188 tests · 41/41 · 4,108 rows/s |

#### How I work

- Rules and code first; a model only where they cannot decide, held to a quote it cannot invent.
- A result counts when a test or an eval says so, and a mutation check proves the test would notice.
- Agents read freely and write only inside the repo; sending, publishing and paying stay with people.

Degree in information security (Lviv Polytechnic). Ukrainian, Italian, English.
