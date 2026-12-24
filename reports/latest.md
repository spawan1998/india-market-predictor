## NIFTY50 daily read: 2026-12-24

Close **25,280.40** (2026-12-24). Model P(up over next 5 sessions) = **0.573**: mild bullish lean.

![price](./NIFTY50_price.png)

## How much to trust it

Walk-forward out-of-sample: accuracy 0.519, balanced 0.493, AUC 0.502, always-up baseline 0.568 over 3702 predictions. **No proven edge** (AUC ~0.5): treat the probability as noise. Close is above the 200-day SMA.

| strategy | CAGR | max DD | Sharpe | switches |
|---|---|---|---|---|
| ml | -1.6% | -46.0% | -0.06 | 579 |
| sma200 | +4.1% | -28.6% | 0.43 | 123 |
| combo | -3.6% | -51.2% | -0.37 | 491 |
| buy_and_hold | +11.4% | -38.4% | 0.77 | 1 |

Costs 20.0 bps per switch; ml enters above 0.55, exits below 0.50.

![equity](./NIFTY50_equity.png)

![importance](./NIFTY50_importance.png)

## NIFTY 50 swing scan: strongest

| symbol     |   close |   score |   rsi14 |   ret_1m |   rel_3m |   from_20d_high |   atr_pct |
|:-----------|--------:|--------:|--------:|---------:|---------:|----------------:|----------:|
| ETERNAL    |  407.15 |     4.5 |      63 |      9.5 |     10.7 |            -1.7 |       2.4 |
| SUNPHARMA  | 2130.5  |     4.1 |      70 |     12.1 |      7   |            -2.4 |       2.1 |
| CIPLA      | 1536.6  |     3.7 |      59 |      7.2 |      2.7 |            -3.7 |       2.3 |
| APOLLOHOSP | 9457.5  |     3.6 |      60 |      1.7 |     -1.3 |            -2.7 |       1.9 |
| TRENT      | 3211    |     3.6 |      50 |     -3.3 |      7   |            -7.3 |       2.7 |
| ITC        |  296.5  |     3.5 |      48 |     -4.1 |      3.2 |            -4.6 |       2.1 |
| ICICIBANK  | 1630    |     3.3 |      53 |     -0.6 |     13.3 |            -3.3 |       1.9 |
| TATACONSUM | 1140    |     3.1 |      53 |     -3.9 |      7.5 |            -2.7 |       2.4 |
| HDFCBANK   |  859.8  |     3.1 |      56 |      1.6 |      8   |            -3   |       1.9 |
| KOTAKBANK  |  510    |     3   |      52 |      0.2 |     15.2 |            -5   |       2.1 |

## NIFTY 50 swing scan: weakest

| symbol    |   close |   score |   rsi14 |   ret_1m |   rel_3m |
|:----------|--------:|--------:|--------:|---------:|---------:|
| INFY      | 1083.5  |     0.2 |      39 |     -4.1 |     -0.7 |
| TATASTEEL |  158.41 |     0   |      36 |     -0.6 |    -22.7 |
| SBILIFE   | 1739.5  |     0   |      39 |     -4.6 |     -9.3 |
| RELIANCE  | 1228.8  |     0   |      30 |    -10.6 |     -9.3 |
| TMPV      |  249.75 |     0   |      39 |     -4.7 |    -25.1 |

## Disclaimer

Educational tool. Out-of-sample accuracy on daily direction is typically 52-56%. A probability is a lean, not a forecast. Risk only what the position-size rule allows.
