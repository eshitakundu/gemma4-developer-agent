# v6

Submission #2 on Kaggle (18 Nov). It scored 0.08 public and 0.12 private, below v3 (0.15 on both), so I dropped this approach.

## What changed

The agent is now two steps in a row:

1. **Locator.** Runs one keyword search (BM25) over every function and class in the repo and passes on the ranked list. Thinking is off here, so it's quick.
2. **Fixer.** The v5 agent, but it starts from that list instead of searching from scratch.

The search script is `localize.py` from bsw0610's gemma4-swe-harness-audit (Apache 2.0). Its folder is shipped twice (`skills/` and `sub_agents/skills/`) because the docs don't say which path is used.

## Why

In bsw0610's audit, this search put the right code in the top 10 for 51 of 115 bugs. The built-in code-graph tools managed 2 to 42. Finding the right spot early leaves more of the 5 minutes for the fix.

## What happened

On the same 20 practice bugs, v6 solved 10 (v5 solved 9). It solved 3 that v5 missed and missed 2 that v5 solved, so the difference is small. The gains were on the `rich` repo. About 8.7 hours for the full run.
