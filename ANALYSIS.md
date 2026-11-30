# Metric trader analysis

Indexed cutoff: 2026-11-30T03:17:23.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 31,626 | 339,667 | $232,655,548 | 73.59% | 13.57% |
| 7d | 122,704 | 1,580,025 | $1,772,602,649 | 86.36% | 22.98% |
| all | 432,756 | 7,670,687 | $11,221,739,334 | 86.60% | 10.65% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x2e5ef37ade8afb712b8be858fec7389fe32857e2](https://bscscan.com/address/0x2e5ef37ade8afb712b8be858fec7389fe32857e2) | $5,386,603 | 50 | 34 | 74.0% | WETH/USDC |
| 2 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $5,178,712 | 15 | 15 | 100.0% | USDC/USDT |
| 3 | [0x638260cf240236b2714b59b1a18ddf06ee4b767b](https://etherscan.io/address/0x638260cf240236b2714b59b1a18ddf06ee4b767b) | $3,974,075 | 14 | 14 | 0.0% | USDC/USDT |
| 4 | [0x171b88caa4c33fd6a97dd6aeb057b6b26ba56d58](https://bscscan.com/address/0x171b88caa4c33fd6a97dd6aeb057b6b26ba56d58) | $3,103,910 | 2,895 | 713 | 0.0% | ANTB/USDT |
| 5 | [0xdf5efc8d625d7b8ef36e6b210322147a9a68cc42](https://bscscan.com/address/0xdf5efc8d625d7b8ef36e6b210322147a9a68cc42) | $2,769,250 | 601 | 305 | 0.0% | NVDAB/USDT |
| 6 | [0x26de5022701d96c36d47f33b1d1a1c48032b1e00](https://robinhoodchain.blockscout.com/address/0x26de5022701d96c36d47f33b1d1a1c48032b1e00) | $2,324,030 | 68 | 68 | 0.0% | WETH/USDG |
| 7 | [0x6109d1e3d8056a19841528ed7385fdbf92f17bde](https://bscscan.com/address/0x6109d1e3d8056a19841528ed7385fdbf92f17bde) | $2,258,908 | 3,043 | 1,353 | 0.0% | ANTB/USDT |
| 8 | [0x52bdecf278721dc919a1510bedd21a14c6cd1495](https://etherscan.io/address/0x52bdecf278721dc919a1510bedd21a14c6cd1495) | $2,209,234 | 18 | 12 | 100.0% | WETH/USDC |
| 9 | [0xd5e25a80c867f04318d28a0e10b12a2d4fd08c19](https://etherscan.io/address/0xd5e25a80c867f04318d28a0e10b12a2d4fd08c19) | $2,191,666 | 1 | 1 | 100.0% | USDC/USDT |
| 10 | [0xbee7c5fd94c72067d1dd447a4b7f4bc7bbf7ccce](https://etherscan.io/address/0xbee7c5fd94c72067d1dd447a4b7f4bc7bbf7ccce) | $2,174,965 | 21 | 17 | 0.0% | WETH/USDC |

## Interpretation

The top-volume cohort contains 317 addresses and accounts for 73.59% of estimated 24-hour pool turnover. Its entry cutoff is $167,148, compared with median wallet volume of $66.
Of 339,667 swaps, 339,667 have a USD estimate; 41,846 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 4,328 | 21,638 | 43,276 |
| Trading volume entry cutoff ≈ | $267,387 | $15,996 | $4,850 |
| Lifetime volume total ≈ | $9,718,240,877 | $10,876,639,361 | $11,067,982,287 |
| Volume in last 24h total ≈ | $200,183,862 | $224,702,170 | $227,911,673 |
| Lifetime volume median ≈ | $523,050 | $55,934 | $15,996 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 268.5 | 18 | 10 |
| Active UTC days median | 14 | 4 | 2 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 89 | 612 | 1101 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $1,988 | $2,774 | $1,613 |
| Lifetime deposits median, historical LPs only ≈ | $33,005 | $15,994 | $7,846 |

## Liquidity providers

Full LP history: complete. 7,404 historical owners; 4,915 owners with open shares; 4,914 positive, fully valued active portfolios.
Known active liquidity: $33,316,298. Cumulative deposits: $312,337,970; withdrawals: $279,328,746. Both token legs use synced spot quotes; repeated capital counts again in flows.
1 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $115,104 | 50 | 59.20% |
| Top 5% | $16,235 | 246 | 82.52% |
| Top 10% | $5,997 | 492 | 89.91% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $267,387 | 167 / 4,328 | 89 | $1,988 | $33,005 |
| Top 5% | $15,996 | 1,026 / 21,638 | 612 | $2,774 | $15,994 |
| Top 10% | $4,850 | 1,768 / 43,276 | 1,101 | $1,613 | $7,846 |

### LP snapshot verification

241 pools verified against pinned contract storage; 1,815 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26525344, 2026-11-30T03:17:23.000Z, hash 0xb190b9d3456153f8d1564019aa5ce58d1b3c6b85c3760e41690fd0f81c844257.
- BNB Chain: block 136542607, 2026-11-30T03:29:37.000Z, hash 0x504ba5b50c42d5b6bd9726f97aee67ed55d41ca69af53a88ef2f25489b5c6035.
- Robinhood: block 126230005, 2026-11-30T03:30:11.000Z, hash 0xa743a85126397b46643edd45d4c5205f6f9081e3222d9f759e354079e843cd5c.
