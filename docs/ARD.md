# NodeAgentSpec — Agent Requirement Document

**Decision:** Use a shared, adaptable operating contract when teams need to define goals, state, permissions, recovery, traces and user control for long-running agents. **Status:** this repository is a Markdown specification pack, **not** an agent runtime. Implemented state here means documents and an anchor checker, not runtime guarantees. [Anthropic FDE method](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents)

## Problem and manual baseline
Engineers start with a capable model loop, then discover unclear cancellation, hidden costs, missing worker state and unverifiable completion. The manual baseline is a product-specific requirements document, spreadsheet of permissions, runbook and acceptance matrix written from scratch. Compare authoring time, missing safeguards caught before review, and independent reviewer agreement. No measured adoption baseline is checked in. Simple deterministic tasks may need only direct code and a checklist.

## Scope and user interaction
- **Trigger/input:** an engineer adopts the pack and supplies a real workflow, agents/tools, owned resources, permissions, budgets, success criteria, escalation and human roles.
- **Output:** product-specific operating documents and referenced acceptance tests in the consuming repository. Use the exact capability/worker/room/eval templates rather than pretending generic policy grants authority.
- The pack does not run an assistant, connect accounts, monitor live jobs, execute tools or store company context. No live deployment or certification is implied by validating citations.

## Present documentation and intended consumer architecture

```mermaid
flowchart LR
  A["Engineer and domain owner"] --> B["Copy and tailor document pack"]
  B --> C["Define state, roles, skills and bounds"]
  C --> D["Independent design review"]
  D --> E["Consumer implements executable contracts"]
  E --> F["Consumer runs acceptance cases"]
  F --> C
```

```mermaid
flowchart TD
  A["Consumer receives a goal"] --> B["State and policy classify the request"]
  B --> C{"Authorized and within budget?"}
  C -->|No| D["Show block reason or ask human"]
  C -->|Yes| E["Worker attempts scoped tool action"]
  E --> F{"Attempt still eligible to publish?"}
  F -->|No| G["Reject stale result and preserve history"]
  F -->|Yes| H["Publish artifact and trace"]
  H --> I["User can inspect and steer"]
```

The second diagram is prescribed consumer behavior, not execution within this repo. [Reading route](START_HERE.md) · [Harness](../harness.md) · [Permissions](../permissions.md) · [Worker tests](../evals.md) · [Trace vocabulary](../trace-schema.md)

## Authority and governance
A model proposes; host and tool layers enforce entitlements, budget and approval. Distinguish internal read, external read, local write and consequential side effects. Refuse unknown or stale approval; retain attributable evidence without exposing payload secrets. Keep collaborators able to see and intervene. Pack contributors should never paste private logs or production credentials into examples. A consuming product decides its own policies, data handling, approval boundaries and escalation owners.

## Evaluation and acceptance
| Level | Check | Expected result |
|---|---|---|
| Pack | `node .tours/validate.mjs` ([implementation](../.tours/validate.mjs)) | Paths and headings resolve; not an agent test |
| Adoption | Review tailored [templates](../templates), [readiness](../readiness.md) and permissions decision table | No generic defaults passed off as policy; owners and failure behavior stated |
| Consumer | Count-to-N, interrupt/retarget, parallel goals, premature done, stale attempt and no-write on cancellation | Inspect real state and artifacts; no unsupported terminal claims |
| Pilot | Independent re-run over a real product scenario and compare with manual workflow | Agree baseline, zero-tolerance failures, and quality, latency and cost thresholds before broad adoption |

## Rollout, sustain and open questions
Pack maintainer owns spec/tour quality; consumer engineers own runtime correctness; domain owner defines acceptance; designated human controls release. Pilot in one workflow, record gaps, and revise the pack only if another consumer can understand the change. No rollout date, named owner for downstream agents, or measured business result is assumed. If a consuming agent misses a permission or recovery gate, disable that action path and revert to manual work until revalidated.
