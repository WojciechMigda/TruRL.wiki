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
<#####>...
    {10, 0.000000, 100.000000},
    {10, 0.000000, 100.000000},
    {10, 0.000000, 200.000000},})
Scaler({[-5.000000, 5.000000], [0, 10000]})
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
Gym: <TimeLimit<WavyMarketEnv, gen_fn=07_klines Actions=[<Actions.HOLD: 0>, <Actions.BUY100: 1>, <Actions.SELL100: 2>]>>
```
</details>

Eksperyment wykonano jako realizacja jednej z konkluzji w eksperymentu dzień wcześniej [[2021-01-10 Klines 1 - window]].

Wykonano 10 powtórzeń, po 100 epizodów, każdy epizod po 200 kroków.

![AUC Plot](https://user-images.githubusercontent.com/3889167/104242531-95fdda00-545f-11eb-8333-4847cc09966a.png)

Zaobserwowane zachowanie przebiegu nowego eksperymentu jest niepokojące.

Pierwszy pomysł, to że każde z indywidualnych wykonań różni się od siebie na tyle, że o ile sumarycznie zwykle dają one rosnącą krzywą, która daje zafałszowany obraz jak te eksperymenty w rzeczywistości przebiegają, ale w niektórych przypadkach, jak akurat ten, uruchomień które nie zaowocowały skutecznym samouczeniem jest więcej niż tych zakończonych sukcesem. Może to być spowodowane niestabilnym uczeniem, np. na skutek nieoptymalnych parametrów samego regresora.

Hipoteza ta zdaje się znaleźć potwierdzenie gdy przedstawi się parametry poszczególnych uruchomień.

Przy zmodyfikowanych skrypcie `run_csv.py` otrzymujemy np.:

```
Cumulative rewards for each run
[-3.494904 -3.103412  9.198191  8.286059 10.979849 -3.818248 10.219593
  5.246016  6.020353  0.550576]
Cumulative rewards maxima for each run
10.979849
Cumulative rewards for each run
[-1.120206 16.0518   -4.191248  2.324136  5.04001   6.940921 12.423509
 -0.480449 -6.184236  3.165272]
Cumulative rewards maxima for each run
16.0518
Cumulative rewards for each run
[-1.452000e-03  5.994990e+00  3.465350e-01  1.191969e+00  2.445425e+00
  7.141003e+00  1.497570e+00 -3.636520e-01 -5.319170e+00 -3.152567e+00]
Cumulative rewards maxima for each run
7.141003
```

Widać tu sumaryczną nagrodę dla każdego z uruchomień w ramach każdego z trzech eksperymentów. Różnią się one w każdym przypadku dramatycznie.

Drugi pomysł, to że samo karmienie algorytmu podciągami przebiegu czasowego nie jest na tyle losowe aby samouczenie przebiegało stabilnie. W efekcie czasami ono 'zaskakuje' wcześniej, a czasami później.

Wydaje się, że pierwszy pomysł jest bardziej prawdopodobny. W najbliższym czasie należy sprawdzić zachowanie przebiegu samouczenia dla innych parametrów regresora. Wybór loss function wydaje się być najlepszym kandydatem na początek. Oczekiwanie jest takie, że zaobserwuję większą zgodność przebiegów poszczególnych uruchomień w ramach pojedynczego eksperymentu.

### Dane
Lokalizacja: `/experiments/2021-01-11_klines_1m_window`

Uzyte skrypty są wersjonowane w katalogu powyżej.
