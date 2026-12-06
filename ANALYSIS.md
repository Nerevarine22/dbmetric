# Metric trader analysis

Indexed cutoff: 2026-12-06T21:43:47.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 19,073 | 122,654 | $118,256,976 | 68.91% | 17.64% |
| 7d | 128,040 | 1,461,272 | $1,912,041,563 | 86.98% | 15.18% |
| all | 500,926 | 9,046,895 | $13,064,748,570 | 87.81% | 10.03% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x5da653887e24138ed983e906599a219daf596617](https://robinhoodchain.blockscout.com/address/0x5da653887e24138ed983e906599a219daf596617) | $3,274,130 | 3,157 | 3,157 | 0.0% | WETH/USDG |
| 2 | [0x280000f00c70cb9a08070ecb403c5b98de59ac8f](https://etherscan.io/address/0x280000f00c70cb9a08070ecb403c5b98de59ac8f) | $2,801,413 | 9 | 6 | 100.0% | USDC/USDT |
| 3 | [0x516ecc7e24c953aec27da8ae645b605bc8ed74e6](https://etherscan.io/address/0x516ecc7e24c953aec27da8ae645b605bc8ed74e6) | $2,250,609 | 47 | 46 | 0.0% | USDC/USDT |
| 4 | [0xd0a6db95f52d2a0285bf2f920c9bd527407b47a8](https://etherscan.io/address/0xd0a6db95f52d2a0285bf2f920c9bd527407b47a8) | $2,187,128 | 11 | 10 | 100.0% | WETH/USDC |
| 5 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $2,089,728 | 2,509 | 2,039 | 0.0% | USDC/USDT |
| 6 | [0xa1dc78095fa86d9ae2dc9207d4ddc670ec734361](https://etherscan.io/address/0xa1dc78095fa86d9ae2dc9207d4ddc670ec734361) | $1,910,909 | 65 | 61 | 0.0% | USDC/USDT |
| 7 | [0x6b063481f8216b5624ec496dd72376bef00faffd](https://etherscan.io/address/0x6b063481f8216b5624ec496dd72376bef00faffd) | $1,726,452 | 7 | 7 | 100.0% | WETH/USDC |
| 8 | [0xf6d7c5b12ad519b7dde5dd54b188066df80bc253](https://etherscan.io/address/0xf6d7c5b12ad519b7dde5dd54b188066df80bc253) | $1,668,407 | 12 | 5 | 0.0% | USDC/USDT |
| 9 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $1,529,174 | 139 | 126 | 0.0% | USDC/USDT |
| 10 | [0x67c9cc4af1bd9ec25d004d5c94d360009fab163c](https://etherscan.io/address/0x67c9cc4af1bd9ec25d004d5c94d360009fab163c) | $1,427,645 | 11 | 10 | 100.0% | WETH/USDC |

## Interpretation

The top-volume cohort contains 191 addresses and accounts for 68.91% of estimated 24-hour pool turnover. Its entry cutoff is $107,325, compared with median wallet volume of $75.
Of 122,654 swaps, 122,654 have a USD estimate; 38,675 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,010 | 25,047 | 50,093 |
| Trading volume entry cutoff ≈ | $251,065 | $14,899 | $4,451 |
| Lifetime volume total ≈ | $11,472,336,704 | $12,693,481,875 | $12,898,093,368 |
| Volume in last 24h total ≈ | $100,058,129 | $113,388,459 | $115,793,046 |
| Lifetime volume median ≈ | $518,168 | $50,324 | $14,899 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 231.5 | 17 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 97 | 593 | 1066 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $2,164 | $2,511 | $1,508 |
| Lifetime deposits median, historical LPs only ≈ | $43,486 | $16,873 | $7,806 |

## Liquidity providers

Full LP history: complete. 7,628 historical owners; 4,573 owners with open shares; 4,569 positive, fully valued active portfolios.
Known active liquidity: $27,056,870. Cumulative deposits: $327,180,411; withdrawals: $300,373,302. Both token legs use synced spot quotes; repeated capital counts again in flows.
4 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $88,699 | 46 | 59.38% |
| Top 5% | $14,918 | 229 | 81.84% |
| Top 10% | $5,156 | 457 | 89.42% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $251,065 | 198 / 5,010 | 97 | $2,164 | $43,486 |
| Top 5% | $14,899 | 1,139 / 25,047 | 593 | $2,511 | $16,873 |
| Top 10% | $4,451 | 1,955 / 50,093 | 1,066 | $1,508 | $7,806 |

### LP snapshot verification

261 pools verified against pinned contract storage; 2,064 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26573928, 2026-12-06T21:43:47.000Z, hash 0xfee50010ebdf81b687e3c941a58b95122061efaab6b9037f7425ecace2722b6f.
- BNB Chain: block 137838581, 2026-12-06T21:56:04.000Z, hash 0xcbbbbc60deb4e190d4182b08ae0955ee9efa9102c847bbea39ef6628176d85dc.
- Robinhood: block 131760679, 2026-12-06T21:56:36.000Z, hash 0x9f2021346b6862ace797e542b86b4a22bb37891d2d3cceeb20fe31e5a5d10bf9.
