# image prompting — the two formats

An image is either the **end product** a human looks at, or an **input a model reads**.
They are different formats and using the wrong one is the most common mistake here.

---

## Format A — end product (six slots)

**Scaffold: `references/templates.md` § 2.**

For anything a person will look at. Used by `workflows/01-brief.md`.

`subject · action · environment · art style · lighting · camera`

- Lighting is really three: **direction · quality · colour**.
- Camera is really four: **lens · height · azimuth · distance**. Azimuth is the one everybody forgets and it is the one that moves between rolls.
- A blank slot is a decision. Name it as blank.
- **Convergence is the completeness test.** Roll the same prompt twice. Whatever changed is a slot you did not fill.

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
- **With two references attached, assign roles in the prompt** ("use image 1 for the character, image 2 for the style only") or the style image donates its content.
- **Emptiness is not composition.** Stacked negatives delete depth cues and return a sticker on a backdrop. Replace absence with quiet.

Full test record: `life-os-vault/grove/quests/learning/image-prompting/`.
