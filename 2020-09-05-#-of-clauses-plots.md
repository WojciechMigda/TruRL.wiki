## Specificity plot for `max_episode_steps=200`

Run parameters:
```
Episodes: 1000
max_episode_steps: 200
TsetliniClassifierBitwise({
        "threshold": 32000,
        "s": 4.0,
        "number_of_regressor_clauses": <#####>,
        "number_of_states": 127,
        "boost_true_positive_feedback": 1,
        "random_state": 1,
        "n_jobs": 2,
        "clause_output_tile_size": 16,
        "weighted": true,
        "verbose": false
    })
```
Six number of clauses values were examined: 800, 1600, 2400, and 3200.

![Plot](https://user-images.githubusercontent.com/3889167/92312913-cf13d280-efc5-11ea-8e21-88dc278f1038.png)
![AUC Plot](https://user-images.githubusercontent.com/3889167/92312915-d4711d00-efc5-11ea-9fe6-0f64060ca6a7.png)

Conclusions:
* all numbers of clauses give similar learning performance,
* the smallest plotted value (800) takes longer to learn, but then it catches up,
* the best two values are 2400 and 3200,

### Plotting scripts
`steps_200_C.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_200_C.csv', header=None, names=['800', '1600', '2400', '3200'])

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['800'], lw=lw, color='orange', alpha=0.7, label='800')
    plt.plot(df.index + 1, df['1600'], lw=lw, color='red', alpha=0.7, label='1600')
    plt.plot(df.index + 1, df['2400'], lw=lw, color='purple', alpha=0.7, label='2400')
    plt.plot(df.index + 1, df['3200'], lw=lw, color='navy', alpha=0.7, label='3200')

    plt.xlabel("Episode")
    plt.ylabel("Avg. reward")

    plt.xlim(1, 1000)
    plt.ylim(0, 200)

    plt.title("Averaged 10x runs, 200 steps\n[T=32000, s=4.0]")
    plt.legend(loc='center right')

    plt.show()
    return 0


if __name__ == '__main__':
    plac.call(main)
```
`steps_200_C_AUC.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_200_C.csv', header=None, names=['800', '1600', '2400', '3200'])

    df = df.cumsum(axis=0)

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['800'], lw=lw, color='orange', alpha=0.7, label='800')
    plt.plot(df.index + 1, df['1600'], lw=lw, color='red', alpha=0.7, label='1600')
    plt.plot(df.index + 1, df['2400'], lw=lw, color='purple', alpha=0.7, label='2400')
    plt.plot(df.index + 1, df['3200'], lw=lw, color='navy', alpha=0.7, label='3200')

    plt.xlabel("Episode")
    plt.ylabel("Avg. cumulative reward")

    plt.xlim(1, 1000)
    plt.ylim(0, 170000)

    plt.title("AUC: Averaged 10x runs, 200 steps\n[T=32000, s=4.0]")
    plt.legend(loc='upper left')

    plt.show()
    return 0


if __name__ == '__main__':
    plac.call(main)
```

### Data
Location: `/experiments/2020-09-05_step200_C`

Logs were created by running `/experiments/run.sh` script (invocation parameters hardcoded inside). Logs were transformed into CSV file with averaged runs by executing `/experiments/run_csv.py`:
```
../run_csv.py steps_200_C.csv run_test6.log run_test7.log run_test8.log run_test9.log
```

### Commit
96c6b4e71c80ff7d3a26fd0a15faf2d7aef4a152 for data
