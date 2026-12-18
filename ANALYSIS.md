# Metric trader analysis

Indexed cutoff: 2026-12-18T12:36:35.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 24,651 | 176,762 | $232,350,055 | 75.74% | 23.01% |
| 7d | 112,567 | 1,119,727 | $1,238,917,584 | 87.10% | 21.27% |
| all | 596,033 | 10,797,501 | $15,022,751,600 | 88.73% | 9.72% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $14,021,916 | 37 | 37 | 78.4% | USDC/USDT |
| 2 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $8,861,165 | 38 | 38 | 0.0% | USDC/USDT |
| 3 | [0x99b7a4af8b00b75dad637bca070dedf54011199b](https://etherscan.io/address/0x99b7a4af8b00b75dad637bca070dedf54011199b) | $7,002,702 | 61 | 53 | 0.0% | USDC/USDT |
| 4 | [0x3763760eabe7a2a9231c9f91b2e856cb1eac7ecf](https://etherscan.io/address/0x3763760eabe7a2a9231c9f91b2e856cb1eac7ecf) | $4,989,473 | 43 | 38 | 0.0% | USDC/USDT |
| 5 | [0x9ade709e39a39c9d0175ccf03753873bcfd12170](https://etherscan.io/address/0x9ade709e39a39c9d0175ccf03753873bcfd12170) | $3,519,565 | 74 | 49 | 0.0% | USDC/USDT |
| 6 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $3,433,276 | 141 | 126 | 0.0% | USDC/USDT |
| 7 | [0xb4fb31e7b1471a8e52dd1e962a281a732ead59c1](https://etherscan.io/address/0xb4fb31e7b1471a8e52dd1e962a281a732ead59c1) | $3,307,103 | 2 | 1 | 100.0% | USDC/USDT |
| 8 | [0x6214f59748490c92424706a66c4f21f959909623](https://etherscan.io/address/0x6214f59748490c92424706a66c4f21f959909623) | $3,186,978 | 86 | 78 | 0.0% | USDC/USDT |
| 9 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://etherscan.io/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $2,714,899 | 201 | 120 | 46.3% | USDC/USDT |
| 10 | [0x2a246c8e4a76de5044e5bf59388340566c9e4bf5](https://etherscan.io/address/0x2a246c8e4a76de5044e5bf59388340566c9e4bf5) | $2,431,893 | 69 | 57 | 0.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 247 addresses and accounts for 75.74% of estimated 24-hour pool turnover. Its entry cutoff is $151,408, compared with median wallet volume of $92.
Of 176,762 swaps, 176,762 have a USD estimate; 37,709 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,961 | 29,802 | 59,604 |
| Trading volume entry cutoff ≈ | $230,104 | $13,381 | $3,945 |
| Lifetime volume total ≈ | $13,329,729,712 | $14,626,188,261 | $14,844,247,352 |
| Volume in last 24h total ≈ | $199,981,865 | $225,976,777 | $229,126,989 |
| Lifetime volume median ≈ | $515,521 | $45,398 | $13,381 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 207 | 16 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 102 | 614 | 1033 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $4,655 | $2,162 | $1,515 |
| Lifetime deposits median, historical LPs only ≈ | $44,781 | $17,729 | $7,735 |

## Liquidity providers

Full LP history: complete. 7,939 historical owners; 4,303 owners with open shares; 4,295 positive, fully valued active portfolios.
Known active liquidity: $28,166,542. Cumulative deposits: $363,557,364; withdrawals: $335,910,147. Both token legs use synced spot quotes; repeated capital counts again in flows.
8 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $106,260 | 43 | 61.95% |
| Top 5% | $14,562 | 215 | 83.02% |
| Top 10% | $5,424 | 430 | 90.08% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $230,104 | 234 / 5,961 | 102 | $4,655 | $44,781 |
| Top 5% | $13,381 | 1,301 / 29,802 | 614 | $2,162 | $17,729 |
| Top 10% | $3,945 | 2,178 / 59,604 | 1,033 | $1,515 | $7,735 |

### LP snapshot verification

309 pools verified against pinned contract storage; 2,421 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26657277, 2026-12-18T12:36:35.000Z, hash 0xaedfdf06d11aae18b381e996545e6d660dc0868e1db213c2eecc70320abec21f.
- BNB Chain: block 140067888, 2026-12-18T12:48:49.000Z, hash 0x905f88e73258aedfa9d31f5304740497e80b525a077b82932fcf46337d9af535.
- Robinhood: block 141132055, 2026-12-18T12:49:24.000Z, hash 0x931a446d175f4a1b8521a3da50b43c3e1a3332dac7e0c9e2d82aff7ae5bf02e1.
