<details>
<summary><b>Parametry eksperymentu:</b></summary>

```
Episodes: 100
max_episode_steps: 200
Memory capacity: 100000
GAMMA: 0.70000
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
Scaler({[-0.500000, 0.500000], [0, 100000]})
TsetliniClassifierBitwise({
        "threshold": 100000,
        "s": 8.000000,
        "number_of_regressor_clauses": 3200,
        "number_of_states": 127,
        "boost_true_positive_feedback": 1,
        "random_state": 1,
        "n_jobs": 6,
        "clause_output_tile_size": 16,
        "weighted": true,
        "box_muller": false,
        "loss_fn": "MSE",
        "loss_fn_C1": 0.000000,
        "max_weight": 2147483647,
        "verbose": false
    })
Gym: <TimeLimit<WavyMarketEnv, gen_fn=07_klines (../../experiments/klines/Binance_BTCUSDT_1m_1597190400000-1598227200000.json) window_size=30 Actions=[<Actions.HOLD: 0>, <Actions.BUY100: 1>, <Actions.SELL100: 2>] Fees=0/0>>
```
</details>

Celem eksperymentu było sprawdzenie wpływu _specificity_ na stabilność samouczenia. Eksperyment wykonano przy trzech wartościach Threshold={10k, 32k, 100k} i roboczym zakresie Q=[-0.5, 0.5] lub Q=[-5, 5].

![Box Plot](https://user-images.githubusercontent.com/3889167/104815369-5b57c100-5814-11eb-86da-0045839c5255.png)

Wnioski:
 * użycie większego roboczego zakresu wartości funkcji Q nie poprawia samouczenia ani dla T=10k ani T=100k,
 * w każdym eksperymencie obserwowano duży rozrzut skumulowanej nagrody,
 * najlepiej wypadł eksperyment z T=10k, Q=[-0.5, +0.5], s=8.0,
 * dla zakresu Q=[-0.5, +0.5] dla każdego T wydaje się, że s=8 wypadło lepiej od innych wartości _specificity_,

**Pomysły na przyszłość:**
 * przeprowadzić eksperyment z włączonym próbkowaniem Box-Muller, ale dla wysokiego _specificity_. 16 stycznia powinien wystartować eksperyment z s=50,
 * skoro ani T=32k, ani T=100k nie przyniosło poprawy względem T=10k, to może spróbować z mniejszym Threshold?

### Dane
Lokalizacja: `/experiments/2021-01-14_klines_1m_specificity`

Użyte skrypty są wersjonowane w katalogu powyżej.
