## NIFTY50 daily read: 2026-12-23

Close **25,526.00** (2026-12-23). Model P(up over next 5 sessions) = **0.541**: NO EDGE - coin flip, stay out or size tiny.

![price](./NIFTY50_price.png)

## How much to trust it

Walk-forward out-of-sample: accuracy 0.519, balanced 0.493, AUC 0.502, always-up baseline 0.569 over 3700 predictions. **No proven edge** (AUC ~0.5): treat the probability as noise. Close is above the 200-day SMA.

| strategy | CAGR | max DD | Sharpe | switches |
|---|---|---|---|---|
| ml | -1.6% | -46.0% | -0.05 | 579 |
| sma200 | +4.2% | -28.6% | 0.44 | 123 |
| combo | -3.5% | -51.2% | -0.37 | 491 |
| buy_and_hold | +11.5% | -38.4% | 0.77 | 1 |

Costs 20.0 bps per switch; ml enters above 0.55, exits below 0.50.

![equity](./NIFTY50_equity.png)

![importance](./NIFTY50_importance.png)

## NIFTY 50 swing scan: strongest

| symbol     |   close |   score |   rsi14 |   ret_1m |   rel_3m |   from_20d_high |   atr_pct |
|:-----------|--------:|--------:|--------:|---------:|---------:|----------------:|----------:|
| ETERNAL    |   410.5 |     4.7 |      66 |     13.4 |     12.9 |            -0.8 |       2.4 |
| CIPLA      |  1564.5 |     4   |      65 |     11.8 |      3.5 |            -1.9 |       2.3 |
| ITC        |   303.9 |     4   |      58 |      1   |      4.5 |            -2.3 |       2   |
| APOLLOHOSP |  9484.5 |     3.6 |      62 |      2.5 |     -2.9 |            -2.4 |       1.9 |
| SUNPHARMA  |  2154   |     3.6 |      74 |     15.8 |      5.9 |            -1.3 |       2.1 |
| TRENT      |  3203.5 |     3.5 |      49 |     -0.1 |      4.4 |            -7.5 |       2.8 |
| M&M        |  3504.6 |     3.3 |      61 |      0.5 |      5.4 |            -1.1 |       2.2 |
| ICICIBANK  |  1632.1 |     3.2 |      53 |      2.9 |     12   |            -3.1 |       1.9 |
| HDFCBANK   |   865   |     3.2 |      60 |      5.8 |      7.6 |            -2.4 |       1.9 |
| EICHERMOT  |  8404   |     3.1 |      65 |      2.8 |      2.5 |            -1.5 |       2   |

## NIFTY 50 swing scan: weakest

| symbol    |   close |   score |   rsi14 |   ret_1m |   rel_3m |
|:----------|--------:|--------:|--------:|---------:|---------:|
| TMPV      |  253    |     0.3 |      41 |     -2.3 |    -25.5 |
| TMCV      |  407.65 |     0.3 |      43 |    -10.2 |    -17.6 |
| TATASTEEL |  159.32 |     0.1 |      37 |     -2.3 |    -22.5 |
| RELIANCE  | 1235    |     0   |      31 |     -8.6 |    -10.3 |
| SBILIFE   | 1743.9  |     0   |      39 |     -3.4 |    -10   |

## Disclaimer

Educational tool. Out-of-sample accuracy on daily direction is typically 52-56%. A probability is a lean, not a forecast. Risk only what the position-size rule allows.
