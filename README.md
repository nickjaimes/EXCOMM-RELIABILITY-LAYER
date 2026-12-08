# EXCOMM — Error-Resilient Test-Time Scaling

**The infrastructure of correctness: individual agent errors, caught during exploration — before they poison the collective outcome.**

The fourth pillar of the QUENNE agent-economy series. The first three projects build the infrastructure of *trust*; ExComm builds the infrastructure of *correctness*.

## The motivating finding

**The majority of intermediate errors in parallel agentic reasoning produce detectable cross-agent factual conflicts before they corrupt the final answer.**

Existing test-time scaling methods fail because they let agents **self-detect** mistakes (unreliable), or refine only **after** errors have already shaped the reasoning path. ExComm intervenes **during exploration**, while the error is still catchable.

## The loop in one view

1. **Gather agent states** — after every execution step, each of the N solver agents exposes its belief state (a fact sheet) and its remaining plan. Agents never see each other's full plans — only conflict signals and directives.
2. **ExComm communication layer** — an **Online Belief Consistency** module detects and classifies cross-agent conflicts (conflicting / common / neutral) and a tool-using verifier resolves them; a **Trajectory Diversification** module redirects redundant plans toward orthogonal approaches.
3. **Per-agent soft updates** — a verified correction is *appended* as an external suggestion with a veracity caveat, never overwritten; redundant plans are *augmented* with a hint, never replaced. The final answer is a majority vote — cast after errors are caught and diversity preserved.

Full detail: [ARCHITECTURE.md](ARCHITECTURE.md) · Phases: [ROADMAP.md](ROADMAP.md)

## Performance profile (the paper's results)

Evaluated on **AIME 2024, AIME 2025, and GAIA** with Gemini-2.5-Flash-Lite and Qwen3.5-4B (code interpreter + web search):

- **Average gains: +5.7% and +5.0%** over the best-performing test-time scaling baselines.
- **Cost efficiency:** ExComm with **N=4** solver agents matches or outperforms independent scaling with **N=8**, at lower API cost — targeted exploration-stage communication beats brute-forcing more trajectories.
- **Diversity:** stronger trajectory diversity than adapted communication baselines — the diversification module prevents the collapse that normally accompanies inter-agent communication.

Built-in ablations as experimental controls: `--no-diversify`, `--hard-update`, `--no-verifier` — each tests one of the three design choices that make ExComm work. Official codebase: `woominsong/ExComm` (Apache 2.0), based on Co-Sight (ZTE-AICloud), with LangGraph and smolagents framework ports.

## Where ExComm fits — the complete stack

| Layer | Project | Function | ExComm's role |
|---|---|---|---|
| Commerce | Decentralized Marketplace | Discovery, delegation, payment | Reliability gate before payment release |
| Trust | Portable Reputation | Evidence-based scoring | Execution-grounded failure evidence |
| Security | Collusion Detection | Multi-modal collusion detection | Diversity preservation as a collusion-breaker |
| **Correctness** | **ExComm** | **Exploration-stage error control** | **Prevents corrupted outputs from entering the stack** |

The first three projects assume the agents' outputs are worth evaluating. **ExComm is what makes that assumption safe.** Without it, the marketplace settles payments for corrupted work, the reputation layer records corrupted evidence, and the collusion detector flags legitimate coordination as suspicious. ExComm is the correctness substrate the rest of the stack rests on.

## Status — honest frame

**Blueprint / integration stage.** This repository holds the complete design: the two-module architecture and soft-update discipline, the performance profile, the three-phase roadmap (reproduce → integrate with Projects 1–3 → extend beyond the paper), and the four hard problems. The official ExComm codebase exists upstream under Apache 2.0; this project adopts and extends it. No code has been run from this repository yet.

---

Created by Nick Santiago — Founder, QUENNE Initiative
Powered by Muse AI
© 2026 Nick Santiago · Free to use · Copying or republishing without permission is not allowed.
