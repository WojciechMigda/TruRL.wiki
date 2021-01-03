## Samples memory size plot for `max_episode_steps=200` and MAE loss function

Run parameters:
```
Episodes: 1000
max_episode_steps: 200
Memory capacity: <#####>
KBinsDiscretizer({
    {34, -4.800000, 4.800000},
    {34, -2.600000, 2.600000},
    {34, -0.418000, 0.418000},
    {34, -3.000000, 3.000000},})
TsetliniClassifierBitwise({
        "threshold": 32000,
        "s": 4.000000,
        "number_of_regressor_clauses": 3200,
        "number_of_states": 127,
        "boost_true_positive_feedback": 1,
        "random_state": 1,
        "n_jobs": 6,
        "clause_output_tile_size": 16,
        "weighted": true,
        "loss_fn": "MAE",
        "loss_fn_C1": 0.000000,
        "max_weight": 2147483647,
        "verbose": false
    })
```
For the MAE loss function two samples' memory size values were examined: 10000 and 100000. The latter was used in original Jaromiru's experiments.

![Plot](https://user-images.githubusercontent.com/3889167/92994057-40d4aa80-f4f7-11ea-9276-052bf01a7ffc.png)

Conclusions:
* initially there is a steep increase in average reward,
* subsequently, in some runs the model collapsed and the rewards fell around values that a random agent would produce. In other runs the model maintaned its performance close to 200. Hence, observed plateau of averaged reward values is around 100.

### Plotting scripts
`steps_200_MAE.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_200_MAE.csv', header=None, names=['M10k', 'M100k'])

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['M10k'], lw=lw, color='orange', alpha=0.7, label='M=10k')
    plt.plot(df.index + 1, df['M100k'], lw=lw, color='red', alpha=0.7, label='M=100k')

    plt.xlabel("Episode")
    plt.ylabel("Avg. reward")

    plt.xlim(1, 1000)
    plt.ylim(0, 200)

    plt.title("Averaged 10x runs, 200 steps\n[3200 clauses, T=32000, s=4.0]")
    plt.legend(loc='lower right')

    plt.show()
    return 0


if __name__ == '__main__':
    plac.call(main)
```

### Data
Location: `/experiments/2020-09-11_step200_MAE`

Logs were created by running `/experiments/run.sh` script (invocation parameters hardcoded inside). Logs were transformed into CSV file with averaged runs by executing `/experiments/run_csv.py`:
```
../run_csv.py steps_200_MAE.csv run_test5.log run_test8.log
```

### Commit
bae3067dcdadfe946e9411368156d47b8e5d3347