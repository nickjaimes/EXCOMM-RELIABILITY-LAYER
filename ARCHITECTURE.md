# ARCHITECTURE — Two Modules, One Soft Update Discipline

The official codebase (`woominsong/ExComm`, Apache 2.0) implements a clean three-stage loop. Adopt it directly; extend it deliberately.

## Stage 1 — Gather Agent States

After every execution step, each of the N solver agents exposes:

- its **current belief state** (a fact sheet), and
- its **remaining plan** (the trajectory it intends to follow).

Critically, agents do **not** see each other's full plans — only the conflict signals and directives the communication layer produces.

## Stage 2 — The ExComm Communication Layer

| Module | Function | Why it matters |
|---|---|---|
| **Online Belief Consistency** | Detects conflicts between agents' fact sheets. Classifies each as **conflicting** (agents hold opposing beliefs), **common** (multiple agents share the same incorrect belief), or **neutral** (no relevant belief). A **verifier agent** resolves conflicts using tools. | Catches the majority of intermediate errors that manifest as cross-agent factual disagreement. The verifier is the only component with external grounding. |
| **Trajectory Diversification** | Jointly analyzes the agents' remaining plans. If trajectories are redundant (converging on the same strategy), it generates **diversification directives** redirecting them toward orthogonal approaches. | Prevents the failure mode where communication collapses N independent explorers into one correlated cluster — destroying the diversity that makes parallel scaling work in the first place. |

## Stage 3 — Per-Agent Soft Updates

The design choice that separates ExComm from naive belief-sharing:

- **Soft belief update** — a verified correction is **appended** to the agent's belief state as an external suggestion with a veracity caveat, **not overwritten**. The agent retains its prior state and can reason about the conflict. Hard updates, by contrast, overwrite beliefs and risk propagating verifier errors irreversibly.
- **Plan redirection** — redundant plans are **augmented** with a new directional hint, **not replaced**.

The final answer is the **majority vote** over the agents' answers — but the votes are cast *after* errors have been caught and diversity preserved, rather than over N independently corrupted trajectories.

## Integration interface (Project deliverable)

An **ExCommNode** wraps the official executor and exposes a clean interface to the rest of the stack:

```
reliability_check(agent_states, plans) -> {corrections, directives, risk_flags}
```

- **Marketplace (Project 1):** before the orchestrator releases an x402 payment, hired agents' intermediate outputs pass through the belief-consistency check. A verifier-confirmed conflict triggers a task-level retry or an escrow hold — rather than paying for a corrupted result. The upstream **LangGraph port** plugs directly into a LangGraph orchestrator graph as a reliability node.
- **Reputation (Project 2):** an error ExComm catches mid-exploration becomes **negative evidence in the agent's passport** — a high-signal, execution-grounded failure record, not a subjective rating.
- **Collusion Detection (Project 3):** the diversification module is a natural defense against collusive convergence — suspiciously correlated plans receive a diversification directive as a **collusion-breaking intervention** before the runtime gate needs to quarantine.

---

Created by Nick Santiago — Founder, QUENNE Initiative
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
