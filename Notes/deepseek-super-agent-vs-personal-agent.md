---
title: 'DeepSeek Super agent vs personal agent: who starts the work?'
source: https://www.tiktok.com/@sean_ai_stories/video/7708296908325899542
type: video
author: Sean's AI Stories (@sean_ai_stories, ~10.7k followers)
duration: 18:50
published: 2026-11-15
captured: 2026-12-06
tags: [ai-agents, deepseek, claude-code, multi-agent, opensource, orchestration]
---

## Summary

An 18-minute English explainer that draws the line between two kinds of agent. A personal agent is an executive assistant: always on, it remembers you, but the work starts with you or with a cron job you scheduled. A super agent is a teammate that picks up work before you know it was assigned. Sean points at a DeepSeek open-source prototype that behaves the second way: tag it on a GitHub issue, a router opens a ticket, and a worker comes back with a pull request. He ran it side by side with Claude on the same repo and commented "how did this go" on both issues — Claude did not reply, the super agent replied on both. He is explicit that it is a prototype: he had to tag it three times before it picked up a single issue. His conclusion is that the interesting shift is not smarter agents but the change from "one person using an agent" to humans and agents working as a team.

Note: this summary is built from the creator's own caption plus nine sampled frames (a talking-head bubble over whiteboard diagrams and GitHub issue pages). The full spoken track was not transcribed, so detail beyond that is not claimed.

## Key points

- Definition used in the video: personal agent = starts when you or a scheduler start it; super agent = starts from an event, without you.
- Architecture shown on the slides: `@agent → Router → ticket → worker`, with "one ticket per job" and "always on"; the personal-agent path is `@claude → fresh job → pull request` with nothing routing in or out.
- Subagent vs lead: a subagent is "a helper in one chat", while a lead splits one question across peers that hand work off.
- The open question the slides keep returning to: how much "human in the loop" you want, and whether the agent designs before asking questions.
- Demo repo is deliberately small and buggy (e.g. `format_amount()` renders 1000 USD instead of 10.00 USD, a 10% discount applied when none was given), so each issue can be a self-contained ticket.
- The A/B claim: same repo, same issue threads, Claude stayed silent when asked "how did this go", the DeepSeek prototype answered on both issues.
- Reliability caveat, stated by the creator: three tags were needed before one issue was picked up. It is a prototype, not a product.
- Framing: the unit of work moves from "a person prompting an agent" to "a team of humans and agents with tickets as the interface".

## Takeaways

- The meaningful distinction is the trigger: scheduled/prompted (personal) versus event-driven, ticket-owning (super).
- The ticket/PR is the integration point — it is what lets a human and several agents share a queue without a chat protocol.
- Unreliable pickup (3 tags for 1 issue) is the real gap; an event-driven agent that misses events is worse than a manual one, so observability on the router matters more than model quality.
- Running the same repo against two agents and asking the same follow-up question is a cheap, honest benchmark; worth repeating before believing any orchestration demo.

## Related

- [[orca-agent-team-holetex]]: the practical version — worktrees, a coordinator agent, and a VPS so the team runs without a laptop.
- [[building-effective-agents]]: orchestrator-workers vs single-agent guidance; this video's router/ticket/worker is that pattern with a queue attached.
- [[google-antigravity-6-layer-commands]]: another take on layering commands above agents; here the layer is a ticket router instead.
