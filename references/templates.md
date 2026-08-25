# templates — the scaffolds

Findings say what is true. **These say what to type.** Every one is transcribed from a
tested akasha record; the record name is cited so the source can be re-read.

## Pick one

| you are making | use | record |
|---|---|---|
| a reference asset for a model to read | **7 blocks** | `image-prompt-format-for-references` |
| an image a person will look at | **six slots** | `know-what-you-want-before-the-six-slots` |
| a clip, idea clear but beats not | **5 blocks, cuts without timings** | `simple-video-prompt-format` |
| a clip, exact seconds known, timing must be exact | **9 blocks, timecoded stages** | `advanced-video-prompt-format` |

⚠ **The simple format is not the weak option.** The source's best realism result used it.
Reach for the advanced one when you need control over specific seconds — not because the
other is for beginners.

★ **The shortest prompt is a live option.** One sentence with no structure at all is
sometimes the experiment worth running. Shot-list discipline is for when you know what you
want, not a tax on every generation.

---

## 1 — Image reference asset · 7 blocks

For `workflows/02-assets.md`. The asset is **read by a model, never viewed by a person**.

```
[IMAGE TYPE]
[SUBJECT]
[DESIGN]
[POSE]
[ENVIRONMENT: Pure white seamless studio background.]
[CAMERA]
[EXCLUSIONS]
```

| block | what goes in it |
|---|---|
| image type | the artefact's **job** — e.g. *"Isolated costume production asset"* |
| subject | the thing itself |
| design | colours, materials, detailing |
| pose | how it is presented |
| environment | pure white seamless studio background |
| camera | lens and framing |
| exclusions | what must not appear |

★ **`IMAGE TYPE` does more work than it looks.** Naming it *isolated production asset*
tells the generator this is a **component, not a picture**, which is what makes the white
background and tight framing coherent instead of arbitrary.

**The two non-obvious settings, and they follow from the same fact:**
- **White seamless** — the reference says what the subject *is*, not where it is. Background is context the video prompt supplies itself; anything in it is noise the model may carry into the shot.
- **4:5, not 16:9** — widescreen crops a tall subject. **The frame serves the subject, not the eventual video's format.**

**Worked example:**

```
[IMAGE TYPE: Isolated costume production asset]
[SUBJECT: An extremely long oversized trench coat, worn open, no wearer visible]
[DESIGN: Charcoal wool, storm flap, wide notch lapels, oversized horn buttons,
         belted cuffs, floor-length hem]
[POSE: Front-facing, hanging straight, fully flat and unobstructed]
[ENVIRONMENT: Pure white seamless studio background.]
[CAMERA: Straight-on eye level, even diffuse lighting, whole garment in frame,
         no perspective distortion]
[EXCLUSIONS: No mannequin, no hanger, no shadows on the backdrop, no props,
             no text or labels]
```

- **Characters → GPT Image 2** (renders more realistically). Objects → either.
- **One reference multiplies into coverage** — one shoe image became six angles; one selfie became four upper-body views. Those angle sets group as ONE subject downstream.
- ⚠ **Character sheets are obsolete.** They were a compression trick for one or two slots. With thirty available, separate photographs carry more detail. **The sheet compressed away the information that keeps a face stable.**
- ⚠ **A reference only pins what it resolves.** A building small and distant in the reference carried too little information to drive a close-up, and the close roll silently redesigned its footprint, roof and porch. **Below some apparent size a reference stops being identity and becomes suggestion.**

---

## 2 — Image end-product · six slots

For `workflows/01-brief.md`.

```
subject · action · environment · art style · lighting · camera
```

Not a phrasing trick. **The common failure is not underprompting — it is not having
decided what is on screen.** Sub-slots that get skipped: lighting = direction · quality ·
colour; camera = lens · height · **azimuth** · distance.

Findings, gotchas and the completeness test → `references/image-prompting.md`.

---

## 3 — Video · simple · 5 blocks, cuts without timings

For `workflows/03-shot.md` when the idea is clear but the beat sheet is not.

```
@image1
@image2
@audio1 — Voice reference for [character]. Match this voice exactly for their dialogue.
@video1

Scene context: [Where we are, who is there, is this one long continuous take?
Technical details like lens, depth of field, grain.]

Dialogue language: [language, accent, delivery style].

CUT 1 — [framing and angle] — [what happens]
CUT 2 — [framing and angle] — [what happens]
CUT 3 — …

OR

[One long continuous take, no cuts] [what happens — the shot and all the dialogue]

Keep consistent: [identities, clothing, who is holding what, which direction
things are in].
```

