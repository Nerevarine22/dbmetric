# Metric trader analysis

Indexed cutoff: 2026-12-18T05:14:23.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 25,689 | 173,183 | $213,353,843 | 75.74% | 22.17% |
| 7d | 113,596 | 1,124,785 | $1,203,455,789 | 87.06% | 21.06% |
| all | 592,925 | 10,742,171 | $14,954,509,331 | 88.71% | 9.72% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $12,856,337 | 30 | 30 | 73.3% | USDC/USDT |
| 2 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $7,366,686 | 34 | 34 | 0.0% | USDC/USDT |
| 3 | [0x99b7a4af8b00b75dad637bca070dedf54011199b](https://etherscan.io/address/0x99b7a4af8b00b75dad637bca070dedf54011199b) | $6,391,711 | 64 | 57 | 0.0% | USDC/USDT |
| 4 | [0x3763760eabe7a2a9231c9f91b2e856cb1eac7ecf](https://etherscan.io/address/0x3763760eabe7a2a9231c9f91b2e856cb1eac7ecf) | $3,649,503 | 44 | 39 | 0.0% | USDC/USDT |
| 5 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $3,305,996 | 121 | 105 | 0.0% | USDC/USDT |
| 6 | [0x9ade709e39a39c9d0175ccf03753873bcfd12170](https://etherscan.io/address/0x9ade709e39a39c9d0175ccf03753873bcfd12170) | $3,232,957 | 72 | 51 | 0.0% | USDC/USDT |
| 7 | [0x2a246c8e4a76de5044e5bf59388340566c9e4bf5](https://etherscan.io/address/0x2a246c8e4a76de5044e5bf59388340566c9e4bf5) | $3,144,932 | 72 | 63 | 0.0% | USDC/USDT |
| 8 | [0x6214f59748490c92424706a66c4f21f959909623](https://etherscan.io/address/0x6214f59748490c92424706a66c4f21f959909623) | $3,039,134 | 80 | 71 | 0.0% | USDC/USDT |
| 9 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $2,180,749 | 4,259 | 3,405 | 0.0% | USDC/USDT |
| 10 | [0xa74fdd71c0467b22affc9aaf9280d991224026e7](https://etherscan.io/address/0xa74fdd71c0467b22affc9aaf9280d991224026e7) | $2,142,738 | 22 | 19 | 0.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 257 addresses and accounts for 75.74% of estimated 24-hour pool turnover. Its entry cutoff is $128,000, compared with median wallet volume of $86.
Of 173,183 swaps, 173,183 have a USD estimate; 35,366 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,930 | 29,647 | 59,293 |
| Trading volume entry cutoff ≈ | $230,782 | $13,412 | $3,957 |
| Lifetime volume total ≈ | $13,266,727,118 | $14,559,050,875 | $14,776,507,118 |
| Volume in last 24h total ≈ | $182,944,040 | $206,985,135 | $210,059,791 |
| Lifetime volume median ≈ | $516,199 | $45,338 | $13,412 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 208 | 16 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 103 | 617 | 1038 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $4,892 | $2,313 | $1,534 |
| Lifetime deposits median, historical LPs only ≈ | $44,597 | $17,923 | $7,752 |

## Liquidity providers

Full LP history: complete. 7,914 historical owners; 4,319 owners with open shares; 4,316 positive, fully valued active portfolios.
Known active liquidity: $28,661,189. Cumulative deposits: $362,142,652; withdrawals: $333,934,847. Both token legs use synced spot quotes; repeated capital counts again in flows.
3 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $105,974 | 44 | 62.46% |
| Top 5% | $14,736 | 216 | 83.22% |
| Top 10% | $5,475 | 432 | 90.23% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $230,782 | 234 / 5,930 | 103 | $4,892 | $44,597 |
| Top 5% | $13,412 | 1,294 / 29,647 | 617 | $2,313 | $17,923 |
| Top 10% | $3,957 | 2,169 / 59,293 | 1,038 | $1,534 | $7,752 |

### LP snapshot verification

304 pools verified against pinned contract storage; 2,405 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26655073, 2026-12-18T05:14:23.000Z, hash 0xb0bab1c44e9877d207478d09fc85776b74bb17b3f99ca945e940c8b90de71e1f.
- BNB Chain: block 140008960, 2026-12-18T05:26:35.000Z, hash 0xce593428242c5c6d038a909210fcce35610a9c027a01b19a55806fc9f052984a.
- Robinhood: block 140891872, 2026-12-18T05:27:09.000Z, hash 0x732a204351ab47bf0111d799f7f1f582a3cce4d3da10f2e0f72384beb2cf74e5.
