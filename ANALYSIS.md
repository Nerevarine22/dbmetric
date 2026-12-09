# Metric trader analysis

Indexed cutoff: 2026-12-09T16:33:35.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 22,665 | 137,774 | $146,778,305 | 72.48% | 20.02% |
| 7d | 110,530 | 1,153,681 | $1,703,728,559 | 85.59% | 14.91% |
| all | 522,580 | 9,427,414 | $13,557,991,827 | 88.00% | 9.87% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x6214f59748490c92424706a66c4f21f959909623](https://etherscan.io/address/0x6214f59748490c92424706a66c4f21f959909623) | $5,024,184 | 20 | 20 | 0.0% | USDC/USDT |
| 2 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $4,143,858 | 14 | 14 | 0.0% | USDC/USDT |
| 3 | [0x3a2db3c1fc55e855acd3267fb18e71a0d5506667](https://robinhoodchain.blockscout.com/address/0x3a2db3c1fc55e855acd3267fb18e71a0d5506667) | $4,065,106 | 35 | 33 | 100.0% | USDC/USDT |
| 4 | [0xa98102c6898162511b268260a9364bbf7e0f2567](https://etherscan.io/address/0xa98102c6898162511b268260a9364bbf7e0f2567) | $3,104,609 | 25 | 25 | 0.0% | USDC/USDT |
| 5 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://robinhoodchain.blockscout.com/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $2,528,738 | 230 | 140 | 79.6% | USDC/USDT |
| 6 | [0x8542f5820e5e42d8ba5ed6c2edf185cdb0abcac4](https://robinhoodchain.blockscout.com/address/0x8542f5820e5e42d8ba5ed6c2edf185cdb0abcac4) | $2,291,739 | 7,520 | 7,520 | 0.0% | WETH/USDG |
| 7 | [0x5c3593481cba011737e36ded62f1797c9f6afce1](https://etherscan.io/address/0x5c3593481cba011737e36ded62f1797c9f6afce1) | $2,279,693 | 122 | 89 | 93.4% | WBTC/USDC |
| 8 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $2,117,516 | 2,315 | 1,939 | 0.0% | USDC/USDT |
| 9 | [0xba2e1a61aa596cc0f4d3335393fadd4bfde57332](https://etherscan.io/address/0xba2e1a61aa596cc0f4d3335393fadd4bfde57332) | $2,051,782 | 2 | 2 | 0.0% | USDC/USDT |
| 10 | [0x842f821739d0b25a5c009ca3097b4dcb2d9ca6cf](https://etherscan.io/address/0x842f821739d0b25a5c009ca3097b4dcb2d9ca6cf) | $1,775,052 | 8 | 4 | 100.0% | WETH/USDC |

## Interpretation

The top-volume cohort contains 227 addresses and accounts for 72.48% of estimated 24-hour pool turnover. Its entry cutoff is $111,875, compared with median wallet volume of $61.
Of 137,774 swaps, 137,774 have a USD estimate; 48,456 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,226 | 26,129 | 52,258 |
| Trading volume entry cutoff ≈ | $246,789 | $14,631 | $4,342 |
| Lifetime volume total ≈ | $11,931,035,886 | $13,179,171,935 | $13,388,122,067 |
| Volume in last 24h total ≈ | $122,436,962 | $141,676,171 | $144,050,951 |
| Lifetime volume median ≈ | $507,740 | $49,781 | $14,630 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 223 | 17 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 94 | 595 | 1061 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $4,577 | $2,529 | $1,568 |
| Lifetime deposits median, historical LPs only ≈ | $44,268 | $17,434 | $7,923 |

## Liquidity providers

Full LP history: complete. 7,700 historical owners; 4,475 owners with open shares; 4,473 positive, fully valued active portfolios.
Known active liquidity: $28,105,622. Cumulative deposits: $339,397,798; withdrawals: $311,644,369. Both token legs use synced spot quotes; repeated capital counts again in flows.
2 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $99,970 | 45 | 60.36% |
| Top 5% | $14,852 | 224 | 82.59% |
| Top 10% | $5,355 | 448 | 89.78% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $246,789 | 205 / 5,226 | 94 | $4,577 | $44,268 |
| Top 5% | $14,631 | 1,179 / 26,129 | 595 | $2,529 | $17,434 |
| Top 10% | $4,342 | 2,004 / 52,258 | 1,061 | $1,568 | $7,923 |

### LP snapshot verification

267 pools verified against pinned contract storage; 2,156 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26593843, 2026-12-09T16:33:35.000Z, hash 0xbd4fbcc99ad819786e7935610192f7e800d7db5c12cf63a59f7b9d2f55b5c769.
- BNB Chain: block 138372916, 2026-12-09T16:45:55.000Z, hash 0x6edcc8efaf76be6e814b41004773fd593c787d2006e97854ed4c1b8261f6e6d3.
- Robinhood: block 134040510, 2026-12-09T16:46:30.000Z, hash 0x4b16101e737da97ea57a28075e4ea7435206b218e08e510c7de156a35fec08e9.
