# v10

Budget-Fit with one change: the agent reproduces the bug before fixing it.

## What changed

- New step before the edit: write a tiny script in /tmp that shows the reported behaviour, and run it in one command. At most 2 calls. If it breaks for an unrelated reason, skip it.
- After the edit, rerun that same script and check the output now matches the issue. Then submit.
- Nothing else changed. Same model, same settings, same 8 minutes and 28 calls.

## Why

- Budget-Fit only checks the fix with existing tests. Those often don't cover the new behaviour, or are broken, so the agent submits without ever seeing its fix work.
- Strong open-source coding agents (mini-swe-agent, Agentless) all reproduce first. Agentless measured 32% vs 25.7% with reproduction tests.
- Nobody in this competition has posted a test of this. Setting tweaks on Budget-Fit (time, calls, temperature, thinking) all measured as no gain, so a change in how the agent works is the thing left to try.

## Risks

- About half of generated repro scripts are wrong (Agentless). The prompt says to print, not assert, so a wrong script costs a call but doesn't block the fix.
- Two extra calls come out of the 28. Editing by call 12 is kept.

## Result

Submitted four times unchanged. Kaggle used runs 1 and 2 for my final rank.

| Run | Public | Private |
|---|---|---|
| 1 | 0.18 | 0.17 |
| 2 | 0.17 | 0.17 |
| 3 | 0.15 | 0.13 |
| 4 (after the deadline) | 0.15 | 0.15 |
| Average | 0.16 | 0.16 |
