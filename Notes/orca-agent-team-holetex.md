---
title: 'Orca: run a whole team of AI agents in parallel 24/7 (Holetex)'
source: https://www.youtube.com/watch?v=7DiQulxI1IE
type: video
author: Holetex (Tùng)
duration: 34:17
published: 2026-11-28
captured: 2026-12-04
tags: [ai-agents, orca, claude-code, codex, orchestration, self-hosting, tailscale]
---

## Summary

A 34-minute Vietnamese tutorial and demo of Orca, an open-source (MIT, by Stably AI, launched March 2026 — the video cites ~140k GitHub stars) environment in which you run your own coding agents — Claude Code, Codex, Gemini/Antigravity and others — side by side. Orca is not an agent: it is the workspace around them. Its core trick is giving every task its own git worktree and branch, so parallel agents never overwrite each other, plus an in-app diff/comment loop and a server mode that lets a laptop or phone act purely as the UI. The video walks through install, an orchestration demo where one Claude agent splits four GitHub issues across two Claude workers, one Codex and one Antigravity, has each open a PR, then reviews all four PRs in plain language, and finally moves the whole thing to a VPS with Tailscale so it keeps running with the laptop off.

## Key points

- Orca is an environment, not a model: it detects installed agents (Claude Code, Codex, Antigravity, Hermes Agent) and runs them in one app, in either a terminal or a chat UI.
- Worktree isolation is what makes parallelism work: each task = new folder + new branch (`npm install` can be auto-run per worktree), so agents do not collide.
- Review loop: changed lines are visible in-app; you comment on a line and send the note back to the same or a new agent, which fixes it in place (demo: variable renamed to `normalizeFull`).
- Two remote modes: SSH borrows a remote machine but stops when your laptop sleeps; "Remote Orca Server" installs Orca on the remote box, so laptop and phone are only clients and work continues 24/7.
- UI map: left nav has Tasks, Automations, Orca Mobile, Bots and Projects; a project is a repo, workspaces are worktrees, and each workspace holds one or more agent sessions with status icons.
- Quota visibility: a bottom bar shows each agent's plan usage and resets (demo showed Claude weekly at ~91%, Antigravity 1%, Codex 0%), so you stop opening each vendor app to check limits.
- Orchestration Skill: settings let one agent act as coordinator and call others; Nest/Worker Depth 1 keeps a flat boss/worker tree, finished workers auto-close after ~2 minutes, and the coordinator can auto-approve worker permission requests.
- Plain-language orchestration demo: "split the four open issues — two for Claude, one for Codex, one for Antigravity — fix in parallel, each opens a PR, Claude reviews each PR and posts pass or needs-fixes, do not merge, then print a table." Orca created four worktrees and four PRs, and the reviewer agent posted pass verdicts.
- Bots vs workers: workers are seasonal (one task, then closed); bots are long-lived teammates with memory, schedules or external triggers, connectable to GitHub/Slack, and there are templates for PR review, bug investigation, workspace cleanup and README writing.
- GitHub connection: the CLI alone lets Orca read PRs but cannot receive events; connecting an Orca account and installing the Orca Bots GitHub app (all repos or selected ones) enables the automation, which can be invoked with `@orca-bots pull request review` on a PR.
- Workspace cleanup: Orca proposes workspaces to delete; you must review any with uncommitted local files first, otherwise unmerged work is lost.
- 24/7 setup: on a VPS (demo used Hostinger KVM 2 — 2 vCPU, 8 GB RAM, 100 GB, 8 TB) install Orca Server + Claude Code + Tailscale; Tailscale gives a private network instead of exposing the box publicly; pair with `orca ide pair`, then add it under Settings → Remote Orca Servers; phone pairs with `orca ide pair mobile` and a QR code in the Orca Mobile app.
- Also mentioned: a Computer Use skill that lets Orca agents drive other desktop apps, like Codex/Claude's computer use.

## Takeaways

- Parallel agents only work if isolation is structural; git worktrees beat "be careful" instructions.
- A single coordinator agent plus plain-language delegation is enough to split work across vendors; you do not need a bespoke orchestration framework.
- Quota-aware routing matters in practice: the demo deliberately spread work across three subscriptions and watched usage in one bar.
- 24/7 really means a machine that never sleeps; a VPS plus a private Tailscale network is the pragmatic answer, and the phone becomes a thin client.
- Caveats: this is a sponsored video (Hostinger), the star count and model names (Opus 5.5, GPT 6 Luna, Gemini 4 Neon) are as stated in the video, and Orca's own automation still depends on GitHub app permissions.

## Related

- [[google-antigravity-6-layer-commands]]: the other multi-agent command-layer approach the TikTok covered; Orca implements a similar idea with real worktrees.
- [[all-code-is-slop-lauren-tan]]: argues you must fix the codebase and verification before scaling agent volume — the missing half of this demo.
- [[building-effective-agents]]: orchestrator-workers patterns that Orca's coordinator/worker model maps onto.
