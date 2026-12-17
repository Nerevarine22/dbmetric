# Metric trader analysis

Indexed cutoff: 2026-12-17T07:08:23.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 23,112 | 144,772 | $239,165,856 | 78.59% | 27.27% |
| 7d | 112,623 | 1,078,424 | $1,124,059,393 | 87.25% | 20.30% |
| all | 585,865 | 10,579,678 | $14,754,350,579 | 88.67% | 9.73% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $22,930,351 | 53 | 53 | 75.5% | USDC/USDT |
| 2 | [0xcbb6ae51eb69f0a86421462e52549c6bfab43d2e](https://etherscan.io/address/0xcbb6ae51eb69f0a86421462e52549c6bfab43d2e) | $9,321,183 | 31 | 19 | 0.0% | USDC/USDT |
| 3 | [0x6214f59748490c92424706a66c4f21f959909623](https://etherscan.io/address/0x6214f59748490c92424706a66c4f21f959909623) | $7,434,422 | 115 | 106 | 0.0% | USDC/USDT |
| 4 | [0x99b7a4af8b00b75dad637bca070dedf54011199b](https://etherscan.io/address/0x99b7a4af8b00b75dad637bca070dedf54011199b) | $6,878,383 | 81 | 69 | 0.0% | USDC/USDT |
| 5 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://bscscan.com/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $5,067,338 | 161 | 111 | 33.5% | USDC/USDT |
| 6 | [0x3763760eabe7a2a9231c9f91b2e856cb1eac7ecf](https://etherscan.io/address/0x3763760eabe7a2a9231c9f91b2e856cb1eac7ecf) | $3,060,728 | 32 | 28 | 0.0% | USDC/USDT |
| 7 | [0x41f6a54a627d31d7744cdf4a470cb3a32d6cb114](https://etherscan.io/address/0x41f6a54a627d31d7744cdf4a470cb3a32d6cb114) | $2,813,478 | 12 | 12 | 100.0% | USDC/USDT |
| 8 | [0x2bd72f8fb377337c9cc16da4dd2dd274537ffb82](https://etherscan.io/address/0x2bd72f8fb377337c9cc16da4dd2dd274537ffb82) | $2,660,828 | 4 | 4 | 100.0% | USDC/USDT |
| 9 | [0x280000f00c70cb9a08070ecb403c5b98de59ac8f](https://etherscan.io/address/0x280000f00c70cb9a08070ecb403c5b98de59ac8f) | $2,599,453 | 3 | 3 | 100.0% | USDC/USDT |
| 10 | [0xeee8aeefe1a12c7745cf092ae6107a712f273513](https://etherscan.io/address/0xeee8aeefe1a12c7745cf092ae6107a712f273513) | $2,451,117 | 5 | 1 | 0.0% | WETH/USDC |

## Interpretation

The top-volume cohort contains 232 addresses and accounts for 78.59% of estimated 24-hour pool turnover. Its entry cutoff is $155,319, compared with median wallet volume of $75.
Of 144,772 swaps, 144,772 have a USD estimate; 34,645 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,859 | 29,294 | 58,587 |
| Trading volume entry cutoff ≈ | $231,597 | $13,438 | $3,964 |
| Lifetime volume total ≈ | $13,083,114,183 | $14,362,790,589 | $14,578,091,656 |
| Volume in last 24h total ≈ | $211,991,633 | $234,107,741 | $236,331,561 |
| Lifetime volume median ≈ | $512,412 | $45,236 | $13,438 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 209 | 16 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 104 | 621 | 1045 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $4,752 | $2,336 | $1,527 |
| Lifetime deposits median, historical LPs only ≈ | $44,415 | $17,990 | $7,801 |

## Liquidity providers

Full LP history: complete. 7,879 historical owners; 4,335 owners with open shares; 4,333 positive, fully valued active portfolios.
Known active liquidity: $28,978,875. Cumulative deposits: $359,538,299; withdrawals: $330,921,532. Both token legs use synced spot quotes; repeated capital counts again in flows.
2 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $118,718 | 44 | 61.97% |
| Top 5% | $15,056 | 217 | 83.15% |
| Top 10% | $5,502 | 434 | 90.24% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $231,597 | 230 / 5,859 | 104 | $4,752 | $44,415 |
| Top 5% | $13,438 | 1,285 / 29,294 | 621 | $2,336 | $17,990 |
| Top 10% | $3,964 | 2,151 / 58,587 | 1,045 | $1,527 | $7,801 |

### LP snapshot verification

299 pools verified against pinned contract storage; 2,373 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26648466, 2026-12-17T07:08:23.000Z, hash 0x44814bf0ca280081d6c4be45bd7ed078b30f3a6d27880c673c7541b1be5f7c17.
- BNB Chain: block 139832244, 2026-12-17T07:20:42.000Z, hash 0xa237cbda8f56420bd44f8cc62df69409a725974fc58272f67fc7929aaf62c967.
- Robinhood: block 140137142, 2026-12-17T07:21:17.000Z, hash 0x9fe60412beb5ef46743ab0a1a12af37d7e9aca6253a57caf56ddbf9c585170cd.
