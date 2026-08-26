# studio

**This repo writes prompts. It generates nothing.** No backend, no API key, no model call.
What comes out is text you paste into whatever you generate with — ChatGPT, Higgsfield,
Kling, Seedance, whatever is open.

It exists because the expensive mistakes in generation are not prompt-wording mistakes. They
are decisions skipped: what screen this plays on, what the character actually looks like, what
happens at second four. This repo makes you take them in the order that costs least.

## Use it

Open Claude Code (or Codex, or Cursor) in this folder and say **`/shoot`**, or just describe
what you want to make. The agent walks the pipeline and stops at each gate to ask you.

Coming back to something? Name it — `continue grey-lady` — and it resumes where you left off.

Nothing here needs installing.

## The pipeline

One **project** is one thing to be made: a ghost loop, a product shot, a title card.

| # | step | the question | you approve |
|---|---|---|---|
| 0 | **output** | Where does this play, how long, which model? | the constraints |
| 1 | **brief** | What is on screen? Six slots. | the slots |
| 2 | **assets** | What does the character actually look like? | a still image |
| 3 | **shot** | What changes, second by second? | the beat list |
| 4 | **render** | — | *you paste and generate* |
| 5 | **review** | What worked, what broke, what changes? | the verdict |

Steps 2→5 loop. Review usually sends you **backwards** to whichever step the fix lives in —
that is the normal case, not a failure.

**The agent proposes, you prune, then the file gets written.** Never the other order. It will
not write a project file you have not seen.

## What you get

Every project is a folder of five plain markdown files and an assets folder. Look at
[projects/_template/](projects/_template/) — that is exactly the shape, with the fields
explained. Copy it to start by hand, or let `/shoot` do it.

```
projects/<slug>/
  MEMORY.md    where this project is. Status, and the one next action
  output.md    venue, ratio, duration, loop, model
  brief.md     the six slots
  assets/      one file per approved still, each next to its .png
  shot.md      the beat list + THE ONE PROMPT TO RUN NEXT
  runs/        every run that happened: one .txt per run + a log with the verdicts
```

**`shot.md` holds exactly one prompt — the next one to run.** When you run it, it moves to
`runs/` and is deleted from `shot.md`. That is the whole answer to *which of these do I paste*:
the live file has one, and the archive has all the rest.

The point of `runs/`: **the full prompt text is stored, never the job id.** A job id is a receipt.
Only a prompt can be re-rolled, edited or handed to someone else.

Each run's prompt is its own `.txt`, so `diff runs/09-v10.txt runs/10-v11.txt` tells you exactly
what changed between two attempts.

An asset's `.png` sits next to its `.md`, same name. **If the image is there, it was generated** —
there is no status field to go stale.

Your projects are gitignored — the folder ships, its contents stay yours. `_template` is the
one exception.

## Reading, without a project

[references/](references/) is the craft on its own — the scaffolds, and what breaks them.

- [templates.md](references/templates.md) — **start here.** What to actually type: four scaffolds, image and video.
- [image-prompting.md](references/image-prompting.md) — the two image formats and why using the wrong one fails.
- [video-prompting.md](references/video-prompting.md) — motion grammar, pinning, loops, reading a failure.
- [models.md](references/models.md) — durations, prompt caps, reference slots.

## For the agent

[AGENTS.md](AGENTS.md) is the rules file — gates, the status state machine, the hard rules.
You do not need to read it. `CLAUDE.md` just points there.
