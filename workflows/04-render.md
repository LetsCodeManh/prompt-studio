# 04 — render

Emit. This repo has no backend and calls no model — it produces a string and the settings
to run it with.

In: `shot.md`, `output.md`.

## Output

- The **full prompt**, in a copy block, nothing else in it.
- **Settings**: model, duration, resolution, aspect ratio, seed if the model takes one.
- **Pins**: which approved still goes in which slot. **Slots are per model — check `references/models.md`.** A model with only a start frame is not the same as one with a reference slot: a start frame puts the subject on screen at 0.0s, which kills any prompt that opens on an empty hold.
- **Reference budget check** — 30 images / 10 videos / 10 audio hard, **1–8 distinct subjects** recommended. Angle sets of one subject group as ONE, and ⚠ maxing it is not the goal. Full budget, including video and audio limits → `references/templates.md` § 5.

## If it loops

Two strategies, pick before generating:

1. **Black→black cheat** — the clip begins and ends on the empty dark scene with the subject fully dissolved, so the loop point is black-to-black. Cheaper and more reliable than matching a start frame to an end frame, and re-appearing reads as intentional.
2. **ffmpeg palindrome** — first frame IS the last frame by construction:

```bash
ffmpeg -i in.mp4 -filter_complex "[0:v]split[a][b];[b]reverse,select='gt(n\,0)',setpts=N/FRAME_RATE/TB[r];[a][r]concat=n=2:v=1[v]" -map "[v]" -an -c:v libx264 -crf 20 -pix_fmt yuv420p out-loop.mp4
```

⚠ **The palindrome retraces the motion.** Oscillating motion palindromes invisibly — breathing, swirling, shimmering, curling in place. Directional motion looks rewound — smoke rising steadily, a glow travelling a path, wind one way. **So a loopable prompt's job is to forbid net travel, not to request a loop.**

## The reverse trick

If the shot is a formation — something coming into being — generate the **dissolve** with the
approved still as the start pin, then reverse the file. Every model supports a start pin;
few take an end pin. The reversed clip's last frame **is** the approved still, exactly, by
construction. No interpolation risk, no drift, no end-pin slot needed.

## After the run

Two files, **immediately**, before looking at the clip:

1. **`projects/<slug>/runs/NN-vN.txt`** — the prompt **exactly as pasted, and nothing else in the
   file.** No heading, no settings, no commentary. This is what makes runs diffable.
2. **A section appended to `projects/<slug>/runs/README.md`** — the log:

```
## run N — YYYY-MM-DD, vN — <one-line verdict>

| field | value |
|---|---|
| model / duration / resolution | |
| references / pins | which asset in which slot |

verdict: (blank until step 5)

**Prompt as run: [`NN-vN.txt`](NN-vN.txt)**
```

⚠ **Only what actually ran goes in `runs/`.** A version that was written and abandoned has no file
there — `runs/` records history, not intent.

★ **The payoff:** `diff runs/09-v10.txt runs/10-v11.txt` answers *what exactly did I change* in one
command. When a result shifts and nobody can say why, that diff is the answer.

⚠ **Never write only the job id.**

⚠⚠ **Then CUT the prompt out of `shot.md`.** It has just moved from live to archive, and
`shot.md` holds exactly one prompt: the next one to run, or none. Copying is not moving — leaving
it in both files is the bug this rule exists to stop (`AGENTS.md`, hard rules). `shot.md`'s NEXT
block now reads either the new version, or *nothing is written yet*.

Set `status: review`.
