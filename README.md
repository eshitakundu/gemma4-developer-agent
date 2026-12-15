# Gemma 4 Developer Agent

My entry for [Google DeepMind's Gemma 4 Developer Agent competition](https://www.kaggle.com/competitions/gemma-4-developer-agent) on Kaggle. **Ranked 972nd of 7,142 entries (top 14%)** with a private score of 0.17.

It is a coding agent that fixes real bugs in Python projects. It runs offline on Gemma 4 31B. The agent itself is a few config and text files: which model and tools to use, how long it can work, and how to approach a bug.

`main` is **v10**, the version Kaggle used for my final rank.

## How it works

1. **Find** the code the bug report points to.
2. **Reproduce** the bug with a tiny script in `/tmp`, in one command.
3. **Fix** the source code by tool call 12.
4. **Rerun** the same script and check that the output now matches the report.
5. **Submit** the patch, within 28 tool calls and 8 minutes per bug.

v10 starts from a public config called Budget-Fit, which already had the time limits and most of the instructions. My change is the reproduce and rerun steps. [See the exact change](../../compare/budgetfit...v10).

## What I learned

- **One score doesn't prove much.** Four identical runs of v10 scored 0.13 to 0.17 on the private test. v10 averaged 0.16 against 0.14 for Budget-Fit, which is too close to call a clear win.
- **My local test was misleading.** v6 solved 10 of 20 practice bugs and Budget-Fit solved 7, but on Kaggle v6 scored lower (0.08 public, against 0.13 and 0.15).
- **The agent copied examples and ignored advice.** In v7 it never used a command I only recommended, but it did pick up the `timeout` I had put inside the example commands.

## Versions

Each version is a branch with a short README on what changed and why. Scores are the share of hidden bugs solved. Runs of the same version are identical uploads.

| Branch | Built on | What changed | Public score | Private score |
|---|---|---|---|---|
| [`sample`](../../tree/sample) | - | Kaggle's starting sample | not submitted | - |
| [`v1`](../../tree/v1) | `sample` | Realistic time limit | not submitted | - |
| [`v2`](../../tree/v2) | `v1` | New settings and step-by-step instructions | not submitted | - |
| [`v3`](../../tree/v3) | `v2` | Safer output limits, shorter instructions | 0.15 | 0.15 |
| [`v4`](../../tree/v4) | `v3` | 6 minutes per bug | not submitted | - |
| [`v5`](../../tree/v5) | `v4` | Fixes for errors seen in v3's logs | not submitted (local: 9 of 20) | - |
| [`v6`](../../tree/v6) | `v5` | Separate search step before the fix | 0.08 | 0.12 |
| [`v6.1`](../../tree/v6.1) | `v6` | Search skips hidden files | not submitted | - |
| [`v6.2`](../../tree/v6.2) | `v6.1` | Better search ranking | not submitted (local: 8 of 20) | - |
| [`v7`](../../tree/v7) | `v6` | Cheaper code reading | not submitted (local: 8 of 20) | - |
| [`v8`](../../tree/v8) | `v7` | Search step also passes the code | not submitted (local: 7 of 20) | - |
| [`budgetfit`](../../tree/budgetfit) | `sample` | Public Budget-Fit config, unchanged | 0.13, 0.15 | 0.13, 0.15 |
| **[`v10`](../../tree/v10)** (`main`) | `budgetfit` | **Reproduce the bug, then rerun after the fix** | **0.18, 0.17**, 0.15, 0.15* | **0.17, 0.17**, 0.13, 0.15* |
| [`v11`](../../tree/v11) | `v10` | Compile the edited file in the same check | 0.15, 0.17 | 0.15, 0.17 |
| [`v12`](../../tree/v12) | `v11` | Run the one related test file | 0.17, 0.15 | 0.18, 0.13 |
| [`v13`](../../tree/v13) | `v11` | Shorter thinking | not submitted | - |
| [`v14`](../../tree/v14) | `v11` | Higher temperature | not submitted | - |

Bold scores are the two runs Kaggle counted. \* Finished after the deadline, so it didn't count. v9 was a draft I never used.

## Files

- `agent.yaml`: which model and tools the agent uses.
- `prompts/system.md`: the instructions it follows.
- `configs/sampling.yaml`: how the model writes (temperature, thinking length).
- `eval_config.yaml`: how much time and how many tool calls it gets per bug.

To submit a version, zip those four files into `submission.zip` with `agent.yaml` at the top level, and upload it on Kaggle.

## Credits

- **Budget-Fit** by verracodeguacas (Kaggle notebook "Gemma 4 Agent: Budget-Fit Single Agent", Apache 2.0) is the base for v10 to v14. In v10 I changed only `prompts/system.md`.
- **`localize.py`** by [bsw0610](https://github.com/bsw0610/gemma4-swe-harness-audit) (Apache 2.0) is the search script in v6 to v8.

The licence text for both is in [`licenses/Apache-2.0.txt`](licenses/Apache-2.0.txt).
