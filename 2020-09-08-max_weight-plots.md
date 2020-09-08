## Encoding plot for `max_episode_steps=200`

Run parameters:
```
Episodes: 1000
max_episode_steps: 200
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
        "max_weight": <#####>,
        "verbose": false
    })
```

Three values of max_weight were examined: MAX, 40, and 20.

![Plot](https://user-images.githubusercontent.com/3889167/92531128-0389c780-f22e-11ea-865f-17a3d4f86804.png)
![AUC Plot](https://user-images.githubusercontent.com/3889167/92531135-05ec2180-f22e-11ea-906b-51ab90d3eee1.png)

Conclusions:
* no limit on weights (MAX) and max_weight=40 perform the best, with the limitless learning slightly better,
* stricter limit of 20 causes somewhat worse learning,
* overall, it seems like there is no reason at this moment to impose limits on clause weights,

### Plotting scripts
`steps_200_w.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_200_w.csv', header=None, names=['wMAX', 'w40', 'w20'])

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['wMAX'], lw=lw, color='orange', alpha=0.7, label='w=MAX')
    plt.plot(df.index + 1, df['w40'], lw=lw, color='red', alpha=0.7, label='w=40')
    plt.plot(df.index + 1, df['w20'], lw=lw, color='purple', alpha=0.7, label='w=20')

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
`steps_200_w_AUC.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_200_w.csv', header=None, names=['wMAX', 'w40', 'w20'])

    df = df.cumsum(axis=0)

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['wMAX'], lw=lw, color='orange', alpha=0.7, label='w=MAX')
    plt.plot(df.index + 1, df['w40'], lw=lw, color='red', alpha=0.7, label='w=40')
    plt.plot(df.index + 1, df['w20'], lw=lw, color='purple', alpha=0.7, label='w=20')

    plt.xlabel("Episode")
    plt.ylabel("Avg. cumulative reward")

    plt.xlim(1, 1000)
    plt.ylim(0, 180000)

    plt.title("Averaged 10x runs, 200 steps\n[3200 clauses, T=32000, s=4.0]")
    plt.legend(loc='lower right')

    plt.show()
    return 0


if __name__ == '__main__':
    plac.call(main)
```

### Data
Location: `/experiments/2020-09-08_step200_w`

Logs were created by running `/experiments/run.sh` script (invocation parameters hardcoded inside). Logs were transformed into CSV file with averaged runs by executing `/experiments/run_csv.py`:
```
../run_csv.py steps_200_w.csv run_test7.log  run_test9.log run_test1.log
```

### Commit
221b778d50081cacaefcff0cb9cb46b8f6c6a76d
