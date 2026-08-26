# runs — every generation, with its full prompt

Appended at `workflows/04-render.md`, **immediately after running, before looking at the clip**.
**This file is the archive and it only grows.** It is read backwards and never edited. When a
prompt lands here it is deleted from `shot.md` — that is the live/archive split, `AGENTS.md`.
⚠ Never write only the job id. A job id is a receipt, not a record.

**One `.txt` per run beside this file, holding ONLY the prompt as pasted.** That is what makes
them diffable: `diff 01-v1.txt 02-v2.txt` shows the change and nothing else.
⚠ **Only what actually ran gets a file.** A version written and abandoned has none.

| run | date | version | verdict | prompt |
|---|---|---|---|---|
| 1 | YYYY-MM-DD | v1 | <one line> | [`01-v1.txt`](01-v1.txt) |

---

## run 1 — YYYY-MM-DD, v1 — <one-line verdict>

| field | value |
|---|---|
| model / duration / resolution | |
| references / pins | <which approved still in which slot> |

verdict: <blank until step 5. Then: what was good, what was bad, and the class of each bad item>

**Prompt as run: [`01-v1.txt`](01-v1.txt)**
