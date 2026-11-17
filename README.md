# v5

Tested locally. Not submitted.

## What changed

Same settings as v3. Only the instructions changed, with four fixes:

- **Scratch scripts through run_command.** v3 told the agent to save test scripts in /tmp with write_file, but write_file can't write there. That failed 9 times.
- **Run code instead of reasoning it through.** Some turns spent over a minute thinking about what code does. Now it runs a one-liner to check.
- **A stop rule.** After 8 reads or searches with no edit, make the best edit now.
- **Safer edits.** No quote or backtick at the start or end of an edit, and keep each edit short. This avoids a known bug in how tool calls get read.

## Why

I read through every step of v3's practice runs and counted where the time and calls went. These four were the biggest avoidable losses.

## What happened

On 20 practice bugs (a setup where correct fixes pass, like on Kaggle), v5 solved 9. Each bug took about 4.2 minutes, about 8 hours for the full run.
