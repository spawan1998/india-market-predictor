## NIFTY50 daily read: 2026-12-16

Close **25,790.10** (2026-12-16). Model P(up over next 5 sessions) = **0.561**: mild bullish lean.

![price](./NIFTY50_price.png)

## How much to trust it

Walk-forward out-of-sample: accuracy 0.519, balanced 0.493, AUC 0.501, always-up baseline 0.569 over 3695 predictions. **No proven edge** (AUC ~0.5): treat the probability as noise. Close is above the 200-day SMA.

| strategy | CAGR | max DD | Sharpe | switches |
|---|---|---|---|---|
| ml | -1.5% | -46.0% | -0.04 | 576 |
| sma200 | +4.3% | -28.6% | 0.44 | 123 |
| combo | -3.4% | -51.2% | -0.35 | 488 |
| buy_and_hold | +11.6% | -38.4% | 0.78 | 1 |

Costs 20.0 bps per switch; ml enters above 0.55, exits below 0.50.

![equity](./NIFTY50_equity.png)

![importance](./NIFTY50_importance.png)

## NIFTY 50 swing scan: strongest

| symbol    |   close |   score |   rsi14 |   ret_1m |   rel_3m |   from_20d_high |   atr_pct |
|:----------|--------:|--------:|--------:|---------:|---------:|----------------:|----------:|
| SUNPHARMA | 2036.7  |     4.2 |      69 |      9.1 |      0.8 |            -0.5 |       2.1 |
| HDFCBANK  |  872.25 |     3.6 |      65 |      6.8 |     13.3 |            -1.6 |       2   |
| INDIGO    | 5776    |     3.4 |      64 |      3.4 |      7   |            -0.8 |       2.2 |
| TECHM     |  947.5  |     3.3 |      58 |      6.7 |     14.1 |            -3.2 |       2.9 |
| KOTAKBANK |  519.35 |     3.3 |      60 |      5.1 |     14.1 |            -3.3 |       2.2 |
| ICICIBANK | 1646    |     3.3 |      57 |      3.8 |      9.5 |            -2.3 |       2   |
| ETERNAL   |  412.3  |     3.2 |      74 |     11.1 |     17.6 |            -0.4 |       2.4 |
| AXISBANK  | 1450.5  |     3.2 |      62 |      8.1 |      6.6 |            -2.1 |       2.2 |
| LT        | 4324    |     3.1 |      69 |      4.4 |      0.2 |            -0.6 |       1.7 |
| M&M       | 3506.2  |     3   |      63 |      5   |      3   |            -1.8 |       2.3 |

## NIFTY 50 swing scan: weakest

| symbol     |   close |   score |   rsi14 |   ret_1m |   rel_3m |
|:-----------|--------:|--------:|--------:|---------:|---------:|
| SHRIRAMFIN |  895.55 |     0.3 |      41 |     -8.5 |    -22.1 |
| TATASTEEL  |  162.27 |     0.3 |      41 |    -11   |    -21.2 |
| ADANIENT   | 2437.6  |     0   |      27 |     -8.3 |    -30.2 |
| JIOFIN     |  212.71 |     0   |      40 |     -5.9 |    -17.3 |
| RELIANCE   | 1257.4  |     0   |      34 |     -6.5 |     -9.9 |

## Disclaimer

Educational tool. Out-of-sample accuracy on daily direction is typically 52-56%. A probability is a lean, not a forecast. Risk only what the position-size rule allows.
