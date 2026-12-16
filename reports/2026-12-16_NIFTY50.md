## NIFTY50 daily read: 2026-12-16

Close **25,900.60** (2026-12-15). Model P(up over next 5 sessions) = **0.562**: mild bullish lean.

![price](./NIFTY50_price.png)

## How much to trust it

Walk-forward out-of-sample: accuracy 0.519, balanced 0.493, AUC 0.501, always-up baseline 0.569 over 3695 predictions. **No proven edge** (AUC ~0.5): treat the probability as noise. Close is above the 200-day SMA.

| strategy | CAGR | max DD | Sharpe | switches |
|---|---|---|---|---|
| ml | -1.5% | -46.0% | -0.04 | 577 |
| sma200 | +4.3% | -28.6% | 0.44 | 123 |
| combo | -3.4% | -51.2% | -0.35 | 489 |
| buy_and_hold | +11.6% | -38.4% | 0.78 | 1 |

Costs 20.0 bps per switch; ml enters above 0.55, exits below 0.50.

![equity](./NIFTY50_equity.png)

![importance](./NIFTY50_importance.png)

## NIFTY 50 swing scan: strongest

| symbol    |   close |   score |   rsi14 |   ret_1m |   rel_3m |   from_20d_high |   atr_pct |
|:----------|--------:|--------:|--------:|---------:|---------:|----------------:|----------:|
| TECHM     |  958.35 |     4.6 |      61 |      8.7 |     16.3 |            -2.1 |       2.9 |
| ETERNAL   |  408.6  |     4.1 |      73 |     12.4 |     16.5 |            -1   |       2.5 |
| LT        | 4261    |     4.1 |      66 |      2.8 |     -2.6 |            -0.2 |       1.7 |
| DRREDDY   | 1383.4  |     3.8 |      51 |      0.2 |     10.7 |            -4.7 |       2.2 |
| HDFCLIFE  |  609.3  |     3.8 |      63 |      2.9 |      5.5 |            -1.2 |       2.6 |
| HDFCBANK  |  874.2  |     3.7 |      67 |      8.7 |     15.7 |            -1.4 |       2   |
| ICICIBANK | 1667.5  |     3.5 |      63 |      5.3 |     10.1 |            -1   |       2   |
| INDIGO    | 5793    |     3.5 |      64 |      3.7 |      6.8 |            -0.5 |       2.2 |
| SUNPHARMA | 2042.6  |     3.5 |      71 |      8.6 |     -0.6 |            -0.3 |       2.2 |
| AXISBANK  | 1462.3  |     3.3 |      66 |      9.9 |      7   |            -1.3 |       2.3 |

## NIFTY 50 swing scan: weakest

| symbol     |   close |   score |   rsi14 |   ret_1m |   rel_3m |
|:-----------|--------:|--------:|--------:|---------:|---------:|
| TMCV       |  410.3  |     0.3 |      43 |     -5.4 |    -16.9 |
| SHRIRAMFIN |  897    |     0.3 |      41 |     -7.5 |    -23.2 |
| JIOFIN     |  212.45 |     0   |      39 |     -6.6 |    -18.1 |
| RELIANCE   | 1271    |     0   |      37 |     -5.1 |    -10.6 |
| TATASTEEL  |  160    |     0   |      36 |    -14.3 |    -24.7 |

## Disclaimer

Educational tool. Out-of-sample accuracy on daily direction is typically 52-56%. A probability is a lean, not a forecast. Risk only what the position-size rule allows.
