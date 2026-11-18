# v8

Not submitted. It solved 7 of 20 practice bugs locally (v6 solved 10).

## What changed

Built on v6 (not v7). The search step now hands the fixer the code itself, not just a list of places to look.

- **The search script prints the top 3 functions,** with real line numbers. Doc text longer than 3 lines is hidden. A long signature (fastapi's run over 100 lines) is shortened to one line listing the parameter names.
- **The locator copies only the short ranking.** The code reaches the fixer through the conversation, so the locator doesn't spend time copying it.
- **The fixer reads that code first,** with no tool call, and opens files only for the lines it will edit.
- **Kept from v7:** `timeout 30` in the example test commands. That was the one v7 change the agent actually used.
- **Dropped from v7:** the reading advice the agent ignored. Calls are back to 40.

## Why

v7 showed that the agent ignores tips written as sentences. In fastapi, most of a read is documentation, and the agent ran out of calls while still scrolling. This change doesn't need the agent to follow any advice: the search step always runs, so the code is always there.

For the router bug, the right function comes out first. 128 lines of signature and docs shrink to one line, and the actual checks and error messages show up right away.

## What happened

- The fixer did use the code it was given. It made fewer calls (21 vs 24) and usually edited sooner. But 12 of the 20 bugs still ran out of time, the same as before.
- The search step often ran the same search 3 to 5 times in a row. Each extra copy added about 6,000 characters for the fixer to carry.
- The search was also ranking the sandbox's own wrapper file (`.adk_exec_*.py`, which contains the issue text) first. That bug is in v6 too. The fix is to skip hidden files.
