# v4

Tested locally only. Not submitted.

## What changed

- **6 minutes per bug instead of 5.** Nothing else. The instructions now say "about 6 minutes".

## Why

The rank-13 team found that more time per bug helped a lot (13 bugs won, 1 lost). Our research also flagged the 5-minute cap as v3's weakest point.

## What happened

I ran v3 and v4 on the same 15 practice bugs in a Kaggle notebook, one after the other for each bug.

- Both solved 6 of 15, and they were the exact same 6 bugs.
- The extra minute did not fix a single new bug.
- v4 took longer on average (4.8 vs 4.4 minutes per bug), which pushes the full run closer to the 12-hour limit.

So more time is not what's holding the agent back. The failed bugs mostly end with a wrong fix or no fix, not with running out of time.
