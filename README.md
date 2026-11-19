# Gemma 4 Developer Agent

My entry for the Gemma 4 Developer Agent competition on Kaggle (Google DeepMind).

The goal is a coding agent that fixes real bugs in Python projects. It runs offline on Gemma 4 31B. The agent is just a few config and text files: which model to use, how long it can work, and how to approach a bug.

## This branch: Kaggle's starting sample

`main` holds the sample submission Kaggle gives every team (the `sample_submission/` folder on the competition's Data tab). Every version builds on it, so each branch's diff shows exactly what I changed.

The sample also ships two adapter folders (`adapters/main_lora` and `adapters/tool_lora`, about 218 KB each). They are empty placeholders, not real fine-tuning, so they are left out here. `agent.yaml` still names them, like the original.

The sample is set very low on purpose: 1 minute and 10 tool calls per bug.

## Versions

Each version is a branch with a short README on what changed and why.

| Branch | Built on | Kaggle submission | Public score |
|---|---|---|---|
| `v1` | `main` | not submitted (draft) | - |
| `v2` | `v1` | not submitted (draft) | - |
| `v3` | `v2` | #1, 17 Nov 2026 | **0.15** |
| `v4` | `v3` | not submitted (local test: no gain over v3) | - |
| `v5` | `v4` | not submitted (local: 9 of 20 practice bugs) | - |
| `v6` | `v5` | #2, 18 Nov 2026 (local: 10 of 20) | **0.08** |
| `v7` | `v6` | not submitted (local: 8 of 20, no gain over v6) | - |
| `v8` | `v7` | not submitted (local: 7 of 20, no gain over v6) | - |
| `v6.1` | `v6` | not submitted (search bug fix) | - |
| `v6.2` | `v6.1` | not submitted (dropped with the v6 line after its 0.08) | - |
| `budgetfit` | `main` | #3, 19 Nov 2026 (public Budget-Fit config, unchanged) | **0.13** |

## Files

- `agent.yaml`: the agent. Which model, which tools.
- `prompts/system.md`: the instructions the agent follows.
- `configs/sampling.yaml`: how the model writes (temperature, thinking length).
- `eval_config.yaml`: how much time and how many tool calls it gets per bug.
- `sub_agents/`: optional helper agents.

To submit a version, zip that branch's files (not the README) into `submission.zip`, with `agent.yaml` at the top level, and upload it on Kaggle.
