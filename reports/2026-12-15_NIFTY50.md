## NIFTY50 daily read: 2026-12-15

Close **25,972.50** (2026-12-15). Model P(up over next 5 sessions) = **0.557**: mild bullish lean.

![price](./NIFTY50_price.png)

## How much to trust it

Walk-forward out-of-sample: accuracy 0.519, balanced 0.492, AUC 0.501, always-up baseline 0.570 over 3695 predictions. **No proven edge** (AUC ~0.5): treat the probability as noise. Close is above the 200-day SMA.

| strategy | CAGR | max DD | Sharpe | switches |
|---|---|---|---|---|
| ml | -1.5% | -46.0% | -0.04 | 577 |
| sma200 | +4.3% | -28.6% | 0.45 | 123 |
| combo | -3.4% | -51.2% | -0.35 | 489 |
| buy_and_hold | +11.6% | -38.4% | 0.78 | 1 |

Costs 20.0 bps per switch; ml enters above 0.55, exits below 0.50.

![equity](./NIFTY50_equity.png)

![importance](./NIFTY50_importance.png)

## NIFTY 50 swing scan: strongest

| symbol    |   close |   score |   rsi14 |   ret_1m |   rel_3m |   from_20d_high |   atr_pct |
|:----------|--------:|--------:|--------:|---------:|---------:|----------------:|----------:|
| TECHM     |   970   |     4.8 |      63 |     10   |     17.6 |            -0.9 |       2.8 |
| ETERNAL   |   408.9 |     4.1 |      73 |     12.4 |     16.3 |            -0.9 |       2.5 |
| SUNPHARMA |  2007   |     4.1 |      67 |      6.8 |     -2.8 |            -0.2 |       2.1 |
| HDFCBANK  |   878.7 |     3.8 |      68 |      9.3 |     16   |            -0.9 |       2   |
| ICICIBANK |  1672.6 |     3.6 |      64 |      5.6 |     10.2 |            -0.7 |       2   |
| INDIGO    |  5781.5 |     3.4 |      64 |      3.5 |      6.3 |            -0.7 |       2.2 |
| AXISBANK  |  1465   |     3.4 |      66 |     10.1 |      7   |            -1.1 |       2.3 |
| TCS       |  2661.6 |     3.2 |      61 |     10.6 |     10.8 |            -3   |       2.8 |
| HCLTECH   |  1534.3 |     3.1 |      61 |     11.3 |     17.6 |            -4.4 |       3.1 |
| KOTAKBANK |   514.6 |     3.1 |      58 |      5.3 |     12.9 |            -4.2 |       2.3 |

## NIFTY 50 swing scan: weakest

| symbol     |   close |   score |   rsi14 |   ret_1m |   rel_3m |
|:-----------|--------:|--------:|--------:|---------:|---------:|
| TMCV       |  411.05 |     0.3 |      43 |     -5.2 |    -17   |
| SHRIRAMFIN |  897.3  |     0.3 |      41 |     -7.5 |    -23.5 |
| JIOFIN     |  212.44 |     0   |      39 |     -6.6 |    -18.4 |
| RELIANCE   | 1278.8  |     0   |      39 |     -4.5 |    -10.2 |
| TATASTEEL  |  161.15 |     0   |      38 |    -13.7 |    -24.3 |

## Disclaimer

Educational tool. Out-of-sample accuracy on daily direction is typically 52-56%. A probability is a lean, not a forecast. Risk only what the position-size rule allows.
