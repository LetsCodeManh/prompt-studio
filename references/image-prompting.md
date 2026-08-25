# image prompting — the two formats

An image is either the **end product** a human looks at, or an **input a model reads**.
They are different formats and using the wrong one is the most common mistake here.

---

## Format A — end product (six slots)

**Scaffold: `references/templates.md` § 2.**

For anything a person will look at. Used by `workflows/01-brief.md`.

`subject · action · environment · art style · lighting · camera`

- **Slots buy predictability, not quality.** A vague one-liner can produce a good image. It cannot produce the *same* image twice, and it fills the background with things nobody asked for.
- **A slot is not atomic.** Lighting is really three — **direction · quality · colour**. Camera is really four — **lens · height · azimuth · distance**. Camera filled with "85mm, ground level, shallow DOF" still moved between rolls, because azimuth was never stated. Azimuth is the one everybody forgets and it is the one that moves.
- **Convergence is the completeness test.** Roll the same prompt twice. Whatever changed is a slot you did not fill. **Variance lives in the blanks** — repeat rolls hold everything specified and drift on everything else.
- **A blank slot is a decision. Name it as blank.** And a delegated blank has a *stable* default, which can be worse than the fill: blank lighting gave the same flat boring light every roll — consistent, not random — while blank background *enriched* the image. Decide per slot, do not blanket-fill.
- **There is no arrangement slot.** Four rolls of one fully slotted landscape returned four completely different landscapes in one style. For an object, arrangement is invisible; for a scene, it is the whole picture. Fix with a **proper noun** — naming a real place with a canonical viewpoint imports the geography *and* the composition. A longer description does not.
- **Prose ordering does not survive into pixels.** "In this order: A, B, C" is not a layout instruction.
- **The six slots also work as an audit of a prompt you already wrote.** Run them over it. The empty ones are what will drift.

## Format B — reference asset (read, not viewed)

**Scaffold: `references/templates.md` § 1** — 7 blocks.

For a still whose only job is to be handed to a video model or used as a character pin.
Used by `workflows/02-assets.md`.

- **White seamless background.** No scene, no set, no story.
- **4:5**, subject full in frame, nothing cropped.
- **Neutral even light.** Mood lighting belongs in the shot, not in the reference — bake it here and you cannot change it later.
- **Neutral pose**, unless the pose is the identity.
- Describe the thing's **design**: materials, wear, proportion, colour, distinguishing marks. Not its atmosphere.

The test for Format B is not "is it a nice image". It is **"can a model read every feature off it"**.

---

## Cross-cutting

- **Text pins a category, never an instance.** This is why Format B exists at all.
- **Named converges, invented scatters** — per element, not per prompt.
- **Two-stage when style is a hand**: photoreal first for composition, restyle second. One prompt asking for real geography *and* a painterly hand loses the hand, repeatedly. Stage one is throwaway.
- **With two references attached, assign roles in the prompt** ("use image 1 for the character, image 2 for the style only") or the style image donates its content. Style is category-not-instance too — "sumi-e ink wash" is a thousand hands.
- **A reference only pins what it resolves.** A subject small and distant in the reference carries too little information to drive a close-up — the close roll silently redesigns it. Below some apparent size a reference stops being identity and becomes suggestion.
- **Models differ on reference fidelity.** Character-holding from an uploaded reference is an axis a version bump can lose. Check it on your subject; do not assume the newer model wins.
- **A picture can be finished and the diagram still fail.** If the image has to communicate something structural, judge that separately from whether it looks good.
- **Emptiness is not composition.** Stacked negatives delete depth cues and return a sticker on a backdrop. Replace absence with quiet.
