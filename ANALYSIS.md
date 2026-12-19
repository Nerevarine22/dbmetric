# Metric trader analysis

Indexed cutoff: 2026-12-19T01:08:59.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 24,740 | 167,813 | $210,597,905 | 73.57% | 23.62% |
| 7d | 112,517 | 1,117,107 | $1,222,462,974 | 86.24% | 19.98% |
| all | 599,252 | 10,884,594 | $15,116,800,784 | 88.72% | 9.72% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $14,637,147 | 36 | 36 | 80.6% | USDC/USDT |
| 2 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $7,189,685 | 31 | 31 | 0.0% | USDC/USDT |
| 3 | [0x3763760eabe7a2a9231c9f91b2e856cb1eac7ecf](https://etherscan.io/address/0x3763760eabe7a2a9231c9f91b2e856cb1eac7ecf) | $5,998,422 | 54 | 49 | 0.0% | USDC/USDT |
| 4 | [0x99b7a4af8b00b75dad637bca070dedf54011199b](https://etherscan.io/address/0x99b7a4af8b00b75dad637bca070dedf54011199b) | $4,063,173 | 53 | 46 | 0.0% | USDC/USDT |
| 5 | [0xe39031f2037c0545ec5f1ded9e3d477064500dff](https://etherscan.io/address/0xe39031f2037c0545ec5f1ded9e3d477064500dff) | $3,651,879 | 63 | 50 | 0.0% | USDC/USDT |
| 6 | [0xb4fb31e7b1471a8e52dd1e962a281a732ead59c1](https://etherscan.io/address/0xb4fb31e7b1471a8e52dd1e962a281a732ead59c1) | $3,307,103 | 2 | 1 | 100.0% | USDC/USDT |
| 7 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $3,183,237 | 149 | 130 | 0.0% | USDC/USDT |
| 8 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://robinhoodchain.blockscout.com/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $3,033,342 | 170 | 110 | 38.8% | USDC/USDT |
| 9 | [0x842676a6cc8e8031194e15bf475d4216cce36b16](https://etherscan.io/address/0x842676a6cc8e8031194e15bf475d4216cce36b16) | $2,350,432 | 4 | 4 | 0.0% | USDC/USDT |
| 10 | [0x41f6a54a627d31d7744cdf4a470cb3a32d6cb114](https://etherscan.io/address/0x41f6a54a627d31d7744cdf4a470cb3a32d6cb114) | $2,331,305 | 8 | 8 | 100.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 248 addresses and accounts for 73.57% of estimated 24-hour pool turnover. Its entry cutoff is $148,104, compared with median wallet volume of $100.
Of 167,813 swaps, 167,813 have a USD estimate; 40,839 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,993 | 29,963 | 59,926 |
| Trading volume entry cutoff ≈ | $230,080 | $13,426 | $3,950 |
| Lifetime volume total ≈ | $13,411,272,341 | $14,717,228,946 | $14,936,942,285 |
| Volume in last 24h total ≈ | $177,568,769 | $204,066,663 | $207,221,264 |
| Lifetime volume median ≈ | $514,336 | $45,624 | $13,423 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 207 | 16 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 101 | 616 | 1034 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $4,433 | $2,271 | $1,442 |
| Lifetime deposits median, historical LPs only ≈ | $45,534 | $17,918 | $7,916 |

## Liquidity providers

Full LP history: complete. 7,966 historical owners; 4,298 owners with open shares; 4,290 positive, fully valued active portfolios.
Known active liquidity: $30,712,865. Cumulative deposits: $372,493,225; withdrawals: $342,745,812. Both token legs use synced spot quotes; repeated capital counts again in flows.
8 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $107,671 | 43 | 64.65% |
| Top 5% | $14,823 | 215 | 84.27% |
| Top 10% | $5,506 | 429 | 90.76% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $230,080 | 234 / 5,993 | 101 | $4,433 | $45,534 |
| Top 5% | $13,426 | 1,306 / 29,963 | 616 | $2,271 | $17,918 |
| Top 10% | $3,950 | 2,187 / 59,926 | 1,034 | $1,442 | $7,916 |

### LP snapshot verification

313 pools verified against pinned contract storage; 2,471 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26661027, 2026-12-19T01:08:59.000Z, hash 0xc6d39fe96eee3e4b5c7052821f366a5c6975eabc4425844cc628d7f36fc978de.
- BNB Chain: block 140168155, 2026-12-19T01:21:12.000Z, hash 0xb40c0e85133a35eaada10bd0e43dc9bc1c733e6cc8f1eef3e0b3c886a48e80c7.
- Robinhood: block 141563280, 2026-12-19T01:21:45.000Z, hash 0xc46709c7ddaab0c6d079d4a5157dfa822bee47eb6e77f82a638c5ee00a559c53.
