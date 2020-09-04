## Specificity plot for `max_episode_steps=200`

Run parameters:
```
Episodes: 1000
max_episode_steps: 200
TsetliniClassifierBitwise({
        "threshold": 16000,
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
Six number of clauses values were examined: 800, 1600, 2400, 3200, 6400, and 12800.

![Plot](https://user-images.githubusercontent.com/3889167/92238010-a3ef8d00-eeb8-11ea-9a3b-3ab32398ecff.png)
![AUC Plot](https://user-images.githubusercontent.com/3889167/92241328-59710f00-eebe-11ea-926d-55a10ac6e9f2.png)

Conclusions:
* three largest numbers of clauses (3200, 6400, and 12800) perform the worst,
* three smallest numbers of clauses (800, 1600, and 2400) perform much better, with C=1600 as the best one,

### Plotting scripts
`steps_200_C.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_200_C.csv', header=None, names=['800', '1600', '2400', '3200', '6400', '12800'])

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['800'], lw=lw, color='orange', alpha=0.7, label='800')
    plt.plot(df.index + 1, df['1600'], lw=lw, color='red', alpha=0.7, label='1600')
    plt.plot(df.index + 1, df['2400'], lw=lw, color='purple', alpha=0.7, label='2400')
    plt.plot(df.index + 1, df['3200'], lw=lw, color='navy', alpha=0.7, label='3200')
    plt.plot(df.index + 1, df['6400'], lw=lw, color='green', alpha=0.7, label='6400')
    plt.plot(df.index + 1, df['12800'], lw=lw, color='brown', alpha=0.7, label='12800')

    plt.xlabel("Episode")
    plt.ylabel("Avg. reward")

    plt.xlim(1, 1000)
    plt.ylim(0, 200)

    plt.title("Averaged 10x runs, 200 steps\n[T=16000, s=4.0]")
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
    df = pd.read_csv('steps_200_C.csv', header=None, names=['800', '1600', '2400', '3200', '6400', '12800'])

    df = df.cumsum(axis=0)

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['800'], lw=lw, color='orange', alpha=0.7, label='800')
    plt.plot(df.index + 1, df['1600'], lw=lw, color='red', alpha=0.7, label='1600')
    plt.plot(df.index + 1, df['2400'], lw=lw, color='purple', alpha=0.7, label='2400')
    plt.plot(df.index + 1, df['3200'], lw=lw, color='navy', alpha=0.7, label='3200')
    plt.plot(df.index + 1, df['6400'], lw=lw, color='green', alpha=0.7, label='6400')
    plt.plot(df.index + 1, df['12800'], lw=lw, color='brown', alpha=0.7, label='12800')

    plt.xlabel("Episode")
    plt.ylabel("Avg. cumulative reward")

    plt.xlim(1, 1000)
    plt.ylim(0, 170000)

    plt.title("AUC: Averaged 10x runs, 200 steps\n[T=16000, s=4.0]")
    plt.legend(loc='top left')

    plt.show()
    return 0


if __name__ == '__main__':
    plac.call(main)
```

### Data
Location: `/experiments/2020-09-04_step200_C`

Logs were created by running `/experiments/run.sh` script (invocation parameters hardcoded inside). Logs were transformed into CSV file with averaged runs by executing `/experiments/run_csv.py`:
```
../run_csv.py steps_200_C.csv run_test4.log run_test1.log run_test2.log run_test6.log run_test3.log run_test5.log
```

### Commit
465a462114ba539a8f770068b6a2939b31291371

### Follow-up steps
* plot for T=32000
