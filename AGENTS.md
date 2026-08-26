# studio — rules

## Start here

**This repo writes prompts. It does not generate anything.** No backend, no API call. The output
of every project is text you paste into whatever tool you generate with.

- **New thing to make?** Run `/shoot`, or read `workflows/00-output.md` and start at step 0.
- **Coming back to something?** Read `projects/<slug>/MEMORY.md` and resume at its `status`.
- **Want the craft, not a project?** `references/` — the rules and the scaffolds, standalone.
- **Never seen this repo?** `README.md`, and `projects/_template/` for the shape of a project.

One engine. A **project** is one thing to be generated (a ghost loop, a product shot, a title card).
Nothing in the engine is project-specific.

Pipeline: **output → brief → assets → shot → render → review → delivered.**

**The repo is self-contained.** It reads nothing outside itself — no vault, no notes, no external
findings file. Anything worth keeping gets written *into* the repo, in its own words. A rule that
cannot be stated here does not exist here.

---

## The law

**AI proposes, the human prunes, the file gets written after.** Never the other order.

| # | Gate | Nothing proceeds until |
|---|------|------------------------|
| 1 | Project creation | user confirms the slug — `workflows/00-output.md` |
| 2 | Output constraints | user confirms venue, duration, ratio, model |
| 3 | Brief slots | user prunes + fills |
| 4 | Asset still | user approves a generated image |
| 5a | Shot format | user picks simple or advanced before any content is written |
| 5b | Shot beats | user approves the beat list before the prompt is emitted |

The agent walks the steps itself, driven by `status` in the project `MEMORY.md`.
It may not skip a gate. It may not write a project file the user has not seen.

## Status — the whole state machine

`status` in `MEMORY.md` is the only thing that says where a project is. These are the legal
values. Nothing else is one.

| status | means | next |
|---|---|---|
| `output` | slug confirmed, nothing else | `workflows/00-output.md` |
| `brief` | constraints locked | `workflows/01-brief.md` |
| `assets` | brief pruned and filled | `workflows/02-assets.md` |
| `shot` | stills approved | `workflows/03-shot.md` |
| `render` | beats approved | `workflows/04-render.md` |
| `review` | a clip exists, unjudged | `workflows/05-review.md` |
| `parked` | waiting on a person, not on work | nothing — **name who, and what for** |
| `delivered` | master shipped at the `output.md` spec | nothing |

Review sends a project **backwards** to whichever step the fix lives in — that is the normal
case, not a failure. `parked` and `delivered` are the only states where the correct next action
is to stop.

---

## Step order

1. `workflows/00-output.md` — what the thing has to be. Constraints and model. **Before any creative work.**
2. `workflows/01-brief.md` — what is on screen. Six slots.
3. `workflows/02-assets.md` — lock the character (and props) as approved stills.
4. `workflows/03-shot.md` — what changes, second by second. Pinned to the approved still.
5. `workflows/04-render.md` — emit the final prompt + the run settings.
6. `workflows/05-review.md` — the clip came back. What was good, what was bad, what changes.

Steps 2→5 loop. Step 0 and 1 are revisited only when something upstream was wrong.

---

## Hard rules

- **One live prompt, one archive. `shot.md` holds EXACTLY ONE prompt — the next one to run.** The moment it runs it moves to `runs/` and `shot.md` carries its replacement or nothing. Two prompt blocks in `shot.md` is a bug: it is how a session ends with nobody able to say which text to paste. **Superseding a prompt means deleting it from `shot.md`, and that is safe precisely because `runs/` already has it verbatim.** Everything else in `shot.md` — inventory, beats, verdicts, fallbacks — accumulates freely. Only prompt blocks are unique.
- **`MEMORY.md` is a pointer and nothing else.** Status, the single next action, what is blocked. **No history, no narrative, no re-litigating.** Every project file grew a diary in `MEMORY.md` and stopped being scannable, which is the failure this rule exists to stop. A fact about the shot lives in `shot.md`; a fact about an asset lives with that asset.
- **Store the FULL PROMPT, never the job id.** A job id is a receipt, not a record. Every run goes in `projects/<slug>/runs/` as its own `.txt`, with its exact prompt text. The v3 Grey Lady prompt was nearly lost because only an 8-character job id was written down.
- **Model the output before writing the prompt.** Venue physics are knowable in advance. Three separate ghost re-briefs were each caused by skipping this.
- **Accepted prompt text is a locked artefact, not a draft.** Reuse it verbatim; change only the nouns the inventory changed. Paraphrasing loses what the clause bought.
- **Name the frame, not the mood.** State a fact about what is true at a given second. Do not describe the mechanism by which it happens.
- **The noun is the knob.** Before writing motion, inventory the still element by element and agree every name with the user. A subject called `tower` will be frozen because architecture reads as rigid.
- **The engine emits a prompt, it never runs one.** No backend, no API call. A model's cap, duration and pin slots belong here because they change the text; what a run costs does not, and neither does which platform is paying for it.
- **`.claude/` holds zero logic.** Delete it and the repo still works in Codex or Cursor — you lose the `/shoot` shortcut, nothing else.
- **An asset's `.png` next to its `.md` IS the generated flag.** Same stem, same folder. Never add a "rendered: yes/no" field — `assets.md` claimed asset F was unrendered for a day while F sat on disk, because a status field is a second copy of a fact the filesystem already holds.
- **`AGENTS.md` is the rules file. `CLAUDE.md` is a pointer. `README.md` is for the human** — what the pipeline is and how to start, no rules. Never two rules files.
- **One rule, one home.** `references/` holds the craft law and its evidence — it reads standalone. `workflows/` hold procedure, gates and what to write. A workflow may *name* a rule in a line and link to it; it may not restate it. Two copies of a rule is one rule that will go stale.

---

## References

- **`references/templates.md`** — the scaffolds. What to actually type. Start here.
- `references/image-prompting.md` — the two image formats and what breaks them.
- `references/video-prompting.md` — motion grammar, pinning, loops, failure reading.
- `references/models.md` — durations, prompt caps, pins.

---

## Project layout

Copy `projects/_template/` — the one project folder that ships — and fill it as you go.

```
projects/<slug>/
  MEMORY.md    status + the single next action. POINTER ONLY, no history
  output.md    venue, ratio, duration, loop, model
  brief.md     the six slots
  assets/
    README.md          the index — role, file, which shots use it
    <letter>-<role>.md one asset: its FULL prompt, why it exists, how to attach it
    <letter>-<role>.png the render. Present = generated. Absent = not
  shot.md      inventory + beats + THE ONE PROMPT TO RUN NEXT
  runs/
    README.md          the log — one section per run: settings, verdict, link to its prompt
    NN-vN.txt          ONE run's prompt, exactly as pasted. Nothing else in the file
```

**The live/archive split is the spine of the layout.** `shot.md` answers *what do I paste right
now* and stays short because it holds one prompt. `runs/` answers *what did we already try* and
grows forever, which is fine — it is read backwards and never edited.

**One `.txt` per run, holding only the prompt.** That is what makes runs diffable:
`diff runs/09-v10.txt runs/10-v11.txt` shows the delta between two versions and nothing else — no
verdict prose in the way. A version that was **never run has no file here**; the folder is a record
of what happened, not of what was written.

**One file per asset, no pointer chain.** `assets/README.md` is an index, not a hop: it names roles
and routing. The prompt for asset G lives in `assets/G-three-quarter.md`, one file away, next to
`assets/G-three-quarter.png`. Do not add a third level of indirection between an asset and its
prompt.
