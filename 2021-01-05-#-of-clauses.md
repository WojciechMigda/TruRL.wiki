<details>
<summary><b>Experiment parameters:</b></summary>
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

Three values of C were evaluated: 3200 (from yesterday's experiment), 1600, and 800.

All other parameters were the same as in yesterday's experiment (baseline).

There were 10 separate runs, each consisted of 100 episodes and each episode ran for 200 steps.

![Plot](https://user-images.githubusercontent.com/3889167/104102996-0100b280-52a0-11eb-9a77-cab247723dd3.png)
![AUC Plot](https://user-images.githubusercontent.com/3889167/104102997-02ca7600-52a0-11eb-9f7e-803066a46e71.png)

There seems to be a slight trend of performance improving with greater number of clauses. It will be interesting put this to test in experiments using more demanding generating functions.

### Q function

Q function statistics are stable across different C values. Nothing unusal is happening.

![Q stats Plot](https://user-images.githubusercontent.com/3889167/103709109-2648a480-4fb2-11eb-8812-9bb360c91044.png)

### Data
Location: `/experiments/2021-01-05_wavy_C`

Scripts are versioned in the folder above.
