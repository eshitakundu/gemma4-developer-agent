# Kaggle's starting sample

The sample submission Kaggle gave every team (the `sample_submission/` folder on the competition's Data tab). `v1` and `budgetfit` both start from here, so comparing a branch with this one shows what changed.

The sample also shipped two adapter folders (`adapters/main_lora` and `adapters/tool_lora`, about 218 KB each). They were empty placeholders, not real fine-tuning, so they are left out. `agent.yaml` still names them, like the original.

The sample is set very low on purpose: 1 minute and 10 tool calls per bug.

My final version is on [`main`](../../tree/main).
