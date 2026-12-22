## NIFTY50 daily read: 2026-12-22

Close **25,465.20** (2026-12-22). Model P(up over next 5 sessions) = **0.567**: mild bullish lean.

![price](./NIFTY50_price.png)

## How much to trust it

Walk-forward out-of-sample: accuracy 0.519, balanced 0.493, AUC 0.502, always-up baseline 0.569 over 3700 predictions. **No proven edge** (AUC ~0.5): treat the probability as noise. Close is above the 200-day SMA.

| strategy | CAGR | max DD | Sharpe | switches |
|---|---|---|---|---|
| ml | -1.6% | -46.0% | -0.05 | 579 |
| sma200 | +4.2% | -28.6% | 0.43 | 123 |
| combo | -3.5% | -51.2% | -0.37 | 491 |
| buy_and_hold | +11.5% | -38.4% | 0.77 | 1 |

Costs 20.0 bps per switch; ml enters above 0.55, exits below 0.50.

![equity](./NIFTY50_equity.png)

![importance](./NIFTY50_importance.png)

## NIFTY 50 swing scan: strongest

| symbol    |   close |   score |   rsi14 |   ret_1m |   rel_3m |   from_20d_high |   atr_pct |
|:----------|--------:|--------:|--------:|---------:|---------:|----------------:|----------:|
| ETERNAL   |  397.95 |     4.1 |      59 |      9.3 |     12.7 |            -3.9 |       2.4 |
| LT        | 4259    |     3.8 |      61 |      1.2 |      0.6 |            -2.4 |       1.7 |
| SUNPHARMA | 2150    |     3.7 |      74 |     14.1 |      7.9 |            -1.5 |       2.2 |
| TRENT     | 3225.2  |     3.5 |      51 |     -0.9 |      5.1 |            -6.9 |       2.8 |
| TECHM     |  950.75 |     3.4 |      57 |      8.9 |     15.7 |            -2.9 |       2.9 |
| INDIGO    | 5473    |     3.4 |      46 |     -2.1 |      2.2 |            -6   |       2.5 |
| SBIN      | 1086.2  |     3.2 |      47 |     -6.8 |     -0   |            -6.7 |       2.4 |
| HDFCBANK  |  864.7  |     3.2 |      59 |      2.2 |      9.2 |            -2.4 |       2   |
| KOTAKBANK |  514.25 |     3.2 |      55 |     -0.3 |     15.6 |            -4.2 |       2.1 |
| M&M       | 3478.2  |     3.1 |      59 |     -1.9 |      4.9 |            -1.8 |       2.3 |

## NIFTY 50 swing scan: weakest

| symbol    |   close |   score |   rsi14 |   ret_1m |   rel_3m |
|:----------|--------:|--------:|--------:|---------:|---------:|
| TMCV      |  402.7  |     0.3 |      41 |    -11.8 |    -18.2 |
| TATASTEEL |  159.6  |     0.2 |      37 |    -10.3 |    -23.1 |
| SBILIFE   | 1747.9  |     0   |      40 |     -4.3 |     -8.1 |
| RELIANCE  | 1235    |     0   |      31 |    -10.3 |     -8.4 |
| TMPV      |  250.65 |     0   |      38 |     -5.9 |    -26.6 |

## Disclaimer

Educational tool. Out-of-sample accuracy on daily direction is typically 52-56%. A probability is a lean, not a forecast. Risk only what the position-size rule allows.
