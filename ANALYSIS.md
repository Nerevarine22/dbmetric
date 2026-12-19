# Metric trader analysis

Indexed cutoff: 2026-12-19T14:00:47.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 25,325 | 176,712 | $172,923,332 | 70.60% | 20.17% |
| 7d | 111,461 | 1,129,966 | $1,274,988,884 | 85.87% | 20.14% |
| all | 604,271 | 10,986,005 | $15,208,056,901 | 88.72% | 9.72% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $11,883,871 | 28 | 28 | 78.6% | USDC/USDT |
| 2 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $3,291,481 | 14 | 14 | 0.0% | USDC/USDT |
| 3 | [0x4219cda0b930e73f8e4f507365d9072dcbf4b685](https://robinhoodchain.blockscout.com/address/0x4219cda0b930e73f8e4f507365d9072dcbf4b685) | $3,236,796 | 48 | 48 | 0.0% | WETH/USDG |
| 4 | [0xe39031f2037c0545ec5f1ded9e3d477064500dff](https://etherscan.io/address/0xe39031f2037c0545ec5f1ded9e3d477064500dff) | $2,897,137 | 71 | 56 | 0.0% | USDC/USDT |
| 5 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $2,660,412 | 156 | 127 | 0.0% | USDC/USDT |
| 6 | [0x777cc339592d1949af3fd355f8df408472171e21](https://etherscan.io/address/0x777cc339592d1949af3fd355f8df408472171e21) | $2,455,667 | 281 | 97 | 0.0% | WETH/USDC |
| 7 | [0x99b7a4af8b00b75dad637bca070dedf54011199b](https://etherscan.io/address/0x99b7a4af8b00b75dad637bca070dedf54011199b) | $2,256,300 | 64 | 54 | 0.0% | USDC/USDT |
| 8 | [0xcbb6ae51eb69f0a86421462e52549c6bfab43d2e](https://etherscan.io/address/0xcbb6ae51eb69f0a86421462e52549c6bfab43d2e) | $2,235,395 | 33 | 19 | 0.0% | USDC/USDT |
| 9 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://bscscan.com/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $2,042,543 | 161 | 112 | 37.9% | USDC/USDT |
| 10 | [0x3763760eabe7a2a9231c9f91b2e856cb1eac7ecf](https://etherscan.io/address/0x3763760eabe7a2a9231c9f91b2e856cb1eac7ecf) | $1,916,478 | 27 | 27 | 0.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 254 addresses and accounts for 70.60% of estimated 24-hour pool turnover. Its entry cutoff is $114,080, compared with median wallet volume of $101.
Of 176,712 swaps, 176,712 have a USD estimate; 42,615 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 6,043 | 30,214 | 60,428 |
| Trading volume entry cutoff ≈ | $229,145 | $13,364 | $3,931 |
| Lifetime volume total ≈ | $13,492,687,131 | $14,806,373,574 | $15,027,049,212 |
| Volume in last 24h total ≈ | $140,939,815 | $165,975,487 | $169,319,957 |
| Lifetime volume median ≈ | $514,544 | $45,627 | $13,363 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 206 | 16 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 104 | 622 | 1040 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $5,146 | $2,413 | $1,416 |
| Lifetime deposits median, historical LPs only ≈ | $45,587 | $18,400 | $8,030 |

## Liquidity providers

Full LP history: complete. 7,985 historical owners; 4,296 owners with open shares; 4,293 positive, fully valued active portfolios.
Known active liquidity: $30,806,197. Cumulative deposits: $374,380,414; withdrawals: $344,566,518. Both token legs use synced spot quotes; repeated capital counts again in flows.
3 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $107,896 | 43 | 64.02% |
| Top 5% | $15,124 | 215 | 83.99% |
| Top 10% | $5,752 | 430 | 90.64% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $229,145 | 234 / 6,043 | 104 | $5,146 | $45,587 |
| Top 5% | $13,364 | 1,312 / 30,214 | 622 | $2,413 | $18,400 |
| Top 10% | $3,931 | 2,195 / 60,428 | 1,040 | $1,416 | $8,030 |

### LP snapshot verification

313 pools verified against pinned contract storage; 2,485 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26664870, 2026-12-19T14:00:47.000Z, hash 0x841db7682716725b3b3630f30d43c074f66efab9e154093ae0dc325eee31b646.
- BNB Chain: block 140271005, 2026-12-19T14:12:58.000Z, hash 0xf20203efa245b347110983763ba37cb32c871f0b8aa91e4ec5ba4574afc2b36f.
- Robinhood: block 141959065, 2026-12-19T14:13:34.000Z, hash 0xd1e39ca83918881203e9857a81c88eee9c671662cb99e191002a35bc5a704eb4.
