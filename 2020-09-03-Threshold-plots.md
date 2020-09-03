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

