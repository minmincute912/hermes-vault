---
title: 'How I vibe code technical videos with Claude Code and Remotion'
source: https://www.youtube.com/watch?v=z7Bkf3Vc63U
type: video
author: John Hartquist
duration: 8:06
published: 2025-12-06
captured: 2026-12-06
tags: [video-production, remotion, claude-code, mcp, automation, react]
---

## Summary

An 8-minute walkthrough of building a technical explainer video entirely by talking to Claude Code, with Remotion (a React library that renders video frame by frame) as the rendering layer. The argument is that the pairing works because Claude Code is strong at React, so the tedious parts of editing — scrubbing timelines, cutting pauses, gathering assets, sequencing, exporting — become code you can describe in natural language. Hartquist demos a starter template: open Remotion Studio, ask for a title slide and three step components, have Claude pull a Mermaid diagram and an animated code snippet, generate a 6-second AI clip through the Replicate MCP, restyle everything (monospace, gruvbox), generate a background image, write a script, synthesize voiceover with ElevenLabs, then align text fades to speech using word-level timestamps from Deepgram before clicking render. His closing line is the point: this is not about AI-generated content, it is about removing friction so you can focus on what you actually want to say.

## Key points

- Remotion = React for video, rendered frame by frame; everything you get from the web ecosystem (syntax-highlighted code, diagrams, smooth animation) becomes available in a video.
- Claude Code writes the React; MCP servers supply assets without leaving the CLI: Playwright MCP opens a browser, navigates docs and screenshots them straight into the video; Replicate MCP generates images (Nano Banana / Nano Banana Pro), video (VO3.1 fast) and audio (ElevenLabs).
- Because it is all code, templates are reusable and versioned in Git; a style change ("monospace", "gruvbox", "centre the title") is a request, not a manual edit.
- Demo flow: dev server + Remotion Studio for live preview → title slide → three step components (Mermaid diagram, animated code snippet, generated clip) → resize, add outro → restyle → generate a gruvbox background image → darken it → draft a funnier script → ElevenLabs voiceover → add audio to slides.
- The sync step is the one worth stealing: a `/transcribe` command runs each clip through Deepgram for word-level timestamps, then transition durations are updated so each line's fade lands on the spoken word.
- Render is a single click; output is a normal MP4, no proprietary project file.
- Stated motivation: technical videos, tutorials, demos. He explicitly disclaims wanting AI-generated slop — the goal is less friction, not less authorship.

## Takeaways

- For template-driven explainers, a code-based renderer plus an LLM beats a timeline editor: changes are diffs, not mouse work.
- Word-level timestamps (Deepgram/Whisper) are the key to captions and text animations that actually land on the beat.
- MCP is what makes it a single surface: screenshots, images, video and speech all arrive as files in the assets folder.
- Cost/lock-in is real: this pipeline leans on Replicate, ElevenLabs and Deepgram, so budget per video, not per project.
- Matches the practical stack used for UI-heavy social videos: real captures (Playwright) + template motion (Remotion) + TTS + word-level captions — generative video only for the small decorative clips.

## Related

- [[google-antigravity-6-layer-commands]]: another case where the leverage is the layer above the model, not the model itself.
