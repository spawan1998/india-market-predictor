## NIFTY50 daily read: 2026-11-30

Close **25,607.20** (2026-11-27). Model P(up over next 5 sessions) = **0.538**: NO EDGE - coin flip, stay out or size tiny.

![price](./NIFTY50_price.png)

## How much to trust it

Walk-forward out-of-sample: accuracy 0.519, balanced 0.493, AUC 0.501, always-up baseline 0.569 over 3683 predictions. **No proven edge** (AUC ~0.5): treat the probability as noise. Close is above the 200-day SMA.

| strategy | CAGR | max DD | Sharpe | switches |
|---|---|---|---|---|
| ml | -1.4% | -46.0% | -0.04 | 573 |
| sma200 | +4.2% | -28.6% | 0.44 | 123 |
| combo | -3.4% | -51.2% | -0.35 | 485 |
| buy_and_hold | +11.6% | -38.4% | 0.78 | 1 |

Costs 20.0 bps per switch; ml enters above 0.55, exits below 0.50.

![equity](./NIFTY50_equity.png)

![importance](./NIFTY50_importance.png)

## NIFTY 50 swing scan: strongest

| symbol     |    close |   score |   rsi14 |   ret_1m |   rel_3m |   from_20d_high |   atr_pct |
|:-----------|---------:|--------:|--------:|---------:|---------:|----------------:|----------:|
| TECHM      |   906.95 |     4.1 |      59 |      0.1 |      9.1 |            -3   |       2.7 |
| HCLTECH    |  1424.1  |     3.8 |      58 |      0.3 |      4   |            -3.1 |       2.9 |
| CIPLA      |  1439.9  |     3.6 |      63 |      6.7 |     -4   |            -2.2 |       1.9 |
| TCS        |  2572.5  |     3.6 |      63 |      3   |      7.4 |            -2.6 |       2.9 |
| APOLLOHOSP |  9128    |     3.5 |      65 |     17.2 |     -2.5 |            -3   |       2.3 |
| ADANIPORTS |  1880    |     3.5 |      52 |      7.2 |      5.2 |            -5   |       2.4 |
| TATACONSUM |  1155    |     3.4 |      66 |     15.5 |      3.7 |            -2.6 |       2.3 |
| DRREDDY    |  1381.7  |     3.4 |      61 |      5.5 |     10.5 |            -1.9 |       1.8 |
| HDFCBANK   |   857.25 |     3.4 |      71 |     26   |     12.6 |            -1.6 |       2.4 |
| ULTRACEMCO | 12578    |     3.3 |      62 |     12.8 |      3.8 |            -3.2 |       2.2 |

## NIFTY 50 swing scan: weakest

| symbol    |   close |   score |   rsi14 |   ret_1m |   rel_3m |
|:----------|--------:|--------:|--------:|---------:|---------:|
| JIOFIN    |  222.6  |     1   |      50 |      7.4 |    -13.7 |
| TATASTEEL |  163.94 |     1   |      36 |     -4.4 |    -17.5 |
| TMCV      |  424.95 |     1   |      47 |      6.5 |    -15.7 |
| COALINDIA |  388.85 |     0.4 |      45 |      0.2 |     -5.2 |
| TMPV      |  258    |     0   |      39 |     -1.2 |    -23.1 |

## Disclaimer

Educational tool. Out-of-sample accuracy on daily direction is typically 52-56%. A probability is a lean, not a forecast. Risk only what the position-size rule allows.
