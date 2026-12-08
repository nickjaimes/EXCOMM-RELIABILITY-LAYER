# IMPLEMENTATION ROADMAP

## Phase 1 — Reproduce the baseline (Week 1)

The official repository is complete and runnable. Reproduce the paper's core numbers on a small subset:

```bash
# AIME 2024 with ExComm, N=4
python run.py --method excomm --benchmark aime2024

# Ablation: no trajectory diversification
python run.py --method excomm --benchmark aime2024 --no-diversify

# Ablation: hard updates instead of soft
python run.py --method excomm --benchmark aime2024 --hard-update
```

The executor (`excomm/executor.py`) handles ExComm, Independent, MAD, and MoA in a unified interface; `excomm/consistency.py` contains the conflict-detection logic. The framework is based on **Co-Sight** (ZTE-AICloud). Framework ports in `framework_ports/` cover **LangGraph** and **smolagents** — the LangGraph port matters for integration with the marketplace orchestrator (Project 1).

## Phase 2 — Integrate with the infrastructure stack (Weeks 2–3)

- **Marketplace integration:** before the orchestrator releases an x402 payment, route hired agents' intermediate outputs through ExComm's belief-consistency check. A verifier-confirmed conflict triggers a task-level retry or an escrow hold.
- **Reputation integration:** a mid-exploration error caught by ExComm becomes negative evidence in the agent's passport (Project 2) — execution-grounded, not subjective.
- **Collusion integration:** repurpose the trajectory diversification module as a collusion-breaking intervention when two agents' plans become suspiciously correlated (Project 3).

**Deliverable:** an **ExCommNode** wrapping the official executor:
`reliability_check(agent_states, plans) -> {corrections, directives, risk_flags}`

## Phase 3 — Extend beyond the paper (Weeks 4–5)

Original contributions on the axes the paper leaves open:

- **Adaptive communication budget** — ExComm currently communicates at every step. Build a learned or heuristic gating function deciding *when* to invoke the consistency check, based on conflict severity and remaining budget. The paper's own framing — "what to share, when to intervene, and how to balance correction with diversity" — names this as an open design space.
- **Cross-framework verification** — agents on LangGraph, smolagents, CrewAI represent beliefs differently. Build a normalization layer mapping heterogeneous agent states into a common fact-sheet schema before conflict detection.
- **Verifier reliability auditing** — the soft-update design protects against verifier errors, but the verifier is a single point of failure. Add a verifier confidence signal and a **multi-verifier consensus mode** for high-stakes tasks: two independent tool-grounded verifiers must agree before a correction is issued.

---

## The hard problems

1. **Verifier reliability** — corrections are only as good as the verifier. A wrong soft-appended correction sits beside the original belief, and the agent may reason over two conflicting "facts" into a third, worse error. The deeper problem is **calibration**: when should the system trust the verifier's resolution versus flagging the conflict for human review?
2. **The diversity–correction trade-off** — communication can collapse agents into a few correlated groups; premature convergence in a shared state can make communication *worse* than independent sampling (Scaling Discovery). Diversification mitigates; it does not solve. Open question: measure the marginal value of communication at each step.
3. **The cost of verification** — every conflict resolution invokes a tool-using verifier. N=4-beats-N=8 is a system-level win, but per-step verifier overhead is non-trivial. Production needs a **budget-aware scheduler** allocating verification where expected error-reduction is highest.
4. **Heterogeneous agent pools** — ExComm assumes N interchangeable solvers on the same task. In a marketplace, "parallel agents" are different vendors' specialists with different capabilities, tools, and belief representations. Adapting ExComm to heterogeneous teams is an open research direction beyond the paper's scope.

---

Created by Nick Santiago — Founder, QUENNE Initiative
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
