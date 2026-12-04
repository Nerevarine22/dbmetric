# Metric trader analysis

Indexed cutoff: 2026-12-04T05:47:35.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 30,402 | 219,600 | $365,649,559 | 75.02% | 19.93% |
| 7d | 137,378 | 1,631,867 | $1,839,093,580 | 87.82% | 18.00% |
| all | 481,074 | 8,604,702 | $12,382,174,208 | 87.52% | 10.33% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0xf6d7c5b12ad519b7dde5dd54b188066df80bc253](https://etherscan.io/address/0xf6d7c5b12ad519b7dde5dd54b188066df80bc253) | $22,683,570 | 110 | 74 | 0.0% | USDC/USDT |
| 2 | [0xbee242d3a94420551c65f5b16d9a1c918910cccd](https://etherscan.io/address/0xbee242d3a94420551c65f5b16d9a1c918910cccd) | $9,229,933 | 50 | 40 | 0.0% | WETH/USDC |
| 3 | [0x5c3593481cba011737e36ded62f1797c9f6afce1](https://etherscan.io/address/0x5c3593481cba011737e36ded62f1797c9f6afce1) | $8,964,965 | 169 | 140 | 88.8% | WETH/USDC |
| 4 | [0xab6490e9eb4c12c7a57a0779befe0ed942565b6c](https://etherscan.io/address/0xab6490e9eb4c12c7a57a0779befe0ed942565b6c) | $6,118,737 | 24 | 17 | 100.0% | USDC/USDT |
| 5 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $5,339,541 | 3,498 | 2,597 | 0.0% | USDC/USDT |
| 6 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $5,301,823 | 111 | 101 | 0.0% | USDC/USDT |
| 7 | [0xdae3fff7f6f4cd9d6d370fa3327950aa7587337b](https://etherscan.io/address/0xdae3fff7f6f4cd9d6d370fa3327950aa7587337b) | $4,284,871 | 2 | 1 | 0.0% | USDC/USDT |
| 8 | [0x747f1f72d09605ad65d716e9b09983efdc5b4da3](https://etherscan.io/address/0x747f1f72d09605ad65d716e9b09983efdc5b4da3) | $4,055,188 | 17 | 15 | 0.0% | USDC/USDT |
| 9 | [0x9cbf099ff424979439dfba03f00b5961784c06ce](https://etherscan.io/address/0x9cbf099ff424979439dfba03f00b5961784c06ce) | $3,485,250 | 3 | 3 | 100.0% | USDC/USDT |
| 10 | [0xbee355e5a9b1c5359796cf907138448b27f0ccca](https://etherscan.io/address/0xbee355e5a9b1c5359796cf907138448b27f0ccca) | $3,426,604 | 35 | 29 | 2.9% | WETH/USDC |

## Interpretation

The top-volume cohort contains 305 addresses and accounts for 75.02% of estimated 24-hour pool turnover. Its entry cutoff is $202,263, compared with median wallet volume of $84.
Of 219,600 swaps, 219,600 have a USD estimate; 57,323 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 4,811 | 24,054 | 48,108 |
| Trading volume entry cutoff ≈ | $253,208 | $15,039 | $4,497 |
| Lifetime volume total ≈ | $10,836,280,784 | $12,022,043,600 | $12,220,672,279 |
| Volume in last 24h total ≈ | $319,858,051 | $356,237,403 | $360,769,813 |
| Lifetime volume median ≈ | $511,570 | $50,637 | $15,039 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 248 | 17 | 10 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 100 | 646 | 1151 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $3,567 | $2,535 | $1,517 |
| Lifetime deposits median, historical LPs only ≈ | $45,387 | $16,767 | $7,801 |

## Liquidity providers

Full LP history: complete. 7,582 historical owners; 4,883 owners with open shares; 4,881 positive, fully valued active portfolios.
Known active liquidity: $31,771,610. Cumulative deposits: $324,165,209; withdrawals: $292,725,935. Both token legs use synced spot quotes; repeated capital counts again in flows.
2 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $99,838 | 49 | 60.89% |
| Top 5% | $15,363 | 245 | 82.58% |
| Top 10% | $5,681 | 489 | 89.87% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $253,208 | 190 / 4,811 | 100 | $3,567 | $45,387 |
| Top 5% | $15,039 | 1,114 / 24,054 | 646 | $2,535 | $16,767 |
| Top 10% | $4,497 | 1,914 / 48,108 | 1,151 | $1,517 | $7,801 |

### LP snapshot verification

246 pools verified against pinned contract storage; 1,983 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26554798, 2026-12-04T05:47:35.000Z, hash 0x0155d0f02813cda044328ed7f117f1606023ad3b5fa4cbca6c32968b3a04126d.
- BNB Chain: block 137329209, 2026-12-04T05:59:54.000Z, hash 0x6da9398d7059fae6cb76349a9bcdae94cdac716aa251df31d2329e401bc4725a.
- Robinhood: block 129597139, 2026-12-04T06:00:29.000Z, hash 0xf6d5039dd16dfe9db796c9c3f7aeaa5e2979bdc740a83895e0690fabe97beede.