- **Five blocks, not six** — lens, depth of field and grain live *inside* scene context.
- ★ **The cut line has three slots and the middle one gets skipped**: `CUT n — [framing and angle] — [what happens]`. Framing is named per cut, so you are still directing shot by shot. What you are **not** specifying is when each cut starts or how long it runs — the model allocates the seconds.
- **The `OR` is a fork, not an addition.** Numbered cut list *or* one continuous take. Declared in scene context, and the structure below changes shape to match.
- ★ **Keep-consistent is about space, not just identity** — *who is holding what* and *which direction things are in*. Those are the continuity failures an identity-only clause misses: a prop switching hands, a character facing the wrong way after a cut.

---

## 4 — Video · advanced · 9 blocks, timecoded stages

For `workflows/03-shot.md` when the seconds matter and the beats must land exactly.
⚠ **Only some models cap the prompt, and the number is per model** — `references/models.md`
records one where it bit: Kling 3.0 Turbo refuses anything over **2,500** characters. This is the
most block-hungry scaffold here; a full 9-block prompt runs ~3,800 chars. If the model you are on
has a known cap, count before pasting. If it has no known cap, write the prompt the shot needs.

```
[GOAL]
[What kind of video this is, and what happens beginning to end, in one sentence.]
Duration: [n] seconds.

[REFERENCES]
@image1 — [Character A's face and body. Say what to IGNORE — e.g. not the clothing,
           they wear the coat below.]
@image2 — [Character A's coat.]
@image3 — [Main prop.]
@image6 — [Character B's face and body, including clothes worn underneath.]
@image7 — [Character B's accessory. Say whether it stays on or comes off, and when.]
@audio1 — Voice reference for [character]. Match this voice exactly for their
          dialogue. Do not use any other audio from it.
@video1 — [What to take: the motion, pacing, camera move. Then what NOT to take —
          the person, their clothes, the location.]
Do not use any of the backgrounds from the photos.

[CONTINUITY]
[Character A] — [look and wardrobe, the whole way through.]
[Character B] — [same. Then anything that changes, and exactly when.]
The scene — [one location, one lighting setup, start to finish.]

[STAGES]
STAGE 1 — 0-[3]s — [name the beat] — [what happens, and how it is framed] — NO CUT
STAGE 2 — [n]-[n]s — [name the beat] — [what happens] — CUT
STAGE 4 — [n]-[n]s — [name the beat] — [how they deliver it]. In their voice
          (@audio1), [language]: {[the line]} — CUT
LAST STAGE — [n]-[n]s — [name the beat] — [closing shot, and what stays on screen
             as it ends] — NO CUT

[LOOK]
[Sharpness and format.] [Colour and grain.] [Lighting and shadow.] [Mood.]

[CAMERA AND PERFORMANCE]
Cutting — [fast and punchy, or slow and held. Then name camera moves you do NOT want.]
[Character A] — [how they carry themselves, how the performance should read.]

[AUDIO]
Music — [style, and when it drops out.]
Sound — [effect, and the moment it happens.]
Ambience — [what is heard underneath throughout.]
Subtitles — [on or off.]

[KEEP CONSISTENT]
Same [A] and same [B] throughout — faces, clothing, props. [Anything that changes,
and the stage it changes at.] Same items in the same positions once shown.
Same location and lighting throughout.

[DO NOT INCLUDE]
[Brand logos, extra people, on-screen text, anything else you do not want in frame.]
```

- **There is no scene block.** Location sits inside `[CONTINUITY]` as *"The scene"*, because what matters about it is that it does **not** change. It is a constraint, not a description.
- ★ **A stage carries five things and the fifth is the one people miss**: timecode · named beat · what happens · how it is framed · **`CUT` or `NO CUT`**. Defaults are deliberate — **first stage NO CUT, last stage NO CUT**, so the clip opens and closes held and only cuts in the middle.
- **Stages must sum to the declared duration.**
- **Dialogue lives inside a stage**, bound to voice and moment. Braces separate what is *said* from how it is said.
- **Two closing blocks, not one.** `[KEEP CONSISTENT]` is the positive lock; `[DO NOT INCLUDE]` is the negative ban. Separate concerns.

---

