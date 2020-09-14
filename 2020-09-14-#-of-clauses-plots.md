## # of clauses plot for `max_episode_steps=200`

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
        "number_of_regressor_clauses": <#####>,
        "number_of_states": 127,
        "boost_true_positive_feedback": 1,
        "random_state": 1,
        "n_jobs": 6,
        "clause_output_tile_size": 16,
        "weighted": true,
        "loss_fn": "MSE",
        "loss_fn_C1": 0.000000,
        "max_weight": 2147483647,
        "verbose": false
    })
```
Three _number of clauses_ values were examined: 3200, 6400, and 8000.

![Plot](https://user-images.githubusercontent.com/3889167/93108882-ab324a00-f6b3-11ea-9afb-d65eed45d96e.png)
![AUC Plot](https://user-images.githubusercontent.com/3889167/93108893-ad94a400-f6b3-11ea-9ed2-bcac66aca12d.png)

Conclusions:
* all three values of number of clauses learn very slowly,
* of the three number of clauses=6400 allowed better learning compared to other two,

### Plotting scripts
`steps_500_C.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_500_C.csv', header=None, names=['3200', '6400', '8000'])

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['3200'], lw=lw, color='orange', alpha=0.7, label='3200')
    plt.plot(df.index + 1, df['6400'], lw=lw, color='red', alpha=0.7, label='6400')
    plt.plot(df.index + 1, df['8000'], lw=lw, color='purple', alpha=0.7, label='8000')

    plt.xlabel("Episode")
    plt.ylabel("Avg. reward")

    plt.xlim(1, 1000)
    plt.ylim(0, 500)

    plt.title("Averaged 10x runs, 500 steps\n[T=80000, s=4.0]")
    plt.legend(loc='upper left')

    plt.show()
    return 0


if __name__ == '__main__':
    plac.call(main)
```
`steps_500_C_AUC.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_500_C.csv', header=None, names=['3200', '6400', '8000'])

    df = df.cumsum(axis=0)
    print(df.max(axis=0))

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['3200'], lw=lw, color='orange', alpha=0.7, label='3200')
    plt.plot(df.index + 1, df['6400'], lw=lw, color='red', alpha=0.7, label='6400')
    plt.plot(df.index + 1, df['8000'], lw=lw, color='purple', alpha=0.7, label='8000')

    plt.xlabel("Episode")
    plt.ylabel("Avg. cumulative reward")

    plt.xlim(1, 1000)
    plt.ylim(0, 170000)

    plt.title("AUC: Averaged 10x runs, 500 steps\n[T=80000, s=4.0]")
    plt.legend(loc='upper left')

    plt.show()
    return 0


if __name__ == '__main__':
    plac.call(main)
```

### Data
Location: `/experiments/2020-09-14_step500_C`

Logs were created by running `/experiments/run.sh` script (invocation parameters hardcoded inside). Logs were transformed into CSV file with averaged runs by executing `/experiments/run_csv.py`:
```
../run_csv.py steps_500_C.csv run_test3.log run_test6.log run_test7.log
```

### Commit
61535fd78fdfa35c93de92e75c10cabedf5c1616