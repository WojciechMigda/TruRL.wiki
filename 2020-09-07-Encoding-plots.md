## Encoding plot for `max_episode_steps=200`

Run parameters:
```
Episodes: 1000
max_episode_steps: 200
KBinsDiscretizer({
    {<####>,    <####>,   <####>},
    {<####>, -2.600000, 2.600000},
    {<####>,    <####>,   <####>},
    {<####>, -3.000000, 3.000000},})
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
For the discretizer with unmodified range parameters values three values of bins (k) were examined: 34, 64, and 96.

In addition to that a modified discretization scheme was tested which accounts for the fact, that cart position and pole angle (features 1 and 3 out of 4) have working ranges of [-2.4, +2.4] and [-0.209, +0.209], respectively. The gym environment determines whether the episode is not done by checking if the cart position and pole angle fall into the above ranges, yet the environment exposes to the outside ranges that are double of that. For these runs values of k examined are 34 and 64, and they are denoted with a star (*).

![Plot](https://user-images.githubusercontent.com/3889167/92384329-2cb43600-f110-11ea-9ca8-2075b187822e.png)
![AUC Plot](https://user-images.githubusercontent.com/3889167/92384335-2faf2680-f110-11ea-81ef-98084e2e9617.png)
![AUC Plot (zoomed)](https://user-images.githubusercontent.com/3889167/92384340-32118080-f110-11ea-9534-ba2b21e03080.png)

Conclusions:
* in general all examined setups perform at the similar level,
* AUC plot shows that the setups with k=34 (k34 and k34*) separate from the others around episode 400. After that they demonstrate slightly worse performance compared to the ones that use more bits for encoding,
* using narrower ranges for cart position and pole angle does not exhibit significant improvement. k34 and k64 lines are close to k34* and k64*,
* 96 bit encoding seems to top the other ones in the long run, but the difference might be within error,

### Plotting scripts
`steps_200_enc.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_200_enc.csv', header=None, names=['k34', 'k64', 'k96', 'k34*', 'k64*'])

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['k34'], lw=lw, color='orange', alpha=0.7, label='k=34')
    plt.plot(df.index + 1, df['k64'], lw=lw, color='red', alpha=0.7, label='k=64')
    plt.plot(df.index + 1, df['k96'], lw=lw, color='purple', alpha=0.7, label='k=96')
    plt.plot(df.index + 1, df['k34*'], lw=lw, color='navy', alpha=0.7, label='k=34*')
    plt.plot(df.index + 1, df['k64*'], lw=lw, color='green', alpha=0.7, label='k=64*')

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
`steps_200_enc_AUC.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_200_enc.csv', header=None, names=['k34', 'k64', 'k96', 'k34*', 'k64*'])

    df = df.cumsum(axis=0)

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['k34'], lw=lw, color='orange', alpha=0.7, label='k=34')
    plt.plot(df.index + 1, df['k64'], lw=lw, color='red', alpha=0.7, label='k=64')
    plt.plot(df.index + 1, df['k96'], lw=lw, color='purple', alpha=0.7, label='k=96')
    plt.plot(df.index + 1, df['k34*'], lw=lw, color='navy', alpha=0.7, label='k=34*')
    plt.plot(df.index + 1, df['k64*'], lw=lw, color='green', alpha=0.7, label='k=64*')

    plt.xlabel("Episode")
    plt.ylabel("Avg. reward")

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
Location: `/experiments/2020-09-06_step200_encoding`

Logs were created by running `/experiments/run.sh` script (invocation parameters hardcoded inside). Logs were transformed into CSV file with averaged runs by executing `/experiments/run_csv.py`:
```
../run_csv.py steps_200_enc.csv run_test7.log run_test3.log run_test4.log run_test1.log run_test2.log
```

### Commit
23627b7bba01930b43dd392e076f315576498cc4
