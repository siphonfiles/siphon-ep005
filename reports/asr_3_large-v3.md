# ASR check (large-v3)

| line | result | differences (script → heard) | heard |
|---|---|---|---|
| a8_of | OK 1.00 |  | but a bet of that size needs a very big fall. |
| a8_s2 | OK 1.00 |  | but a bet that size needs a very big fall. |
| a8_s3 | OK 1.00 |  | but a bet that size needs a very big fall. |
| a8_s4 | OK 1.00 |  | but a bet that size needs a very big fall. |
| b10_Ehtheena_s2 | BAD 0.84 | u s d → usd; eh theena → eastina | A third token would break the same way. USD E, a synthetic dollar made by Eastina. The notice didn't mention it. |
| b10_Etheena_s2 | BAD 0.84 | u s d e → usde; etheena → athena | A third token would break the same way. USDE, a synthetic dollar made by Athena. The notice didn't mention it. |
| b10_Etheena_s3 | BAD 0.84 | u s d e → usde; etheena → athena | A third token would break the same way, USDE, a synthetic dollar made by Athena, the notice didn't mention it. |
| b10_Ethena_s3 | BAD 0.84 | u s d e → usde; ethena → eth | A third token would break the same way, USDE, a synthetic dollar made by ETH, the notice didn't mention it. |
| d6_v8_s2 | BAD 0.70 | u s d e → usde; sixty five cents → zero 65; dollar → ∅ | On Binance, USDE falls to about $0.65. On other venues, it stays close to $1. |
| d6_v9_s3 | BAD 0.70 | u s d e → usd; sixty five cents → zero 65; dollar → ∅ | On Binance, USD falls to about $0.65. On other venues, it stays close to $1. |
| d6_v10_s2 | BAD 0.70 | u s d e → usd; sixty five cents → zero 65; dollar → ∅ | On Binance, USD falls to about $0.65. On other venues it stays close to $1. |
| d6_v11_s3 | BAD 0.70 | u s d e → usdee; sixty five cents → zero 65; dollar → ∅ | On Binance, USDEE falls to about $0.65. On other venues it stays close to $1. |

8 lines to look at

## Words heard with low confidence (p < 0.5)

| line | words |
|---|---|
| a8_of | but@0.0s p0.48 |
| a8_s3 | but@0.0s p0.49 |
| b10_Ehtheena_s2 | E,@2.9s p0.27 |
| d6_v9_s3 | falls@1.4s p0.14 |
| d6_v10_s2 | falls@1.6s p0.37 |
