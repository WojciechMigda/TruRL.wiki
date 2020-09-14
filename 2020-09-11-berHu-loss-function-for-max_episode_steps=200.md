## Parametrization of berHu loss function plot for `max_episode_steps=500`

Run parameters:
```
Episodes: 1000
max_episode_steps: 200
Memory capacity: 10000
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
        "loss_fn": "berHu",
        "loss_fn_C1": <#####>,
        "max_weight": 2147483647,
        "verbose": false
    })
```
Three C parameter values for the berHu loss function were examined: 0, 1E-4, and 5E-5.

![Plot](https://user-images.githubusercontent.com/3889167/93112316-2564cd80-f6b8-11ea-8179-d7d13c4576f8.png)
![AUC Plot](https://user-images.githubusercontent.com/3889167/93112322-27c72780-f6b8-11ea-81d7-d316c7c083fc.png)

Conclusions:
* all three tested C values lead to very similar learning performance - initial steep reward increase phase followed by a plateau,

### Plotting scripts
`steps_200_berHu.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_200_berHu.csv', header=None, names=['C0', 'C1e-4', 'C5e-4'])

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['C0'], lw=lw, color='teal', alpha=0.7, label='C=0 (MSE)')
    plt.plot(df.index + 1, df['C1e-4'], lw=lw, color='orange', alpha=0.7, label='C=0.0001')
    plt.plot(df.index + 1, df['C5e-4'], lw=lw, color='red', alpha=0.7, label='C=0.0005')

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
`steps_200_berHu_AUC.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_200_berHu.csv', header=None, names=['C0', 'C1e-4', 'C5e-4'])

    df = df.cumsum(axis=0)
    print(df.max(axis=0))

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['C0'], lw=lw, color='teal', alpha=0.7, label='C=0 (MSE)')
    plt.plot(df.index + 1, df['C1e-4'], lw=lw, color='orange', alpha=0.7, label='C=0.0001')
    plt.plot(df.index + 1, df['C5e-4'], lw=lw, color='red', alpha=0.7, label='C=0.0005')

    plt.xlabel("Episode")
    plt.ylabel("Avg. cumulative reward")

    plt.xlim(1, 1000)
    plt.ylim(0, 200000)

    plt.title("Averaged 10x runs, 200 steps\n[3200 clauses, T=32000, s=4.0]")
    plt.legend(loc='lower right')

    plt.show()
    return 0


if __name__ == '__main__':
    plac.call(main)
```

### Data
Location: `/experiments/2020-09-11_step200_berHu`

Logs were created by running `/experiments/run.sh` script (invocation parameters hardcoded inside). Logs were transformed into CSV file with averaged runs by executing `/experiments/run_csv.py`:
```
../run_csv.py steps_200_berHu.csv run_test7.log  run_test1.log run_test3.log
```

### Commit
ac0209ffb2267f14278d63e47c58cc5365467bb9