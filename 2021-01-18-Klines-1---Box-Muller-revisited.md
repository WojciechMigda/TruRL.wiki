<details>
<summary><b>Parametry eksperymentu:</b></summary>

```
Episodes: 100
max_episode_steps: 200
Memory capacity: 100000
GAMMA: 0.70000
LAMBDA: 0.00100
BATCH SIZE: 64
Agent's seed: 0
NEPOCHS(20)
KBinsDiscretizer({
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {34, -0.020000, 0.020000},
    {10, 0.000000, 100.000000},
    {10, 0.000000, 100.000000},
    {10, 0.000000, 200.000000},})
Scaler({[-0.500000, 0.500000], [0, 10000]})
TsetliniClassifierBitwise({
        "threshold": 10000,
        "s": 25.000000,
        "number_of_regressor_clauses": 3200,
        "number_of_states": 127,
        "boost_true_positive_feedback": 1,
        "random_state": 1,
        "n_jobs": 6,
        "clause_output_tile_size": 16,
        "weighted": true,
        "box_muller": true,
        "loss_fn": "MSE",
        "loss_fn_C1": 0.000000,
        "max_weight": 2147483647,
        "verbose": false
    })
Gym: <TimeLimit<WavyMarketEnv, gen_fn=07_klines (../../experiments/klines/Binance_BTCUSDT_1m_1597190400000-1598227200000.json) window_size=30 Actions=[<Actions.HOLD: 0>, <Actions.BUY100: 1>, <Actions.SELL100: 2>] Fees=0/0>>
```
</details>


Celem eksperymentu było sprawdzenie wyników samouczenia dla próbkowania Box-Muller przy wysokich wartościach _specificity_.

![Box Plot](https://user-images.githubusercontent.com/3889167/104963740-7c1e4300-59db-11eb-9f65-678f0f5ffb12.png)

Zaskoczenia nie było i nie doszło do rewolucyjnych obserwacji.

Oba eksperymenty z probkowaniem Box-Muller dały słabsze wyniki od baseline. Ten dla s=25.0 trwał 4h20m.

### Dane
Lokalizacja: `/experiments/2021-01-18_klines_1m_box_muller`

Użyte skrypty są wersjonowane w katalogu powyżej.
