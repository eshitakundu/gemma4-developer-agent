# v8

Being tested locally against v6.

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
