## Samples memory size plot for `max_episode_steps=200`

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
        "max_weight": 2147483647,
        "verbose": false
    })
```

Two samples' memory size values were examined: 10000 and 100000. The latter was used in original Jaromiru's experiments.

![Plot](https://user-images.githubusercontent.com/3889167/92787256-3ad0b380-f3a9-11ea-95a6-d597be2465ce.png)
![AUC Plot](https://user-images.githubusercontent.com/3889167/92787274-3dcba400-f3a9-11ea-9062-44d450cf2046.png)

Conclusions:
* larger Memory size has improved learning performance and there seems to be less variance in average reward values.

### Plotting scripts
`steps_200_M.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_200_M.csv', header=None, names=['10k', '100k'])

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['10k'], lw=lw, color='orange', alpha=0.7, label='M=10k')
    plt.plot(df.index + 1, df['100k'], lw=lw, color='red', alpha=0.7, label='M=100k')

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
### Plotting scripts
`steps_200_M_AUC.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_200_M.csv', header=None, names=['10k', '100k'])

    df = df.cumsum(axis=0)

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['10k'], lw=lw, color='orange', alpha=0.7, label='M=10k')
    plt.plot(df.index + 1, df['100k'], lw=lw, color='red', alpha=0.7, label='M=100k')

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
Location: `/experiments/2020-09-10_step200_M`

Logs were created by running `/experiments/run.sh` script (invocation parameters hardcoded inside). Logs were transformed into CSV file with averaged runs by executing `/experiments/run_csv.py`:
```
../run_csv.py steps_200_M.csv run_test7.log run_test4.log
```

### Commit
5c24dce259415744803fc7eddfc9df8b5dedcbd1