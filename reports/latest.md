## NIFTY50 daily read: 2026-12-08

Close **25,921.20** (2026-12-07). Model P(up over next 5 sessions) = **0.529**: NO EDGE - coin flip, stay out or size tiny.

![price](./NIFTY50_price.png)

## How much to trust it

Walk-forward out-of-sample: accuracy 0.519, balanced 0.492, AUC 0.501, always-up baseline 0.569 over 3689 predictions. **No proven edge** (AUC ~0.5): treat the probability as noise. Close is above the 200-day SMA.

| strategy | CAGR | max DD | Sharpe | switches |
|---|---|---|---|---|
| ml | -1.5% | -46.0% | -0.04 | 575 |
| sma200 | +4.3% | -28.6% | 0.45 | 123 |
| combo | -3.4% | -51.2% | -0.35 | 487 |
| buy_and_hold | +11.6% | -38.4% | 0.78 | 1 |

Costs 20.0 bps per switch; ml enters above 0.55, exits below 0.50.

![equity](./NIFTY50_equity.png)

![importance](./NIFTY50_importance.png)

## NIFTY 50 swing scan: strongest

| symbol    |   close |   score |   rsi14 |   ret_1m |   rel_3m |   from_20d_high |   atr_pct |
|:----------|--------:|--------:|--------:|---------:|---------:|----------------:|----------:|
| DRREDDY   | 1437    |     4.9 |      67 |      4.6 |     15.9 |            -0.3 |       2.1 |
| TECHM     |  963.05 |     4.8 |      65 |      8   |     11.3 |            -0.1 |       3   |
| TCS       | 2664.6  |     4.5 |      64 |      9.4 |      5.7 |            -0   |       3   |
| HCLTECH   | 1512    |     4.5 |      66 |      7.6 |      6.2 |            -0.3 |       3   |
| CIPLA     | 1488    |     3.8 |      69 |      6.1 |     -3.1 |            -1.3 |       2   |
| TRENT     | 3321.1  |     3.8 |      60 |      8.5 |      8   |            -4.2 |       2.7 |
| AXISBANK  | 1454    |     3.5 |      69 |     18   |      7.6 |            -0.6 |       2.4 |
| ETERNAL   |  379    |     3.5 |      62 |     10   |      7.4 |            -0.8 |       2.6 |
| KOTAKBANK |  522.4  |     3.5 |      67 |     13.7 |     15   |            -2.7 |       2.3 |
| HDFCBANK  |  869    |     3.4 |      69 |     18   |     15.6 |            -0.7 |       2.2 |

## NIFTY 50 swing scan: weakest

| symbol     |   close |   score |   rsi14 |   ret_1m |   rel_3m |
|:-----------|--------:|--------:|--------:|---------:|---------:|
| ADANIENT   | 2613.9  |     0.3 |      43 |     -3.5 |    -18   |
| JIOFIN     |  217.4  |     0.3 |      44 |     -2.2 |    -16.6 |
| SHRIRAMFIN |  899.95 |     0.3 |      40 |     -1   |    -21.8 |
| TMPV       |  260.65 |     0.3 |      43 |     -6.4 |    -25.1 |
| TATASTEEL  |  162.5  |     0   |      37 |     -9.7 |    -20   |

## Disclaimer

Educational tool. Out-of-sample accuracy on daily direction is typically 52-56%. A probability is a lean, not a forecast. Risk only what the position-size rule allows.
