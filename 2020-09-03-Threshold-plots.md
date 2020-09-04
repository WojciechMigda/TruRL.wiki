## Threshold plot for `max_episode_steps=200`

Value of 200 episode steps is 10 times smaller than that used in the reference Jaromiru blog.

Run parameters:
```
Episodes: 1000
max_episode_steps: 200
TsetliniClassifierBitwise({
        "threshold": <#####>,
        "s": 4.0,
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
Four threshold values were examined: 4000, 8000, 16,000, and 32,000.

![Plot](https://user-images.githubusercontent.com/3889167/92149557-75bd6f00-ee1e-11ea-9140-a10d656f8865.png)
![AUC Plot](https://user-images.githubusercontent.com/3889167/92242525-33e50500-eec0-11ea-8a50-710fa9a3b128.png)

Conclusions:
* performance of the model gradualy improves with larger Threshold values,
* initial steep learning progress (until approx. step 100) is the same for all Thresholds,
* only the largest Threshold of 32000 exhibits steady model performance after the peak. This behaviour is similar to the one observed in the specificity experiment, in which for T=16000 value of s=8.0 resulted similar plot,

### Plotting script
`steps_200_s.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_200_T.csv', header=None, names=['4k', '8k', '16k', '32k'])

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['4k'], lw=lw, color='orange', alpha=0.7, label='T=4k')
    plt.plot(df.index + 1, df['8k'], lw=lw, color='red', alpha=0.7, label='T=8k')
    plt.plot(df.index + 1, df['16k'], lw=lw, color='purple', alpha=0.7, label='T=16k')
    plt.plot(df.index + 1, df['32k'], lw=lw, color='navy', alpha=0.7, label='T=32k')

    plt.xlabel("Episode")
    plt.ylabel("Avg. reward")

    plt.xlim(1, 1000)
    plt.ylim(0, 200)

    plt.title("Averaged 10x runs, 200 steps\n[3200 clauses, s=4.0]")
    plt.legend(loc='center right')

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
    df = pd.read_csv('steps_200_T.csv', header=None, names=['4k', '8k', '16k', '32k'])

    df = df.cumsum(axis=0)

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['4k'], lw=lw, color='orange', alpha=0.7, label='T=4k')
    plt.plot(df.index + 1, df['8k'], lw=lw, color='red', alpha=0.7, label='T=8k')
    plt.plot(df.index + 1, df['16k'], lw=lw, color='purple', alpha=0.7, label='T=16k')
    plt.plot(df.index + 1, df['32k'], lw=lw, color='navy', alpha=0.7, label='T=32k')

    plt.xlabel("Episode")
    plt.ylabel("Avg. cumulative reward")

    plt.xlim(1, 1000)
    plt.ylim(0, 170000)

    plt.title("Averaged 10x runs, 200 steps\n[3200 clauses, s=4.0]")
    plt.legend(loc='top left')

    plt.show()
    return 0


if __name__ == '__main__':
    plac.call(main)
```

### Data
Location: `/experiments/2020-09-02_step200_T`

Logs were created by running `/experiments/run.sh` script (invocation parameters hardcoded inside). Logs were transformed into CSV file with averaged runs by executing `/experiments/run_csv.py`:
```
../run_csv.py steps_200_T.csv run_test5.log run_test4.log run_test6.log run_test7.log
```

### Commit
5cbe3ab2ff800c21706febcebff0029a81241206

### Follow-up steps
* examine plot for T=32000 and s=8.0, or something similar ✅ [[2020-09-04 Threshold plots]]
