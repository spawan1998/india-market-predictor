## NIFTY50 daily read: 2026-12-02

Close **25,594.65** (2026-12-02). Model P(up over next 5 sessions) = **0.475**: NO EDGE - coin flip, stay out or size tiny.

![price](./NIFTY50_price.png)

## How much to trust it

Walk-forward out-of-sample: accuracy 0.519, balanced 0.493, AUC 0.501, always-up baseline 0.569 over 3686 predictions. **No proven edge** (AUC ~0.5): treat the probability as noise. Close is above the 200-day SMA.

| strategy | CAGR | max DD | Sharpe | switches |
|---|---|---|---|---|
| ml | -1.5% | -46.0% | -0.04 | 574 |
| sma200 | +4.2% | -28.6% | 0.44 | 123 |
| combo | -3.4% | -51.2% | -0.35 | 486 |
| buy_and_hold | +11.6% | -38.4% | 0.78 | 1 |

Costs 20.0 bps per switch; ml enters above 0.55, exits below 0.50.

![equity](./NIFTY50_equity.png)

![importance](./NIFTY50_importance.png)

## NIFTY 50 swing scan: strongest

| symbol     |   close |   score |   rsi14 |   ret_1m |   rel_3m |   from_20d_high |   atr_pct |
|:-----------|--------:|--------:|--------:|---------:|---------:|----------------:|----------:|
| TRENT      | 3451.1  |     4.2 |      74 |     14.4 |     13.2 |            -0.1 |       2.5 |
| DRREDDY    | 1362.7  |     4.1 |      53 |      0.8 |      9.8 |            -3.2 |       2   |
| ADANIPORTS | 1914.1  |     3.9 |      57 |      3.5 |      6.2 |            -3.3 |       2.5 |
| KOTAKBANK  |  517.05 |     3.7 |      69 |     12   |     16.2 |            -1.6 |       2.2 |
| TECHM      |  903.05 |     3.5 |      54 |      0.9 |      5.1 |            -5.2 |       3   |
| TCS        | 2524    |     3.5 |      55 |      0.9 |      2.5 |            -4.4 |       3.1 |
| CIPLA      | 1433.8  |     3.5 |      58 |      4   |     -5.1 |            -2.6 |       1.9 |
| HINDUNILVR | 2147.3  |     3.5 |      67 |     16.3 |      2   |            -2   |       2.3 |
| EICHERMOT  | 8094.5  |     3.4 |      62 |     12.1 |     -5.4 |            -3.2 |       2.6 |
| HCLTECH    | 1388.7  |     3.3 |      51 |     -2.8 |      0.6 |            -5.5 |       3   |

## NIFTY 50 swing scan: weakest

| symbol    |   close |   score |   rsi14 |   ret_1m |   rel_3m |
|:----------|--------:|--------:|--------:|---------:|---------:|
| JIOFIN    |  219.07 |     1   |      46 |      7.1 |    -14   |
| NESTLEIND | 1287.7  |     1   |      49 |     10.3 |    -17.3 |
| TITAN     | 4604.5  |     0.8 |      45 |      3.8 |    -16.8 |
| TMPV      |  264.05 |     0.3 |      45 |     -0.5 |    -23.2 |
| TATASTEEL |  161.17 |     0   |      35 |     -3.8 |    -19.5 |

## Disclaimer

Educational tool. Out-of-sample accuracy on daily direction is typically 52-56%. A probability is a lean, not a forecast. Risk only what the position-size rule allows.
