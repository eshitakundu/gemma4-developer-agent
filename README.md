# v6.2

v6.1 with a better search ranking. Not submitted: v6 scored 0.08, so I dropped this line.

## What changed

Only the search script (`localize.py`) changed. The prompts and settings are the same as v6.

- **Docs are left out of the search index.** Multi-line strings (docstrings, and fastapi's long `Doc(...)` texts) are no longer counted when scoring a function. They were drowning out the code.
- **Exact names count more.** A function whose name appears in the issue text (for example `include_router`) gets a fixed boost.
- **Named files count more.** If the issue names a `.py` path, that file and its functions get a boost.
- **Functions in the best-matching files count a bit more.**
- Hidden files are still skipped, as in v6.1.

## How it was checked

All the public tasks come with the real fix. For each of the 121 tasks whose fix changes a function the search can see, I checked where that function lands in the search output. No model was involved; it ran on CPU only.

| Search | Right function 1st | In top 3 | In top 15 | MRR |
|---|---|---|---|---|
| v6 | 20 | 38 | 66 | 0.278 |
| v6.2 | 32 | 51 | 78 | 0.372 |

The script in this branch gives exactly the same ranking as the tested version (checked on fastapi), and runs in under a second.
