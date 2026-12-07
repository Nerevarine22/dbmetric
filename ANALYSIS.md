# Metric trader analysis

Indexed cutoff: 2026-12-07T03:19:59.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 19,811 | 129,581 | $113,930,589 | 67.07% | 17.09% |
| 7d | 126,585 | 1,405,768 | $1,871,000,931 | 86.98% | 15.46% |
| all | 502,325 | 9,076,869 | $13,092,836,834 | 87.82% | 10.01% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x5da653887e24138ed983e906599a219daf596617](https://robinhoodchain.blockscout.com/address/0x5da653887e24138ed983e906599a219daf596617) | $3,271,392 | 3,074 | 3,074 | 0.0% | WETH/USDG |
| 2 | [0xf6d7c5b12ad519b7dde5dd54b188066df80bc253](https://etherscan.io/address/0xf6d7c5b12ad519b7dde5dd54b188066df80bc253) | $2,063,524 | 46 | 11 | 0.0% | USDC/USDT |
| 3 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $1,964,739 | 2,752 | 2,286 | 0.0% | USDC/USDT |
| 4 | [0x7faeaecccfbc74c18d8d1ae4c07f33d320cc083e](https://etherscan.io/address/0x7faeaecccfbc74c18d8d1ae4c07f33d320cc083e) | $1,940,035 | 43 | 37 | 0.0% | USDC/USDT |
| 5 | [0xa1dc78095fa86d9ae2dc9207d4ddc670ec734361](https://etherscan.io/address/0xa1dc78095fa86d9ae2dc9207d4ddc670ec734361) | $1,875,560 | 66 | 62 | 0.0% | USDC/USDT |
| 6 | [0x516ecc7e24c953aec27da8ae645b605bc8ed74e6](https://etherscan.io/address/0x516ecc7e24c953aec27da8ae645b605bc8ed74e6) | $1,782,403 | 43 | 42 | 0.0% | USDC/USDT |
| 7 | [0x6b063481f8216b5624ec496dd72376bef00faffd](https://etherscan.io/address/0x6b063481f8216b5624ec496dd72376bef00faffd) | $1,751,610 | 6 | 6 | 100.0% | WETH/USDC |
| 8 | [0x5d1c00b0c10d2a4cf4c0ecaf091ee6d4f4f70c4a](https://etherscan.io/address/0x5d1c00b0c10d2a4cf4c0ecaf091ee6d4f4f70c4a) | $1,657,335 | 28 | 25 | 0.0% | USDC/USDT |
| 9 | [0xd0a6db95f52d2a0285bf2f920c9bd527407b47a8](https://etherscan.io/address/0xd0a6db95f52d2a0285bf2f920c9bd527407b47a8) | $1,650,409 | 8 | 8 | 100.0% | WETH/USDC |
| 10 | [0x075004b28f3994eb7484f62d700a22b7e91f2a10](https://etherscan.io/address/0x075004b28f3994eb7484f62d700a22b7e91f2a10) | $1,515,910 | 13 | 13 | 0.0% | WETH/USDC |

## Interpretation

The top-volume cohort contains 199 addresses and accounts for 67.07% of estimated 24-hour pool turnover. Its entry cutoff is $100,335, compared with median wallet volume of $74.
Of 129,581 swaps, 129,581 have a USD estimate; 39,422 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,024 | 25,117 | 50,233 |
| Trading volume entry cutoff ≈ | $250,460 | $14,893 | $4,445 |
| Lifetime volume total ≈ | $11,497,919,902 | $12,720,770,452 | $12,925,833,978 |
| Volume in last 24h total ≈ | $94,217,063 | $108,852,628 | $111,315,562 |
| Lifetime volume median ≈ | $517,304 | $50,261 | $14,893 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 231.5 | 17 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 99 | 595 | 1068 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $2,520 | $2,527 | $1,513 |
| Lifetime deposits median, historical LPs only ≈ | $44,328 | $16,848 | $7,801 |

## Liquidity providers

Full LP history: complete. 7,631 historical owners; 4,570 owners with open shares; 4,566 positive, fully valued active portfolios.
Known active liquidity: $27,090,348. Cumulative deposits: $327,502,760; withdrawals: $300,669,906. Both token legs use synced spot quotes; repeated capital counts again in flows.
4 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $88,935 | 46 | 59.46% |
| Top 5% | $14,918 | 229 | 81.80% |
| Top 10% | $5,208 | 457 | 89.44% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $250,460 | 199 / 5,024 | 99 | $2,520 | $44,328 |
| Top 5% | $14,893 | 1,141 / 25,117 | 595 | $2,527 | $16,848 |
| Top 10% | $4,445 | 1,956 / 50,233 | 1,068 | $1,513 | $7,801 |

### LP snapshot verification

261 pools verified against pinned contract storage; 2,068 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26575606, 2026-12-07T03:19:59.000Z, hash 0x8df33e39624ab567f172eb5a69851cba4e3fcfffb3261c1eb98ebbe9f04b67c6.
- BNB Chain: block 137883388, 2026-12-07T03:32:14.000Z, hash 0xed3d42922223f48f13153d49c460ca42daf502637fbf26b36c9a29717eb15e5a.
- Robinhood: block 131948891, 2026-12-07T03:32:48.000Z, hash 0xc876e58ea698b8225dc75b676f213b362ead99b1d7e82337075b14809bbd933f.
