# Metric trader analysis

Indexed cutoff: 2026-12-17T23:29:47.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 25,946 | 167,818 | $194,673,218 | 75.74% | 21.52% |
| 7d | 113,560 | 1,114,434 | $1,159,255,065 | 87.01% | 20.76% |
| all | 591,253 | 10,705,101 | $14,888,353,004 | 88.70% | 9.72% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $11,659,934 | 24 | 24 | 62.5% | USDC/USDT |
| 2 | [0x99b7a4af8b00b75dad637bca070dedf54011199b](https://etherscan.io/address/0x99b7a4af8b00b75dad637bca070dedf54011199b) | $6,154,727 | 60 | 54 | 0.0% | USDC/USDT |
| 3 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $3,881,640 | 19 | 19 | 0.0% | USDC/USDT |
| 4 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $3,639,965 | 140 | 115 | 0.0% | USDC/USDT |
| 5 | [0x9ade709e39a39c9d0175ccf03753873bcfd12170](https://etherscan.io/address/0x9ade709e39a39c9d0175ccf03753873bcfd12170) | $3,290,260 | 68 | 48 | 0.0% | USDC/USDT |
| 6 | [0x2a246c8e4a76de5044e5bf59388340566c9e4bf5](https://etherscan.io/address/0x2a246c8e4a76de5044e5bf59388340566c9e4bf5) | $3,129,644 | 65 | 58 | 0.0% | USDC/USDT |
| 7 | [0x6214f59748490c92424706a66c4f21f959909623](https://etherscan.io/address/0x6214f59748490c92424706a66c4f21f959909623) | $2,939,363 | 91 | 81 | 0.0% | USDC/USDT |
| 8 | [0x280000f00c70cb9a08070ecb403c5b98de59ac8f](https://etherscan.io/address/0x280000f00c70cb9a08070ecb403c5b98de59ac8f) | $2,599,453 | 3 | 3 | 100.0% | USDC/USDT |
| 9 | [0xcbb6ae51eb69f0a86421462e52549c6bfab43d2e](https://etherscan.io/address/0xcbb6ae51eb69f0a86421462e52549c6bfab43d2e) | $2,490,589 | 25 | 16 | 0.0% | USDC/USDT |
| 10 | [0xa98102c6898162511b268260a9364bbf7e0f2567](https://etherscan.io/address/0xa98102c6898162511b268260a9364bbf7e0f2567) | $2,105,171 | 19 | 18 | 0.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 260 addresses and accounts for 75.74% of estimated 24-hour pool turnover. Its entry cutoff is $104,320, compared with median wallet volume of $83.
Of 167,818 swaps, 167,818 have a USD estimate; 36,050 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,913 | 29,563 | 59,126 |
| Trading volume entry cutoff ≈ | $230,822 | $13,396 | $3,957 |
| Lifetime volume total ≈ | $13,205,818,794 | $14,494,051,089 | $14,710,751,690 |
| Volume in last 24h total ≈ | $164,951,384 | $188,552,805 | $191,352,838 |
| Lifetime volume median ≈ | $514,336 | $45,259 | $13,396 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 208 | 16 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 105 | 620 | 1041 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $4,927 | $2,315 | $1,519 |
| Lifetime deposits median, historical LPs only ≈ | $44,706 | $18,065 | $7,744 |

## Liquidity providers

Full LP history: complete. 7,913 historical owners; 4,330 owners with open shares; 4,327 positive, fully valued active portfolios.
Known active liquidity: $28,949,390. Cumulative deposits: $362,001,713; withdrawals: $333,490,214. Both token legs use synced spot quotes; repeated capital counts again in flows.
3 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $119,369 | 44 | 62.21% |
| Top 5% | $14,726 | 217 | 83.29% |
| Top 10% | $5,500 | 433 | 90.26% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $230,822 | 234 / 5,913 | 105 | $4,927 | $44,706 |
| Top 5% | $13,396 | 1,292 / 29,563 | 620 | $2,315 | $18,065 |
| Top 10% | $3,957 | 2,166 / 59,126 | 1,041 | $1,519 | $7,744 |

### LP snapshot verification

304 pools verified against pinned contract storage; 2,401 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26653357, 2026-12-17T23:29:47.000Z, hash 0x6045ba4b683dc250785b9d11f890810abaeeac6177f2985fe887256250babd01.
- BNB Chain: block 139963039, 2026-12-17T23:42:04.000Z, hash 0xdda6f8343759956268286aaff1aa39b4f9430d8c83142ebce9476cd606526444.
- Robinhood: block 140700193, 2026-12-17T23:42:39.000Z, hash 0x4b7bf8799e572cbceb89bb4f267fd52b112028abc91e29bb2be4b5831fea1509.
