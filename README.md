# v12

v11 + run the one test file that mentions the changed function (git grep -ln ... '*test*.py'), output kept in /tmp/t.log with PYTEST_EXIT shown, so the pass/fail summary is visible. Old-behaviour test failures are expected; don't undo the fix for them. From Kaggle post 760595 (readable test summaries 37/133 -> 78/119).

Everything else is the same as v11.

## Result

Submitted twice unchanged: 0.17 public and 0.18 private, then 0.15 public and 0.13 private. The 0.18 was my best private score, but the repeat shows it was mostly luck.
