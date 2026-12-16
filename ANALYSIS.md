# Metric trader analysis

Indexed cutoff: 2026-12-16T18:46:59.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 22,179 | 148,421 | $255,325,959 | 79.15% | 29.29% |
| 7d | 112,070 | 1,073,086 | $1,080,645,789 | 87.00% | 19.72% |
| all | 582,391 | 10,512,527 | $14,647,157,030 | 88.64% | 9.70% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $27,392,980 | 78 | 78 | 70.5% | USDC/USDT |
| 2 | [0xcbb6ae51eb69f0a86421462e52549c6bfab43d2e](https://etherscan.io/address/0xcbb6ae51eb69f0a86421462e52549c6bfab43d2e) | $13,387,399 | 57 | 32 | 0.0% | USDC/USDT |
| 3 | [0x6214f59748490c92424706a66c4f21f959909623](https://etherscan.io/address/0x6214f59748490c92424706a66c4f21f959909623) | $8,573,616 | 118 | 109 | 0.0% | USDC/USDT |
| 4 | [0x99b7a4af8b00b75dad637bca070dedf54011199b](https://etherscan.io/address/0x99b7a4af8b00b75dad637bca070dedf54011199b) | $5,274,328 | 70 | 62 | 0.0% | USDC/USDT |
| 5 | [0x3a2db3c1fc55e855acd3267fb18e71a0d5506667](https://etherscan.io/address/0x3a2db3c1fc55e855acd3267fb18e71a0d5506667) | $4,306,418 | 16 | 13 | 0.0% | USDC/USDT |
| 6 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://etherscan.io/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $4,061,142 | 158 | 92 | 44.9% | USDC/USDT |
| 7 | [0x3763760eabe7a2a9231c9f91b2e856cb1eac7ecf](https://etherscan.io/address/0x3763760eabe7a2a9231c9f91b2e856cb1eac7ecf) | $3,522,148 | 44 | 39 | 0.0% | USDC/USDT |
| 8 | [0x41f6a54a627d31d7744cdf4a470cb3a32d6cb114](https://etherscan.io/address/0x41f6a54a627d31d7744cdf4a470cb3a32d6cb114) | $3,082,234 | 15 | 15 | 100.0% | USDC/USDT |
| 9 | [0x2bd72f8fb377337c9cc16da4dd2dd274537ffb82](https://etherscan.io/address/0x2bd72f8fb377337c9cc16da4dd2dd274537ffb82) | $2,660,828 | 4 | 4 | 100.0% | USDC/USDT |
| 10 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $2,535,584 | 8 | 8 | 0.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 222 addresses and accounts for 79.15% of estimated 24-hour pool turnover. Its entry cutoff is $171,102, compared with median wallet volume of $76.
Of 148,421 swaps, 148,421 have a USD estimate; 32,504 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,824 | 29,120 | 58,240 |
| Trading volume entry cutoff ≈ | $232,190 | $13,434 | $3,978 |
| Lifetime volume total ≈ | $12,983,442,769 | $14,257,200,159 | $14,471,547,177 |
| Volume in last 24h total ≈ | $229,891,665 | $250,461,444 | $252,687,515 |
| Lifetime volume median ≈ | $510,959 | $45,241 | $13,433 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 208 | 16 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 105 | 620 | 1041 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $5,213 | $2,442 | $1,505 |
| Lifetime deposits median, historical LPs only ≈ | $43,894 | $17,661 | $7,760 |

## Liquidity providers

Full LP history: complete. 7,867 historical owners; 4,325 owners with open shares; 4,318 positive, fully valued active portfolios.
Known active liquidity: $28,452,026. Cumulative deposits: $355,969,787; withdrawals: $327,707,049. Both token legs use synced spot quotes; repeated capital counts again in flows.
7 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $116,429 | 44 | 61.16% |
| Top 5% | $15,067 | 216 | 82.79% |
| Top 10% | $5,633 | 432 | 90.10% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $232,190 | 230 / 5,824 | 105 | $5,213 | $43,894 |
| Top 5% | $13,434 | 1,285 / 29,120 | 620 | $2,442 | $17,661 |
| Top 10% | $3,978 | 2,145 / 58,240 | 1,041 | $1,505 | $7,760 |

### LP snapshot verification

290 pools verified against pinned contract storage; 2,365 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26644772, 2026-12-16T18:46:59.000Z, hash 0xeac285b395b3dea1bd4453687ab890b74ef3d8addb8d03459bcad9206af52e58.
- BNB Chain: block 139733408, 2026-12-16T18:59:12.000Z, hash 0x7e62360483db30d60ade1986db0e5394e831d07ece9644e429cc125987d1cfa1.
- Robinhood: block 139723659, 2026-12-16T18:59:47.000Z, hash 0x76b5abd4f02af0aa924e31e9c5a4b0b4d49bb36d67ad53302b7b134fabb7d964.
