# ASR check (medium.en)

| line | result | differences (script → heard) | heard |
|---|---|---|---|
| a8_of | OK 1.00 |  | But a bet of that size needs a very big fall. |
| a8_s2 | BAD 0.90 | a → i | But I bet that size needs a very big fall. |
| a8_s3 | OK 1.00 |  | But a bet that size needs a very big fall. |
| a8_s4 | BAD 0.90 | a → i | But I bet that size needs a very big fall. |
| b10_Ehtheena_s2 | BAD 0.82 | u s d e → usde; eh theena → eastina | A third token would break the same way, USDE, a synthetic dollar made by Eastina. The notice didn't mention it. |
| b10_Etheena_s2 | BAD 0.84 | u s d e → usde; etheena → athena | A third token would break the same way, USDE, a synthetic dollar made by Athena. The notice didn't mention it. |
| b10_Etheena_s3 | BAD 0.84 | u s d e → usde; etheena → athena | A third token would break the same way, USDE, a synthetic dollar made by Athena, the notice didn't mention it. |
| b10_Ethena_s3 | BAD 0.84 | u s d e → usde; ethena → ethanea | A third token would break the same way, USDE, a synthetic dollar made by Ethanea. The notice didn't mention it. |
| d6_v8_s2 | BAD 0.70 | u s d e → usde; sixty five cents → zero 65; dollar → ∅ | On Binance, USDE falls to about $0.65. On other venues it stays close to $1. |
| d6_v9_s3 | BAD 0.70 | u s d e → usde; sixty five cents → zero 65; dollar → ∅ | On Binance, USDE falls to about $0.65. On other venues, it stays close to $1. |
| d6_v10_s2 | BAD 0.70 | u s d e → usde; sixty five cents → zero 65; dollar → ∅ | On Binance, USDE falls to about $0.65. On other venues, it stays close to $1. |
| d6_v11_s3 | BAD 0.76 | u s d e → usdee; sixty five → 65; dollar → ∅ | On Binance, USDEE falls to about 65 cents, on other venues it stays close to $1. |

10 lines to look at

## Words heard with low confidence (p < 0.5)

| line | words |
|---|---|
| a8_of | But@0.0s p0.44 |
| a8_s2 | But@0.0s p0.34 |
| a8_s3 | But@0.0s p0.48 |
| d6_v11_s3 | 65@2.8s p0.35 |
