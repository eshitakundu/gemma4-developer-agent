# v1

Kaggle's sample agent with a few fixes. This version was never submitted. v2 replaced it before upload.

## What changed

- **More time per bug.** The sample gave the agent 1 minute and 10 tool calls per bug. That is far too little to read code and make a fix. I raised it to 4 minutes and 40 tool calls.
- **Removed the adapters.** The sample came with two tiny adapter files (218 KB). They were empty placeholders, not real fine-tuning, so they did nothing useful.
- **Instructions match the new budget.** The sample told the agent to finish in under 8 to 10 turns. I changed that to "use your budget". I also added two rules from the official docs: put scratch files in /tmp, and never touch pytest.ini or conftest.py.

## Why

The whole run has 12 hours for about 120 bugs. That is about 6 minutes per bug, including setup. 4 minutes leaves room to spare.
