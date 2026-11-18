# v7

Tested locally. Not submitted: it did worse than v6.

## What changed

Three changes to the fixer's instructions, plus one setting:

- **A code-only view.** A one-line `awk` command that hides the long `"""` doc blocks but keeps the real line numbers.
- **Bigger reads.** 120 to 150 lines at a time, not 40-line pages.
- **`timeout 30` on test scripts,** so a script that loops forever can't burn half the time.
- **50 tool calls per bug instead of 40.** The 5-minute limit still caps every bug, so the full run can't go over 12 hours.

## Why

fastapi was the weakest repo: v5 and v6 both missed 7 of its 11 practice bugs. Reading those runs showed:

- In 3 to 4 of the misses, the agent never edited anything. It ran out of calls while still reading.
- fastapi files are mostly documentation. In one function the agent read, 31 of 42 lines were docs.
- The agent read in 40-line pages: the median across 207 reads, though 150 are allowed.
- One test script looped forever and used 155 of the 300 seconds.

## What happened

On the same 20 practice bugs, v7 solved 8. v6 solved 10.

The agent never used the code-only view, not once in 20 bugs. It also kept reading in small pages, even smaller than before (30 lines). The only change it picked up was `timeout 30`, because that was written into the example commands.

So a tip written as a sentence gets ignored. A fix has to sit right inside a command the agent copies, or in a script that always runs.
