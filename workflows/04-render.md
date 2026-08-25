# 04 — render

Emit. This repo has no backend and calls no model — it produces a string and the settings
to run it with.

In: `shot.md`, `output.md`.

## Output

- The **full prompt**, in a copy block, nothing else in it.
- **Settings**: model, duration, resolution, aspect ratio, seed if the model takes one.
- **Pins**: which approved still goes in which slot. Check `references/models.md` — Kling 3.0 accepts `start_image` and `end_image` only.
- **Reference budget check** — 30 images / 10 videos / 10 audio hard, **1–8 distinct subjects** recommended. Angle sets of one subject group as ONE. ⚠ Maxing it is not the goal.
- **Cost**: credits or dollars for this run, and what remains in the budget from `output.md`.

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

Append to `projects/<slug>/runs.md` **immediately**, before looking at the clip:

```
## run N — YYYY-MM-DD
model / duration / resolution / pins / cost / job id
verdict: (blank until step 5)

<full prompt text, verbatim>
```

⚠ **Never write only the job id.** Set `status: review`.
