Basic cartpole agent from https://jaromiru.com/2016/10/03/lets-make-a-dqn-implementation/

~~[[2020-09-02 Threshold plots]]~~ integer overflow bug for Threshold

### `max_episode_steps=200`

[[2020-09-03 Threshold plots]]

[[2020-09-03 Specificity plots]]

[[2020-09-04 # of clauses plots]]

[[2020-09-04 Specificity plots]] follow-up to [[2020-09-03 Specificity plots]], with s={8.0, 12.0, 16.0}

[[2020-09-04 Threshold plots]] follow-up to [[2020-09-03 Threshold plots]], with s=8.0 and T=32000

[[2020-09-05 # of clauses plots]] follow-up to [[2020-09-04 # of clauses plots]], with T=32000, # of clauses={800, 1600, 2400, 3200}

[[2020-09-06 Specificity plots]] follow-up for T=32000, with s={2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0}

[[2020-09-07 Encoding plots]] T=32000, s=4.0, C=3200

[[2020-09-07 Threshold offset plots]] T=32000, s=4.0, C=3200, with Toff={0, 400, 800, 1600}

[[2020-09-08 max_weight plots]] T=32000, s=4.0, C=3200

[[2020-09-10 Samples memory size plots]] T=32000, s=4.0, C=3200

[[2020-09-24 # of clauses plots without boost_tpf]] T=32000, s=4.0, M=100000

[[2020-09-27 Number of EPOCHS]] T=32000, s=4.0

[[2021-01-03 Summary]] Summary of work so far

[[2021-01-04 RL:Gamma]] T=32000, s=4.0

### `max_episode_steps=500`

#### Memory size=10000
[[2020-09-09 Threshold offset plots]] T=32000, s=4.0, C=3200, with Toff={**0**, 400, 800, 1600}. Best AUC: Toff=0: 95458.7

[[2020-09-09 Threshold offset plots T=64k]] T=64000, s=4.0, C=3200, with Toff={0, 400, 800, **1600**}. Best AUC: Toff=1600: 228098.2

[[2020-09-10 Threshold offset plots T=80k]] T=80000, s=4.0, C=3200, with Toff={0, 1600, **3200**}. Best AUC: Toff=3200: 289102.1

[[2020-09-14 # of clauses plots]] T=80000, C={3200, 6400, 8000}. Best AUC: C=6400: 101629.1

***
### Loss functions

[[2020-09-11 MAE loss function for max_episode_steps=200]]

[[2020-09-11 berHu loss function for max_episode_steps=200]]

[[2020-09-11 MAE loss function for max_episode_steps=500]]. Best AUC: M=25000/max_weight=100: 278038.6

[[2020-09-11 berHu loss function for max_episode_steps=500]]. Best AUC: C=5E-4: 331303.7

[[2020-09-30 L1+L2 loss function for max_episode_steps=500]]. Best AUC: C1=0.1: 358010.2

***

### TODO:
* other loss functions
* effect of training EPOCHs
* effect of LAMBDA (rate of EPSILON decay)
* effect of max_weight on MAE and L1+2 loss functions
* uncouple max reward from regression upper bound
* non-linear regression target mapping
* 