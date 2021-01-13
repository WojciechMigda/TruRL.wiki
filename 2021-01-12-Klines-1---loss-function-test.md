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
        "loss_fn": "L1+2",
        "loss_fn_C1": 0.100000,
        "max_weight": 2147483647,
        "verbose": false
    })
Gym: <TimeLimit<WavyMarketEnv, gen_fn=07_klines Actions=[<Actions.HOLD: 0>, <Actions.BUY100: 1>, <Actions.SELL100: 2>]>>
```
</details>

Celem tego eksperymentu było uzyskanie wglądu na ile zmiana loss function może poprawić stabilność samouczenia.

Wyjściowy eksperyment to log #2 z [[2021-01-10 Klines initiative 1]].
W jego przypadku dla każdego z 10 uruchomień uzyskano poniższe wartości skumulowanej nagrody:

```
[-3.494904 -3.103412  9.198191  8.286059 10.979849 -3.818248 10.219593  5.246016  6.020353  0.550576]
max = 10.979849
mean = 4.0084073
```

Eksperyment wykonany w ramach tego zadania używał loss function `L1+2 (C1=0.1)`.
Uzyskane w nim wartości skumulowanej nagrody to:

```
[-0.046441  9.103477 12.179603 12.023683  6.59136   4.667242  2.395696  3.612194 -3.882783  0.029964]
max = 12.179603
mean = 4.6673995
```

Jak widać, niestety mimo że można mówić o pewnej poprawie, to cały czas mamy do czynienia z dużym rozrzutem.

![Box Plot](https://user-images.githubusercontent.com/3889167/104513967-c5901c00-55f0-11eb-996e-6a55c8689a30.png)

### Dane
Lokalizacja: `/experiments/2021-01-12_klines_loss_fn`

Uzyte skrypty są wersjonowane w katalogu powyżej.
