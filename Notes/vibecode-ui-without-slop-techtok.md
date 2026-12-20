---
title: 'How to vibecode UI without producing UI slop (Techtok, Part 16)'
source: https://www.tiktok.com/@dev.lu.295/video/7689444076206165268
type: video
author: Techtok (@dev.lu.295)
duration: 2:03
published: 2026-09-25
captured: 2026-12-20
tags: [ui-design, frontend, vibecoding, design-systems, design-tokens, ant-design]
---

## Summary

A two-minute Vietnamese TikTok (dark-background kinetic type, no presenter) arguing that a vibe-coded frontend looks AI-made for a specific reason: not because the model is bad at UI, but because you hand it every design decision at once. "Make me a pretty dashboard" forces the AI to invent colors, spacing, corner radius, fonts and copy — and it defaults to gradients, glassmorphism, cards inside cards and shadows everywhere. The fix is to lock the UI before generation in four steps: choose a design system, freeze the design tokens with an explicit ban list, humanise the copy, and replace vague adjectives with numbers taken from a screenshot or Figma. The flow ends with skeleton first, components second, then an audit.

## Key points

- Diagnosis: slop comes from too many open decisions (colour, spacing, radius, type scale, in-app wording), not from weak code generation.
- **Step 1 — pick a design system first.** For admin or internal tools the default is Ant Design; if you need heavier customisation, shadcn. Once components exist, do not let the AI rebuild button, select or modal from scratch.
- **Step 2 — freeze design tokens plus anti-slop rules.** Explicit ban list: gradients, glassmorphism, card-inside-card, shadows everywhere. Corner radius 6px, spacing on a single scale, and the AI may only use those tokens — no inventing values mid-task.
- **Step 3 — humanise the copy.** AI tends to write filler like "Seamlessly manage all your projects" that tells the user nothing. Label the screen what it is: "Projects" stays "Projects"; short, literal, no marketing voice.
- **Step 4 — stop saying "make it beautiful".** Give a screenshot or a Figma link and make the AI convert it into numbers: sidebar 240, header 56, padding 24, gap 8, row height 44, radius 6, body type 13–14.
- **Flow:** choose design system → lock tokens + anti-slop and copy rules → build the skeleton first, then implement component by component → audit the result against the rules.
- Closing argument: this is still fast, but the UI stops looking like template #1. Vibe coding does not mean handing design to the AI — the human decides the system, the AI implements inside it.

## Takeaways

- The unit of instruction should be tokens and prohibitions, not adjectives; "beautiful" is undefined, "radius 6px, spacing 4/8/16/24" is enforceable.
- A ban list is cheaper than review: four banned patterns remove most of the "AI look" before it is generated.
- Copy is part of the UI system — write labels in the same place you write tokens.
- Screenshot/Figma → numeric spec is the highest-leverage prompt for matching an existing product's look.

## Related

- [[all-code-is-slop-lauren-tan]]: the same argument one level up — every correction should become a deterministic rule in the codebase, not another paragraph of instructions.
