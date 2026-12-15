# budgetfit

Kaggle submissions #3 and #4, two identical runs. They scored 0.13 and 0.15, public and private.

This is the public "Budget-Fit" config by verracodeguacas (Kaggle notebook "Gemma 4 Agent: Budget-Fit Single Agent", Apache 2.0), unchanged. The files were taken byte-for-byte from bundle A in Zbigniew Kirchner's notebook "Gemma 4 Agent: Run Your Agent Locally".

## Why go back to it

- v6 (two stages with a search skill) scored 0.08, half of v3's 0.15.
- Every public notebook at 0.20 or above is a variant of Budget-Fit. Over 10 identical submissions it averaged 0.166 (0.13 to 0.18).
- v3 to v6 had moved away from it: 5 minutes instead of 8, thinking 2048 instead of 4096, a 150 s command timeout instead of 240 s, and a rewritten prompt. In the v6 traces, 12 of 20 tasks ran into the 5 minute limit.

## Settings

- One agent, Gemma 4 31B, temperature 0.2, top_p 0.95, thinking 4096, output 8192.
- 8 minutes, 28 tool calls, 80 turns, 240 s per command.
- Prompt: Kaggle's sample prompt plus a budget section (edit a source file by call 12, no new exploration after call 20).

From here, each new version is one change on top of this one.
