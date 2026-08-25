# 01 — brief

What is on screen. **Not** what moves — that is step 3.

In: `output.md`, plus whatever the user says about the idea.

Template: `references/templates.md` § 2.

## The six slots

| slot | catches |
|---|---|
| subject | who or what |
| action | what they are doing (a landscape may have none) |
| environment | where, and what else is in frame |
| art style | the hand |
| lighting | direction · quality · colour — all three |
| camera | lens · height · **azimuth** · distance |

Ask for them conversationally, one or two at a time. Do not show a form.
Fill what the user says, mark what they left blank, and show the result.

## GATE 3

Show the six slots filled. The user prunes and fills.
**Any slot deliberately left blank must be named as blank**, not silently defaulted.

## Write

`projects/<slug>/brief.md`. Set `status: assets`.

## Rules earned

- **Slots buy predictability, not quality.** A vague one-liner can produce a good image. It cannot produce the *same* image twice, and it fills the background with things nobody asked for.
- **Variance lives in the blanks.** Repeat rolls hold everything specified and drift on everything else. **So convergence is the test that a spec is complete** — roll the same prompt twice; whatever moved is a missing slot.
- **A delegated blank has a stable default, and the default can be worse than the fill.** Blank lighting gave the same flat boring light every roll — consistent, not random. Blank background *enriched* the image. Decide per slot, do not blanket-fill.
- **A slot is not atomic.** Camera filled with "85mm, ground level, shallow DOF" still moved between rolls, because azimuth was never stated. Lighting has the same problem: direction, quality and colour are three sub-slots wearing one name.
- **The six slots also work as an audit of your own prompt.** Run them over a prompt you already wrote. The empty ones are what will drift.
- **Text pins a category, never an instance.** "Worn leather boot" is a class of boots. More design detail lowers the drift floor but never reaches zero — which is the entire reason step 2 exists.
- **There is no arrangement slot.** Four rolls of one fully slotted landscape returned four completely different landscapes in one style. For an object, arrangement is invisible; for a scene, it is the whole picture. Fix with a **proper noun** — naming a real place with a canonical viewpoint imports the geography *and* the composition. A longer description does not.
- **Prose ordering does not survive into pixels.** "In this order: A, B, C" is not a layout instruction.
- **Stacked negatives subtract the world.** Six locally sensible exclusions together deleted every depth cue and returned the subject as a sticker on a backdrop. Replace absence with QUIET — receding ranks, low contrast, soft edges — not with more bans.
