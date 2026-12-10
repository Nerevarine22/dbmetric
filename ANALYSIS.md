# Metric trader analysis

Indexed cutoff: 2026-12-10T06:43:23.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 23,184 | 141,550 | $140,755,772 | 71.21% | 21.34% |
| 7d | 106,185 | 1,096,583 | $1,591,966,213 | 84.82% | 15.82% |
| all | 525,916 | 9,498,900 | $13,628,159,796 | 88.01% | 9.83% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $5,879,969 | 20 | 20 | 0.0% | USDC/USDT |
| 2 | [0x6214f59748490c92424706a66c4f21f959909623](https://etherscan.io/address/0x6214f59748490c92424706a66c4f21f959909623) | $5,872,701 | 20 | 20 | 0.0% | USDC/USDT |
| 3 | [0xa98102c6898162511b268260a9364bbf7e0f2567](https://etherscan.io/address/0xa98102c6898162511b268260a9364bbf7e0f2567) | $4,060,172 | 41 | 41 | 0.0% | USDC/USDT |
| 4 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $2,526,937 | 2,538 | 2,125 | 0.0% | USDC/USDT |
| 5 | [0x2ee7a685bedf18bb2667e4cd7848595e92d68587](https://etherscan.io/address/0x2ee7a685bedf18bb2667e4cd7848595e92d68587) | $2,524,426 | 5 | 5 | 100.0% | USDC/USDT |
| 6 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://bscscan.com/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $2,036,594 | 225 | 149 | 87.1% | USDC/USDT |
| 7 | [0xba2e1a61aa596cc0f4d3335393fadd4bfde57332](https://etherscan.io/address/0xba2e1a61aa596cc0f4d3335393fadd4bfde57332) | $1,949,807 | 2 | 2 | 0.0% | USDC/USDT |
| 8 | [0x5c3593481cba011737e36ded62f1797c9f6afce1](https://etherscan.io/address/0x5c3593481cba011737e36ded62f1797c9f6afce1) | $1,912,354 | 72 | 56 | 91.7% | WBTC/USDC |
| 9 | [0xbee584df29c8223df7347ada7d4de76175efcccf](https://etherscan.io/address/0xbee584df29c8223df7347ada7d4de76175efcccf) | $1,641,199 | 34 | 25 | 0.0% | WETH/USDC |
| 10 | [0x68e7e72938db36a5cbbca7b52c71dbbaadfb8264](https://etherscan.io/address/0x68e7e72938db36a5cbbca7b52c71dbbaadfb8264) | $1,638,797 | 14 | 9 | 0.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 232 addresses and accounts for 71.21% of estimated 24-hour pool turnover. Its entry cutoff is $108,123, compared with median wallet volume of $66.
Of 141,550 swaps, 141,550 have a USD estimate; 51,195 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,260 | 26,296 | 52,592 |
| Trading volume entry cutoff ≈ | $246,656 | $14,597 | $4,333 |
| Lifetime volume total ≈ | $11,994,526,861 | $13,247,636,120 | $13,457,559,575 |
| Volume in last 24h total ≈ | $115,654,431 | $135,025,861 | $137,753,985 |
| Lifetime volume median ≈ | $507,740 | $49,617 | $14,597 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 223 | 17 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 95 | 593 | 1049 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $2,255 | $2,333 | $1,544 |
| Lifetime deposits median, historical LPs only ≈ | $39,707 | $17,444 | $7,879 |

## Liquidity providers

Full LP history: complete. 7,714 historical owners; 4,445 owners with open shares; 4,441 positive, fully valued active portfolios.
Known active liquidity: $27,904,147. Cumulative deposits: $339,194,385; withdrawals: $311,560,463. Both token legs use synced spot quotes; repeated capital counts again in flows.
4 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $98,586 | 45 | 60.58% |
| Top 5% | $14,782 | 223 | 82.59% |
| Top 10% | $5,239 | 445 | 89.80% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $246,656 | 207 / 5,260 | 95 | $2,255 | $39,707 |
| Top 5% | $14,597 | 1,185 / 26,296 | 593 | $2,333 | $17,444 |
| Top 10% | $4,333 | 2,013 / 52,592 | 1,049 | $1,544 | $7,879 |

### LP snapshot verification

277 pools verified against pinned contract storage; 2,165 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26598077, 2026-12-10T06:43:23.000Z, hash 0x446ebe1419fa0bac7f2c688fa78e4e6813c90864b334c43ad3ef17a145768bf5.
- BNB Chain: block 138486171, 2026-12-10T06:55:37.000Z, hash 0x417bcc97549603c90d055dba25a0d892f392597bb0d5905209bf1896ab494351.
- Robinhood: block 134522129, 2026-12-10T06:56:12.000Z, hash 0xf4c709b94010058e57fbeff88eea7b474ed8bac4408f5fda01152732d3d6235c.
