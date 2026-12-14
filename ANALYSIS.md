# Metric trader analysis

Indexed cutoff: 2026-12-14T04:55:47.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 25,637 | 151,280 | $89,892,309 | 75.76% | 20.20% |
| 7d | 108,224 | 1,005,471 | $968,722,885 | 85.37% | 17.29% |
| all | 560,202 | 10,092,306 | $14,071,590,951 | 88.41% | 9.63% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x555ce236c0220695b68341bc48c68d52210cc35b](https://robinhoodchain.blockscout.com/address/0x555ce236c0220695b68341bc48c68d52210cc35b) | $3,960,075 | 51 | 45 | 68.6% | USDC/USDT |
| 2 | [0x5c3593481cba011737e36ded62f1797c9f6afce1](https://etherscan.io/address/0x5c3593481cba011737e36ded62f1797c9f6afce1) | $3,333,502 | 62 | 46 | 93.5% | USDC/USDT |
| 3 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $1,903,906 | 4 | 4 | 0.0% | USDC/USDT |
| 4 | [0x1b2e668df159c7e06fec46bfc5949d0f7029ec04](https://etherscan.io/address/0x1b2e668df159c7e06fec46bfc5949d0f7029ec04) | $1,752,526 | 6 | 3 | 0.0% | USDC/USDT |
| 5 | [0xef8afb58887f84ccb6910fa9fb7db3dd2671ab7a](https://bscscan.com/address/0xef8afb58887f84ccb6910fa9fb7db3dd2671ab7a) | $1,661,855 | 2,426 | 2,426 | 100.0% | USDC/USDT |
| 6 | [0x3343e4e6f90a316b35cf672786e7f74a6e68eeba](https://etherscan.io/address/0x3343e4e6f90a316b35cf672786e7f74a6e68eeba) | $1,322,014 | 1 | 1 | 0.0% | USDC/USDT |
| 7 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $1,161,569 | 2,809 | 2,337 | 0.0% | WBNB/USDT |
| 8 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://bscscan.com/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $1,047,624 | 89 | 71 | 66.3% | USDC/USDT |
| 9 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $1,023,072 | 152 | 127 | 0.0% | USDC/USDT |
| 10 | [0x0dc6672a7edcc724310e5707c2094d70a6993eaf](https://etherscan.io/address/0x0dc6672a7edcc724310e5707c2094d70a6993eaf) | $987,743 | 6 | 6 | 0.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 257 addresses and accounts for 75.76% of estimated 24-hour pool turnover. Its entry cutoff is $56,296, compared with median wallet volume of $58.
Of 151,280 swaps, 151,280 have a USD estimate; 29,148 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,603 | 28,011 | 56,021 |
| Trading volume entry cutoff ≈ | $235,578 | $13,668 | $4,052 |
| Lifetime volume total ≈ | $12,440,257,852 | $13,689,546,546 | $13,899,732,509 |
| Volume in last 24h total ≈ | $74,365,640 | $84,796,257 | $86,839,357 |
| Lifetime volume median ≈ | $501,888 | $46,106 | $13,668 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 214 | 16 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 99 | 600 | 1014 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $4,629 | $2,354 | $1,472 |
| Lifetime deposits median, historical LPs only ≈ | $42,029 | $17,744 | $7,787 |

## Liquidity providers

Full LP history: complete. 7,790 historical owners; 4,337 owners with open shares; 4,335 positive, fully valued active portfolios.
Known active liquidity: $27,917,758. Cumulative deposits: $350,714,384; withdrawals: $323,037,678. Both token legs use synced spot quotes; repeated capital counts again in flows.
2 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $99,977 | 44 | 61.51% |
| Top 5% | $14,674 | 217 | 83.00% |
| Top 10% | $5,282 | 434 | 90.07% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $235,578 | 225 / 5,603 | 99 | $4,629 | $42,029 |
| Top 5% | $13,668 | 1,250 / 28,011 | 600 | $2,354 | $17,744 |
| Top 10% | $4,052 | 2,099 / 56,021 | 1,014 | $1,472 | $7,787 |

### LP snapshot verification

284 pools verified against pinned contract storage; 2,266 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26626262, 2026-12-14T04:55:47.000Z, hash 0xedb7a98e068408dc821d8d0f87a90f15764e8007a36b18a74b9f7f9e65fd6c0e.
- BNB Chain: block 139239116, 2026-12-14T05:08:00.000Z, hash 0xbc48ad159aa4ae970c6fd60857cb5992bdb5494631a941daf77b7532ec29551e.
- Robinhood: block 137605489, 2026-12-14T05:08:34.000Z, hash 0xc986a1e6fb1fb635c6a010efe0e48700959874376f17ba89d011b6d6ddc8f1d1.
