## Threshold offset plot for `max_episode_steps=500`

Run parameters:
```
Episodes: 1000
max_episode_steps: 500
KBinsDiscretizer({
    {34, -4.800000, 4.800000},
    {34, -2.600000, 2.600000},
    {34, -0.418000, 0.418000},
    {34, -3.000000, 3.000000},})
TsetliniClassifierBitwise({
        "threshold": 64000,
        "s": 4.000000,
        "number_of_regressor_clauses": 3200,
        "number_of_states": 127,
        "boost_true_positive_feedback": 1,
        "random_state": 1,
        "n_jobs": 6,
        "clause_output_tile_size": 16,
        "weighted": true,
        "max_weight": 2147483647,
        "verbose": false
    })
```

Four Threshold offset values were examined: 0, 400, 800, and 1600.

![Plot](https://user-images.githubusercontent.com/3889167/92646302-81110e80-f2e6-11ea-86c8-33917c91b5b6.png)
![AUC Plot](https://user-images.githubusercontent.com/3889167/92646306-83736880-f2e6-11ea-920f-fa9ed966d26e.png)

Conclusions:
* increasing Threshold from 32000 to 64000 (2x) helps with learning,
* using Threshold offsets boosts learning speed. This improved performance is kept, in contrast to the experiment with Threshold of 32000,
* with Threshold offset Toff=1600 the model maintains averaged reward above 200,
* used parameter set is insufficient to learn the model so as it would get close to an average reward of 500.

### Plotting scripts
`steps_500_Toff.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_500_Toff.csv', header=None, names=['t0', 't400', 't800', 't1600'])

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['t0'], lw=lw, color='orange', alpha=0.7, label='t=0')
    plt.plot(df.index + 1, df['t400'], lw=lw, color='red', alpha=0.7, label='t=400')
    plt.plot(df.index + 1, df['t800'], lw=lw, color='purple', alpha=0.7, label='t=800')
    plt.plot(df.index + 1, df['t1600'], lw=lw, color='navy', alpha=0.7, label='t=1600')

    plt.xlabel("Episode")
    plt.ylabel("Avg. reward")

    plt.xlim(1, 1000)
    plt.ylim(0, 500)

    plt.title("Averaged 10x runs, 500 steps\n[3200 clauses, T=64000, s=4.0]")
    plt.legend(loc='lower right')

    plt.show()
    return 0


if __name__ == '__main__':
    plac.call(main)
```
`steps_500_Toff_AUC.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_500_Toff.csv', header=None, names=['t0', 't400', 't800', 't1600'])

    df = df.cumsum(axis=0)

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['t0'], lw=lw, color='orange', alpha=0.7, label='t=0')
    plt.plot(df.index + 1, df['t400'], lw=lw, color='red', alpha=0.7, label='t=400')
    plt.plot(df.index + 1, df['t800'], lw=lw, color='purple', alpha=0.7, label='t=800')
    plt.plot(df.index + 1, df['t1600'], lw=lw, color='navy', alpha=0.7, label='t=1600')

    plt.xlabel("Episode")
    plt.ylabel("Avg. cumulative reward")

    plt.xlim(1, 1000)
    plt.ylim(0, 240000)

    plt.title("Averaged 10x runs, 500 steps\n[3200 clauses, T=64000, s=4.0]")
    plt.legend(loc='upper left')

    plt.show()
    return 0


if __name__ == '__main__':
    plac.call(main)
```

### Data
Location: `/experiments/2020-09-09_step500_T64k_Toff`

Logs were created by running `/experiments/run.sh` script (invocation parameters hardcoded inside). Logs were transformed into CSV file with averaged runs by executing `/experiments/run_csv.py`:
```
../run_csv.py steps_500_Toff.csv run_test9.log run_test6.log run_test7.log run_test8.log
```

### Commit
f98ed0b3be172345972e5a59e5e02e00751cc691