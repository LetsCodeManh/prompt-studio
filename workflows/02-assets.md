# 02 — assets

**Lock the character before anything moves.** At minimum one character. Props are optional
and only worth a still if they carry identity (a specific lamp, a specific sign).

Why this step exists: text pins a category, never an instance (finding 4). Two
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
only, then restyle. Stage one is throwaway and the doubled cost is acceptable.

## Write

`projects/<slug>/assets.md` — one section per asset: role, approved file path, **full prompt text**, model, date.
Set `status: shot`.

## Rules earned

- **Style is category-not-instance, same as subject.** "Sumi-e ink wash" is a thousand hands. If you attach both a subject reference and a style reference, **assign the roles explicitly in the prompt** or the style image donates its content too.
- **Named converges, invented scatters** — and it works per element, not per prompt. One invented element in an otherwise named scene is where the drift lands.
- **Models differ on reference fidelity.** Character-holding from an uploaded reference is an axis a version bump can lose. Check it on your subject, do not assume the newer model wins.
- **A picture can be finished and the diagram still fail.** If the image has to communicate something structural, judge that separately from whether it looks good.
- **A reference only pins what it resolves.** A subject that is small and distant in the reference carries too little information to drive a close-up — the close roll silently redesigns it. Below some apparent size a reference stops being identity and becomes suggestion.
- ⚠ **Do not build a character sheet.** It was a compression trick for a world with one or two reference slots. With thirty available, separate photographs carry more detail — the sheet compresses away exactly the information that keeps a face stable.
