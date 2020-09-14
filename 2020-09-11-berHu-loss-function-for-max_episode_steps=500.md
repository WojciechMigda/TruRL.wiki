## Parametrization of berHu loss function plot for `max_episode_steps=500`

Run parameters:
```
Episodes: 1000
max_episode_steps: 500
Memory capacity: 10000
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
        "loss_fn": "berHu",
        "loss_fn_C1": <#####>,
        "max_weight": 2147483647,
        "verbose": false
    })
```

Three C parameter values for the berHu loss function were examined: 1E-4, 5E-4, and 1.25E-3.

![Plot](https://user-images.githubusercontent.com/3889167/93099856-cba8d700-f6a8-11ea-99b3-833fa77b6321.png)
![AUC Plot](https://user-images.githubusercontent.com/3889167/93099865-ce0b3100-f6a8-11ea-8cce-25ac4cc5a710.png)

Conclusions:
* all three tested C values lead to very similar learning performance - initial steep reward increase phase followed by somewhat slightly descending plateau,

### Plotting scripts
`steps_500_berHu.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_500_berHu.csv', header=None, names=['C1e-4', 'C5e-4', 'C125e-3'])

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['C1e-4'], lw=lw, color='orange', alpha=0.7, label='C=0.0001')
    plt.plot(df.index + 1, df['C5e-4'], lw=lw, color='red', alpha=0.7, label='C=0.0005')
    plt.plot(df.index + 1, df['C125e-3'], lw=lw, color='purple', alpha=0.7, label='C=0.00125')

    plt.xlabel("Episode")
    plt.ylabel("Avg. reward")

    plt.xlim(1, 1000)
    plt.ylim(0, 500)

    plt.title("Averaged 10x runs, 500 steps\n[3200 clauses, T=80000, s=4.0]")
    plt.legend(loc='lower right')

    plt.show()
    return 0


if __name__ == '__main__':
    plac.call(main)
```
`steps_500_berHu_AUC.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_500_berHu.csv', header=None, names=['C1e-4', 'C5e-4', 'C125e-3'])

    df = df.cumsum(axis=0)
    print(df.max(axis=0))

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['C1e-4'], lw=lw, color='orange', alpha=0.7, label='C=0.0001')
    plt.plot(df.index + 1, df['C5e-4'], lw=lw, color='red', alpha=0.7, label='C=0.0005')
    plt.plot(df.index + 1, df['C125e-3'], lw=lw, color='purple', alpha=0.7, label='C=0.00125')

    plt.xlabel("Episode")
    plt.ylabel("Avg. cumulative reward")

    plt.xlim(1, 1000)
    plt.ylim(0, 350000)

    plt.title("Averaged 10x runs, 500 steps\n[3200 clauses, T=80000, s=4.0]")
    plt.legend(loc='lower right')

    plt.show()
    return 0


if __name__ == '__main__':
    plac.call(main)
```

### Data
Location: `/experiments/2020-09-12_step500_berHu`

Logs were created by running `/experiments/run.sh` script (invocation parameters hardcoded inside). Logs were transformed into CSV file with averaged runs by executing `/experiments/run_csv.py`:
```
../run_csv.py steps_500_berHu.csv run_test2.log run_test4.log run_test5.log
```

### Commit
3618dacf72d4376825256133c0c03bacb674a794