# 05 — review

The clip came back. This is the only step that runs after money has been spent.

In: the clip, `runs.md`, `shot.md`.

## First — which mode?

Ask, and say which one you think it is:

- **IMPROVING** — the clip broadly works and you are raising it. Several things can change at once. Say in writing which ones moved and name the fallback before rolling.
- **DIAGNOSING** — something specific is broken and nobody knows why. **One variable, control held.** Otherwise the credits get spent and nothing is learned.

Getting this wrong is expensive in both directions: one-variable when you are improving wastes runs; multi-variable when you are diagnosing wastes the *information*.

## Then — good and bad, separately

Ask for both, not for a verdict. "What worked" is the half people skip, and it is the half
that stops the next prompt from deleting a clause that was doing a job.

For each bad item, classify it before writing a fix:

| class | fix |
|---|---|
| the model did the wrong thing | change the prompt |
| the model refused to do the thing | ⚠ **stop — see below** |
| the still was wrong | go back to step 2, not step 3 |
| the constraint was wrong | go back to step 0 |

## ⚠ A persistent failure mode is evidence about what the model is GOOD at

Two of the most expensive failures on record flipped into features the moment the ask
changed. A generator that crossfades precisely when you ban dissolve is *telling you it is
good at dissolves*. A model handed both ends that interpolates instead of flying is *good at
interpolation*. **Before rolling a third time against the same refusal, ask whether the
refusal is the effect you actually want somewhere.**

## ★★ Never throw a generation away

**A generation is a partial result, not a verdict.** Three techniques, all the same move —
convert sunk cost into input for the next attempt. Reach for these BEFORE re-rolling.

**1. Salvage the good frame.** Cut the one frame or scene that has the look you wanted out of
the failed clip, restart from that frame, prompt for a better version of the original attempt.

**2. Edit rather than regenerate.** Modern editors can add people into a sparse shot so
lighting and placement match instead of looking composited, swap one object with everything
else untouched, recolour a single element, add or remove a music track. ⚠ **This is a
capability that arrived, not a technique that was always available** — check whether the
model in `references/models.md` has it before planning around it.

**3. Chain, do not ask for length.** Feed the previous clip back in as a reference and
describe what happens next. This also lets you introduce new subjects partway through.
⚠ **Avoid long-duration modes** — they are several clips stitched from ONE prompt against a
~5,000 character cap. The mechanism is a ratio: 5,000 characters over 30 seconds is ~167
characters of direction per second; over 180 seconds it is ~28. **Six times less direction
per second, and everything unstated falls to defaults.** A single prompt also offers no place
to intervene, so an error in segment one compounds through all six.

⚠ Chaining trades against **finding 22 (chain vs star)** — chained pins compound error. Chain
for *narrative continuation*, star from one approved still for *variations of the same beat*.

## Also

- **Two complementary failures can merge in one generation.** If run A is right about X and wrong about Y, and run B the reverse, the next prompt combines them — do not roll the same prompt again hoping.
- **The instrument can lie.** Three times a measurement produced a confident wrong answer. If a number disagrees with what the user sees, the user is right and the instrument is the suspect.
- **Trust the user's eye over the metric, and the metric over your own screenshot.**

## Write

Fill the `verdict:` line on the run in `runs.md` — good, bad, and which class each bad item was.
Then set `status` to whichever step the fix lives in.
