# Metric trader analysis

Indexed cutoff: 2026-12-18T21:48:59.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 24,501 | 169,681 | $209,073,875 | 73.79% | 23.54% |
| 7d | 112,282 | 1,115,459 | $1,214,441,789 | 86.28% | 19.76% |
| all | 598,485 | 10,864,769 | $15,088,964,305 | 88.71% | 9.71% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $13,926,701 | 36 | 36 | 80.6% | USDC/USDT |
| 2 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $7,885,666 | 34 | 34 | 0.0% | USDC/USDT |
| 3 | [0x3763760eabe7a2a9231c9f91b2e856cb1eac7ecf](https://etherscan.io/address/0x3763760eabe7a2a9231c9f91b2e856cb1eac7ecf) | $5,857,382 | 49 | 44 | 0.0% | USDC/USDT |
| 4 | [0x99b7a4af8b00b75dad637bca070dedf54011199b](https://etherscan.io/address/0x99b7a4af8b00b75dad637bca070dedf54011199b) | $4,926,633 | 59 | 50 | 0.0% | USDC/USDT |
| 5 | [0xe39031f2037c0545ec5f1ded9e3d477064500dff](https://etherscan.io/address/0xe39031f2037c0545ec5f1ded9e3d477064500dff) | $3,586,809 | 56 | 48 | 0.0% | USDC/USDT |
| 6 | [0xb4fb31e7b1471a8e52dd1e962a281a732ead59c1](https://etherscan.io/address/0xb4fb31e7b1471a8e52dd1e962a281a732ead59c1) | $3,307,103 | 2 | 1 | 100.0% | USDC/USDT |
| 7 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://robinhoodchain.blockscout.com/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $2,702,354 | 149 | 100 | 41.6% | USDC/USDT |
| 8 | [0x842676a6cc8e8031194e15bf475d4216cce36b16](https://etherscan.io/address/0x842676a6cc8e8031194e15bf475d4216cce36b16) | $2,350,432 | 4 | 4 | 0.0% | USDC/USDT |
| 9 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $2,336,002 | 4,424 | 3,828 | 0.0% | USDC/USDT |
| 10 | [0x41f6a54a627d31d7744cdf4a470cb3a32d6cb114](https://etherscan.io/address/0x41f6a54a627d31d7744cdf4a470cb3a32d6cb114) | $2,331,305 | 8 | 8 | 100.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 246 addresses and accounts for 73.79% of estimated 24-hour pool turnover. Its entry cutoff is $147,169, compared with median wallet volume of $98.
Of 169,681 swaps, 169,681 have a USD estimate; 38,878 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,985 | 29,925 | 59,849 |
| Trading volume entry cutoff ≈ | $230,090 | $13,412 | $3,950 |
| Lifetime volume total ≈ | $13,385,862,690 | $14,690,088,146 | $14,909,436,726 |
| Volume in last 24h total ≈ | $176,163,474 | $202,710,905 | $205,822,855 |
| Lifetime volume median ≈ | $513,889 | $45,623 | $13,412 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 207 | 16 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 101 | 616 | 1038 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $4,429 | $2,265 | $1,413 |
| Lifetime deposits median, historical LPs only ≈ | $45,410 | $17,965 | $7,890 |

## Liquidity providers

Full LP history: complete. 7,962 historical owners; 4,301 owners with open shares; 4,298 positive, fully valued active portfolios.
Known active liquidity: $28,621,199. Cumulative deposits: $369,542,860; withdrawals: $341,829,854. Both token legs use synced spot quotes; repeated capital counts again in flows.
3 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $107,430 | 43 | 62.11% |
| Top 5% | $14,824 | 215 | 82.98% |
| Top 10% | $5,549 | 430 | 90.03% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $230,090 | 234 / 5,985 | 101 | $4,429 | $45,410 |
| Top 5% | $13,412 | 1,304 / 29,925 | 616 | $2,265 | $17,965 |
| Top 10% | $3,950 | 2,186 / 59,849 | 1,038 | $1,413 | $7,890 |

### LP snapshot verification

312 pools verified against pinned contract storage; 2,467 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26660027, 2026-12-18T21:48:59.000Z, hash 0x37e6cc06416b4cec6eb80567660e6e7ee9ba897c771ad05e40bc9222980ea67f.
- BNB Chain: block 140141496, 2026-12-18T22:01:12.000Z, hash 0x17e2934691fa88e457ce7811b902230fed1160e3dc68fca697161a9bf0e96827.
- Robinhood: block 141452976, 2026-12-18T22:01:48.000Z, hash 0x319001e10dba9fb62bd12b2ac45051fa901cdd59d6e6cb0c3c63709e5ed15e19.
