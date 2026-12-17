# Metric trader analysis

Indexed cutoff: 2026-12-17T00:46:35.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 22,405 | 146,797 | $252,726,488 | 78.78% | 28.83% |
| 7d | 111,934 | 1,074,362 | $1,098,595,578 | 87.18% | 20.23% |
| all | 583,312 | 10,544,169 | $14,706,688,759 | 88.66% | 9.73% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $27,826,658 | 72 | 72 | 72.2% | USDC/USDT |
| 2 | [0xcbb6ae51eb69f0a86421462e52549c6bfab43d2e](https://etherscan.io/address/0xcbb6ae51eb69f0a86421462e52549c6bfab43d2e) | $9,822,017 | 39 | 25 | 0.0% | USDC/USDT |
| 3 | [0x6214f59748490c92424706a66c4f21f959909623](https://etherscan.io/address/0x6214f59748490c92424706a66c4f21f959909623) | $9,065,533 | 121 | 113 | 0.0% | USDC/USDT |
| 4 | [0x99b7a4af8b00b75dad637bca070dedf54011199b](https://etherscan.io/address/0x99b7a4af8b00b75dad637bca070dedf54011199b) | $5,811,091 | 79 | 69 | 0.0% | USDC/USDT |
| 5 | [0x3a2db3c1fc55e855acd3267fb18e71a0d5506667](https://etherscan.io/address/0x3a2db3c1fc55e855acd3267fb18e71a0d5506667) | $4,306,418 | 16 | 13 | 0.0% | USDC/USDT |
| 6 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://bscscan.com/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $4,206,297 | 140 | 88 | 35.0% | USDC/USDT |
| 7 | [0x3763760eabe7a2a9231c9f91b2e856cb1eac7ecf](https://etherscan.io/address/0x3763760eabe7a2a9231c9f91b2e856cb1eac7ecf) | $3,504,961 | 37 | 32 | 0.0% | USDC/USDT |
| 8 | [0x41f6a54a627d31d7744cdf4a470cb3a32d6cb114](https://etherscan.io/address/0x41f6a54a627d31d7744cdf4a470cb3a32d6cb114) | $3,163,571 | 16 | 16 | 100.0% | USDC/USDT |
| 9 | [0x2bd72f8fb377337c9cc16da4dd2dd274537ffb82](https://etherscan.io/address/0x2bd72f8fb377337c9cc16da4dd2dd274537ffb82) | $2,660,828 | 4 | 4 | 100.0% | USDC/USDT |
| 10 | [0x44713eca0eb997134847d26e3d41a67a59b47056](https://etherscan.io/address/0x44713eca0eb997134847d26e3d41a67a59b47056) | $2,505,638 | 28 | 26 | 3.6% | USDC/USDT |

## Interpretation

The top-volume cohort contains 225 addresses and accounts for 78.78% of estimated 24-hour pool turnover. Its entry cutoff is $166,220, compared with median wallet volume of $74.
Of 146,797 swaps, 146,797 have a USD estimate; 33,967 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,834 | 29,166 | 58,332 |
| Trading volume entry cutoff ≈ | $232,190 | $13,466 | $3,980 |
| Lifetime volume total ≈ | $13,038,227,373 | $14,315,657,524 | $14,530,660,794 |
| Volume in last 24h total ≈ | $226,564,506 | $247,827,423 | $250,050,056 |
| Lifetime volume median ≈ | $512,581 | $45,303 | $13,466 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 208.5 | 16 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 104 | 619 | 1041 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $5,100 | $2,441 | $1,546 |
| Lifetime deposits median, historical LPs only ≈ | $44,106 | $17,654 | $7,790 |

## Liquidity providers

Full LP history: complete. 7,872 historical owners; 4,325 owners with open shares; 4,318 positive, fully valued active portfolios.
Known active liquidity: $28,855,736. Cumulative deposits: $357,881,432; withdrawals: $329,268,324. Both token legs use synced spot quotes; repeated capital counts again in flows.
7 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $116,744 | 44 | 61.78% |
| Top 5% | $15,294 | 216 | 83.02% |
| Top 10% | $5,620 | 432 | 90.22% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $232,190 | 230 / 5,834 | 104 | $5,100 | $44,106 |
| Top 5% | $13,466 | 1,283 / 29,166 | 619 | $2,441 | $17,654 |
| Top 10% | $3,980 | 2,145 / 58,332 | 1,041 | $1,546 | $7,790 |

### LP snapshot verification

292 pools verified against pinned contract storage; 2,371 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26646563, 2026-12-17T00:46:35.000Z, hash 0xc1e2ddd3ead90095d39f9bcb272a063d6f0b31eecb33ccf6cc9630770578e2a3.
- BNB Chain: block 139781323, 2026-12-17T00:58:41.000Z, hash 0x066d480d5addcf99dbbadb01e37e2351f04f7b674e7ae916483ddacb72ed378f.
- Robinhood: block 139929819, 2026-12-17T00:59:16.000Z, hash 0x22c06df48e5b18481efabaa96518ec0d0ff9f64de4652ab2994e6be7b973a5bd.
