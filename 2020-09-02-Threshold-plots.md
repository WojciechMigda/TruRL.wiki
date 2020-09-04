## Threshold plot for `max_episode_steps=2000`

Value of 2000 episode steps was used in the reference Jaromiru blog.

Run parameters:
```
Episodes: 1000
max_episode_steps: 2000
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
Three threshold values were examined: 8000, 20,000, and 80,000.

![Plot](https://user-images.githubusercontent.com/3889167/92037409-01c58d00-ed72-11ea-934b-6a488c056cc8.png)

Conclusions:
* examined Threshold range was insufficient to train the model to the extent that the agent would learn the problem.
* there is no difference between 8000 and 20,000 Thresholds,
* Threshold of 80,000 improves barely, but the average reward is far from 2000,

### Plotting script
`steps_2000_T.py`

```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('steps_2000_T.csv', header=None, names=['8k', '20k', '80k'])

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['8k'], lw=lw, color='orange', alpha=0.7, label='T=8k')
    plt.plot(df.index + 1, df['20k'], lw=lw, color='red', alpha=0.7, label='T=20k')
    plt.plot(df.index + 1, df['80k'], lw=lw, color='purple', alpha=0.7, label='T=80k')

    plt.xlabel("Episode")
    plt.ylabel("Avg. reward")

    plt.xlim(1, 1000)
    plt.ylim(0, 100)

    plt.title("Averaged 10x runs, 2000 steps\n[3200 clauses, s=4.0]")
    plt.legend(loc='upper left')

    plt.show()
    return 0


if __name__ == '__main__':
    plac.call(main)
```

### Data
Location: `/experiments/2020-09-02_step2000_T`

Logs were created by running `/experiments/run.sh` script (invocation parameters hardcoded inside). Logs were transformed into CSV file with averaged runs by executing `/experiments/run_csv.py`:
```
./run_csv.py steps_2000.csv run_test1.log run_test2.log run_test3.log
```

### Commit
5897be30ced4d350d4b2ad0398b3488a36f75331

### Future steps
* examine Threshold plots for smaller `max_episode_steps` values (see [[2020-09-03 Threshold plots]]),
* revisit the problem,