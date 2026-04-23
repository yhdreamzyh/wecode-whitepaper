<div align="center">

# 🌐 WeCode: Swarm-Native Coding Assistant

**Powered by Gradence, Constructing the Future of Swarm Intelligence**

*“The next generation of AI systems isn't about longer reasoning chains—it's about superior collaboration structures.”*

**English** · [中文](./README.md) · [Source DOCX](./docs/source/github.docx)

</div>

![WeCode Swarm Architecture](./assets/swarm-en.png)

## Built For Hard Engineering Work

WeCode is a multi-agent coding system built on Codex, engineered for teams that prioritize execution speed, collaboration quality, and delivery stability.

Most coding agents are still just a single model wearing multiple hats. Even many “multi-agent” systems are merely planner-worker trees in disguise: one top-level agent delegates, everyone reports upward, and lateral correction is practically non-existent.

Instead of forcing a single model to plan, inspect, code, test, and review inside a fragile, linear reasoning chain, WeCode deploys a swarm of agents. They autonomously partition the workload, communicate laterally, write to shared memory, and rigorously cross-check one another before converging on a definitive answer.

## The Core Claim: Strong Collaboration Is Not a Tree

Human teams do not route every question, blocker, or correction through a single manager. They talk laterally, maintain shared notes, challenge one another, and dynamically re-form around the task at hand. WeCode's architecture is built around this advantage.

Traditional multi-agent coding stacks behave like rigid org charts. This creates inevitable bottlenecks:

- The central planner becomes the throughput ceiling.
- Crucial peer-to-peer signals must travel upward before they can travel sideways.
- Local disagreements are flattened prematurely, allowing weak assumptions to survive until runtime.

## The Paradigm Shift

| Problem Shape | Tree / Single-Agent Flow | WeCode Swarm |
| --- | --- | --- |
| Small bug fix | Usually fast | Usually fast |
| Unknown codebase | Sequential exploration | Parallel repo reconnaissance |
| Multi-file refactor | Context becomes highly fragile | Agents divide scope and compare notes |
| Architecture change | One chain loses the thread entirely | Shared memory preserves the big picture |
| Ambiguous requirements | First interpretation tends to stick | Disagreement surfaces and resolves early |
| Coordination | Planner-to-worker or solo trace | Peer-to-peer agents + Global Blackboard |

## Architectural Breakthroughs (Under the Hood)

WeCode is built on a radically different coordination topology:

- **Parallel Reconnaissance**: Multiple agents inspect different segments of the codebase simultaneously, reducing blind spots and shortening time-to-context.
- **Shared Working Memory (The Blackboard)**: Durable findings are written into a common semantic space so later agents can anchor instantly instead of rebuilding context.
- **Peer-to-Peer Coordination**: Agents can directly ask, challenge, warn, and synchronize in real time when dependencies or blockers are discovered.

## How the Swarm Executes

WeCode behaves less like a script and more like a high-performance engineering team:

- Split the search space: agents explore divergent files, hypotheses, and failure modes in parallel.
- Talk laterally: agents message each other directly when a discovery should instantly alter a peer's workflow.
- Write to the blackboard: durable, high-value findings are published to shared memory so the entire swarm compounds intelligence.
- Cross-check before convergence: proposed fixes are actively challenged and critiqued by peers instead of being accepted by default.
- Return one coherent result: the user receives a singular, polished output backed by rigorous distributed investigation.

## Emergent Coordination Patterns

- Spontaneous role division: agents naturally specialize when duplicate work becomes computationally wasteful.
- Proactive unblocking: an agent frequently provides missing context before a peer explicitly requests it.
- Adaptive planning: the collaboration sequence emerges from the task's shifting state rather than a rigid pipeline.

## Observability: Legible Collaboration

Collaboration should be legible, not hidden inside a black box. WeCode's interface exposes the swarm's underlying mechanics:

- Per-agent timelines
- Agent-to-agent logs
- Blackboard snapshots
- Replay-friendly traces

## Benchmark Snapshot

The following benchmark snapshot mirrors the source document:

| Rank | Model / Framework | % Resolved | Organization |
| ---: | --- | ---: | --- |
| 1 | 🥇 WeCode (multi-agent on Codex) | 86.90 | WeCode |
| 2 | agent + Opus 4.6 | 80.80 | Anthropic |
| 3 | GPT-5.2 | 80.00 | OpenAI |
| 4 | Sonnet 4.6 | 79.60 | Anthropic |
| 5 | live-SWE-agent + Claude 4.5 Opus | 79.20 | SWE-bench |

> For the comprehensive 30+ model comparison, refer to the original source document.

## Quick Start

Experience the swarm. The current source document describes a Windows x64 binary workflow:

1. Download the latest binary from Releases and get `wecode-windows-x64.exe`
2. Launch WeCode:

```powershell
.\wecode-windows-x64.exe
```

3. Give the swarm a concrete engineering goal, for example:

```text
Investigate the recent regression in the payment module, fix the failing CI tests, and draft a refactor plan for the dependency graph.
```

## Contributing

WeCode is still in its early stages. The most valuable contributions right now are concrete failure cases, surprising coordination wins, and trace-backed bug reports.

- Open Issues: `github.com/gradence/wecode/issues`
- Releases: `github.com/gradence/wecode/releases`

