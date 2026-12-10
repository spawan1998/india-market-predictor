## NIFTY50 daily read: 2026-12-10

Close **25,935.35** (2026-12-08). Model P(up over next 5 sessions) = **0.452**: NO EDGE - coin flip, stay out or size tiny.

![price](./NIFTY50_price.png)

## How much to trust it

Walk-forward out-of-sample: accuracy 0.519, balanced 0.493, AUC 0.501, always-up baseline 0.569 over 3690 predictions. **No proven edge** (AUC ~0.5): treat the probability as noise. Close is above the 200-day SMA.

| strategy | CAGR | max DD | Sharpe | switches |
|---|---|---|---|---|
| ml | -1.5% | -46.0% | -0.04 | 576 |
| sma200 | +4.3% | -28.6% | 0.45 | 123 |
| combo | -3.4% | -51.2% | -0.35 | 488 |
| buy_and_hold | +11.6% | -38.4% | 0.78 | 1 |

Costs 20.0 bps per switch; ml enters above 0.55, exits below 0.50.

![equity](./NIFTY50_equity.png)

![importance](./NIFTY50_importance.png)

## NIFTY 50 swing scan: strongest

| symbol    |   close |   score |   rsi14 |   ret_1m |   rel_3m |   from_20d_high |   atr_pct |
|:----------|--------:|--------:|--------:|---------:|---------:|----------------:|----------:|
| DRREDDY   | 1446.8  |     4.9 |      68 |      5.9 |     16.6 |            -0.4 |       2.1 |
| TECHM     |  958.45 |     4.8 |      63 |      5.2 |     12.3 |            -0.6 |       3.1 |
| HCLTECH   | 1555    |     4.7 |      70 |      8.7 |     10.3 |            -0.2 |       3   |
| TCS       | 2667.1  |     4.3 |      64 |      6.9 |      6.9 |            -1.3 |       3   |
| WIPRO     |  202.36 |     4   |      64 |      2   |      6.5 |            -0.4 |       2.7 |
| TRENT     | 3302    |     3.7 |      58 |      8.1 |      8.6 |            -4.7 |       2.7 |
| ETERNAL   |  379.4  |     3.5 |      62 |      5.9 |      8.2 |            -1   |       2.5 |
| ICICIBANK | 1666.5  |     3.4 |      64 |     11.1 |      7.9 |            -1.1 |       2.2 |
| INFY      | 1228.9  |     3.4 |      65 |      5.3 |      2.6 |            -2.6 |       3.1 |
| HDFCBANK  |  870.9  |     3.3 |      70 |     14.6 |     14.6 |            -0.8 |       2.1 |

## NIFTY 50 swing scan: weakest

| symbol     |    close |   score |   rsi14 |   ret_1m |   rel_3m |
|:-----------|---------:|--------:|--------:|---------:|---------:|
| BAJAJ-AUTO | 10250    |     0.3 |      43 |     -4.7 |    -22.6 |
| TATASTEEL  |   165.6  |     0.3 |      43 |     -9   |    -18.7 |
| SHRIRAMFIN |   913.85 |     0.3 |      44 |     -5.2 |    -20.4 |
| TMPV       |   262.15 |     0.3 |      45 |    -10.7 |    -24.6 |
| ADANIENT   |  2566.8  |     0   |      38 |     -6.1 |    -20.2 |

## Disclaimer

Educational tool. Out-of-sample accuracy on daily direction is typically 52-56%. A probability is a lean, not a forecast. Risk only what the position-size rule allows.