## 5 — Cross-cutting mechanics

### Structure first, because duration is a budget

Declare shot count · total duration · aspect ratio at the top, and restate the total at the
bottom (`Total: 15s / 6 shots / 16:9`). ★ **A budget has to exist before it can be spent** —
six shots in fifteen seconds is ~2.5s each, which decides how much action fits in any one.
Given fifteen seconds for content written without a budget, the model **rushes the beats or
ends at the peak of the drama**.

⚠ Partly superseded: duration is now a generator toggle on most models, so it need not be
written into the prompt. Continuity got promoted to its own block in exchange.

**Style is a fixed preamble, not per-shot.** Declare the look once for the whole clip, same
as the budget.

**Shape is chosen before any content is written**, because it changes the whole layout:
cut between numbered shots · one continuous shot with internal beats as flowing prose ·
one shot sliced by timecode.

**Give an arc, not an event list.** `calm → threat → transformation → aftermath`. A fight
needs three things named: clear location, clear power mismatch, defined escalation.

### Negatives and blanks — the same tool, opposite directions

**Silence is not neutral.** What a prompt does not mention falls to the model's defaults.

- ★ **The load-bearing negative is `no cuts`.** Working phrasing: `no cuts, no zoom, natural head movement`. **The model learned "video" from footage that had already been edited**, so cutting is the norm it absorbed — and a cut is cheap, because after one nothing has to match. **Suppressing the cut removes the model's own escape hatch**, which is why continuous-shot formats are the demanding ones.
- **Negatives fix material look too** — skin too smooth or plasticky, use `no 3D, no cartoon, no VFX`. Nothing is added; three wrong directions are ruled out.
- **Blanks are the inverse** — `add a visual gag in the background` specifies a slot and refuses to fill it. Deliberate delegation, not forgetting.
- **Inline brackets buy specificity without costing a cut** — `[VFX: branching electric circuits, sparks jumping between fingers]` inside the action text keeps "one continuous shot" intact.
- ⚠ On the image side, stacked negatives **subtract the world** — see `image-prompting.md`. Video negatives suppress defaults; image negatives can delete depth cues. Not the same risk.

### The reference budget

- Hard limits per request: **30 images · 10 videos · 10 audio**. Vendor guidance: **1–8 distinct subjects.** Both are right — a distinct subject is one person or object, **assembled from many images**. Four face angles + four body angles = **one** subject, not eight.
- **Group, don't enumerate.** Angle sets bundle under one identity; individual tags are for distinct things.
- Video refs: 10 clips but **30 seconds combined**. Audio: 30s total, and **separated by kind** — dialogue, voice characteristics, ambience, music each on their own track. Never voice and music mixed.
- ★ **Every reference declares what to ignore.** A reference is not "use this", it is *use this part, not that part*. Every image carries information you did not ask for — a background, an outfit, a light direction — and **unassigned information is information the model may use**. The `@video1` line is the clearest case: it decomposes a clip into behaviour and content, and takes only the behaviour.
- **With two references, assign roles explicitly** and exclude the other's content by name, or the style image donates its subject matter.
- **Image models count the same way** — Nano Banana 2 reports **up to 5 characters and 14 objects**. Drop every reference in, describe the scene in prose, and **tag inline with `@`** at the point you describe it.
- ⚠ **Maxing the budget is not the goal.** The limits are headroom for describing a few subjects thoroughly, not a target.

### Never throw a generation away

Salvage the good frame · edit rather than regenerate · chain rather than ask for length.
Full procedure in `workflows/05-review.md`. ⚠ **Long-duration modes starve the prompt** —
the character cap is fixed, so direction-per-second collapses as duration grows.

### Reading an image backwards

A finished image can be read back into its own spec — the setup that produced it, or the
structure behind its walls. ⚠ **Evidence-backed inference and outright invention come back
stated with identical confidence, and the further the ask reaches from the pixels, the more
of the answer is invented.** Useful for reverse-engineering a look you like. Do not trust it
about anything not visible.

---

Sources, all in `~/Developer/akasha/records/`: `image-prompt-format-for-references` ·
`know-what-you-want-before-the-six-slots` · `simple-video-prompt-format` ·
`advanced-video-prompt-format` · `the-prompt-is-a-shot-list` ·
`negatives-constrain-blanks-delegate` · `references-are-counted-in-distinct-subjects` ·
`an-image-read-backwards-into-its-spec`
