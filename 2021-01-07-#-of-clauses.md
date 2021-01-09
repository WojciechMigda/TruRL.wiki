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
Gym: <TimeLimit<WavyMarketEnv, gen_fn=06_noisier_two_sines Actions=[<Actions.HOLD: 0>, <Actions.BUY100: 1>, <Actions.SELL100: 2>]>>
```
</details>

Four values of C were evaluated: 6400, 3200 (from gamma experiment), 1600, and 800.

All other parameters were the same as in the baseline experiment.

There were 10 separate runs, each consisted of 100 episodes and each episode ran for 200 steps.

![Plot](https://user-images.githubusercontent.com/3889167/104103407-373f3180-52a2-11eb-8316-b8074caf0930.png)
![AUC Plot](https://user-images.githubusercontent.com/3889167/104103409-3908f500-52a2-11eb-97a7-fc0e6900b99f.png)

There is a noticeable trend in performance vs. number of clauses, even more pronounced than in the earlier noisy function experiment [[ [1]|2021-01-06 # of clauses noisy sine]]. Largest evaluated C=6400 is the winner.

### Q function

![Q stats Plot](https://user-images.githubusercontent.com/3889167/103924666-a720b100-5116-11eb-8f4a-1d884ca56e55.png)

### Data
Location: `/experiments/2021-01-07_wavy_C_noisy`

Scripts are versioned in the folder above.
