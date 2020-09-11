## Samples memory size plot for `max_episode_steps=500`

Run parameters:
```
Episodes: 1000
max_episode_steps: 500
Memory capacity: <#####>
KBinsDiscretizer({
    {34, -4.800000, 4.800000},
    {34, -2.600000, 2.600000},
    {34, -0.418000, 0.418000},
    {34, -3.000000, 3.000000},})
TsetliniClassifierBitwise({
        "threshold": 80000,
        "s": 4.000000,
        "number_of_regressor_clauses": 3200,
        "number_of_states": 127,
        "boost_true_positive_feedback": 1,
        "random_state": 1,
        "n_jobs": 6,
        "clause_output_tile_size": 16,
        "weighted": true,
        "loss_fn": "MAE",
        "max_weight": 2147483647,
        "verbose": false
    })
```

For the MAE loss function two samples' memory size values were examined: 10000 and 100000. The latter was used in original Jaromiru's experiments.

![Plot](https://user-images.githubusercontent.com/3889167/92975527-c2412400-f488-11ea-9758-c8eb1a33aa03.png)

Conclusions:
* initially, the model exhibits steep reward increase that was not seen in previous experiments with and without Threshold offset,
* after initial sharp increase the model performance collapses and fails to pick up steam again, oscilating around low reward values,
* larger sample memory size appears to be an improvement,

### Plotting scripts
`steps_500_MAE.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_500_MAE.csv', header=None, names=['M10k', 'M100k'])

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['M10k'], lw=lw, color='orange', alpha=0.7, label='M=10k')
    plt.plot(df.index + 1, df['M100k'], lw=lw, color='red', alpha=0.7, label='M=100k')

    plt.xlabel("Episode")
    plt.ylabel("Avg. reward")

    plt.xlim(1, 1000)
    plt.ylim(0, 500)

    plt.title("Averaged 10x runs, 500 steps\n[3200 clauses, T=80000, s=4.0]")
    plt.legend(loc='upper left')

    plt.show()
    return 0


if __name__ == '__main__':
    plac.call(main)
```
`steps_500_MAE_AUC.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_500_MAE.csv', header=None, names=['M10k', 'M100k'])

    df = df.cumsum(axis=0)

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['M10k'], lw=lw, color='orange', alpha=0.7, label='M=10k')
    plt.plot(df.index + 1, df['M100k'], lw=lw, color='red', alpha=0.7, label='M=100k')

    plt.xlabel("Episode")
    plt.ylabel("Avg. cumulative reward")

    plt.xlim(1, 1000)
    plt.ylim(0, 300000)

    plt.title("Averaged 10x runs, 500 steps\n[3200 clauses, T=80000, s=4.0]")
    plt.legend(loc='upper left')

    plt.show()
    return 0


if __name__ == '__main__':
    plac.call(main)
```

### Data
Location: `/experiments/2020-09-11_step500_MAE`

Logs were created by running `/experiments/run.sh` script (invocation parameters hardcoded inside). Logs were transformed into CSV file with averaged runs by executing `/experiments/run_csv.py`:
```
../run_csv.py steps_500_MAE.csv run_test6.log run_test7.log
```

### Commit
a98dd6b6e206c434b8c6a0297295ae254ba60df4