# Metric trader analysis

Indexed cutoff: 2026-12-05T14:12:23.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 24,731 | 195,805 | $390,785,325 | 74.70% | 20.40% |
| 7d | 134,844 | 1,633,784 | $1,972,172,970 | 87.18% | 14.46% |
| all | 493,102 | 8,869,647 | $12,889,296,540 | 87.72% | 10.12% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0xf6d7c5b12ad519b7dde5dd54b188066df80bc253](https://etherscan.io/address/0xf6d7c5b12ad519b7dde5dd54b188066df80bc253) | $23,921,383 | 117 | 70 | 0.0% | USDC/USDT |
| 2 | [0x5d1c00b0c10d2a4cf4c0ecaf091ee6d4f4f70c4a](https://etherscan.io/address/0x5d1c00b0c10d2a4cf4c0ecaf091ee6d4f4f70c4a) | $10,048,733 | 81 | 71 | 0.0% | USDC/USDT |
| 3 | [0x5c3593481cba011737e36ded62f1797c9f6afce1](https://etherscan.io/address/0x5c3593481cba011737e36ded62f1797c9f6afce1) | $8,122,122 | 148 | 118 | 71.6% | WETH/USDC |
| 4 | [0xa1dc78095fa86d9ae2dc9207d4ddc670ec734361](https://etherscan.io/address/0xa1dc78095fa86d9ae2dc9207d4ddc670ec734361) | $8,119,270 | 89 | 79 | 0.0% | USDC/USDT |
| 5 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $6,373,591 | 118 | 96 | 0.0% | USDC/USDT |
| 6 | [0x6d164ee84397bad84548975684b65b6f4db690a8](https://etherscan.io/address/0x6d164ee84397bad84548975684b65b6f4db690a8) | $6,083,347 | 144 | 70 | 0.0% | USDC/USDT |
| 7 | [0x8f4f3abce1c65cd5207f480172da4b580b0f205a](https://etherscan.io/address/0x8f4f3abce1c65cd5207f480172da4b580b0f205a) | $4,933,256 | 18 | 13 | 0.0% | USDC/USDT |
| 8 | [0xbee584df29c8223df7347ada7d4de76175efcccf](https://etherscan.io/address/0xbee584df29c8223df7347ada7d4de76175efcccf) | $4,580,650 | 74 | 65 | 0.0% | WETH/USDC |
| 9 | [0xf09b089b00151bea92291209a876490e2924bc6c](https://etherscan.io/address/0xf09b089b00151bea92291209a876490e2924bc6c) | $3,981,985 | 3 | 2 | 100.0% | USDC/USDT |
| 10 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $3,547,660 | 5,809 | 3,907 | 0.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 248 addresses and accounts for 74.70% of estimated 24-hour pool turnover. Its entry cutoff is $287,111, compared with median wallet volume of $84.
Of 195,805 swaps, 195,805 have a USD estimate; 58,727 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 4,932 | 24,656 | 49,311 |
| Trading volume entry cutoff ≈ | $252,733 | $15,028 | $4,486 |
| Lifetime volume total ≈ | $11,306,693,180 | $12,521,181,371 | $12,724,214,427 |
| Volume in last 24h total ≈ | $351,345,566 | $382,894,345 | $387,082,795 |
| Lifetime volume median ≈ | $518,964 | $50,705 | $15,028 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 239 | 17 | 10 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 94 | 599 | 1066 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $1,998 | $2,047 | $1,477 |
| Lifetime deposits median, historical LPs only ≈ | $44,897 | $16,684 | $7,636 |

## Liquidity providers

Full LP history: complete. 7,611 historical owners; 4,631 owners with open shares; 4,627 positive, fully valued active portfolios.
Known active liquidity: $27,299,616. Cumulative deposits: $318,965,891; withdrawals: $291,591,460. Both token legs use synced spot quotes; repeated capital counts again in flows.
4 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $97,311 | 47 | 60.64% |
| Top 5% | $14,179 | 232 | 82.58% |
| Top 10% | $4,941 | 463 | 89.76% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $252,733 | 192 / 4,932 | 94 | $1,998 | $44,897 |
| Top 5% | $15,028 | 1,131 / 24,656 | 599 | $2,047 | $16,684 |
| Top 10% | $4,486 | 1,941 / 49,311 | 1,066 | $1,477 | $7,636 |

### LP snapshot verification

248 pools verified against pinned contract storage; 2,025 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26564494, 2026-12-05T14:12:23.000Z, hash 0xbc0db0a39e667de8133bffebe54e147655cd9bcdce77c97d36b02e7457697411.
- BNB Chain: block 137586508, 2026-12-05T14:24:49.000Z, hash 0x67824c8aa3a12ba972f71932aecdc6cf1c38a2ea5e68d395646a18df2e74a174.
- Robinhood: block 130717750, 2026-12-05T14:25:24.000Z, hash 0x554c9eb189d2bff49de8e68ab33f5d99885ae3704201de92e38907e7daf89f1f.
