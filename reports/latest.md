## NIFTY50 daily read: 2026-12-18

Close **25,728.55** (2026-12-18). Model P(up over next 5 sessions) = **0.528**: NO EDGE - coin flip, stay out or size tiny.

![price](./NIFTY50_price.png)

## How much to trust it

Walk-forward out-of-sample: accuracy 0.520, balanced 0.493, AUC 0.502, always-up baseline 0.569 over 3698 predictions. **No proven edge** (AUC ~0.5): treat the probability as noise. Close is above the 200-day SMA.

| strategy | CAGR | max DD | Sharpe | switches |
|---|---|---|---|---|
| ml | -1.5% | -46.0% | -0.05 | 578 |
| sma200 | +4.2% | -28.6% | 0.44 | 123 |
| combo | -3.5% | -51.2% | -0.36 | 490 |
| buy_and_hold | +11.6% | -38.4% | 0.78 | 1 |

Costs 20.0 bps per switch; ml enters above 0.55, exits below 0.50.

![equity](./NIFTY50_equity.png)

![importance](./NIFTY50_importance.png)

## NIFTY 50 swing scan: strongest

| symbol    |   close |   score |   rsi14 |   ret_1m |   rel_3m |   from_20d_high |   atr_pct |
|:----------|--------:|--------:|--------:|---------:|---------:|----------------:|----------:|
| LT        | 4324.8  |     4.2 |      70 |      4   |      2.8 |            -0.8 |       1.7 |
| INDIGO    | 5582    |     3.8 |      51 |      1.5 |      7.1 |            -4.1 |       2.5 |
| M&M       | 3462    |     3.7 |      58 |      3.1 |      2   |            -3   |       2.3 |
| HDFCBANK  |  876.45 |     3.6 |      66 |      8.5 |     10.7 |            -1.1 |       2   |
| TECHM     |  960.8  |     3.6 |      60 |      9.8 |     13.5 |            -1.8 |       2.9 |
| SUNPHARMA | 2170.8  |     3.5 |      78 |     16   |      6.3 |            -0.2 |       2.2 |
| CIPLA     | 1589.5  |     3.5 |      78 |     12.2 |      6.2 |            -0.3 |       2.1 |
| TRENT     | 3195.9  |     3.5 |      49 |      0.2 |      4.6 |            -7.8 |       2.8 |
| KOTAKBANK |  520.85 |     3.4 |      61 |      5.3 |     14.7 |            -3   |       2.2 |
| SBIN      | 1112    |     3.3 |      53 |     -2   |      1.3 |            -5.9 |       2.3 |

## NIFTY 50 swing scan: weakest

| symbol    |   close |   score |   rsi14 |   ret_1m |   rel_3m |
|:----------|--------:|--------:|--------:|---------:|---------:|
| TMPV      |  257.1  |     0.3 |      43 |      1.8 |    -25.4 |
| TATASTEEL |  163.04 |     0.3 |      43 |     -8.9 |    -21.7 |
| ADANIENT  | 2385.8  |     0   |      23 |    -11.1 |    -29.1 |
| JIOFIN    |  210.12 |     0   |      37 |     -6.4 |    -17.4 |
| RELIANCE  | 1246    |     0   |      33 |     -8.6 |    -10.3 |

## Disclaimer

Educational tool. Out-of-sample accuracy on daily direction is typically 52-56%. A probability is a lean, not a forecast. Risk only what the position-size rule allows.
