# SK Saimon

SK Saimon (SK S), founder of Super Intelligence Systems in Oakville, Ontario. I build AI systems that act on real records, and I measure them before I describe them.

Most of my work sits in one of two shapes: document pipelines that extract, validate and file at scale with a written reason for every exception, and agents that take actions behind a human approval, with an audit trail that shows what happened and why.

## Products

Two live products, both built and run here:

- [Command in Sync](https://www.commandinsync.com): the office system for commercial construction. Estimating, labor burden, AIA change orders and job-cost control in one ledger. Six free office calculators (labor burden, change order, concrete yield, trench spoil, voltage drop, crane rigging), no account needed. GPS coordinates saved by a foreman in the field land in the office log table, the report preview and the printed PDF. Writes are limited to the author or an admin, with an audit trail on every change. 26 Vitest tests at 99.16% statement coverage.
- [Sync Crew](https://www.synccrew.app): the field terminal. Offline GPS timecards with Nominatim street labels and photo log attachments, queued on the phone and synced into Command in Sync on reconnect. Four free MEP trade calculators (pipe offset, cable tray fill, conduit and box fill, wire pull). 23 Vitest tests.

## What I am working on

- Local-first automation loops (`agent-factory`) - free shell gates detect real issues on a schedule, and an LLM runs only on verified findings.
- Evaluation you can trust - ground-truth sets, refusal items, a paired interval, and a negative control that fails the build when the measurement itself is broken.
- Agent approval gates - every write goes through a person, the decision is logged with a stable id, and a retry cannot produce a second write.
- Document extraction at scale - deterministic validation, exception queues, and holding a record instead of guessing.

## Public work

Every row below is one sentence on what it does, the count its suite reports, and the number the repo actually measured. Rows without a CI badge say so and point at the committed run output instead.

| repository | what it does | evidence |
|---|---|---|
| [agent-factory](https://github.com/devops-gm88/agent-factory) | local-first automation loop where free shell gates detect issues before an LLM runs | MIT, CI (`check_public_safe.sh`), local fixtures and one-way sync pattern |
| [eval-harness](https://github.com/devops-gm88/eval-harness) | scoring for retrieval and agent output, with a shuffled-pairing control that fails when the measurement is broken | 76 tests, CI; reproduces 25/30 -> 27/30 and 3/3 refusals; control p = 0.0010 |
| [agent-approval](https://github.com/devops-gm88/agent-approval) | an approval as a single-use, expiring, payload-bound token over a hash-chained ledger | 25 tests, CI; demo does 1 write, records 4 refusals, verifies the chain |
| [claimcheck](https://github.com/devops-gm88/claimcheck) | claim in, per-item evidence report out, with a status on every row | 51 tests, CI; verdict NOT SUPPORTED on a null claim, control at chance p = 0.005 |
| [local-agent-bridge](https://github.com/devops-gm88/local-agent-bridge) | phone approval in front of sensitive writes by a local agent | 134 tests: 133 pass, 1 skipped, CI |
| [automation-audit](https://github.com/devops-gm88/automation-audit) | ten rules over an n8n export, every finding cites a JSON pointer that re-verifies | 24 tests, CI; 14/14 findings re-derived from 12 workflows |
| [fleet-inspection](https://github.com/devops-gm88/fleet-inspection) | pre-use and post-use inspection compared item by item, with photo evidence | 54 tests, CI; 15/15 acceptance checks pass |
| [signal-method-lab](https://github.com/devops-gm88/signal-method-lab) | a hand-written training loop and an experiment design that can report a null | 45 tests, CI; method minus augmentation OOD AUC +0.000 [-0.003, +0.002] |
| [local-llm-k8s](https://github.com/devops-gm88/local-llm-k8s) | single-node k3s model serving with a measured benchmark and a cost model | 12 tests, CI; 104.8-107.1 output tokens/s CPU-only, 0% errors |
| [rag-eval-demo](https://github.com/devops-gm88/rag-eval-demo) | a published eval set: 30 questions, 3 that must be refused, every result in JSON | 25/30 -> 27/30, 3/3 refusals; committed reports, no CI |
| [lora-eval-delta](https://github.com/devops-gm88/lora-eval-delta) | LoRA fine-tune evaluated before and after on the same 100 documents | 35/100 -> 100/100 exact match, 95% CI [+0.55, +0.74]; committed results, no CI |
| [mcp-validation-server](https://github.com/devops-gm88/mcp-validation-server) | MCP server with data-validation tools that return reasons, not exceptions | 139 tests, CI; on PyPI |
| [mcp-connector-lint](https://github.com/devops-gm88/mcp-connector-lint) | three read-only checks for an MCP connector and its directory listing | 81 tests, CI; no network |
| [fastapi-rag-service](https://github.com/devops-gm88/fastapi-rag-service) | typed FastAPI RAG service with Pydantic contracts on every request | 34 tests passed against real Postgres and a real model; no CI |
| [synthetic-etl-env](https://github.com/devops-gm88/synthetic-etl-env) | synthetic transformation tasks with a deterministic verifier and a measured baseline | reference 120/120, model baseline 16/120; committed results, no CI |

Site and write-ups: [superintelligencesystems.ca](https://superintelligencesystems.ca/) | [superintelligencesystems.ca/proof](https://superintelligencesystems.ca/proof/) | [commandinsync.com](https://www.commandinsync.com/) | [synccrew.app](https://www.synccrew.app/)

## How I work

- Numbers in these repos are quoted from a run: a test, a fixture or a CI log. Where a run is missing, the README says that instead of showing a badge.
- If a claim cannot be shown, it is written as a limitation.
- Small systems that a team can own, documented so it can be extended without me.
