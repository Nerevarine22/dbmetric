# Metric trader analysis

Indexed cutoff: 2026-12-03T04:51:35.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 32,166 | 202,517 | $233,520,232 | 78.52% | 24.87% |
| 7d | 133,338 | 1,625,610 | $1,613,793,165 | 87.57% | 20.98% |
| all | 469,616 | 8,370,281 | $11,987,407,817 | 87.36% | 10.48% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0xf6d7c5b12ad519b7dde5dd54b188066df80bc253](https://etherscan.io/address/0xf6d7c5b12ad519b7dde5dd54b188066df80bc253) | $10,948,715 | 71 | 55 | 0.0% | USDC/USDT |
| 2 | [0x52bdecf278721dc919a1510bedd21a14c6cd1495](https://bscscan.com/address/0x52bdecf278721dc919a1510bedd21a14c6cd1495) | $6,967,843 | 29 | 25 | 100.0% | WBNB/USDT |
| 3 | [0xdebc13171403cc4c6ed9aa852f5ed492b7e2f091](https://etherscan.io/address/0xdebc13171403cc4c6ed9aa852f5ed492b7e2f091) | $6,087,219 | 6 | 4 | 100.0% | USDC/USDT |
| 4 | [0xe2f72d68f9db3b6f4ed442318b0eee9ebad2684c](https://bscscan.com/address/0xe2f72d68f9db3b6f4ed442318b0eee9ebad2684c) | $5,473,253 | 313 | 313 | 100.0% | USDC/USDT |
| 5 | [0x4f3688fc742e6aad7970120a20e4c537959a9e4e](https://bscscan.com/address/0x4f3688fc742e6aad7970120a20e4c537959a9e4e) | $5,140,149 | 311 | 311 | 100.0% | USDC/USDT |
| 6 | [0x5ae90d59f100692f24b0f72acd99b7dc223046cc](https://bscscan.com/address/0x5ae90d59f100692f24b0f72acd99b7dc223046cc) | $5,035,400 | 298 | 298 | 100.0% | USDC/USDT |
| 7 | [0x47ff802449c24c80a3ec4d193f13c27051a7e27c](https://bscscan.com/address/0x47ff802449c24c80a3ec4d193f13c27051a7e27c) | $4,920,296 | 337 | 337 | 100.0% | USDC/USDT |
| 8 | [0xb583dbf908fef2437072391188b687e1c3dc4655](https://bscscan.com/address/0xb583dbf908fef2437072391188b687e1c3dc4655) | $4,564,063 | 342 | 342 | 100.0% | USDC/USDT |
| 9 | [0x525abc3bbb2230909281cd8588aaf1072c8189c1](https://bscscan.com/address/0x525abc3bbb2230909281cd8588aaf1072c8189c1) | $4,554,821 | 321 | 321 | 100.0% | USDC/USDT |
| 10 | [0x513baef24e881bbc4bff805b18b77f9628fda65f](https://bscscan.com/address/0x513baef24e881bbc4bff805b18b77f9628fda65f) | $4,391,418 | 332 | 332 | 100.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 322 addresses and accounts for 78.52% of estimated 24-hour pool turnover. Its entry cutoff is $117,710, compared with median wallet volume of $66.
Of 202,517 swaps, 202,517 have a USD estimate; 44,711 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 4,697 | 23,481 | 46,962 |
| Trading volume entry cutoff ≈ | $255,291 | $15,082 | $4,529 |
| Lifetime volume total ≈ | $10,471,823,073 | $11,634,170,966 | $11,829,038,820 |
| Volume in last 24h total ≈ | $205,432,188 | $225,481,309 | $228,773,711 |
| Lifetime volume median ≈ | $511,478 | $50,418 | $15,081 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 257 | 18 | 10 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 103 | 677 | 1191 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $3,628 | $2,668 | $1,596 |
| Lifetime deposits median, historical LPs only ≈ | $44,941 | $16,980 | $7,977 |

## Liquidity providers

Full LP history: complete. 7,562 historical owners; 4,998 owners with open shares; 4,997 positive, fully valued active portfolios.
Known active liquidity: $33,470,666. Cumulative deposits: $327,022,357; withdrawals: $294,236,565. Both token legs use synced spot quotes; repeated capital counts again in flows.
1 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $113,007 | 50 | 58.19% |
| Top 5% | $17,056 | 250 | 81.81% |
| Top 10% | $6,257 | 500 | 89.58% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $255,291 | 187 / 4,697 | 103 | $3,628 | $44,941 |
| Top 5% | $15,082 | 1,098 / 23,481 | 677 | $2,668 | $16,980 |
| Top 10% | $4,529 | 1,885 / 46,962 | 1,191 | $1,596 | $7,977 |

### LP snapshot verification

246 pools verified against pinned contract storage; 1,951 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26547335, 2026-12-03T04:51:35.000Z, hash 0x8581c59c274a1891e8b5aa66a5dbb164110321f62451242d28a4f8236d681346.
- BNB Chain: block 137130688, 2026-12-03T05:03:45.000Z, hash 0x705db9ad781ef57a849f8ae5377cbd72171c97399714fd7932168f30e770180a.
- Robinhood: block 128720474, 2026-12-03T05:04:20.000Z, hash 0xaa986c6cba6b7877a991068d0f3836bdf191dbb9a558b82d5737ab1357222b9e.
