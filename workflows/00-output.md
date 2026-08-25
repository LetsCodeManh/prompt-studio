# 00 — output

**The first step, and the one that is always skipped.** Nothing creative gets written until
this file exists. Every constraint below is knowable before a single word of the prompt is
written, and each one has invalidated a whole round of generation at least once.

In: a rough intent ("a ghost loop for a mini-golf hole").

## GATE 1 — the slug

Nothing exists until the project does. Propose a slug from the intent — lowercase, hyphenated,
the thing itself and not the venue (`grey-lady`, not `minigolf-screen-3`). **The user confirms
it.** Then copy `projects/_template/` to `projects/<slug>/`, which is what the six files look
like, and set `status: output` in its `MEMORY.md`.

```bash
cp -r projects/_template projects/<slug>
```

The template ships filled with the field schema and nothing else. Overwrite the placeholders as
each step earns them — do not delete a file because it is not filled yet.

## Ask, one at a time

1. **Where does it play?** Physical screen, web page, projector, phone. Ambient light? Blacklight/UV? Is there a physical frame or bezel around the screen that crops it?
2. **Aspect ratio and resolution** — from the screen, not from taste.
3. **How long?** Then check it against `references/models.md`. A 20-second ask on Kling 3.0 Turbo is dead on arrival — it caps at 15.
4. **Does it repeat?** ⚠ Say this out loud: *seamless loop is a PLAYBACK SETTING, not a file property.* Writing "seamless loop" in a prompt does nothing. The venue player has to be set to repeat (VLC → Loop, `ffplay -loop 0`). If it loops, see the two loop strategies in `references/video-prompting.md`.
5. **Sound?** Usually no. If no, say so — it changes nothing in the prompt but it changes the delivery file.
6. **Model** — pick from `references/models.md` against the answers above. Check its prompt character cap and its pin/reference slots there too; both decide what can be written at all.

## Resolution is not a screen question

⚠ **Coherence is currently bought with resolution.** The models that hold identity, anatomy
and motion across a sequence tend to render lower — 720p against an older model's native 4K.

★ **So the trade is decided by SHOT TYPE, not screen size.** A wide shot spreads 720 lines
across a whole scene and the face gets a few dozen pixels — big pull-backs and wide
establishing work are where it hurts. **Close work, POV and anything where a face or
hands fill the frame pays almost nothing.** One same-prompt hands-on test judged the 720p
model the *most* realistic of three, with fine facial detail surviving better than on
higher-resolution rivals.

**Ask the shot-type question here, at step 0**, because it decides the model.

## GATE 2

Show the filled constraint list. User confirms or corrects.

## Write

`projects/<slug>/output.md`, and `projects/<slug>/MEMORY.md` with `status: brief`.

## Rules earned

- **Model the venue before writing the prompt.** The ghost project re-briefed three times — one wide video → two per-panel loops → one wide video again — and each re-brief threw away a round of generation. The physics were knowable every time.
- **Every failure is at a seam** — between frames, shots and beats, never inside a single still. Budget the constraint accordingly: a 15-second budget makes a transformation rush, or the drama's peak arrives exactly as the clock runs out.
- **A physical frame in the venue means no frame in the render.** Keep a rendered frame only for a flat-screen send that needs legibility; drop it for the delivery master.
