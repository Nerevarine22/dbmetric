# Metric trader analysis

Indexed cutoff: 2026-11-29T21:36:11.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 30,101 | 292,281 | $191,804,092 | 73.69% | 15.23% |
| 7d | 121,501 | 1,559,202 | $1,779,843,922 | 86.28% | 22.75% |
| all | 430,169 | 7,583,835 | $11,151,033,201 | 86.56% | 10.66% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x2e5ef37ade8afb712b8be858fec7389fe32857e2](https://etherscan.io/address/0x2e5ef37ade8afb712b8be858fec7389fe32857e2) | $5,123,689 | 46 | 33 | 84.8% | WETH/USDC |
| 2 | [0x171b88caa4c33fd6a97dd6aeb057b6b26ba56d58](https://bscscan.com/address/0x171b88caa4c33fd6a97dd6aeb057b6b26ba56d58) | $4,169,472 | 2,750 | 1,017 | 0.0% | ANTB/USDT |
| 3 | [0x638260cf240236b2714b59b1a18ddf06ee4b767b](https://etherscan.io/address/0x638260cf240236b2714b59b1a18ddf06ee4b767b) | $3,226,092 | 9 | 9 | 0.0% | USDC/USDT |
| 4 | [0x54e1d0283cbc300030b83cb1cec8c9f70db5e6e7](https://bscscan.com/address/0x54e1d0283cbc300030b83cb1cec8c9f70db5e6e7) | $2,928,183 | 1,439 | 648 | 0.0% | ANTB/USDT |
| 5 | [0xdf5efc8d625d7b8ef36e6b210322147a9a68cc42](https://bscscan.com/address/0xdf5efc8d625d7b8ef36e6b210322147a9a68cc42) | $2,622,563 | 534 | 287 | 0.0% | NVDAB/USDT |
| 6 | [0xbee7c5fd94c72067d1dd447a4b7f4bc7bbf7ccce](https://etherscan.io/address/0xbee7c5fd94c72067d1dd447a4b7f4bc7bbf7ccce) | $2,332,599 | 19 | 14 | 0.0% | WETH/USDC |
| 7 | [0x6109d1e3d8056a19841528ed7385fdbf92f17bde](https://bscscan.com/address/0x6109d1e3d8056a19841528ed7385fdbf92f17bde) | $2,260,552 | 3,047 | 1,357 | 0.0% | ANTB/USDT |
| 8 | [0x52bdecf278721dc919a1510bedd21a14c6cd1495](https://etherscan.io/address/0x52bdecf278721dc919a1510bedd21a14c6cd1495) | $2,209,234 | 18 | 12 | 100.0% | WETH/USDC |
| 9 | [0xd5e25a80c867f04318d28a0e10b12a2d4fd08c19](https://etherscan.io/address/0xd5e25a80c867f04318d28a0e10b12a2d4fd08c19) | $2,191,666 | 1 | 1 | 100.0% | USDC/USDT |
| 10 | [0x3fa13b6ddb62e562f5dfe621787da339e3d965b8](https://bscscan.com/address/0x3fa13b6ddb62e562f5dfe621787da339e3d965b8) | $2,145,188 | 3,276 | 1,035 | 0.0% | ANTB/USDT |

## Interpretation

The top-volume cohort contains 302 addresses and accounts for 73.69% of estimated 24-hour pool turnover. Its entry cutoff is $149,491, compared with median wallet volume of $59.
Of 292,281 swaps, 292,281 have a USD estimate; 35,624 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 4,302 | 21,509 | 43,017 |
| Trading volume entry cutoff ≈ | $267,133 | $16,053 | $4,873 |
| Lifetime volume total ≈ | $9,652,809,107 | $10,806,562,112 | $10,997,574,983 |
| Volume in last 24h total ≈ | $163,724,540 | $184,560,068 | $187,467,771 |
| Lifetime volume median ≈ | $521,625 | $56,132 | $16,053 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 264.5 | 18 | 10 |
| Active UTC days median | 14 | 4 | 2 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 89 | 606 | 1101 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $1,988 | $2,679 | $1,583 |
| Lifetime deposits median, historical LPs only ≈ | $32,953 | $15,995 | $7,837 |

## Liquidity providers

Full LP history: complete. 7,394 historical owners; 4,916 owners with open shares; 4,915 positive, fully valued active portfolios.
Known active liquidity: $32,880,242. Cumulative deposits: $309,582,624; withdrawals: $276,929,408. Both token legs use synced spot quotes; repeated capital counts again in flows.
1 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $115,492 | 50 | 58.80% |
| Top 5% | $16,060 | 246 | 82.43% |
| Top 10% | $5,949 | 492 | 89.85% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $267,133 | 167 / 4,302 | 89 | $1,988 | $32,953 |
| Top 5% | $16,053 | 1,018 / 21,509 | 606 | $2,679 | $15,995 |
| Top 10% | $4,873 | 1,761 / 43,017 | 1,101 | $1,583 | $7,837 |

### LP snapshot verification

238 pools verified against pinned contract storage; 1,810 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26523642, 2026-11-29T21:36:11.000Z, hash 0x0b795f05bd8470d4095d05785b00d6b10ca57ca7001ff607399e48dcbb880440.
- BNB Chain: block 136497111, 2026-11-29T21:48:20.000Z, hash 0x91d4878e9721abd52a8d47e60a958a17a36f50660f50800acf086cb8296f8372.
- Robinhood: block 126046685, 2026-11-29T21:48:54.000Z, hash 0x57b8629df62a6f74af94667c2c9991229a5ac9e77bb9c5d5f78778e3cedde763.
