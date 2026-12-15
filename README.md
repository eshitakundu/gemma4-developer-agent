# v11

v10 with one change: the check after the edit also compiles the edited file.

## What changed

- After the edit, one command now compiles the edited file and then reruns the /tmp repro (or imports the module if there is no repro).
- If it shows SyntaxError, IndentationError, NameError or ImportError, the agent fixes that before anything else. It never submits code that doesn't compile.
- Nothing else changed. Same settings as v10 and Budget-Fit.

## Why

- v10 scored 0.18 and 0.17, against 0.13 and 0.15 for Budget-Fit. So v11 builds on v10.
- In a public trace study (Kaggle discussion 760595), 12 of 83 failed tasks had an edit that broke the code, and in half of those the agent saw the error and submitted anyway.
- A separate "compile your file" instruction was followed only about 24% of the time in another team's test. So the check is folded into the command the agent already runs after its edit, not added as a new rule.

## Result

Submitted twice unchanged: 0.15 public and private, then 0.17 public and private. No clear gain over v10.
