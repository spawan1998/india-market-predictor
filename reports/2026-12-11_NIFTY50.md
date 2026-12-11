## NIFTY50 daily read: 2026-12-11

Close **25,624.20** (2026-12-11). Model P(up over next 5 sessions) = **0.400**: BEARISH lean (strong for this model).

![price](./NIFTY50_price.png)

## How much to trust it

Walk-forward out-of-sample: accuracy 0.519, balanced 0.493, AUC 0.501, always-up baseline 0.569 over 3693 predictions. **No proven edge** (AUC ~0.5): treat the probability as noise. Close is above the 200-day SMA.

| strategy | CAGR | max DD | Sharpe | switches |
|---|---|---|---|---|
| ml | -1.5% | -46.0% | -0.04 | 576 |
| sma200 | +4.2% | -28.6% | 0.44 | 123 |
| combo | -3.4% | -51.2% | -0.35 | 488 |
| buy_and_hold | +11.6% | -38.4% | 0.78 | 1 |

Costs 20.0 bps per switch; ml enters above 0.55, exits below 0.50.

![equity](./NIFTY50_equity.png)

![importance](./NIFTY50_importance.png)

## NIFTY 50 swing scan: strongest

| symbol     |   close |   score |   rsi14 |   ret_1m |   rel_3m |   from_20d_high |   atr_pct |
|:-----------|--------:|--------:|--------:|---------:|---------:|----------------:|----------:|
| ETERNAL    |  401.85 |     4.6 |      69 |     11.3 |     16.5 |            -2   |       2.6 |
| DRREDDY    | 1409.2  |     4.4 |      57 |      2.3 |     14   |            -3   |       2   |
| TECHM      |  943.6  |     4.3 |      59 |      4.6 |     13.2 |            -3   |       3.1 |
| HCLTECH    | 1538.5  |     4.1 |      62 |     10.3 |     13.1 |            -4.1 |       3.1 |
| TCS        | 2637.7  |     3.9 |      60 |      6.7 |      9.2 |            -3.8 |       2.9 |
| HINDUNILVR | 2216.4  |     3.5 |      68 |     12.4 |      5.7 |            -2.4 |       2.2 |
| HDFCBANK   |  853.55 |     3.3 |      61 |      5.8 |     13   |            -2.8 |       2   |
| INDIGO     | 5707    |     3.3 |      63 |      0.7 |      5.7 |            -1   |       2.2 |
| ICICIBANK  | 1648.4  |     3.3 |      60 |      4.9 |      9.4 |            -2.2 |       2   |
| WIPRO      |  195.7  |     3.1 |      53 |     -1.2 |      5.7 |            -4.6 |       2.7 |

## NIFTY 50 swing scan: weakest

| symbol    |   close |   score |   rsi14 |   ret_1m |   rel_3m |
|:----------|--------:|--------:|--------:|---------:|---------:|
| HINDALCO  |  897.45 |     0.3 |      43 |     -6.5 |    -19.2 |
| TMPV      |  257.5  |     0.3 |      41 |    -14   |    -24.4 |
| ADANIENT  | 2472.4  |     0   |      29 |     -8.9 |    -24.7 |
| JIOFIN    |  211.2  |     0   |      38 |     -8.4 |    -17.8 |
| TATASTEEL |  160.47 |     0   |      37 |    -15.2 |    -21.3 |

## Disclaimer

Educational tool. Out-of-sample accuracy on daily direction is typically 52-56%. A probability is a lean, not a forecast. Risk only what the position-size rule allows.
