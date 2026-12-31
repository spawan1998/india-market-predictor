## NIFTY50 daily read: 2026-12-31

Close **25,309.90** (2026-12-31). Model P(up over next 5 sessions) = **0.696**: BULLISH lean (strong for this model).

![price](./NIFTY50_price.png)

## How much to trust it

Walk-forward out-of-sample: accuracy 0.519, balanced 0.493, AUC 0.502, always-up baseline 0.568 over 3706 predictions. **No proven edge** (AUC ~0.5): treat the probability as noise. Close is above the 200-day SMA.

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
| ETERNAL    |   417   |     4   |      68 |     11.6 |     14.9 |             0   |       2.2 |
| BAJAJ-AUTO | 10840   |     3.9 |      62 |      5.9 |    -12.8 |            -0.7 |       2.2 |
| ITC        |   296.3 |     3.6 |      48 |     -3.9 |      0.6 |            -3.4 |       2   |
| TRENT      |  3378   |     3.5 |      65 |      1.6 |     17.5 |            -2.5 |       2.5 |
| EICHERMOT  |  8485.5 |     3.5 |      64 |      5.1 |      6.5 |            -0.5 |       2   |
| KOTAKBANK  |   521.7 |     3.4 |      58 |      0.4 |     18.8 |            -2.9 |       2.2 |
| GRASIM     |  3120.2 |     3.3 |      51 |     -1.1 |    -12.1 |            -3.4 |       2.3 |
| ICICIBANK  |  1623.8 |     3.2 |      51 |     -1.3 |     13.6 |            -3.5 |       1.9 |
| M&M        |  3480.3 |     3.2 |      56 |      1.7 |      5.1 |            -1.7 |       2.3 |
| BAJFINANCE |  1104.1 |     3.1 |      56 |      1.7 |      1   |            -1   |       2.6 |

## NIFTY 50 swing scan: weakest

| symbol     |   close |   score |   rsi14 |   ret_1m |   rel_3m |
|:-----------|--------:|--------:|--------:|---------:|---------:|
| SBILIFE    |  1725   |       0 |      37 |     -8.5 |    -11.3 |
| SHRIRAMFIN |   841.8 |       0 |      36 |     -8.6 |    -24.2 |
| TATASTEEL  |   156.8 |       0 |      36 |     -3.8 |    -26.9 |
| TMPV       |   246.4 |       0 |      37 |     -8.7 |    -23.7 |
| TMCV       |   388.5 |       0 |      38 |     -9.5 |    -21.4 |

## Disclaimer

Educational tool. Out-of-sample accuracy on daily direction is typically 52-56%. A probability is a lean, not a forecast. Risk only what the position-size rule allows.
