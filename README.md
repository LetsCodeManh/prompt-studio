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

Every project is a folder of six plain markdown files. Look at
[projects/_template/](projects/_template/) — that is exactly the shape, with the fields
explained. Copy it to start by hand, or let `/shoot` do it.

```
projects/<slug>/
  MEMORY.md    where this project is. Status, and what it is waiting on
  output.md    venue, ratio, duration, loop, model
  brief.md     the six slots
  assets.md    each approved still + the EXACT prompt that made it
  shot.md      the beat list + the approved video prompt
  runs.md      every run: full prompt, settings, verdict
```

The point of `runs.md`: **the full prompt text is stored, never the job id.** A job id is a
receipt. Only a prompt can be re-rolled, edited or handed to someone else.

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
