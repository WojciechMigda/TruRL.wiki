<details>
<summary><b>Parametry eksperymentu:</b></summary>

```
Episodes: 100
max_episode_steps: 200
Memory capacity: 100000
GAMMA: 0.70000
LAMBDA: 0.00000
BATCH SIZE: 2
Agent's seed: 10
NEPOCHS(1)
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
Scaler({[-0.500000, 0.500000], [0, 100]})
TsetliniClassifierBitwise({
        "threshold": 100,
        "s": 80.000000,
        "number_of_regressor_clauses": 8,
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

Eksperyment przeprowadzono, żeby sprawdzić jakie wyniki samouczenia osiąga Agent podejmujący losowe akcje.

![Box Plot](https://user-images.githubusercontent.com/3889167/104825075-d8f0f080-5857-11eb-947b-80089ddadb75.png)

Obserwacje:
 * zagadka dużej wariancji została rozwiązana. W przypadku 100 epizodów po 200 kroków widać dużą wariancję widoczną we wcześniejszych eksperymentach. Co jest interesujące, to samo widać dla pojedynczego epizodu o długości całego przebiegu czasowego.
 * losowy Agent osiąga całkiem przyzwoite wyniki, co widać szczególnie po maksymalnych indywidualnych osiągach. Warto to mieć na uwadze próbując oceniać wyniki Agenta, który próbuje się uczyć.

Wnioski:
 * wygląda na to, że aby oceniać wyniki Agenta należy:
   * brać pod uwagę średnią,
   * użyć modelu na walidacyjnym przebiegu czasowym,

### Dane
Lokalizacja: `/experiments/2021-01-16_klines_1m_random_walk`

Użyte skrypty są wersjonowane w katalogu powyżej.
