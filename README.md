# SK Saimon

I build AI systems that act on real records, and I measure them before I describe them.

Most of my work sits in one of two shapes: **document pipelines** that extract, validate and file at scale with a
written reason for every exception, and **agents** that take actions behind a human approval, with an audit trail that
shows what happened and why.

## What I am working on

- **Agent approval gates** - every write goes through a person, the decision is logged with a stable id, and a retry
  cannot produce a second write.
- **Evaluation you can trust** - ground-truth sets, refusal items, and a negative control that fails the build when the
  measurement itself is broken.
- **Document extraction at scale** - deterministic validation, exception queues, and holding a record instead of
  guessing.

## Public work

| repository | what it does | proof |
|---|---|---|
| [claimcheck](https://github.com/devops-gm88/claimcheck) | claim in, run out, a status on every row | 51 tests; negative control fails the build |
| [local-agent-bridge](https://github.com/devops-gm88/local-agent-bridge) | phone approval in front of sensitive writes | 134 tests |
| [automation-audit](https://github.com/devops-gm88/automation-audit) | ten rules over an n8n export, every finding cites a JSON pointer that re-verifies | 15/15 acceptance, clean control at zero |
| [fleet-inspection](https://github.com/devops-gm88/fleet-inspection) | 15 named acceptance checks that fail the build | 54 tests |
| [signal-method-lab](https://github.com/devops-gm88/signal-method-lab) | 7 arms, 5 seeds, pre-registered | published null with confidence interval |
| [local-llm-k8s](https://github.com/devops-gm88/local-llm-k8s) | single-node k3s model serving with a cost model | 97-107 tokens/s CPU-only, 0 errors |

Site and write-ups: [superintelligencesystems.ca/proof](https://superintelligencesystems.ca/proof/)

## How I work

- A number in a README is a test, a fixture or a CI check, or it is not written.
- If a claim cannot be shown, it is stated as a limitation instead.
- Small systems that a team can own, documented so it can be extended without me.
