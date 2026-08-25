# video prompting — motion a still cannot carry

The image records answer *what is on screen*. Video adds the question they cannot reach:
**what changes, and does the model change it the way a physical medium would.**

---

**Scaffolds: `references/templates.md` § 3 (simple) and § 4 (advanced).** This file is why
they work and how they break.

## The grammar knobs

- **The noun is the knob, and it outranks every other lever.** The name a subject is given decides how much it is allowed to move. Rigid nouns — tower, building, architecture, machine — get frozen. The word `tower` sat in twelve hero generations; architecture reads as rigid, so the model froze it and spent the whole motion budget on brightness instead. Renaming the *same pixels* to "interleaved curling ribbon-sheets", with `tower` deleted and `architecture / building / walls / masonry` pushed into the negatives, produced movement that eleven rounds of harder asking never touched. Inventory the still and agree every name before writing motion — and check what is actually in frame, because the user's own word for a thing may be landing on the wrong element.
- **A first authored motion prompt names every carrier it wants moving.** The "one target per generation" law governs micro-edits chasing a missing layer *after the fact* — not the first pass. An accepted idle drove six carriers at once; a deliberately minimal one moved nothing at all.
- **Named carrier + physical part + verb pair.** "Pigment travels along the curl" animates nothing. "The lip rolls further over and eases back" animates something. Every carrier you want moving needs all three.
- **Facts about frames, not mechanisms.** "By 2s no ground line exists in frame" beats "the ground peels away". Describing a mechanism invents nouns and the model builds them.
- **Grammar is a prompt knob, not a property of the artwork.** The same start pin produced two different dissolve grammars with only the motion block changed. If the behaviour is wrong, the prompt is wrong — do not blame the still.
- **Accepted clauses are locked artefacts.** Copy verbatim, change only the nouns the inventory changed.

## Pinning

- **Chain vs star.** Serial pins compound error along a chain and fail late and total. Independent generations from one approved still fail early and locally. Prefer the star.
- **First and last frames must share geometry** or the model manufactures a seam. Banning fade words does not create a correspondence — it only changes where the model hides the cut.
- **Reversed dissolution.** For a formation, generate the *dissolve* from the approved still and reverse the file. The reversed clip's last frame **is** the approved still, by construction. Most models take a start pin; few take an end pin.

## Loops

- ⚠ **"Seamless loop" in a prompt does nothing.** Loop is a playback setting.
- **Black→black cheat** — open and close on the empty scene, subject fully dissolved.
- **ffmpeg palindrome** — command and the trade-off in `workflows/04-render.md`. Consequence for the prompt: **a loopable prompt's job is to forbid net travel**, not to request a loop.

## Camera

- **A pre-rendered clip cannot be approached.** Flying toward a subject enlarges pixels that already exist; anything sharper is invented detail, which is identity drift. Travel feeling comes from things **passing** the lens, not things growing.

## Failure reading

- **A persistent refusal is evidence about what the model is good at**, not a defect. Two of the worst failures on record became intended effects once the ask changed.
- **Complementary failures merge.** Right-about-X plus right-about-Y becomes one prompt, not a re-roll.
