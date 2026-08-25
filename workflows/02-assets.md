# 02 — assets

**Lock the character before anything moves.** At minimum one character. Props are optional
and only worth a still if they carry identity (a specific lamp, a specific sign).

Why this step exists: text pins a category, never an instance. Two
generations from the same character description are two different characters. An
approved still is an instance, and step 3 pins to it.

In: `brief.md`.

## Procedure

1. Propose an **image prompt per asset** using the **7-block reference format** — `references/templates.md` § 1. Reference assets are read by a model, not viewed by a human: white seamless background, 4:5, full subject in frame, no scene, no mood lighting.
   - **Characters → GPT Image 2.** Objects → either it or nano-banana-pro.
   - **One approved subject multiplies into coverage** — generate several angles of it. Angle sets count as ONE distinct subject downstream, so this is cheap.
2. The user generates it themselves — ChatGPT, nano-banana-pro, whatever they have open. This repo never calls a model.
3. They look at it. It is usually wrong the first time. **Iterate**: they say what is off, the prompt gets one edit, they roll again.
4. **GATE 4** — the user says a still is approved.
5. Write the approved image AND the exact prompt string that produced it.

## Two-stage, when the style is a hand

If the brief wants a real place or real geometry *and* a distinctive art style, one prompt
loses the style, repeatedly. Do it in two stages: photoreal first, judged on composition
only, then restyle. Stage one is throwaway and the extra pass is worth it.

## Write

`projects/<slug>/assets.md` — one section per asset: role, approved file path, **full prompt text**, model, date.
Set `status: shot`.

## The law behind it

`references/image-prompting.md` § Format B and § Cross-cutting — why a reference is read and
not viewed, what it fails to pin, and the two-reference role problem.
`references/templates.md` § 1 — the 7 blocks, and ⚠ **why character sheets are obsolete.**
