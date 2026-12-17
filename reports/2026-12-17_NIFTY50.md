## NIFTY50 daily read: 2026-12-17

Close **25,660.25** (2026-12-17). Model P(up over next 5 sessions) = **0.533**: NO EDGE - coin flip, stay out or size tiny.

![price](./NIFTY50_price.png)

## How much to trust it

Walk-forward out-of-sample: accuracy 0.520, balanced 0.493, AUC 0.502, always-up baseline 0.569 over 3697 predictions. **No proven edge** (AUC ~0.5): treat the probability as noise. Close is above the 200-day SMA.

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
| INDIGO    | 5710    |     4.3 |      58 |      1.8 |      8.6 |            -1.9 |       2.3 |
| LT        | 4290    |     4   |      67 |      3.2 |      0.4 |            -1.6 |       1.7 |
| HDFCBANK  |  877.5  |     3.6 |      67 |      7.7 |     11.5 |            -1   |       2   |
| ICICIBANK | 1659.5  |     3.5 |      59 |      3.8 |     11.9 |            -1.5 |       2   |
| SUNPHARMA | 2075    |     3.5 |      72 |     11   |      2.1 |            -1   |       2.1 |
| KOTAKBANK |  518.9  |     3.3 |      60 |      4.4 |     15.6 |            -3.4 |       2.2 |
| ETERNAL   |  412.35 |     3.2 |      73 |      9.9 |     19.8 |            -0.4 |       2.5 |
| CIPLA     | 1520.5  |     3.1 |      69 |      9.5 |      1.6 |            -1   |       1.9 |
| M&M       | 3492.4  |     3   |      61 |      2.7 |      4.3 |            -2.2 |       2.4 |
| DRREDDY   | 1395.1  |     3   |      54 |      0.5 |     10.8 |            -3.9 |       2.2 |

## NIFTY 50 swing scan: weakest

| symbol     |   close |   score |   rsi14 |   ret_1m |   rel_3m |
|:-----------|--------:|--------:|--------:|---------:|---------:|
| JIOFIN     |   211.2 |       0 |      38 |     -7.8 |    -17.4 |
| INFY       |  1095.2 |       0 |      39 |     -3.1 |     -7   |
| RELIANCE   |  1244   |       0 |      33 |     -9   |    -10.3 |
| SHRIRAMFIN |   871.6 |       0 |      35 |    -11.3 |    -21.3 |
| TMPV       |   254   |       0 |      40 |     -2   |    -27.3 |

## Disclaimer

Educational tool. Out-of-sample accuracy on daily direction is typically 52-56%. A probability is a lean, not a forecast. Risk only what the position-size rule allows.
