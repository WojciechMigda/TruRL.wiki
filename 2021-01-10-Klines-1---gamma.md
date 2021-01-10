<details>
<summary><b>Parametry eksperymentu:</b></summary>

```
Episodes: 100
max_episode_steps: 200
Memory capacity: 100000
GAMMA: <#####>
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
Scaler({[-5.000000, 5.000000], [0, 10000]})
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
Gym: <TimeLimit<WavyMarketEnv, gen_fn=07_klines Actions=[<Actions.HOLD: 0>, <Actions.BUY100: 1>, <Actions.SELL100: 2>]>>
```
</details>

Wartości _gamma_ wzięte pod uwagę: 0.7, 0.8, 0.9.

Wykonano 10 powtórzeń, po 100 epizodów, każdy epizod po 200 kroków.

![Plot](https://user-images.githubusercontent.com/3889167/104136316-9893fd00-5395-11eb-83d3-2b5f3d26ab48.png)
![AUC Plot](https://user-images.githubusercontent.com/3889167/104136318-99c52a00-5395-11eb-9f93-46979d0f41d1.png)

Wykres AUC sugeruje, że gamma równa 0.9 dała o połowę lepszą kumulowaną nagrodę względem wartości 0.7 i 0.8.

Z drugiej strony, wariancja przebiegów jest spora i obserwowane wysforowanie się przebiegu dla 0.9 może być tylko efektem przypadku.
Wypadałoby zweryfikować te obserwacje powtarzając eksperyment dla większej liczby epizodów.

Do sprawdzenia: 0.95, 0.99 .

### Dane
Lokalizacja: `/experiments/2021-01-10_klines_1m`

Uzyte skrypty są wersjonowane w katalogu powyżej.
