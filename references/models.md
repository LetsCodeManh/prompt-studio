# models — capabilities, limits, cost

Read at `workflows/00-output.md`. A constraint here outranks any creative wish.

## Video

| model | duration | pins accepted | notes |
|---|---|---|---|
| Kling 3.0 Turbo | **3–15s, hard max 15** | `start_image`, `end_image` only | 720p / 16:9 used to date. Anything longer than 15s needs a different model or stitching. |
| Seedance 2.0 | per Monid listing | check before use | pay-per-clip USD |

⚠ **Kling-direct ≠ Higgsfield-running-Kling-3.0.** Presets tuned on one do not transfer; re-tune before switching.

## Image

| model | use | notes |
|---|---|---|
| nano-banana-pro | stills, reference assets | ~2 credits a still — cheap enough to bracket widely |
| gpt-image-2 | stills | |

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

See `workflows/00-output.md`. Short version: coherence currently costs pixels, and the cost
lands on **wide shots**, not on close work. Weight a direct same-prompt hands-on test over
vendor positioning, and note that resolution ceilings move fast — re-check before assuming.

## Billing

- **Higgsfield is MCP-only. There is no public REST key.** Any app built on this repo is copy-paste to the user's own authenticated session, not an API call.
- Preflight cost checks are free — run one before a bracket.
- ⚠ **Credits do not roll over.** An unused month is money burned.

## Current budget

- **1,848 Higgsfield credits, expire ~2026-09-03, non-rolling.** €47.48 already paid. Essentially unspent as of 2026-08-24.
