# 03 — shot

What **changes**. The still already carries what is on screen, so this step never
re-describes the subject — it only moves it.

In: `brief.md`, the approved stills from `assets.md`, the duration from `output.md`.

## Step 0 of this step — the inventory

⚠ **Before writing any motion, inventory the approved still element by element and agree
every name with the user.** This is the single highest-leverage move in the whole pipeline.

The word `tower` sat in twelve hero generations. Architecture reads as rigid, so the model
froze it and spent the entire motion budget on brightness instead. Renaming the *same
pixels* to "interleaved curling ribbon-sheets", with `tower` deleted and
`architecture / building / walls / masonry` pushed into the negatives, produced movement
that eleven rounds of harder asking never touched.

**The noun is the knob, and it outranks every other lever.** Also: the user's own word for
a thing may be landing on the wrong element for the model. Check what is actually in frame.

## Choose the format first — GATE 5a

`references/templates.md` § 3 and § 4. This is decided **before** any content is written,
because it changes the whole layout of the prompt.

- **Simple, 5 blocks** — idea clear, beats not. Cuts carry framing but no timings; the model allocates the seconds. ⚠ Not the weak option.
- **Advanced, 9 blocks** — the seconds matter and the timing has to be exact. Timecoded stages, each ending `CUT` or `NO CUT`, summing to the declared duration.

Also decide the **shape**: cut between numbered shots · one continuous shot with internal
beats as flowing prose · one shot sliced by timecode.

⚠ A full 9-block prompt runs ~3,800 characters. **If your model has a known cap** (`references/models.md` — Kling 3.0 Turbo is 2,500), count before pasting.

## The beat list

Walk the duration second by second. This is the part the user can actually judge:

```
0–2s   both mirrors empty and dark, held
2–5s   Grey Lady fades into existence in the LEFT mirror, turns head R then L
5–6s   fully dissolves — gap stays #000000
...
```

Keep it in plain language. No prompt syntax. The user reads it and says what is wrong.

## GATE 5

The user approves the beat list. **Only then** is the prompt written.

## Writing the prompt from the beats

- **Name every carrier you want moving**, each with a **physical part** and a **verb pair**: lip *rolls further over and eases back* · speckle *densens and thins* · fringes *bloom outward and are pulled back in*. An abstract verb on an unnamed part animates nothing.
- **State facts about frames, not mechanisms.** "By 2 seconds no dark band or ground line exists anywhere in frame" works. "The ground peels away" produced black ridges and drips; "lifts off as flat sheets" produced literal flying sheet metal. Describing *how* invents nouns, and invented nouns get built.
- **Push every invented noun into the negatives** once you notice it — sheets, plates, blades, slabs, ridges, embers.
- **Reuse accepted clauses verbatim.** Change only the nouns the inventory changed. A paraphrase of a working clause loses exactly what the clause bought.
- **Place the cuts, do not ban them globally.** `NO CUT` on the first and last stage, so the clip opens and closes held. ⚠ Silence is not neutral — **the model learned "video" from already-edited footage, so cutting is its default**, and a cut is how it hides a continuity failure it could not hold. Suppressing it removes the escape hatch.
- **Give an arc, not an event list** — `calm → threat → transformation → aftermath`.
- **Style is a fixed preamble**, declared once for the whole clip, not per shot.
- **Keep-consistent must reach space, not just identity** — who is holding what, which direction things are facing.
- **Every reference line says what to IGNORE.** Unassigned information in a reference is information the model may use.

## Write

`projects/<slug>/shot.md` — the approved beat list and the full prompt text. Set `status: render`.

## Rules earned

- **A pre-rendered clip cannot be approached.** Flying toward a subject enlarges pixels that already exist; anything sharper is invented detail, which is identity drift. Travel feeling comes from things **passing** the lens, not things growing.
- **Chain vs star.** Every serial pin makes the next generation depend on the *worst* frame of the last, so error compounds along a chain. Independent generations fail locally and early. Prefer a star from one approved still.
- **First and last frames must share geometry**, or the model manufactures a seam. A negative cannot create a correspondence that is not there — banning fades only moves where the model hides the cut.
- **A first authored motion prompt names every carrier it wants moving.** The "one target per generation" law governs micro-edits chasing a missing layer *after the fact* — not the first pass. An accepted idle drove six carriers at once; a deliberately minimal one moved nothing at all.
