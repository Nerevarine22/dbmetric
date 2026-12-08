# Metric trader analysis

Indexed cutoff: 2026-12-08T04:51:59.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 21,631 | 132,787 | $230,441,240 | 72.87% | 21.13% |
| 7d | 119,918 | 1,269,154 | $1,760,936,663 | 86.22% | 14.52% |
| all | 510,342 | 9,219,306 | $13,332,935,617 | 87.91% | 9.94% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0xf6d7c5b12ad519b7dde5dd54b188066df80bc253](https://etherscan.io/address/0xf6d7c5b12ad519b7dde5dd54b188066df80bc253) | $11,302,906 | 116 | 63 | 0.0% | USDC/USDT |
| 2 | [0x6214f59748490c92424706a66c4f21f959909623](https://etherscan.io/address/0x6214f59748490c92424706a66c4f21f959909623) | $8,318,701 | 48 | 47 | 0.0% | USDC/USDT |
| 3 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $6,753,055 | 25 | 25 | 0.0% | USDC/USDT |
| 4 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $4,410,736 | 183 | 161 | 0.0% | USDC/USDT |
| 5 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $4,357,546 | 2,247 | 1,755 | 0.0% | USDC/USDT |
| 6 | [0xad68296a8076a7d64344fdace8e32fe038c15c33](https://etherscan.io/address/0xad68296a8076a7d64344fdace8e32fe038c15c33) | $3,799,946 | 116 | 60 | 0.0% | USDC/USDT |
| 7 | [0x2819070ed008633a8fc6c642144b14861516c5d2](https://etherscan.io/address/0x2819070ed008633a8fc6c642144b14861516c5d2) | $3,035,583 | 15 | 14 | 0.0% | USDC/USDT |
| 8 | [0x787d3f89ea90bc37fb854bf301046ed1d859db9e](https://etherscan.io/address/0x787d3f89ea90bc37fb854bf301046ed1d859db9e) | $2,290,037 | 14 | 9 | 0.0% | USDC/USDT |
| 9 | [0x5da653887e24138ed983e906599a219daf596617](https://robinhoodchain.blockscout.com/address/0x5da653887e24138ed983e906599a219daf596617) | $2,246,124 | 2,035 | 2,035 | 0.0% | WETH/USDG |
| 10 | [0xa1dc78095fa86d9ae2dc9207d4ddc670ec734361](https://etherscan.io/address/0xa1dc78095fa86d9ae2dc9207d4ddc670ec734361) | $2,185,802 | 72 | 64 | 0.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 217 addresses and accounts for 72.87% of estimated 24-hour pool turnover. Its entry cutoff is $209,120, compared with median wallet volume of $69.
Of 132,787 swaps, 132,787 have a USD estimate; 41,186 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,104 | 25,518 | 51,035 |
| Trading volume entry cutoff ≈ | $249,316 | $14,839 | $4,413 |
| Lifetime volume total ≈ | $11,721,419,048 | $12,957,060,625 | $13,164,287,260 |
| Volume in last 24h total ≈ | $203,319,935 | $224,399,373 | $227,517,490 |
| Lifetime volume median ≈ | $512,705 | $50,102 | $14,839 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 227 | 17 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 95 | 600 | 1075 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $3,532 | $2,410 | $1,505 |
| Lifetime deposits median, historical LPs only ≈ | $39,839 | $17,150 | $7,755 |

## Liquidity providers

Full LP history: complete. 7,648 historical owners; 4,506 owners with open shares; 4,502 positive, fully valued active portfolios.
Known active liquidity: $26,870,995. Cumulative deposits: $328,425,843; withdrawals: $301,689,704. Both token legs use synced spot quotes; repeated capital counts again in flows.
4 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $95,305 | 46 | 59.34% |
| Top 5% | $14,684 | 226 | 82.06% |
| Top 10% | $5,158 | 451 | 89.43% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $249,316 | 201 / 5,104 | 95 | $3,532 | $39,839 |
| Top 5% | $14,839 | 1,161 / 25,518 | 600 | $2,410 | $17,150 |
| Top 10% | $4,413 | 1,977 / 51,035 | 1,075 | $1,505 | $7,755 |

### LP snapshot verification

265 pools verified against pinned contract storage; 2,098 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26583230, 2026-12-08T04:51:59.000Z, hash 0x00ba9a4ba859917c45068a448cf3c7aa81935845815bc094ac84d829127c0246.
- BNB Chain: block 138087559, 2026-12-08T05:04:08.000Z, hash 0x972d3748c12e5e315829934ede41fc76804be743230b5f58032a88e133aa2943.
- Robinhood: block 132819766, 2026-12-08T05:04:42.000Z, hash 0x9e74ac1d9e27d6f90979051299d050ec4e523775ac0f20d24ef37ced87953552.
