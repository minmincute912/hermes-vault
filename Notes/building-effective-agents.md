---
title: Building effective AI agents
source: https://www.anthropic.com/engineering/building-effective-agents
type: article
author: Anthropic (engineering)
captured: 2026-12-03
tags: [ai-agents, llm-architecture, workflows, prompt-engineering, tool-design]
---

## Summary

Anthropic's engineering post argues that the successful LLM agent systems they saw in production were built from simple, composable patterns rather than heavy frameworks. It splits agentic systems into two categories: workflows, where LLMs and tools run along predefined code paths, and agents, where the model directs its own process and tool use. It then walks through a progression of patterns from a bare augmented LLM to prompt chaining, routing, parallelization, orchestrator-workers and evaluator-optimizer loops, and finally autonomous agents. The through-line is to start with the simplest thing that works, measure it, and add complexity only when it demonstrably improves results. Two appendices cover real applications (customer support, coding) and how to prompt-engineer tools.

Note: the page carries an editor's caveat that much of the tooling landscape described here has changed since December 2024, and points readers to Anthropic's newer "managed agents" material for the current approach. The patterns themselves still read as the core content.

## Key points

- Definitions: workflows = LLMs orchestrated through predefined code paths; agents = LLMs that dynamically direct their own steps and tool calls. Both sit under "agentic systems".
- Start simple. For many applications a single LLM call with retrieval and good in-context examples beats any multi-step system; agentic designs trade latency and cost for performance.
- Frameworks (Agent SDK, Strands, Rivet, Vellum) speed up the start but add abstraction that hides prompts and responses, hurting debuggability and tempting unnecessary complexity. Prefer calling the API directly; if you use a framework, know what is underneath.
- Building block: the augmented LLM — a model plus retrieval, tools and memory, with a clean, well-documented interface. MCP is one way to wire in third-party tools.
- Prompt chaining: fixed sequence of steps with optional programmatic "gates" between them. Good when the task splits cleanly into fixed subtasks; trades latency for per-step accuracy.
- Routing: classify the input, send it to a specialised prompt, toolset or model. Also used to send easy queries to cheap models and hard ones to stronger models.
- Parallelization: sectioning (independent subtasks at once) or voting (same task several times, aggregate). Separate calls per consideration often beat one call juggling everything — e.g. a guardrail model screening while another answers.
- Orchestrator-workers: a central LLM decomposes the task at runtime and delegates to workers, then synthesises. The flexible cousin of parallelization — subtasks are not known in advance.
- Evaluator-optimizer: one model generates, another critiques, loop. Fits when evaluation criteria are clear and iteration measurably improves output.
- Agents: an LLM using tools in a loop, taking ground truth from the environment (tool results, code execution) at each step, pausing for humans at checkpoints or blockers, and stopping on a completion condition or an iteration cap. Use for open-ended problems where the path cannot be hardcoded; expect higher cost and compounding errors, so sandbox and test heavily.
- Combine and customise the patterns freely; the discipline is measuring and iterating rather than following a prescribed architecture.
- Three core principles: simplicity in design, transparency of planning steps, and a carefully crafted agent-computer interface (ACI).
- Appendix 1: customer support and coding are the two strongest fits, because both combine conversation and action, have clear success criteria, allow feedback loops, and admit human oversight. Coding also has automated tests as verifiable feedback, though human review is still needed for broader system requirements.
- Appendix 2 (tools as prompts): give the model room to think before committing output, keep formats close to natural text, and avoid formatting overhead such as line-count headers or heavy string escaping. Think of tool definitions as docstrings for a junior developer: examples, edge cases, input requirements, boundaries from neighbouring tools. Test with many inputs and poka-yoke the arguments — Anthropic spent more effort optimising tools than the overall prompt on SWE-bench, e.g. forcing absolute file paths after relative paths caused failures.

## Takeaways

- Before reaching for an agent framework, write the plain LLM call and only add a workflow layer if evaluation shows a gain.
- Pick the pattern from the shape of the task: fixed steps -> chaining; distinct input types -> routing; independent pieces -> parallelization; unknown subtasks -> orchestrator-workers; clear quality bar -> evaluator-optimizer; unpredictable path -> agent.
- Treat tool schemas as first-class prompt work and instrument the agent so its plan and tool calls are visible.
- For any autonomous agent, budget for sandboxed testing, iteration caps and human checkpoints, not just capability.
