---
name: shoot
description: Start or continue a generation project — image and video prompts built from tested best practice. Use when the user wants to generate a character, a clip, a loop, or a shot, or says "shoot", "new project", or names an existing project slug.
---

Read `AGENTS.md`, then `workflows/00-output.md`.

If the user named an existing project, read `projects/<slug>/MEMORY.md` and resume at its `status`.

Otherwise start at GATE 1 in `workflows/00-output.md` — confirm a slug, then
`cp -r projects/_template projects/<slug>`.

Follow the step order. Do not skip a gate.
