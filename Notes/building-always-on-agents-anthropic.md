---
title: 'Building always-on agents (Anthropic)'
source: https://claude.com/resources/articles/building-always-on-agents
type: article
author: William Hu, Anthropic
published: 2026-11-13
captured: 2026-12-06
tags: [ai-agents, anthropic, architecture, always-on, memory, permissions]
---

## Summary

Anthropic's engineering guide to "always-on" agents — agents that are stateful and proactive, keep context across sessions and act without supervision. The key insight is that "always on" is a UX label, not a runtime fact: the agent spends most of its time asleep and wakes for short **runs**, each inside a **session** that holds the transcript of messages and tool calls. The core loop is unchanged; what differs is the architecture around it, built from five primitives: **event inbox, timers, memory, permissions, outbox**. Anthropic argues the pattern is now practical because models have better judgment about when to check in and because long-horizon work got much cheaper (their example: Opus 5.5 costs 78% less per solved task than Opus 5 on a long-horizon coding benchmark, vs 40% on typical workloads). The article ends with Claude Managed Agents (beta), which hosts memory, sandboxing and the credential vault for you.

## Key points

- **Cycle:** event → worker starts a run in a new or resumed session → read memory → act within permissions → update memory → push to outbox → dispatcher delivers. A run can set a timer; a user reply re-enters as an inbox event.
- **Event inbox** (why not call the agent directly): direct calls let two events start competing runs and let a crash lose an event. Inbox = durable table + HTTP handler + background worker. Track status, dedupe on source IDs, start with one inbox per user.
- Inbox best practices: handler acknowledges fast (webhook providers treat slow responses as failures) and defers deep checks such as prompt-injection screening to the run; inbox is the source of truth so a dead worker can retry; one active worker per inbox; batch pending events (several user messages → one run, one reply); choose explicitly whether a mid-run event queues, folds into the current run, or interrupts.
- **Timers** are separate from the inbox and split into *follow-ups* (a deadline the agent sets for itself) and *schedules* (recurring cadence, e.g. a daily newsletter). A scheduler polls at a fixed interval, marks follow-ups done or advances schedules, then writes an event and wakes the worker. You can use a durable execution engine instead of writing this service.
- **Memory** gets its own store (a directory of files in Claude's products, mapped to a database or object store so memory outlives the worker). Rule of thumb: only store what the agent cannot look up again; otherwise store a pointer.
- Memory categories: *user instructions* (loaded at the start of every run), *user notes* (role, preferences, corrections — one file first, later many small files with only an index loaded), *past messages* (so nothing is repeated), *task progress* (done vs left, so a new run resumes).
- **Dreaming**: a maintenance pass that reviews past sessions, replaces outdated memories and finds patterns only visible across many runs.
- **Context window**: system prompt + tool defs + memory files are overhead on *every* run — keep it lean and use prompt caching. New sessions start with only overhead plus the triggering events; long sessions should be compacted or restarted, so anything that must survive goes into memory.
- **Permissions** are the highest-risk area: the run carries the user's access and is unattended. Three pieces: a *credential store* as a proxy outside the agent environment that injects credentials into outgoing requests; *auto mode* with classifiers that block dangerous actions; and *deferred tool calls* where the run ends, the session is saved mid-call, the user answers (e.g. an MCP Apps card) and the answer returns as an inbox event that resumes the session. While waiting, the worker handles other events.
- **Outbox**: background agents report outcomes, not step-by-step reasoning. A run ends by sending to the outbox, by deciding nothing is needed, or by deferring for input. A simple "send" tool suffices for most; a real outbox is for pacing and error recovery. Tune volume with evals and start quiet, earning attention over time.
- **Claude Managed Agents (beta)** hosts what is hardest: versioned, syncable memory stores (with a read-only option for untrusted external content), dreaming in research preview, and a harness/sandbox/session-log split ("decouples the brain from the hands") so a failed sandbox is replaced or a failed harness resumes from the last event. Security comes from a credential vault plus permission policies and deferred calls. Scheduled deployments start a session directly without the inbox; follow-up timers, the inbox and any outbox remain yours to build.

## Takeaways

- Build the five primitives before touching prompts; reliability lives in the queue, not the model.
- The inbox is the source of truth and should be idempotent — that single decision makes crash recovery and dedupe tractable.
- Store pointers, not copies; memory should hold only what cannot be looked up again.
- Treat every always-on run as unattended with the user's credentials: proxy the credentials, classify risky calls, and make approval an event rather than a blocking wait.
- Message pacing is a product decision worth evals — an agent that pings too often gets muted, and a muted agent is not "always on".

## Related

- [[deepseek-super-agent-vs-personal-agent]]: the event-driven "router → ticket → worker" prototype; this article is the engineering spec underneath that idea.
- [[orca-agent-team-holetex]]: practical multi-agent orchestration with worktrees and a coordinator, complementary to this runtime architecture.
- [[building-effective-agents]]: the orchestrator-workers and single-agent patterns that decide what a run actually does.
