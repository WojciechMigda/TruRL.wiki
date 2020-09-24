## # of clauses plot for `max_episode_steps=200`

Number of clauses dependency with disabled boost_tpf parameter.

Run parameters:
```
Episodes: 1000
max_episode_steps: 200
Memory capacity: 100000
NEPOCHS(20)
KBinsDiscretizer({
    {34, -4.800000, 4.800000},
    {34, -2.600000, 2.600000},
    {34, -0.418000, 0.418000},
    {34, -3.000000, 3.000000},})
Scaler({[0.000000, 200.000000], [0, 32000]})
TsetliniClassifierBitwise({
        "threshold": 32000,
        "s": 4.000000,
        "number_of_regressor_clauses": <#####>,
        "number_of_states": 127,
        "boost_true_positive_feedback": 0,
        "random_state": 1,
        "n_jobs": 6,
        "clause_output_tile_size": 16,
        "weighted": true,
        "loss_fn": "MSE",
        "loss_fn_C1": 0.000000,
        "max_weight": 2147483647,
        "verbose": false
    })
```
Seven number of clauses values were examined: 200, 400, 800, 1600, 2400, 3200, and 6400.

![Plot](https://user-images.githubusercontent.com/3889167/94200858-6c727000-febb-11ea-9bc2-70012b6f7760.png)
![AUC Plot](https://user-images.githubusercontent.com/3889167/94200866-6f6d6080-febb-11ea-90a3-ba18efa4c105.png)

Comparison plots with boost_tpf disabled/enabled and C=3200.

![Plot](https://user-images.githubusercontent.com/3889167/94200875-709e8d80-febb-11ea-9f1f-171a983cb802.png)
![AUC Plot](https://user-images.githubusercontent.com/3889167/94200883-72685100-febb-11ea-9104-23ce7542f035.png)

Conclusions:
* disabling _boost true positive feedback_ has adverse effect on learning capabilities of the model for the cartpole problem.

### Data
Location: `/experiments/2020-09-24_step200_C_noboost`

Logs were created by running `/experiments/run.sh` script (invocation parameters hardcoded inside). Logs were transformed into CSV file with averaged runs by executing `/experiments/run_csv.py`:
```
../run_csv.py steps_200_T_noboost.csv run_test7.log run_test6.log run_test1.log run_test2.log run_test3.log run_test4.log run_test5.log
../run_csv.py steps_200_boost_noboost.csv run_test4.log run_test8.log
```

### Commit
b0a41186e331275c63d00c9dda43d2f1f1f69cf3