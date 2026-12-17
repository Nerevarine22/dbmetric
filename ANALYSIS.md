# Metric trader analysis

Indexed cutoff: 2026-12-17T19:35:23.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 25,911 | 164,398 | $207,123,028 | 76.58% | 22.19% |
| 7d | 113,406 | 1,106,925 | $1,149,670,567 | 87.04% | 20.68% |
| all | 590,707 | 10,681,733 | $14,861,219,886 | 88.70% | 9.72% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $15,380,379 | 32 | 32 | 71.9% | USDC/USDT |
| 2 | [0x99b7a4af8b00b75dad637bca070dedf54011199b](https://etherscan.io/address/0x99b7a4af8b00b75dad637bca070dedf54011199b) | $5,794,520 | 66 | 59 | 0.0% | USDC/USDT |
| 3 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $5,160,755 | 25 | 25 | 0.0% | USDC/USDT |
| 4 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $3,940,853 | 141 | 113 | 0.0% | USDC/USDT |
| 5 | [0xcbb6ae51eb69f0a86421462e52549c6bfab43d2e](https://etherscan.io/address/0xcbb6ae51eb69f0a86421462e52549c6bfab43d2e) | $3,519,548 | 27 | 18 | 0.0% | USDC/USDT |
| 6 | [0x2a246c8e4a76de5044e5bf59388340566c9e4bf5](https://etherscan.io/address/0x2a246c8e4a76de5044e5bf59388340566c9e4bf5) | $2,699,538 | 58 | 54 | 0.0% | USDC/USDT |
| 7 | [0x6214f59748490c92424706a66c4f21f959909623](https://etherscan.io/address/0x6214f59748490c92424706a66c4f21f959909623) | $2,653,039 | 90 | 81 | 0.0% | USDC/USDT |
| 8 | [0x280000f00c70cb9a08070ecb403c5b98de59ac8f](https://etherscan.io/address/0x280000f00c70cb9a08070ecb403c5b98de59ac8f) | $2,599,453 | 3 | 3 | 100.0% | USDC/USDT |
| 9 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://etherscan.io/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $2,121,012 | 217 | 130 | 40.6% | USDC/USDT |
| 10 | [0x2b41a0850394d716ddd6b0e200c5d43be5bce8fa](https://etherscan.io/address/0x2b41a0850394d716ddd6b0e200c5d43be5bce8fa) | $2,081,486 | 3 | 2 | 100.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 260 addresses and accounts for 76.58% of estimated 24-hour pool turnover. Its entry cutoff is $115,200, compared with median wallet volume of $82.
Of 164,398 swaps, 164,398 have a USD estimate; 36,530 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,908 | 29,536 | 59,071 |
| Trading volume entry cutoff ≈ | $230,720 | $13,392 | $3,954 |
| Lifetime volume total ≈ | $13,181,876,511 | $14,467,618,784 | $14,683,945,350 |
| Volume in last 24h total ≈ | $177,951,279 | $201,207,910 | $203,819,672 |
| Lifetime volume median ≈ | $512,606 | $45,225 | $13,392 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 208.5 | 16 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 105 | 619 | 1040 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $4,492 | $2,352 | $1,541 |
| Lifetime deposits median, historical LPs only ≈ | $44,084 | $18,107 | $7,796 |

## Liquidity providers

Full LP history: complete. 7,907 historical owners; 4,331 owners with open shares; 4,328 positive, fully valued active portfolios.
Known active liquidity: $29,326,976. Cumulative deposits: $364,267,289; withdrawals: $335,587,609. Both token legs use synced spot quotes; repeated capital counts again in flows.
3 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $121,322 | 44 | 62.22% |
| Top 5% | $14,992 | 217 | 83.27% |
| Top 10% | $5,515 | 433 | 90.29% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $230,720 | 233 / 5,908 | 105 | $4,492 | $44,084 |
| Top 5% | $13,392 | 1,292 / 29,536 | 619 | $2,352 | $18,107 |
| Top 10% | $3,954 | 2,165 / 59,071 | 1,040 | $1,541 | $7,796 |

### LP snapshot verification

303 pools verified against pinned contract storage; 2,394 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26652190, 2026-12-17T19:35:23.000Z, hash 0x2b22c2e5508dbe4c3937772b7fca9852091ab99cda270fdef471b8e19af7dd9b.
- BNB Chain: block 139931814, 2026-12-17T19:47:49.000Z, hash 0x2bf3ec8fb5a287274d0a6865687f6090fba4f3f311d390f481f1116e323b0a65.
- Robinhood: block 140563773, 2026-12-17T19:48:24.000Z, hash 0xc1c34f6dc5f4ef156f727cf259cd6d0b90e5998c19e14ce941cd1549f6324713.
