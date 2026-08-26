# 03 — shot

What **changes**. The still already carries what is on screen, so this step never
re-describes the subject — it only moves it.

In: `brief.md`, the approved stills from `assets/`, the duration from `output.md`.

## Step 0 of this step — the inventory

⚠ **Before writing any motion, inventory the approved still element by element and agree
every name with the user.** This is the single highest-leverage move in the whole pipeline.

**The noun is the knob, and it outranks every other lever** — the evidence is in
`references/video-prompting.md` § The grammar knobs. Write the inventory into `shot.md`:
each element, the name agreed for it, and the name it must NOT be given.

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

## GATE 5b

The user approves the beat list. **Only then** is the prompt written.

## Writing the prompt from the beats

- **Name every carrier you want moving**, each with a **physical part** and a **verb pair**: lip *rolls further over and eases back* · speckle *densens and thins* · fringes *bloom outward and are pulled back in*. An abstract verb on an unnamed part animates nothing.
- **State facts about frames, not mechanisms.** "By 2 seconds no dark band or ground line exists anywhere in frame" works. "The ground peels away" produced black ridges and drips; "lifts off as flat sheets" produced literal flying sheet metal. Describing *how* invents nouns, and invented nouns get built.
- **Push every invented noun into the negatives** once you notice it — sheets, plates, blades, slabs, ridges, embers.
- **Reuse accepted clauses verbatim.** Change only the nouns the inventory changed.
- **Place the cuts, do not ban them globally.** `NO CUT` on the first and last stage, so the clip opens and closes held. ⚠ Silence is not neutral — **the model learned "video" from already-edited footage, so cutting is its default**, and a cut is how it hides a continuity failure it could not hold. Suppressing it removes the escape hatch.
- **Give an arc, not an event list** — `calm → threat → transformation → aftermath`.
- **Style is a fixed preamble**, declared once for the whole clip, not per shot.
- **Keep-consistent must reach space, not just identity** — who is holding what, which direction things are facing.
- **Every reference line says what to IGNORE.** Unassigned information in a reference is information the model may use.

## Write

`projects/<slug>/shot.md` — the inventory, the approved beat list, and **exactly ONE prompt: the
next one to run.** Set `status: render`.

⚠⚠ **One live prompt. `runs.md` is the archive.** When a prompt has been run, its verbatim text
belongs in `runs.md` and it is **deleted from `shot.md`** — not kept "for reference", not left
above the new version. Two prompt blocks in `shot.md` is the state where nobody can say which text
to paste, and it is the single most common way this repo gets confusing to use.

Open `shot.md` with the answer to *what do I paste right now*:

```
## NEXT — v10, UNRUN
Attach: assets/G-three-quarter.png alone, no pins. 10s, 9:16, 720p.
```

If nothing is written yet, say **that**, in those words. An empty NEXT block is information; a
stale one is a trap.

## The law behind it

`references/video-prompting.md` — the grammar knobs, chain-vs-star pinning, first/last frame
geometry, and why a camera cannot approach a pre-rendered subject.
