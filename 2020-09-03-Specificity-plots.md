## Specificity plot for `max_episode_steps=200`

Run parameters:
```
Episodes: 1000
max_episode_steps: 200
TsetliniClassifierBitwise({
        "threshold": 16000,
        "s": <#####>,
        "number_of_regressor_clauses": 3200,
        "number_of_states": 127,
        "boost_true_positive_feedback": 1,
        "random_state": 1,
        "n_jobs": 2,
        "clause_output_tile_size": 16,
        "weighted": true,
        "verbose": false
    })
```
Five threshold values were examined: 2.0, 3.0, 4.0, 5.0, and 8.0.

![Plot](https://user-images.githubusercontent.com/3889167/92146339-d7c7a580-ee19-11ea-9450-8e59ec516609.png)
![AUC Plot](https://user-images.githubusercontent.com/3889167/92241986-6c381380-eebf-11ea-8b21-e2798b26e8dd.png)

Conclusions:
* specificity values of 2.0, 3.0, and 4.0 (yellow, orange, purple) seem to oscilate around the same levels as the episodes progress,
* specificity value of 5.0 (blue) performs slightly better,
* specificity value of 8.0 (green) clearly stands out. Although there is a slight lag in the beginning, after the model reaches peak performance it is kept steady at the same level,

### Plotting scripts
`steps_200_s.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_200_s.csv', header=None, names=['2.0', '3.0', '4.0', '5.0', '8.0'])

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['2.0'], lw=lw, color='orange', alpha=0.7, label='s=2.0')
    plt.plot(df.index + 1, df['3.0'], lw=lw, color='red', alpha=0.7, label='s=3.0')
    plt.plot(df.index + 1, df['4.0'], lw=lw, color='purple', alpha=0.7, label='s=4.0')
    plt.plot(df.index + 1, df['5.0'], lw=lw, color='navy', alpha=0.7, label='s=5.0')
    plt.plot(df.index + 1, df['8.0'], lw=lw, color='green', alpha=0.7, label='s=8.0')

    plt.xlabel("Episode")
    plt.ylabel("Avg. reward")

    plt.xlim(1, 1000)
    plt.ylim(0, 200)

    plt.title("Averaged 10x runs, 200 steps\n[3200 clauses, T=16000]")
    plt.legend(loc='lower right')

    plt.show()
    return 0


if __name__ == '__main__':
    plac.call(main)
```
`steps_200_s_AUC.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_200_s.csv', header=None, names=['2.0', '3.0', '4.0', '5.0', '8.0'])

    df = df.cumsum(axis=0)

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['2.0'], lw=lw, color='orange', alpha=0.7, label='s=2.0')
    plt.plot(df.index + 1, df['3.0'], lw=lw, color='red', alpha=0.7, label='s=3.0')
    plt.plot(df.index + 1, df['4.0'], lw=lw, color='purple', alpha=0.7, label='s=4.0')
    plt.plot(df.index + 1, df['5.0'], lw=lw, color='navy', alpha=0.7, label='s=5.0')
    plt.plot(df.index + 1, df['8.0'], lw=lw, color='green', alpha=0.7, label='s=8.0')

    plt.xlabel("Episode")
    plt.ylabel("Avg. cumulative reward")

    plt.xlim(1, 1000)
    plt.ylim(0, 170000)

    plt.title("AUC: Averaged 10x runs, 200 steps\n[3200 clauses, T=16000]")
    plt.legend(loc='top left')

    plt.show()
    return 0


if __name__ == '__main__':
    plac.call(main)
```

### Data
Location: `/experiments/2020-09-03_step200_s`

Logs were created by running `/experiments/run.sh` script (invocation parameters hardcoded inside). Logs were transformed into CSV file with averaged runs by executing `/experiments/run_csv.py`:
```
../run_csv.py steps200_s.csv run_test1.log run_test2.log run_test6.log run_test3.log run_test4.log
```

### Commit
b134b96c7a3962757e5c11760bf71f7e6b5fcdee

### Follow-up steps
* compare with plots made for larger Threshold
* examine larger specificity, maybe 12, 16? ✅ [[2020-09-04 Specificity plots]]
