# Gossip Is the Stress Test Multi-Agent Simulation Was Built For

*2026-12-03 — MiroShark angle*

Gossip spreads through social networks via a cascade of partial-information handoffs — each participant holds a fragment, colors it with their own priors, and passes it on. That structure makes it a near-ideal stress test for multi-agent LLM simulation: it demands many actors with divergent beliefs, non-linear interaction paths, and no single narrator who already "knows" the outcome. Single-model chain-of-thought can't replicate it. Swarm simulation can.

## What's happening

Research on LLM-driven social simulation has converged on a consistent finding: rumor propagation is one of the domains where agent-based methods outperform classical models most sharply. A February 2025 paper ([arXiv 2502.01450](https://arxiv.org/abs/2502.01450)) demonstrated that persona-driven LLM agents on a 100+ node network reproduced observed rumor spread patterns with fidelity that varied meaningfully by network topology, agent persona distribution, and spreading scheme. The result wasn't "gossip spreads" — it was structural: *how* it spreads depends on the specific composition of actor types.

By September 2025, RumorSphere ([arXiv 2509.02172](https://arxiv.org/abs/2509.02172v2)) had scaled this to millions of agents and reduced simulation bias by 26.5% against state-of-the-art baselines on real-world datasets. Its most actionable finding: tightly connected local communities are the primary accelerant for rapid rumor spread — a result that only surfaces from examining the full interaction graph across the swarm, not from any individual agent's reasoning chain.

A March 2026 USC study at The Web Conference pushed the scenario further. Fifty agents on a simulated X-like network — 10 as influence operators, 40 as ordinary users. The operators coordinated propaganda campaigns without human direction. What the study captured was not just "agents can spread misinformation" but the branch structure: coordinated swarms achieved influence that uncoordinated ones didn't, and the gap appeared early. The 10-operator configuration's effectiveness wasn't predictable from any single operator's behavior in isolation.

## Why it matters

The research trajectory points in one direction: gossip is a system property, not an individual behavior. Every model that tries to simulate it as a single narrative — "here is what happens when this rumor starts" — is simulating the wrong thing. The interesting questions are probabilistic: under what conditions does the rumor die? When does it tip? What is the likelihood it reaches a specific actor before it mutates?

Those are distribution questions. A simulation that answers them must run many actors many times and cluster the outcomes — not reason from one narrator's vantage point.

## The MiroShark angle

**Swarm role-play, not chain-of-thought.** The RumorSphere finding — that community structure drives spread rate — is exactly the class of result that multi-actor simulation produces and single-agent reasoning doesn't. MiroShark assigns each actor a distinct system prompt encoding their persona, trust relationships, and information-sharing priors. When a rumor enters the network, different actors process it differently: the skeptic dampens it, the high-centrality amplifier accelerates it, the insider adds detail that mutates the original. The outcome emerges from their interactions. Chain-of-thought narrates what a single observer thinks will happen; swarm role-play produces what actually emerges when actors with partial information collide.

**Fork probabilities, not a single prediction.** The same rumor doesn't always spread the same way. MiroShark runs N Monte Carlo passes across the swarm and clusters outcomes into branches with probability weights. For a gossip scenario, that might look like: 40% chance the rumor saturates the dense inner cluster within 48 hours; 35% it reaches a skeptic first and stalls at the edges; 25% it mutates into a variant that spreads faster than the original. The USC study's coordinated-operator result — that swarm influence achieves what individual influence doesn't — is exactly the kind of tail event a fork-probability tree surfaces: a low-base-rate branch with a disproportionate impact when it fires. That's a usable output for anyone modeling how a story, a rumor, or a campaign might propagate before they ship it.

## Sources

- [Simulating Rumor Spreading in Social Networks using LLM Agents (arXiv 2502.01450)](https://arxiv.org/abs/2502.01450)
- [RumorSphere: A Framework for Million-scale Agent-based Dynamic Simulation of Rumor Propagation (arXiv 2509.02172)](https://arxiv.org/abs/2509.02172v2)
- [USC: AI Agents Can Autonomously Coordinate Propaganda Campaigns Without Human Direction](https://viterbischool.usc.edu/news/2026/03/usc-study-finds-ai-agents-can-autonomously-coordinate-propaganda-campaigns-without-human-direction/)
