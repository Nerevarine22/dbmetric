# Metric trader analysis

Indexed cutoff: 2026-12-19T07:44:59.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 25,623 | 177,397 | $184,381,931 | 71.57% | 19.80% |
| 7d | 112,275 | 1,127,693 | $1,243,755,426 | 86.05% | 19.94% |
| all | 601,758 | 10,938,191 | $15,160,525,454 | 88.72% | 9.71% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $10,417,384 | 26 | 26 | 73.1% | USDC/USDT |
| 2 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $3,478,777 | 14 | 14 | 0.0% | USDC/USDT |
| 3 | [0xb4fb31e7b1471a8e52dd1e962a281a732ead59c1](https://etherscan.io/address/0xb4fb31e7b1471a8e52dd1e962a281a732ead59c1) | $3,307,103 | 2 | 1 | 100.0% | USDC/USDT |
| 4 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://etherscan.io/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $3,039,332 | 160 | 110 | 36.3% | USDC/USDT |
| 5 | [0x4219cda0b930e73f8e4f507365d9072dcbf4b685](https://robinhoodchain.blockscout.com/address/0x4219cda0b930e73f8e4f507365d9072dcbf4b685) | $2,967,064 | 44 | 44 | 0.0% | WETH/USDG |
| 6 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $2,923,009 | 143 | 125 | 0.0% | USDC/USDT |
| 7 | [0xe39031f2037c0545ec5f1ded9e3d477064500dff](https://etherscan.io/address/0xe39031f2037c0545ec5f1ded9e3d477064500dff) | $2,916,468 | 55 | 45 | 0.0% | USDC/USDT |
| 8 | [0x99b7a4af8b00b75dad637bca070dedf54011199b](https://etherscan.io/address/0x99b7a4af8b00b75dad637bca070dedf54011199b) | $2,731,083 | 52 | 47 | 0.0% | USDC/USDT |
| 9 | [0xcbb6ae51eb69f0a86421462e52549c6bfab43d2e](https://etherscan.io/address/0xcbb6ae51eb69f0a86421462e52549c6bfab43d2e) | $2,385,412 | 40 | 26 | 0.0% | USDC/USDT |
| 10 | [0x842676a6cc8e8031194e15bf475d4216cce36b16](https://etherscan.io/address/0x842676a6cc8e8031194e15bf475d4216cce36b16) | $2,350,432 | 4 | 4 | 0.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 257 addresses and accounts for 71.57% of estimated 24-hour pool turnover. Its entry cutoff is $121,468, compared with median wallet volume of $100.
Of 177,397 swaps, 177,397 have a USD estimate; 43,140 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 6,018 | 30,088 | 60,176 |
| Trading volume entry cutoff ≈ | $229,598 | $13,381 | $3,938 |
| Lifetime volume total ≈ | $13,450,007,164 | $14,759,977,822 | $14,980,082,290 |
| Volume in last 24h total ≈ | $151,749,765 | $177,480,495 | $180,740,999 |
| Lifetime volume median ≈ | $514,489 | $45,625 | $13,381 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 207 | 16 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 101 | 614 | 1030 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $4,437 | $2,360 | $1,387 |
| Lifetime deposits median, historical LPs only ≈ | $45,667 | $18,374 | $7,970 |

## Liquidity providers

Full LP history: complete. 7,978 historical owners; 4,289 owners with open shares; 4,286 positive, fully valued active portfolios.
Known active liquidity: $30,629,875. Cumulative deposits: $374,300,000; withdrawals: $344,709,311. Both token legs use synced spot quotes; repeated capital counts again in flows.
3 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $107,893 | 43 | 64.50% |
| Top 5% | $15,105 | 215 | 84.19% |
| Top 10% | $5,540 | 429 | 90.73% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $229,598 | 234 / 6,018 | 101 | $4,437 | $45,667 |
| Top 5% | $13,381 | 1,309 / 30,088 | 614 | $2,360 | $18,374 |
| Top 10% | $3,938 | 2,188 / 60,176 | 1,030 | $1,387 | $7,970 |

### LP snapshot verification

313 pools verified against pinned contract storage; 2,476 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26662999, 2026-12-19T07:44:59.000Z, hash 0x0b9f339f50ef197f661f8ee9e9601163513b5636c40e3d8ef9a4af83885b9b20.
- BNB Chain: block 140220942, 2026-12-19T07:57:17.000Z, hash 0x11bd48c4b324eec21c8cd23cfcc0474122434a058178cbb161ae3995bc32501e.
- Robinhood: block 141772048, 2026-12-19T07:57:51.000Z, hash 0xd17a0008f25454cf0efd73240f00ffeddeae0d01928f090ab50cc0c438fd0fed.
