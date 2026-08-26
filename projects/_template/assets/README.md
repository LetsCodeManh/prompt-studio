# assets — index

Filled at `workflows/02-assets.md`. GATE 4.

**This file is an index. It never holds a prompt.** Each asset's full prompt lives in its own
file beside its render.

| asset | role | model | approved | used by |
|---|---|---|---|---|
| `A-<role>` | <what it pins> | <gpt-image-2 / nano-banana-pro> | <YYYY-MM-DD> | <which shots or beats> |

⚠ **The `.png` beside the `.md` is the generated flag.** Same stem, same folder. Present means it
exists; absent means it does not. **Never add a `rendered:` field** — it is a second copy of a
fact the filesystem already holds, and it will go stale.

## Role assignment — only if more than one asset is attached at once

*"With two references attached, assign roles in the prompt or the style image donates its content."*

```
Use image 1 for <what>. Use image 2 for <what>. Take ONLY <the subject> from both references — ignore their backgrounds completely.
```
