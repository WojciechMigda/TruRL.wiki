<details>
<summary><b>Experiment parameters:</b></summary>

```
Episodes: 100
max_episode_steps: 200
Memory capacity: 100000
GAMMA: 0.70000
Wavy function: 02_two_sines
[2021-01-05 23:12:44.376] [DEBUG] Initializing feed with function 02_two_sines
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
Gym: <TimeLimit<WavyMarketEnv, Actions=[<Actions.HOLD: 0>, <Actions.BUY100: 1>, <Actions.SELL100: 2>]>>
```
</details>

Four values of C were evaluated: 6400, 3200 (from gamma experiment), 1600, and 800.

All other parameters were the same as in the baseline experiment.

There were 10 separate runs, each consisted of 100 episodes and each episode ran for 200 steps.

![Plot](https://user-images.githubusercontent.com/3889167/104103187-14f8e400-52a1-11eb-9162-e64173e18591.png)
![AUC Plot](https://user-images.githubusercontent.com/3889167/104103189-16c2a780-52a1-11eb-8bdd-40e91de0b716.png)

There is a noticeable trend in performance vs. number of clauses (C=6400 wins). Obviously, two sine function has much longer cycle, hence, there are more patterns exposed to the model compared to simple sine function.

It will be interesting to observe the numbers with noisy functions.

### Q function

Q function statistics are stable across different C values. Nothing unusal is happening.
There is, although, different 'bend' to the median Q value in the C=6400 case.

![Q stats Plot](https://user-images.githubusercontent.com/3889167/103780969-0064e380-5036-11eb-8534-702502a23844.png)

### Data
Location: `/experiments/2021-01-06_wavy_C`

Scripts are versioned in the folder above.
