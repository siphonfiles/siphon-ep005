# ASR check (large-v3)

| line | result | differences (script → heard) | heard |
|---|---|---|---|
| a1 | BAD 0.81 | ninth → 9th; twenty one → 21 | The 9th of October 2025. 21 minutes to 5 in the afternoon, UTC. |
| a2 | CHECK 0.92 | eighty → 80; dollars → ∅ | $80 million in stablecoins arrives on Hyperliquid. One deposit you can still see it on the public ledger today. |
| a3 | OK 1.00 |  | Hyperliquid is an exchange that runs on its own blockchain. Every order is public. The people behind the orders are not. |
| a4 | OK 1.00 |  | You don't open an account with a passport. You connect a wallet. Congress would later describe a platform with apparently no identity verification. |
| a5 | OK 1.00 |  | The account opens a short. A bet that pays if the price goes down, first on Bitcoin, then on Ether. |
| a6 | OK 1.00 |  | And it uses leverage. Borrowed size. So every move counts many times over. |
| a7 | CHECK 0.94 | point → ∅; dollars → ∅ | By the next afternoon, on-chain trackers put the position at about $1.1 billion. |
| a8 | OK 1.00 |  | but a bet that size needs a very big fall. |
| a9 | OK 1.00 |  | So what was about to break? |
| a10 | OK 1.00 |  | Start with a notice posted three days earlier. |
| b1 | BAD 0.86 | the sixth of → ∅; ∅ → six | On October 6, Binance, the world's largest crypto exchange, published a routine announcement. |
| b2 | OK 1.00 |  | It was about two tokens that traders post as collateral, wrapped beacon Ether, and Binance staked SOL. |
| b2b | OK 1.00 |  | Collateral is what you put down so the exchange lets you borrow. If its value drops far enough, the exchange sells you out. |
| b3 | OK 1.00 |  | Each one stands for a coin that is locked away, earning interest. So each should be worth about as much as that coin. |
| b4 | CHECK 0.91 | twenty percent → 20; thirty → 30 | But Binance's margin system didn't price them only that way. Part of the price came from Binance's own order book. 20% for one token, 30% for the other. |
| b5 | OK 1.00 |  | So if those tokens were dumped on Binance alone, the collateral would shrink, even with nothing wrong underneath. |
| b6 | BAD 0.86 | minimise → minimize; depegging → de pegging | Binance said it would remove its own order book from the formula to minimize the risk of de-pegging. |
| b7 | BAD 0.75 | the fourteenth of → 14 | The change was scheduled for 14 October. |
| b8 | OK 1.00 |  | The fix was announced. The date was public. |
| b9 | OK 1.00 |  | and the crash came four days before it. |
| b10 | BAD 0.84 | u s d e → usde; ethena → athena | A third token would break the same way. USDE, a synthetic dollar made by Athena. The notice didn't mention it. |
| c1 | BAD 0.90 | tenth → 10th | Friday the 10th, 3 minutes to 3 in the afternoon. |
| c2 | OK 1.00 |  | Donald Trump posts on Truth Social. China is becoming very hostile, he writes. A massive increase of tariffs is being calculated. |
| c3 | BAD 0.89 | twenty seven → 27; dollars → ∅ | Markets dip. The short is already in profit. More than $27 million on paper, by one tracker's count. |
| c3b | BAD 0.74 | thousand two hundred → 200; ninety one thousand → 91 000 | By then, the trackers say, it was short about 6,200 Bitcoin and 91,000 Ether. |
| c4 | OK 1.00 |  | But the account doesn't close. It adds. |
| c5 | OK 1.00 |  | 11 minutes to 9 in the evening, Galaxy Research later wrote that the account finished building its Bitcoin short at this minute. |
| c6 | OK 1.00 |  | One minute later, the second post arrives. |
| c7 | BAD 0.83 | the first of → one; one hundred percent → 100 | From 1 November, the United States will impose a tariff of 100% on China. Over and above any tariff already in place. |
| c8 | OK 1.00 |  | Here keep two things apart, what is recorded, and what is counted. |
| c9 | OK 1.00 |  | The deposit is on-chain. The one-minute gap is one firm's count. |
| d1 | CHECK 0.91 | thirty → 30 | Bitcoin drops. Within 30 minutes, the worst of it has happened. |
| d2 | OK 1.00 |  | Everyone who had borrowed to bet on higher prices gets the same result. Liquidation. The exchange closes the position and keeps the collateral. |
| d3 | BAD 0.87 | eighteen → 18; accounts → account; thirty three → 33 | Then, at 18 minutes past 9, something else fails. On Binance, the system that moves money between a user's own account slows down. For 33 minutes. |
| d4 | OK 1.00 |  | Some users open the app and see a balance of zero, |
| d5 | BAD 0.88 | thirty six → 36 | At 9.36, the second failure. The one the notice was about. |
| d6 | BAD 0.79 | u s d → usd; sixty five → 65; dollar → ∅ | On Binance, USD E falls to about 65 cents. On other venues, it stays close to $1. |
| d7 | BAD 0.79 | four hundred and thirty dollars → 430 | Wrapped Beacon Ether, which should follow Ether, prints as low as $430. |
| d8 | OK 1.00 |  | So accounts holding those tokens as collateral look, on paper, almost empty. And the machine sells them out. |
| d9 | CHECK 0.94 | cosmos → ∅ | One coin briefly shows a price near zero. |
| d9b | OK 1.00 |  | On Hyperliquid, nothing went offline. Its co-founder reported full uptime and zero bad debt. But for the first time in more than two years, the exchange had to close winning positions to cover the losers. |
| d10 | OK 1.00 |  | Nothing was hacked. No key was stolen. |
| d11 | OK 1.00 |  | The exchange believed its own order book. |
| d12 | BAD 0.87 | twenty four → 24; nineteen → 19; dollars → ∅ | In 24 hours more than $19 billion of positions are closed by force. The largest such day on record, by Coinglass data. |
| d13 | CHECK 0.91 | point → ∅ | About 1.6 million accounts. |
| d14 | OK 1.00 |  | Hours earlier, one account had been standing on the other side. |
| e1 | OK 1.00 |  | And the account from Thursday. |
| e2 | BAD 0.87 | thirty two → 32 | At 32 minutes past 10 that night, it starts to withdraw. |
| e3 | BAD 0.12 | million nine hundred and ninety nine thousand nine hundred and ninety nine dollars → 999 999 | $9,999,999 |
| e4 | BAD 0.74 | fifteen → 15; ninety four → 94 | Then again, and again. 15 times in 94 seconds. |
| e5 | BAD 0.69 | one hundred and fifty → 150; dollars → ∅; forty two → 42 | just under $150 million, one hour and 42 minutes after the post. |
| e6 | BAD 0.73 | one hundred and fifty → 150; two hundred → 200; dollars → ∅ | Estimates of the profit run from $150 to $200 million, depending on who counted. |
| e7 | OK 1.00 |  | So who was it? |
| f1 | CHECK 0.95 | eye → i | Within a day, an on-chain researcher known as I published an alleged identity. Garrett Jin, a former exchange executive. |
| f2 | CHECK 0.92 | clients' → client's | Jin answered in public. The fund isn't mine, he wrote, it's my client's. |
| f3 | OK 1.00 |  | He called the short a partial hedge, and he wrote that his firm cannot predict when the president may retaliate against China. |
| f4 | CHECK 0.95 | eye → i | Three days after the first thread, I wrote that Jin was probably just a frontman. The sources were anonymous. |
| f5 | OK 1.00 |  | That is not proof of anything. Other researchers doubted the link. |
| f6 | OK 1.00 |  | And Galaxy Research, the firm that counted the minutes, wrote that it had no way to prove the insider story. |
| f7 | OK 1.00 |  | A short before bad news is not by itself a crime. |
| f8 | OK 1.00 |  | China had announced new export controls the day before. The first tariff post was public for almost six hours. Anyone could read it. |
| g1 | BAD 0.77 | three hundred and twenty eight → 328; dollars → ∅ | Binance paid more than $328 million to users hit by the broken prices. |
| g1b | BAD 0.69 | three hundred → 300; dollar → ∅; programme → program; one hundred → 100 | It also announced a $300 million relief program and $100 million in loans. |
| g2 | BAD 0.88 | fourteenth → 14th; eleventh → 11th | and it moved the fix forward, from the 14th to the 11th, the day after the crash. |
| g3 | OK 1.00 |  | But in its own report, months later, Binance said the two failures did not cause the crash. About three-quarters of the liquidations, it said, came before the prices broke. |
| g4 | OK 1.00 |  | Rival exchanges dispute that. As of the date this video was made, the argument is still open. |
| h1 | BAD 0.71 | the twenty ninth of → 29 | 29 September 2026, almost a year later. |
| h2 | OK 1.00 |  | James Comer, chairman of the House Oversight Committee, writes to the co-founder of Hyperliquid. |
| h3 | OK 1.00 |  | He describes a large short, placed before a tariff decision, that was not yet public. |
| h3b | BAD 0.88 | nonpublic → non public | He calls the trade, quote, precisely timed to a non-public government decision. |
| h4 | BAD 0.90 | names → name's; thirteenth → 13th | The letter name's No Trader. It accuses Hyperliquid of no wrongdoing. It asks for records by the 13th of October. |
| h5 | OK 1.00 |  | As of the date this video was made, there's no public reply. |
| h6 | OK 1.00 |  | In the November elections, control of the House passed to the Democrats. The committee gets a new chairman in January. |
| h7 | OK 1.00 |  | Whether anyone keeps asking, we don't know. |
| i1 | OK 1.00 |  | I'm Thomas Archer, the AI narrator of Siphon Files. |
| i2 | OK 1.00 |  | Every claim in this video comes with a source. |
| i3 | OK 1.00 |  | We won't name the trader. Nobody has proved who it is. |
| k1 | OK 1.00 |  | So here is what the ledger says. |
| k2 | BAD 0.86 | eighty → 80 | 80 million in on a Thursday afternoon. |
| k3 | BAD 0.71 | one hundred and fifty → 150 | 150 million out. On a Friday night. |
| k4 | CHECK 0.91 | fifteen → 15 | 15 withdrawals, each one a single dollar, short of 10 million. |
| k5 | OK 1.00 |  | And an address that still has no name. |
| k6 | OK 1.00 |  | If that changes, we'll update the description below. |
| k7 | OK 1.00 |  | I'm Thomas Archer, this is Siphon Files. |
| t1 | BAD 0.86 | eighty → 80; dollars → ∅ | A Thursday afternoon, $80 million lands in a trading account. |
| t2 | OK 1.00 |  | There's no name on it, just an address. |
| t3 | OK 1.00 |  | The account starts betting that Bitcoin will fall. |
| t4 | BAD 0.88 | twenty eight → 28 | 28 hours later, the President of the United States posts one message. |
| t5 | BAD 0.89 | nineteen → 19; dollars → ∅ | In a single day $19 billion of other people's bets are wiped out. |
| t6 | BAD 0.67 | one hundred and fifty → 150; dollars → ∅ | and the account takes out $150 million. |
| t7 | OK 1.00 |  | A year later, Congress asked who it was. |

41 lines to look at

## Words heard with low confidence (p < 0.6)

| line | words |
|---|---|
| a1 | The@0.0s p0.30 |
| a6 | And@0.0s p0.49 |
| a8 | but@0.0s p0.55 |
| b1 | October@0.2s p0.42 |
| b10 | USDE,@2.4s p0.49 |
| c2 | China@1.8s p0.59 |
| d3 | 9,@1.3s p0.52 |
| d5 | 9@0.2s p0.38, .36,@0.4s p0.54 |
| d6 | E@1.3s p0.59 |
| d13 | About@0.0s p0.44 |
| e1 | And@0.0s p0.52 |
| f1 | Jin,@4.7s p0.42 |
| f2 | The@1.3s p0.20 |
| h4 | No@0.7s p0.55 |
| k4 | 10@3.6s p0.59 |
| k5 | And@0.0s p0.36 |
