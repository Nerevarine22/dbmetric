# Metric trader analysis

Indexed cutoff: 2026-12-16T07:53:47.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 22,598 | 152,031 | $248,920,482 | 79.37% | 30.11% |
| 7d | 112,955 | 1,074,224 | $1,031,884,353 | 86.54% | 18.43% |
| all | 578,799 | 10,439,118 | $14,525,565,239 | 88.61% | 9.67% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $23,875,778 | 72 | 72 | 61.1% | USDC/USDT |
| 2 | [0xcbb6ae51eb69f0a86421462e52549c6bfab43d2e](https://etherscan.io/address/0xcbb6ae51eb69f0a86421462e52549c6bfab43d2e) | $14,003,227 | 73 | 41 | 0.0% | USDC/USDT |
| 3 | [0x99b7a4af8b00b75dad637bca070dedf54011199b](https://etherscan.io/address/0x99b7a4af8b00b75dad637bca070dedf54011199b) | $9,263,770 | 65 | 61 | 0.0% | USDC/USDT |
| 4 | [0x6214f59748490c92424706a66c4f21f959909623](https://etherscan.io/address/0x6214f59748490c92424706a66c4f21f959909623) | $6,154,209 | 90 | 82 | 0.0% | USDC/USDT |
| 5 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $4,763,312 | 15 | 15 | 0.0% | USDC/USDT |
| 6 | [0x3a2db3c1fc55e855acd3267fb18e71a0d5506667](https://etherscan.io/address/0x3a2db3c1fc55e855acd3267fb18e71a0d5506667) | $4,306,418 | 16 | 13 | 0.0% | USDC/USDT |
| 7 | [0xa7842153fde380a864726d0e91f14f6ffab7d46c](https://etherscan.io/address/0xa7842153fde380a864726d0e91f14f6ffab7d46c) | $3,774,438 | 16 | 16 | 100.0% | USDC/USDT |
| 8 | [0x95480d3f27658e73b2785d30beb0c847d78294c7](https://etherscan.io/address/0x95480d3f27658e73b2785d30beb0c847d78294c7) | $3,430,995 | 24 | 22 | 0.0% | USDC/USDT |
| 9 | [0x76ac94a97089345b7012a3105bdf905d9b0fd535](https://etherscan.io/address/0x76ac94a97089345b7012a3105bdf905d9b0fd535) | $2,863,951 | 4 | 1 | 100.0% | USDC/USDT |
| 10 | [0x44713eca0eb997134847d26e3d41a67a59b47056](https://etherscan.io/address/0x44713eca0eb997134847d26e3d41a67a59b47056) | $2,505,638 | 28 | 26 | 3.6% | USDC/USDT |

## Interpretation

The top-volume cohort contains 226 addresses and accounts for 79.37% of estimated 24-hour pool turnover. Its entry cutoff is $168,396, compared with median wallet volume of $71.
Of 152,031 swaps, 152,031 have a USD estimate; 34,948 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,788 | 28,940 | 57,880 |
| Trading volume entry cutoff ≈ | $232,554 | $13,427 | $3,988 |
| Lifetime volume total ≈ | $12,870,429,413 | $14,137,306,282 | $14,350,592,671 |
| Volume in last 24h total ≈ | $224,667,809 | $243,657,526 | $246,100,140 |
| Lifetime volume median ≈ | $508,414 | $45,265 | $13,426 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 210 | 16 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 103 | 608 | 1038 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $5,299 | $2,473 | $1,538 |
| Lifetime deposits median, historical LPs only ≈ | $44,074 | $17,842 | $7,772 |

## Liquidity providers

Full LP history: complete. 7,861 historical owners; 4,339 owners with open shares; 4,332 positive, fully valued active portfolios.
Known active liquidity: $28,566,447. Cumulative deposits: $355,791,040; withdrawals: $327,442,549. Both token legs use synced spot quotes; repeated capital counts again in flows.
7 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $117,544 | 44 | 61.12% |
| Top 5% | $14,835 | 217 | 82.84% |
| Top 10% | $5,548 | 434 | 90.06% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $232,554 | 230 / 5,788 | 103 | $5,299 | $44,074 |
| Top 5% | $13,427 | 1,273 / 28,940 | 608 | $2,473 | $17,842 |
| Top 10% | $3,988 | 2,136 / 57,880 | 1,038 | $1,538 | $7,772 |

### LP snapshot verification

288 pools verified against pinned contract storage; 2,336 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26641517, 2026-12-16T07:53:47.000Z, hash 0x9881bcfff432c99bd6d2340945c598d168a1408cbbbcb08f5655cf4823ab87f6.
- BNB Chain: block 139646340, 2026-12-16T08:05:52.000Z, hash 0xbca96b20d2247097d8979f75706d3b8e938522bf509cc02f7c72253ac5788970.
- Robinhood: block 139344373, 2026-12-16T08:06:27.000Z, hash 0xfddaad55913e7648d4149049da4e840f4a8585254b83bd1c32b9981ce938f7cc.
