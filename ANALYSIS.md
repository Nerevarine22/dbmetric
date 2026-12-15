# Metric trader analysis

Indexed cutoff: 2026-12-15T16:40:59.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 25,994 | 166,035 | $215,018,637 | 78.25% | 26.59% |
| 7d | 112,696 | 1,059,872 | $960,770,449 | 85.97% | 16.80% |
| all | 575,026 | 10,350,290 | $14,372,255,755 | 88.55% | 9.63% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $15,116,080 | 43 | 43 | 48.8% | USDC/USDT |
| 2 | [0x5d1c00b0c10d2a4cf4c0ecaf091ee6d4f4f70c4a](https://etherscan.io/address/0x5d1c00b0c10d2a4cf4c0ecaf091ee6d4f4f70c4a) | $7,402,489 | 32 | 17 | 0.0% | USDC/USDT |
| 3 | [0x99b7a4af8b00b75dad637bca070dedf54011199b](https://etherscan.io/address/0x99b7a4af8b00b75dad637bca070dedf54011199b) | $6,871,410 | 55 | 47 | 0.0% | USDC/USDT |
| 4 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $5,837,032 | 21 | 21 | 0.0% | USDC/USDT |
| 5 | [0xcbb6ae51eb69f0a86421462e52549c6bfab43d2e](https://etherscan.io/address/0xcbb6ae51eb69f0a86421462e52549c6bfab43d2e) | $5,719,178 | 21 | 12 | 0.0% | USDC/USDT |
| 6 | [0x5c3593481cba011737e36ded62f1797c9f6afce1](https://etherscan.io/address/0x5c3593481cba011737e36ded62f1797c9f6afce1) | $3,675,239 | 64 | 48 | 82.8% | USDC/USDT |
| 7 | [0xa7842153fde380a864726d0e91f14f6ffab7d46c](https://etherscan.io/address/0xa7842153fde380a864726d0e91f14f6ffab7d46c) | $3,463,620 | 14 | 14 | 100.0% | USDC/USDT |
| 8 | [0x6214f59748490c92424706a66c4f21f959909623](https://etherscan.io/address/0x6214f59748490c92424706a66c4f21f959909623) | $3,293,938 | 61 | 55 | 0.0% | USDC/USDT |
| 9 | [0x95480d3f27658e73b2785d30beb0c847d78294c7](https://etherscan.io/address/0x95480d3f27658e73b2785d30beb0c847d78294c7) | $2,925,100 | 29 | 27 | 0.0% | USDC/USDT |
| 10 | [0x76ac94a97089345b7012a3105bdf905d9b0fd535](https://bscscan.com/address/0x76ac94a97089345b7012a3105bdf905d9b0fd535) | $2,866,306 | 6 | 3 | 83.3% | USDC/USDT |

## Interpretation

The top-volume cohort contains 260 addresses and accounts for 78.25% of estimated 24-hour pool turnover. Its entry cutoff is $125,050, compared with median wallet volume of $70.
Of 166,035 swaps, 166,035 have a USD estimate; 34,531 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,751 | 28,752 | 57,503 |
| Trading volume entry cutoff ≈ | $232,412 | $13,455 | $3,996 |
| Lifetime volume total ≈ | $12,726,992,960 | $13,985,723,963 | $14,198,009,823 |
| Volume in last 24h total ≈ | $188,741,752 | $208,457,986 | $211,546,912 |
| Lifetime volume median ≈ | $506,110 | $45,265 | $13,455 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 212 | 16 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 102 | 607 | 1031 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $6,038 | $2,377 | $1,518 |
| Lifetime deposits median, historical LPs only ≈ | $42,974 | $17,690 | $7,765 |

## Liquidity providers

Full LP history: complete. 7,849 historical owners; 4,333 owners with open shares; 4,326 positive, fully valued active portfolios.
Known active liquidity: $28,124,002. Cumulative deposits: $353,039,120; withdrawals: $325,106,416. Both token legs use synced spot quotes; repeated capital counts again in flows.
7 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $116,853 | 44 | 61.74% |
| Top 5% | $14,673 | 217 | 82.74% |
| Top 10% | $5,545 | 433 | 89.99% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $232,412 | 229 / 5,751 | 102 | $6,038 | $42,974 |
| Top 5% | $13,455 | 1,265 / 28,752 | 607 | $2,377 | $17,690 |
| Top 10% | $3,996 | 2,128 / 57,503 | 1,031 | $1,518 | $7,765 |

### LP snapshot verification

287 pools verified against pinned contract storage; 2,324 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26636962, 2026-12-15T16:40:59.000Z, hash 0x385b4cbc8cf557548991614b745b5abcfe90b5ba056ec691c83199c9560c66b2.
- BNB Chain: block 139524735, 2026-12-15T16:53:03.000Z, hash 0x15da18651a2289b4784aaf0f7c52599668ac683feb3ce9c13abb50f1711f1c79.
- Robinhood: block 138825283, 2026-12-15T16:53:39.000Z, hash 0x1da49ef5d455a91a7a36de04c458e9e8c4f73763c3135f9664a460d10d877e40.
