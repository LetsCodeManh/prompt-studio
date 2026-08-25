# video prompting — motion a still cannot carry

The image records answer *what is on screen*. Video adds the question they cannot reach:
**what changes, and does the model change it the way a physical medium would.**

---

**Scaffolds: `references/templates.md` § 3 (simple) and § 4 (advanced).** This file is why
they work and how they break.

## The grammar knobs

- **The noun is the knob.** The name a subject is given decides how much it is allowed to move. Rigid nouns — tower, building, architecture, machine — get frozen. Rename the same pixels and the motion budget goes where you want it. Inventory the still and agree every name before writing motion.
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
- **ffmpeg palindrome** — see `workflows/04-render.md`. ⚠ It retraces the motion, so **oscillating motion palindromes invisibly** (breathing, swirling, shimmering, curling in place) and **directional motion looks rewound** (steady rise, travel along a path, one-way wind). A loopable prompt's job is to forbid net travel.

## Camera

- **A pre-rendered clip cannot be approached.** Flying in enlarges existing pixels; invented sharpness is identity drift. Travel comes from things **passing** the lens.

## Failure reading

- **A persistent refusal is evidence about what the model is good at**, not a defect. Two of the worst failures on record became intended effects once the ask changed.
- **Complementary failures merge.** Right-about-X plus right-about-Y becomes one prompt, not a re-roll.

Full test record (61 numbered findings): `life-os-vault/grove/quests/learning/video-prompting/`.
