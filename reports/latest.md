## NIFTY50 daily read: 2026-12-12

Close **25,921.80** (2026-12-11). Model P(up over next 5 sessions) = **0.443**: mild bearish lean.

![price](./NIFTY50_price.png)

## How much to trust it

Walk-forward out-of-sample: accuracy 0.519, balanced 0.492, AUC 0.501, always-up baseline 0.569 over 3693 predictions. **No proven edge** (AUC ~0.5): treat the probability as noise. Close is above the 200-day SMA.

| strategy | CAGR | max DD | Sharpe | switches |
|---|---|---|---|---|
| ml | -1.5% | -46.0% | -0.04 | 576 |
| sma200 | +4.3% | -28.6% | 0.44 | 123 |
| combo | -3.4% | -51.2% | -0.35 | 488 |
| buy_and_hold | +11.6% | -38.4% | 0.78 | 1 |

Costs 20.0 bps per switch; ml enters above 0.55, exits below 0.50.

![equity](./NIFTY50_equity.png)

![importance](./NIFTY50_importance.png)

## NIFTY 50 swing scan: strongest

| symbol     |   close |   score |   rsi14 |   ret_1m |   rel_3m |   from_20d_high |   atr_pct |
|:-----------|--------:|--------:|--------:|---------:|---------:|----------------:|----------:|
| DRREDDY    | 1417    |     4.5 |      59 |      2.3 |     14.2 |            -2.4 |       2.1 |
| TECHM      |  947.8  |     4.4 |      60 |      5   |     12.5 |            -2.6 |       3   |
| HCLTECH    | 1556.5  |     4.3 |      65 |     10.6 |     12.7 |            -3   |       3.1 |
| TCS        | 2670.1  |     4.1 |      63 |      7.9 |      8.6 |            -2.7 |       3   |
| ETERNAL    |  406.65 |     4.1 |      73 |     11.9 |     17.1 |            -0.8 |       2.6 |
| WIPRO      |  200.03 |     3.6 |      59 |      0.5 |      6.1 |            -2.5 |       2.7 |
| HINDUNILVR | 2220    |     3.5 |      69 |     12.6 |      4.7 |            -2.3 |       2.2 |
| INFY       | 1228    |     3.5 |      62 |      6.4 |      5.8 |            -2.7 |       3   |
| ICICIBANK  | 1660    |     3.3 |      63 |      4.5 |      6.6 |            -1.5 |       2.1 |
| TITAN      | 4813.7  |     3.1 |      57 |     -3.8 |    -13.3 |            -4.3 |       2.6 |

## NIFTY 50 swing scan: weakest

| symbol     |   close |   score |   rsi14 |   ret_1m |   rel_3m |
|:-----------|--------:|--------:|--------:|---------:|---------:|
| SHRIRAMFIN |  900    |     0.3 |      41 |     -6.7 |    -22.2 |
| TMCV       |  416.6  |     0.3 |      45 |     -4.6 |    -19   |
| TMPV       |  258    |     0.3 |      42 |    -12.5 |    -25.6 |
| JIOFIN     |  212.65 |     0   |      39 |     -7.5 |    -19   |
| TATASTEEL  |  162.16 |     0   |      39 |    -12.3 |    -22.3 |

## Disclaimer

Educational tool. Out-of-sample accuracy on daily direction is typically 52-56%. A probability is a lean, not a forecast. Risk only what the position-size rule allows.
