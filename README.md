# v2

Rebuilt after reading what other competitors tested. This version was never submitted. v3 replaced it before upload.

## What changed

- **Temperature 0.2 → 1.0.** Another competitor tested this on all 129 practice bugs. 1.0 solved 51, while 0.2 solved 48.
- **5 minutes and 50 tool calls per bug.** Cutting tool calls from 50 to 25 cost 14 solved bugs in the same tests. Someone's 5.5 minute run finished inside the 12 hour limit.
- **Removed the code-graph tools and the helper agent.** Tests showed no gain from either, and both made runs slower. The graph search often returned nothing.
- **New instructions with a clear workflow:** find the code, read it, fix it, check the syntax, run one related test, clean up, submit. This follows open-source coding agents like SWE-agent and Agentless.
- **A clean-up step before submitting.** The agent must undo any change to test files. Edited test files clash with the hidden tests and make a correct fix fail.
- **Avoid a known edit bug.** Edits that include `"""` docstrings get garbled, and the agent retries them endlessly. The instructions say not to include them.
