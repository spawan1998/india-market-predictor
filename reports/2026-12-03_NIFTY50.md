## NIFTY50 daily read: 2026-12-03

Close **25,648.50** (2026-12-03). Model P(up over next 5 sessions) = **0.535**: NO EDGE - coin flip, stay out or size tiny.

![price](./NIFTY50_price.png)

## How much to trust it

Walk-forward out-of-sample: accuracy 0.519, balanced 0.492, AUC 0.501, always-up baseline 0.569 over 3687 predictions. **No proven edge** (AUC ~0.5): treat the probability as noise. Close is above the 200-day SMA.

| strategy | CAGR | max DD | Sharpe | switches |
|---|---|---|---|---|
| ml | -1.4% | -46.0% | -0.04 | 574 |
| sma200 | +4.2% | -28.6% | 0.44 | 123 |
| combo | -3.4% | -51.2% | -0.35 | 486 |
| buy_and_hold | +11.6% | -38.4% | 0.78 | 1 |

Costs 20.0 bps per switch; ml enters above 0.55, exits below 0.50.

![equity](./NIFTY50_equity.png)

![importance](./NIFTY50_importance.png)

## NIFTY 50 swing scan: strongest

| symbol     |    close |   score |   rsi14 |   ret_1m |   rel_3m |   from_20d_high |   atr_pct |
|:-----------|---------:|--------:|--------:|---------:|---------:|----------------:|----------:|
| DRREDDY    |  1405    |     5   |      64 |      4.7 |     15.2 |            -0.2 |       2   |
| ADANIPORTS |  1921.9  |     4.4 |      58 |      3.7 |     14.1 |            -2.9 |       2.4 |
| TRENT      |  3445    |     4.1 |      73 |     13.1 |     13.1 |            -0.6 |       2.5 |
| CIPLA      |  1464    |     4   |      65 |      5.6 |     -2.6 |            -0.5 |       2   |
| HINDUNILVR |  2167.4  |     3.8 |      69 |     15.3 |      4.7 |            -1   |       2.3 |
| KOTAKBANK  |   517.35 |     3.7 |      69 |     12.9 |     16.8 |            -1.5 |       2.1 |
| EICHERMOT  |  8172    |     3.6 |      64 |     13.3 |     -3.8 |            -2.2 |       2.5 |
| TECHM      |   896    |     3.5 |      52 |      0.3 |      4.5 |            -5.9 |       3   |
| ETERNAL    |   375.95 |     3.3 |      62 |      9.3 |      8.1 |            -1.6 |       2.7 |
| ULTRACEMCO | 12223    |     3.3 |      51 |      7.3 |      0.2 |            -5.9 |       2.3 |

## NIFTY 50 swing scan: weakest

| symbol     |   close |   score |   rsi14 |   ret_1m |   rel_3m |
|:-----------|--------:|--------:|--------:|---------:|---------:|
| BAJAJFINSV | 1818    |     1   |      48 |      7.5 |    -16.6 |
| HINDALCO   |  914.25 |     1   |      48 |      0.3 |    -16.5 |
| JIOFIN     |  218.1  |     0.3 |      44 |      2.3 |    -16.1 |
| TMPV       |  260.1  |     0.3 |      43 |     -4.5 |    -22.3 |
| TATASTEEL  |  161    |     0   |      35 |     -9.2 |    -19.2 |

## Disclaimer

Educational tool. Out-of-sample accuracy on daily direction is typically 52-56%. A probability is a lean, not a forecast. Risk only what the position-size rule allows.
