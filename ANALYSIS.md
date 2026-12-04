# Metric trader analysis

Indexed cutoff: 2026-12-04T22:19:59.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 26,519 | 200,618 | $354,916,909 | 75.88% | 21.29% |
| 7d | 136,788 | 1,631,945 | $1,857,723,313 | 87.45% | 14.90% |
| all | 487,611 | 8,749,124 | $12,660,550,465 | 87.65% | 10.23% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0xf6d7c5b12ad519b7dde5dd54b188066df80bc253](https://etherscan.io/address/0xf6d7c5b12ad519b7dde5dd54b188066df80bc253) | $27,671,371 | 162 | 109 | 0.0% | USDC/USDT |
| 2 | [0xa1dc78095fa86d9ae2dc9207d4ddc670ec734361](https://etherscan.io/address/0xa1dc78095fa86d9ae2dc9207d4ddc670ec734361) | $7,834,781 | 64 | 58 | 0.0% | USDC/USDT |
| 3 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $6,711,509 | 153 | 129 | 0.0% | USDC/USDT |
| 4 | [0x5c3593481cba011737e36ded62f1797c9f6afce1](https://etherscan.io/address/0x5c3593481cba011737e36ded62f1797c9f6afce1) | $6,672,386 | 146 | 114 | 91.8% | WETH/USDC |
| 5 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $5,356,105 | 5,096 | 3,669 | 0.0% | USDC/USDT |
| 6 | [0x8f4f3abce1c65cd5207f480172da4b580b0f205a](https://etherscan.io/address/0x8f4f3abce1c65cd5207f480172da4b580b0f205a) | $4,858,483 | 17 | 15 | 0.0% | USDC/USDT |
| 7 | [0xdae3fff7f6f4cd9d6d370fa3327950aa7587337b](https://etherscan.io/address/0xdae3fff7f6f4cd9d6d370fa3327950aa7587337b) | $4,284,871 | 2 | 1 | 0.0% | USDC/USDT |
| 8 | [0x6d164ee84397bad84548975684b65b6f4db690a8](https://etherscan.io/address/0x6d164ee84397bad84548975684b65b6f4db690a8) | $4,137,949 | 172 | 83 | 0.0% | USDC/USDT |
| 9 | [0xc8ad355c8291cbd52e738ed1df1f5ccbbbbf00ee](https://etherscan.io/address/0xc8ad355c8291cbd52e738ed1df1f5ccbbbbf00ee) | $4,045,730 | 6 | 4 | 100.0% | WETH/USDC |
| 10 | [0xf09b089b00151bea92291209a876490e2924bc6c](https://etherscan.io/address/0xf09b089b00151bea92291209a876490e2924bc6c) | $3,981,738 | 3 | 2 | 100.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 266 addresses and accounts for 75.88% of estimated 24-hour pool turnover. Its entry cutoff is $216,980, compared with median wallet volume of $71.
Of 200,618 swaps, 200,618 have a USD estimate; 42,691 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 4,877 | 24,381 | 48,762 |
| Trading volume entry cutoff ≈ | $252,769 | $15,008 | $4,486 |
| Lifetime volume total ≈ | $11,097,077,021 | $12,296,452,655 | $12,497,239,455 |
| Volume in last 24h total ≈ | $318,863,689 | $347,284,105 | $351,130,628 |
| Lifetime volume median ≈ | $516,435 | $50,536 | $15,008 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 243 | 17 | 10 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 95 | 627 | 1115 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $3,611 | $2,631 | $1,550 |
| Lifetime deposits median, historical LPs only ≈ | $45,375 | $16,988 | $7,754 |

## Liquidity providers

Full LP history: complete. 7,604 historical owners; 4,805 owners with open shares; 4,803 positive, fully valued active portfolios.
Known active liquidity: $30,355,940. Cumulative deposits: $323,497,838; withdrawals: $293,488,670. Both token legs use synced spot quotes; repeated capital counts again in flows.
2 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $99,807 | 49 | 61.45% |
| Top 5% | $14,800 | 241 | 82.64% |
| Top 10% | $5,379 | 481 | 89.88% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $252,769 | 190 / 4,877 | 95 | $3,611 | $45,375 |
| Top 5% | $15,008 | 1,126 / 24,381 | 627 | $2,631 | $16,988 |
| Top 10% | $4,486 | 1,929 / 48,762 | 1,115 | $1,550 | $7,754 |

### LP snapshot verification

248 pools verified against pinned contract storage; 2,004 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26559740, 2026-12-04T22:19:59.000Z, hash 0x97c973ff4fc6cce90af14c65463c0340fd9e55c0b290fb1fdd7c29420a205b89.
- BNB Chain: block 137459552, 2026-12-04T22:32:05.000Z, hash 0x59f5ab18b862444a8c1de54cc74dbb14e57151d4e73c8c882d20b91b16f63b83.
- Robinhood: block 130178486, 2026-12-04T22:32:40.000Z, hash 0x53123cc5eddc8882bcd4d26ca5693e12abd1ff5af899bd5ca43fade9734e6270.
