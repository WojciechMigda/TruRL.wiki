## 2021-01-04

First official Wavy experiment that seems to work was run.

Code was checked out from this hash `94514cc8151df3341ce6d89d8b0b99ed1b0aa978`.

The experiment consisted of 10 runs. Each run consisted of 100 episodes and each episode consisted of 200 steps.

`GAMMA` was set to 0.7, Threshold was set to 10000, and Memory size was 100k large.

Hardcoded Q limit was +/- 50, and the actions were `HOLD`, `BUY100`, and `SELL100`.

The experiment ran for about 1h:40m.
