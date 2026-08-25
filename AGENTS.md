# studio — rules

One engine. A **project** is one thing to be generated (a ghost loop, a product shot, a title card).
Nothing in the engine is ghost-specific.

Pipeline: **output → brief → assets → shot → render → review.**

---

## The law

**AI proposes, the human prunes, the file gets written after.** Never the other order.

| # | Gate | Nothing proceeds until |
|---|------|------------------------|
| 1 | Project creation | user confirms the slug |
| 2 | Output constraints | user confirms venue, duration, ratio, model |
| 3 | Brief slots | user prunes + fills |
| 4 | Asset still | user approves a generated image |
| 5 | Shot beats | user approves the beat list before the prompt is emitted |

The agent walks the steps itself, driven by `status` in the project `MEMORY.md`.
It may not skip a gate. It may not write a project file the user has not seen.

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

- **Store the FULL PROMPT, never the job id.** A job id is a receipt, not a record. Every run goes in `projects/<slug>/runs.md` with its exact prompt text. The v3 Grey Lady prompt was nearly lost because only an 8-character job id was written down.
- **Model the output before writing the prompt.** Venue physics are knowable in advance. Three separate ghost re-briefs were each caused by skipping this.
- **Accepted prompt text is a locked artefact, not a draft.** Reuse it verbatim; change only the nouns the inventory changed. Paraphrasing loses what the clause bought.
- **Name the frame, not the mood.** State a fact about what is true at a given second. Do not describe the mechanism by which it happens.
- **The noun is the knob.** Before writing motion, inventory the still element by element and agree every name with the user. A subject called `tower` will be frozen because architecture reads as rigid.
- **`.claude/` holds zero logic.** Delete it and the repo still works in Codex or Cursor — you lose the `/shoot` shortcut, nothing else.
- **`AGENTS.md` is the rules file. `CLAUDE.md` is a pointer.** Never two rules files.

---

## References

- **`references/templates.md`** — the scaffolds. What to actually type. Start here.
- `references/image-prompting.md` — the two image formats and what breaks them.
- `references/video-prompting.md` — motion grammar, pinning, loops, failure reading.
- `references/models.md` — durations, pins, cost, budget.

---

## Project layout

```
projects/<slug>/
  MEMORY.md    status + next step. POINTER ONLY, no data
  output.md    venue, ratio, duration, loop, model, budget
  brief.md     the six slots
  assets.md    each approved still + the EXACT prompt that made it
  shot.md      beat list + the approved video prompt
  runs.md      every run: full prompt, model, settings, job id, verdict
```
