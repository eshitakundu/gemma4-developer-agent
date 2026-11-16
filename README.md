# v3

Kaggle submission #1 (17 Nov 2026). It builds on v2 with fixes found in public notebooks, GitHub repos, and the rank-13 team's write-up.

## What changed

- **Max output per reply 16,384 → 8,192 tokens.** At 16,384 the agent ran out of memory (context) in 26 of 120 runs in one team's tests. Every top public setup uses 8,192.
- **Added top_k 64.** This is Google's recommended setting for Gemma 4. One team found it cut broken edit retries from 74 to 14.
- **Thinking budget 4,096 → 2,048.** Tests showed the same number of solved bugs, but 4,096 made many more bugs run out of time.
- **5 minutes and 40 tool calls.** On Kaggle's machines one model call takes about 9 seconds, so the clock usually stops the agent before the call limit. The worst case for the whole run is about 11 hours, under the 12 hour limit.
- **Shorter instructions with a pace.** Edit code by call 15, stop exploring after call 28, submit by call 35. In others' tests, about half of all failures were runs that never edited any code. Shorter instructions also run faster, because the model re-reads them every turn.

## What I expect

Scores move a lot by luck. The same setup can score 2 to 3 bugs higher or lower on a rerun. A realistic score for this setup is 0.15 to 0.22.
