# models — capabilities and limits

Read at `workflows/00-output.md`. A constraint here outranks any creative wish.

## Video

| model | duration | prompt cap | pins accepted | notes |
|---|---|---|---|---|
| Kling 3.0 Turbo | **3–15s, hard max 15** | ⚠ **2,500 chars, hard** | `start_image`, `end_image` only | 720p / 16:9 used to date. Anything longer than 15s needs a different model or stitching. |
| Seedance 2.5 | 4–30s | ≥3,819 chars (measured; not 2,500) | reference-image slot, **separate from any start frame** — a reference does not become frame 0 | 480p / 720p. Up to 30 images, each **labelled in the prompt text**; the model will not guess which is which |

⚠⚠ **A cap only belongs in the table above once a model has actually refused a prompt.**
Kling 3.0 Turbo's 2,500 is here because it rejected a 3,819-character prompt. The same 2,500 was
then reported for Seedance 2.5 by every guide that mentioned it — Seedance took the identical
prompt without complaint. **Measure, do not research: pasting the prompt is the cheapest test
there is, and a vendor blog is not a spec sheet.**

## Image

| model | use | notes |
|---|---|---|
| nano-banana-pro | stills, reference assets | cheap and fast — bracket widely |
| gpt-image-2 | stills | |

## Head-to-head, 2026-08-24 — grey-lady, Seedance 2.5 over Kling 3.0

Two stills generated in GPT, then three clips: **two on Kling 3.0, one on Seedance 2.5**.
Verdict was instant and unhedged — **Seedance 2.5 won outright**. ~100 credits for the set.

⚠ **Read this as a preference, not a law, until the prompts are in `projects/grey-lady/runs.md`.**
It is unrecorded whether both engines received the identical string, and a two-against-one
comparison with an unpinned prompt cannot separate *the model is better* from *that prompt
suited it*. The rule this repo already carries applies to its own test: one variable.

## Choosing between versions

⚠⚠ **A version number is not a scalar.** A bump moves some axes and leaves others behind.
Pick the model per capability the work actually needs, and **for anything that must read as a
real photograph, test the older one too.**

The instructive case: a newer image model rendered a face with *more* resolved detail than
its predecessor and looked **less** like a photograph for it. ★ **Detail and realism are
different axes.** No real optical chain resolves everything evenly — a real photograph has
falloff toward the edges, skin that scatters light instead of holding a hard edge, and depth
that goes soft outside the focal plane. Rendering every pore at maximum sharpness is a look
no lens produces, and a face is the one subject every viewer has a lifetime of reference for.

Where newer models tend to win decisively: **structure and grounding** — many specified
elements held at once, legible text under constraint, inferring a spec from a supplied image.
Where the ask is one beautiful surface with nothing to keep track of, the older model is
often at least as good.

⚠ **Beating the alternatives and being correct are separate questions**, and a
comparison-only test cannot tell them apart. One model won a historical-accuracy test against
three rivals while rendering the same monument near-identically across three centuries it
should have differed most in — caught only because the tester knew the history.

## Coherence vs resolution

See `workflows/00-output.md`. Short version: coherence currently costs pixels, and the loss
lands on **wide shots**, not on close work. Weight a direct same-prompt hands-on test over
vendor positioning, and note that resolution ceilings move fast — re-check before assuming.

## Switching models

⚠⚠ **A model switch invalidates step 0.** Cap, max duration, pin and reference slots and static-camera
behaviour are all per model and none of them transfer. Re-run the step-0 checklist before writing.

⚠ **Platform-run ≠ direct.** A model running inside another platform is not the same as the model
direct — presets and settings tuned on one do not carry over. Re-tune before switching.

⚠ **This repo never runs a model.** It emits a prompt and the settings to run it with; the human
pastes it wherever they generate. So a model matters here only where it changes the *text* —
prompt cap, max duration, pin and reference slots. What a run costs is the platform's business,
not this file's.

- **Higgsfield is MCP-only. There is no public REST key.** Any app built on this repo is copy-paste to the user's own authenticated session, not an API call.
