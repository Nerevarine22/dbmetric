# Metric trader analysis

Indexed cutoff: 2026-12-18T17:57:47.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 24,634 | 175,249 | $225,694,987 | 75.63% | 23.46% |
| 7d | 112,273 | 1,118,028 | $1,222,562,350 | 86.52% | 19.71% |
| all | 597,903 | 10,844,504 | $15,070,477,508 | 88.72% | 9.71% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $15,615,899 | 40 | 40 | 82.5% | USDC/USDT |
| 2 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $8,082,280 | 35 | 35 | 0.0% | USDC/USDT |
| 3 | [0x99b7a4af8b00b75dad637bca070dedf54011199b](https://etherscan.io/address/0x99b7a4af8b00b75dad637bca070dedf54011199b) | $6,184,369 | 67 | 57 | 0.0% | USDC/USDT |
| 4 | [0x3763760eabe7a2a9231c9f91b2e856cb1eac7ecf](https://etherscan.io/address/0x3763760eabe7a2a9231c9f91b2e856cb1eac7ecf) | $6,038,874 | 50 | 45 | 0.0% | USDC/USDT |
| 5 | [0xe39031f2037c0545ec5f1ded9e3d477064500dff](https://etherscan.io/address/0xe39031f2037c0545ec5f1ded9e3d477064500dff) | $3,467,231 | 58 | 49 | 0.0% | USDC/USDT |
| 6 | [0xb4fb31e7b1471a8e52dd1e962a281a732ead59c1](https://etherscan.io/address/0xb4fb31e7b1471a8e52dd1e962a281a732ead59c1) | $3,307,103 | 2 | 1 | 100.0% | USDC/USDT |
| 7 | [0x6214f59748490c92424706a66c4f21f959909623](https://etherscan.io/address/0x6214f59748490c92424706a66c4f21f959909623) | $2,869,674 | 76 | 68 | 0.0% | USDC/USDT |
| 8 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://bscscan.com/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $2,652,032 | 163 | 105 | 45.4% | USDC/USDT |
| 9 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $2,375,625 | 4,726 | 3,989 | 0.0% | USDC/USDT |
| 10 | [0x842676a6cc8e8031194e15bf475d4216cce36b16](https://etherscan.io/address/0x842676a6cc8e8031194e15bf475d4216cce36b16) | $2,350,432 | 4 | 4 | 0.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 247 addresses and accounts for 75.63% of estimated 24-hour pool turnover. Its entry cutoff is $147,396, compared with median wallet volume of $95.
Of 175,249 swaps, 175,249 have a USD estimate; 38,430 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,980 | 29,896 | 59,791 |
| Trading volume entry cutoff ≈ | $230,076 | $13,384 | $3,943 |
| Lifetime volume total ≈ | $13,370,921,243 | $14,672,571,763 | $14,891,346,627 |
| Volume in last 24h total ≈ | $192,701,341 | $219,361,173 | $222,408,253 |
| Lifetime volume median ≈ | $514,131 | $45,581 | $13,384 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 207 | 16 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 101 | 618 | 1039 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $4,420 | $2,198 | $1,407 |
| Lifetime deposits median, historical LPs only ≈ | $45,156 | $17,957 | $7,841 |

## Liquidity providers

Full LP history: complete. 7,952 historical owners; 4,300 owners with open shares; 4,297 positive, fully valued active portfolios.
Known active liquidity: $28,551,455. Cumulative deposits: $367,269,426; withdrawals: $339,451,356. Both token legs use synced spot quotes; repeated capital counts again in flows.
3 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $107,000 | 43 | 61.85% |
| Top 5% | $14,884 | 215 | 83.02% |
| Top 10% | $5,504 | 430 | 90.09% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $230,076 | 234 / 5,980 | 101 | $4,420 | $45,156 |
| Top 5% | $13,384 | 1,305 / 29,896 | 618 | $2,198 | $17,957 |
| Top 10% | $3,943 | 2,183 / 59,791 | 1,039 | $1,407 | $7,841 |

### LP snapshot verification

311 pools verified against pinned contract storage; 2,462 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26658876, 2026-12-18T17:57:47.000Z, hash 0x46caa553db941ee9b566fdd530ff61d5ed19a39bcd8f0c78e86eea1786bc938a.
- BNB Chain: block 140110685, 2026-12-18T18:10:03.000Z, hash 0xa6a4fab5d327659bc01087273567c47021465267bfbc54277adc370a4ea1cac1.
- Robinhood: block 141321660, 2026-12-18T18:10:37.000Z, hash 0xc50108989ef86f30ab09e14c6bea1defce364213c1b8af0e7d6f1e8ec1a8e9fa.
