## NIFTY50 daily read: 2026-12-08

Close **25,698.90** (2026-12-04). Model P(up over next 5 sessions) = **0.502**: NO EDGE - coin flip, stay out or size tiny.

![price](./NIFTY50_price.png)

## How much to trust it

Walk-forward out-of-sample: accuracy 0.519, balanced 0.493, AUC 0.501, always-up baseline 0.569 over 3688 predictions. **No proven edge** (AUC ~0.5): treat the probability as noise. Close is above the 200-day SMA.

| strategy | CAGR | max DD | Sharpe | switches |
|---|---|---|---|---|
| ml | -1.4% | -46.0% | -0.04 | 574 |
| sma200 | +4.3% | -28.6% | 0.44 | 123 |
| combo | -3.4% | -51.2% | -0.35 | 486 |
| buy_and_hold | +11.6% | -38.4% | 0.78 | 1 |

Costs 20.0 bps per switch; ml enters above 0.55, exits below 0.50.

![equity](./NIFTY50_equity.png)

![importance](./NIFTY50_importance.png)

## NIFTY 50 swing scan: strongest

| symbol     |   close |   score |   rsi14 |   ret_1m |   rel_3m |   from_20d_high |   atr_pct |
|:-----------|--------:|--------:|--------:|---------:|---------:|----------------:|----------:|
| DRREDDY    | 1383.6  |     4.5 |      57 |      1.1 |     11.3 |            -1.8 |       2   |
| TRENT      | 3354.3  |     4.1 |      63 |     10.5 |     10.7 |            -3.2 |       2.7 |
| ADANIPORTS | 1917    |     4.1 |      57 |      2.7 |      9.5 |            -3.1 |       2.3 |
| KOTAKBANK  |  529.95 |     4   |      73 |     14.1 |     17.9 |            -1.3 |       2.2 |
| CIPLA      | 1470    |     3.9 |      66 |      5.2 |     -3.5 |            -0.7 |       2   |
| HCLTECH    | 1438.8  |     3.9 |      58 |     -0   |      0.6 |            -2.1 |       3   |
| TECHM      |  913.9  |     3.7 |      56 |      2.2 |      5.7 |            -4   |       3   |
| ICICIBANK  | 1663    |     3.4 |      65 |     16.7 |      8.8 |            -1.3 |       2.3 |
| EICHERMOT  | 8100    |     3.4 |      61 |      8.9 |     -5.2 |            -3.1 |       2.4 |
| AXISBANK   | 1443    |     3.4 |      67 |     17.1 |      7.9 |            -1.3 |       2.5 |

## NIFTY 50 swing scan: weakest

| symbol    |   close |   score |   rsi14 |   ret_1m |   rel_3m |
|:----------|--------:|--------:|--------:|---------:|---------:|
| GRASIM    |  3026   |     0.8 |      45 |     -2.1 |    -15.3 |
| TITAN     |  4575   |     0.8 |      43 |      0.3 |    -16.2 |
| JIOFIN    |   216.5 |     0.3 |      43 |      1   |    -15   |
| TMPV      |   259   |     0.3 |      42 |     -6.4 |    -23.3 |
| TATASTEEL |   161.9 |     0   |      36 |     -8.3 |    -18.9 |

## Disclaimer

Educational tool. Out-of-sample accuracy on daily direction is typically 52-56%. A probability is a lean, not a forecast. Risk only what the position-size rule allows.
