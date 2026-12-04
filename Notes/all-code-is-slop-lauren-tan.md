---
title: 'All Code Is Slop (Except Mine) — Lauren Tan'
source: https://www.youtube.com/watch?v=O_zcc6Xl12g
type: video
author: Lauren Tan ("Potato"), Grokbot at SpaceX SI — AI Engineer talk
duration: 17:31
captured: 2026-12-04
tags: [ai-agents, software-engineering, code-quality, verification, linting, formal-methods]
---

## Summary

A 17-minute AI Engineer conference talk by Lauren Tan (aka "Potato", who works on Grokbot) arguing that the core skill of a software engineer is now maintaining or improving code quality while massively increasing output. Her framing is trust, not blind trust: you invest in the agent's environment so agents reliably do the right thing. She lays out an inverse pyramid of where to spend effort — deterministic code constraints (API design, architecture, lint rules, type systems, compilers, tests) first, then runtime and formal verification, and only a thin layer of prose (rules, skills, AGENTS.md) last. Because the codebase is the single biggest input to an agent, fixes belong in code, not in another line of instructions. She reports that after roughly six months of this, her team shipped 11,000 pull requests in a month with a steady ~0.5% revert rate and improving performance. The talk ends as a pitch for Grokbot's orchestration features.

## Key points

- Thesis: "the meta of being a software engineer" is raising quality while raising volume; treat it as an agent-trust problem, not a prompting problem.
- Inverse pyramid of investment: (1) code design/architecture/refactoring, (2) deterministic static checks — lint rules, type systems, compilers, tests, (3) runtime + formal verification, (4) a little prose (rules/skills/AGENTS.md), which is the least enforceable layer.
- Codebase-as-input: agents copy what already exists, so tech debt, anti-patterns and deprecated code spread like weeds; keep the codebase pristine so agents copy the good patterns.
- Garden analogy: code used to arrive a few PRs at a time (3 reviewed in 2024); now it is a near-continuous stream (she cites ~300/day per engineer), so the engineer's job becomes gardening around permanent constraints.
- Concrete example: Dune, the team's Electron client framework ("Next.js for Electron apps"), bans `useEffect` in product code and splits `electron-main`/`electron-renderer` directories with imports between them forbidden by a dependency-graph analyzer and lint rules.
- Comments are an escape hatch: agents use comments/docs to justify quick fixes and over-rotate corrections into permanent "rules", so Grokbot bans ~99% of comments; lint errors instead instruct the agent to fix the root cause.
- Cursor example: agents patched an architecture clash (VS Code imperative vs React declarative) with `setTimeout`/`requestAnimationFrame`/`requestIdleCallback`, causing heavy GC and jank, then wrote comments justifying each quick fix.
- Verification shift: code review shrinks to reviewing artifacts — videos, screenshots, diagrams, formal proofs. Runtime verification gives agents the ability to run the app and use Chrome DevTools; a "feature map" (a sitemap from the user's point of view) gives shared vocabulary; custom CLIs in skills cut tokens and are testable.
- Formal methods in production (experimental): TLA+ for model-checking flows like cross-device notifications, Lean for proving a custom virtualization library has no flicker/jitter, and Bombadil for property-based UI testing.
- Cost stat she cites: another engineer reports ~70% of daily tokens now go to verification; she says that matches her own usage. Her claim is that agents make previously prohibitive testing/formal methods cheap — a "golden age of software testing."
- Results claimed: 11,000 PRs/month, roughly one stable release per day, 227 people contributing at least one PR in October, revert rate steady around 0.5%, and better startup/typing/chat-switching performance on an Electron app.
- Advice: fix the inner loop and verification story before automating anything — automating a sloppy loop just produces more slop at higher token cost.
- Product pitch (end of talk): Grokbot connectors/routines launch Cursor cloud agents and "projects" to orchestrate hundreds or thousands of agents; on each release it fuzzes the whole app, files a fix PR per bug and auto-merges.

## Takeaways

- Every correction should become a deterministic check or an architectural change — not another paragraph of instructions.
- If a construct needs nuance to use well (e.g. `useEffect`), and agents misuse it, ban it categorically instead of reviewing for it forever.
- Enforce structure with the toolchain (dependency graphs, lint, types); prose rules are unenforceable and decay.
- Budget most agent tokens for verification, not generation; review artifacts, not diffs, once the foundations are solid.
- Honest caveat: the numbers are self-reported by the product's own team and the closing section is a sales pitch — treat the velocity claims as case-study evidence, not benchmarks.

## Related

- [[building-effective-agents]]: the single-agent vs orchestrator-workers trade-off that sits underneath "orchestrate hundreds of agents".
- [[google-antigravity-6-layer-commands]]: the multi-agent command-layer approach this talk implicitly argues you should not build before fixing your codebase and verification.
