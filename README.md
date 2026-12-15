# v6.1

v6 with one bug fixed in the search step. Not submitted: v6 scored 0.08, so I dropped this line.

## What changed

- **The search skips hidden files.** The sandbox writes its own wrapper script (`.adk_exec_*.py`) into the repo folder before running the search. That file contains the issue text, so it ranked first in every task and pushed the real code down one place. The search already skipped hidden folders; now it skips hidden files too.

Nothing else is different from v6.

## How it was checked

On a copy of fastapi with a fake wrapper file in the root:

- v6 lists the wrapper as the top file and the top function.
- v6.1 lists `FastAPI.__init__` first.
