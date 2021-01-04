### Short experiment parameters:
```
Episodes: 100
max_episode_steps: 200
Memory capacity: 100000
GAMMA: 0.70000
NEPOCHS(20)
KBinsDiscretizer({
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {34, -0.300000, 0.300000},
    {10, 0.000000, 100.000000},
    {10, 0.000000, 100.000000},
    {10, 0.000000, 200.000000},})
Scaler({[-50.000000, 50.000000], [0, 10000]})
TsetliniClassifierBitwise({
        "threshold": 10000,
        "s": 4.000000,
        "number_of_regressor_clauses": 3200,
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
Gym: <TimeLimit<WavyMarketEnv, Actions=[<Actions.HOLD: 0>, <Actions.BUY100: 1>, <Actions.SELL100: 2>]>>
```
There were 10 separate runs, each consisted of 100 episodes and each episode ran for 200 steps.

Notable parameters:
* non-default Memory size (100k)
* gamma=0.7
* Q function range=[-50,+50]
* three actions: HOLD, BUY100, SELL100
* Wave function: 2*sin(x/5.67)+16 [Plot](http://fooplot.com/#W3sidHlwZSI6MCwiZXEiOiIyKnNpbih4LzUuNjcpKzE2IiwiY29sb3IiOiIjMDAwMDAwIn0seyJ0eXBlIjoxMDAwLCJ3aW5kb3ciOlsiLTE2MCIsIjI1MCIsIjEzIiwiMTkiXX1d)

### Long experiment parameters:
Compared to the short experiment there was just a single run, but it was 10x longer (1000 episodes). All other parameters were the same.

### Short experiment
![Plot](https://user-images.githubusercontent.com/3889167/103569899-6af81100-4ec8-11eb-9c9c-851de509a90c.png)
![AUC Plot](https://user-images.githubusercontent.com/3889167/103569905-6df30180-4ec8-11eb-9ffe-7cc7f9764fdd.png)

The first plot shows model's performance maximising returns. Average reward rises quickly and then keeps steady level.

The second plot shows AUC for the first one. The final cumulative reward is 14321.2 .

### Plotting scripts
`wavy_first.py`
```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('wavy_first.csv', header=None, names=['reward'])

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['reward'], lw=lw, color='orange', alpha=0.7, label='reward')

    plt.xlabel("Episode")
    plt.ylabel("Avg. reward")

    plt.xlim(1, 100)
    plt.ylim(0, 200)

    plt.title("Averaged 10x runs, 200 steps per episode\n[γ=0.7, T=10000, s=4.0, C=3200, M=100k]\nActions: HOLD, BUY100, SELL100")
#    plt.legend(title='reward', loc='lower right')

    plt.show()
    return 0


if __name__ == '__main__':
    plac.call(main)
```
`wavy_first_AUC.py`
```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('wavy_first.csv', header=None, names=['reward'])

    df = df.cumsum(axis=0)
    print(df.max(axis=0))

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['reward'], lw=lw, color='orange', alpha=0.7, label='reward')

    plt.xlabel("Episode")
    plt.ylabel("Avg. cumulative reward")

    plt.xlim(1, 100)
    plt.ylim(0, 15000)

    plt.title("AUC: Averaged 10x runs, 200 steps per episode\n[γ=0.7, T=10000, s=4.0, C=3200, M=100k]\nActions: HOLD, BUY100, SELL100")
#    plt.legend(title='reward', loc='lower right')

    plt.show()
    return 0


if __name__ == '__main__':
    plac.call(main)
```

### Q Function

The next plot shows statistics of Q function values that were passed to train the model.

Each point was collected for a single batch (64 samples) and consists of minimum, median, and maximum values.

There are number of episodes (100) * number of steps (200) points for each run. The values plotted are averages from those 10 runs.

![Q function](https://user-images.githubusercontent.com/3889167/103569913-71868880-4ec8-11eb-9f2c-edd40719efe0.png)

The plot shows that the values are stable during the run.

Tsetlini regressor version was the one that predicts positive response values, starting with 0, hence, the initial Q function values begin with -35 (-50 * gamma).

**Plotting script**
`wavy_first_Q.py`
```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('wavy_first_Q.csv', header=None, names=['Qmin', 'Qmedian', 'Qmax'])

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['Qmin'], lw=lw, color='orange', alpha=0.7, label='min(Q)')
    plt.plot(df.index + 1, df['Qmedian'], lw=lw, color='red', alpha=0.7, label='median(Q)')
    plt.plot(df.index + 1, df['Qmax'], lw=lw, color='brown', alpha=0.7, label='max(Q)')

    plt.xlabel("Episode")
    plt.ylabel("Q function stats")

    plt.xlim(1, len(df))
    plt.ylim(-50 * 0.7, +10)

    plt.title("Averaged 10x runs, Q function stats\n[γ=0.7, T=10000, s=4.0, C=3200, M=100k]\nActions: HOLD, BUY100, SELL100")
    plt.legend(title='Q function', loc='lower right')

    plt.show()
    return 0


if __name__ == '__main__':
    plac.call(main)
```

### Long experiment

The short experiment had only 100 episodes for each run. For comparison, cartpole experiments had 1000 episodes. The long experiment was conducted to assess whether stability of the model will be maintained for 1000 episodes.

![Plot](https://user-images.githubusercontent.com/3889167/103569920-751a0f80-4ec8-11eb-8502-334de7adf561.png)

Plot above confirms the hypothesis. Reward values are stable over time.

**Plotting script**
`wavy_first_long.py`
```python
#!/usr/bin/python3
# -*- coding: utf-8 -*-

import plac
import numpy as np
import pandas as pd


def main():
    df = pd.read_csv('wavy_first_long.csv', header=None, names=['reward'])

    import matplotlib.pyplot as plt

    plt.figure()

    lw = 2

    plt.plot(df.index + 1, df['reward'], lw=lw, color='orange', alpha=0.7, label='reward')

    plt.xlabel("Episode")
    plt.ylabel("Avg. reward")

    plt.xlim(1, len(df))
    plt.ylim(0, 200)

    plt.title("Single run, 200 steps per episode\n[γ=0.7, T=10000, s=4.0, C=3200, M=100k]\nActions: HOLD, BUY100, SELL100")
#    plt.legend(title='reward', loc='lower right')

    plt.show()
    return 0


if __name__ == '__main__':
    plac.call(main)
```

### Data
Location: `/experiments/2021-01-04_wavy_first`

Logs were created by running `vrun1.sh` and `vrun2.sh` scripts. Logs were transformed into CSV files by executing `gen_csv.sh`.

### Commit

`87ec0ce05a1bbe89750eefea169734d2e8ca68c6`
