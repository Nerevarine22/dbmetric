# Metric trader analysis

Indexed cutoff: 2026-12-17T14:54:59.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 25,014 | 153,402 | $207,732,964 | 77.47% | 24.82% |
| 7d | 112,800 | 1,091,690 | $1,125,113,916 | 87.04% | 20.48% |
| all | 589,316 | 10,638,682 | $14,805,573,941 | 88.69% | 9.72% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $19,764,133 | 39 | 39 | 71.8% | USDC/USDT |
| 2 | [0x99b7a4af8b00b75dad637bca070dedf54011199b](https://etherscan.io/address/0x99b7a4af8b00b75dad637bca070dedf54011199b) | $6,228,946 | 66 | 58 | 0.0% | USDC/USDT |
| 3 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://etherscan.io/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $4,546,264 | 189 | 123 | 36.0% | USDC/USDT |
| 4 | [0x6214f59748490c92424706a66c4f21f959909623](https://etherscan.io/address/0x6214f59748490c92424706a66c4f21f959909623) | $4,413,104 | 96 | 87 | 0.0% | USDC/USDT |
| 5 | [0xcbb6ae51eb69f0a86421462e52549c6bfab43d2e](https://etherscan.io/address/0xcbb6ae51eb69f0a86421462e52549c6bfab43d2e) | $4,018,802 | 28 | 18 | 0.0% | USDC/USDT |
| 6 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $3,321,766 | 18 | 18 | 0.0% | USDC/USDT |
| 7 | [0x280000f00c70cb9a08070ecb403c5b98de59ac8f](https://etherscan.io/address/0x280000f00c70cb9a08070ecb403c5b98de59ac8f) | $2,599,453 | 3 | 3 | 100.0% | USDC/USDT |
| 8 | [0x9ade709e39a39c9d0175ccf03753873bcfd12170](https://etherscan.io/address/0x9ade709e39a39c9d0175ccf03753873bcfd12170) | $2,524,423 | 38 | 29 | 0.0% | USDC/USDT |
| 9 | [0x2b41a0850394d716ddd6b0e200c5d43be5bce8fa](https://etherscan.io/address/0x2b41a0850394d716ddd6b0e200c5d43be5bce8fa) | $2,081,486 | 3 | 2 | 100.0% | USDC/USDT |
| 10 | [0xa0508ef7f5939b09108c50952f4b0d299a0d78e1](https://etherscan.io/address/0xa0508ef7f5939b09108c50952f4b0d299a0d78e1) | $2,066,716 | 26 | 25 | 0.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 251 addresses and accounts for 77.47% of estimated 24-hour pool turnover. Its entry cutoff is $116,967, compared with median wallet volume of $79.
Of 153,402 swaps, 153,402 have a USD estimate; 35,740 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,894 | 29,466 | 58,932 |
| Trading volume entry cutoff ≈ | $230,752 | $13,384 | $3,953 |
| Lifetime volume total ≈ | $13,131,468,922 | $14,413,154,939 | $14,628,842,445 |
| Volume in last 24h total ≈ | $179,446,861 | $202,200,830 | $204,583,545 |
| Lifetime volume median ≈ | $511,297 | $45,156 | $13,383 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 208 | 16 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 105 | 620 | 1041 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $4,477 | $2,289 | $1,527 |
| Lifetime deposits median, historical LPs only ≈ | $42,588 | $17,890 | $7,753 |

## Liquidity providers

Full LP history: complete. 7,892 historical owners; 4,325 owners with open shares; 4,318 positive, fully valued active portfolios.
Known active liquidity: $29,331,659. Cumulative deposits: $362,347,962; withdrawals: $333,552,811. Both token legs use synced spot quotes; repeated capital counts again in flows.
7 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $121,647 | 44 | 62.01% |
| Top 5% | $14,988 | 216 | 83.34% |
| Top 10% | $5,523 | 432 | 90.37% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $230,752 | 232 / 5,894 | 105 | $4,477 | $42,588 |
| Top 5% | $13,384 | 1,292 / 29,466 | 620 | $2,289 | $17,890 |
| Top 10% | $3,953 | 2,162 / 58,932 | 1,041 | $1,527 | $7,753 |

### LP snapshot verification

303 pools verified against pinned contract storage; 2,394 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26650792, 2026-12-17T14:54:59.000Z, hash 0x30f5b9b456f58959b4062fa5223ca2692eb2df2db6ea4f305737004705d4e2f9.
- BNB Chain: block 139894411, 2026-12-17T15:07:13.000Z, hash 0xbc5b106d477ba6eda1654b9c0c7342af7ffcf2d33c89c774ef29f48b9422557e.
- Robinhood: block 140399179, 2026-12-17T15:07:48.000Z, hash 0xa6170a697c623e617e998023354d14b0484cfccbfee56197f536b43c74ef22ce.
