# Metric trader analysis

Indexed cutoff: 2026-12-05T04:12:23.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 27,316 | 206,503 | $395,994,731 | 75.95% | 21.93% |
| 7d | 137,039 | 1,646,867 | $1,924,640,284 | 87.38% | 14.83% |
| all | 489,764 | 8,799,207 | $12,758,690,937 | 87.68% | 10.19% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0xf6d7c5b12ad519b7dde5dd54b188066df80bc253](https://etherscan.io/address/0xf6d7c5b12ad519b7dde5dd54b188066df80bc253) | $31,246,264 | 182 | 104 | 0.0% | USDC/USDT |
| 2 | [0x5c3593481cba011737e36ded62f1797c9f6afce1](https://etherscan.io/address/0x5c3593481cba011737e36ded62f1797c9f6afce1) | $9,438,388 | 132 | 107 | 85.6% | WETH/USDC |
| 3 | [0x5d1c00b0c10d2a4cf4c0ecaf091ee6d4f4f70c4a](https://etherscan.io/address/0x5d1c00b0c10d2a4cf4c0ecaf091ee6d4f4f70c4a) | $8,957,081 | 57 | 49 | 0.0% | USDC/USDT |
| 4 | [0xa1dc78095fa86d9ae2dc9207d4ddc670ec734361](https://etherscan.io/address/0xa1dc78095fa86d9ae2dc9207d4ddc670ec734361) | $8,096,499 | 73 | 65 | 0.0% | USDC/USDT |
| 5 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $7,275,296 | 127 | 104 | 0.0% | USDC/USDT |
| 6 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $4,856,524 | 5,807 | 4,057 | 0.0% | USDC/USDT |
| 7 | [0x8f4f3abce1c65cd5207f480172da4b580b0f205a](https://etherscan.io/address/0x8f4f3abce1c65cd5207f480172da4b580b0f205a) | $4,702,682 | 14 | 11 | 0.0% | USDC/USDT |
| 8 | [0x6d164ee84397bad84548975684b65b6f4db690a8](https://etherscan.io/address/0x6d164ee84397bad84548975684b65b6f4db690a8) | $4,307,695 | 161 | 79 | 0.0% | USDC/USDT |
| 9 | [0xc8ad355c8291cbd52e738ed1df1f5ccbbbbf00ee](https://etherscan.io/address/0xc8ad355c8291cbd52e738ed1df1f5ccbbbbf00ee) | $3,994,290 | 5 | 3 | 100.0% | WETH/USDC |
| 10 | [0xf09b089b00151bea92291209a876490e2924bc6c](https://etherscan.io/address/0xf09b089b00151bea92291209a876490e2924bc6c) | $3,981,522 | 2 | 1 | 100.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 274 addresses and accounts for 75.95% of estimated 24-hour pool turnover. Its entry cutoff is $256,481, compared with median wallet volume of $84.
Of 206,503 swaps, 206,503 have a USD estimate; 53,733 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 4,898 | 24,489 | 48,977 |
| Trading volume entry cutoff ≈ | $252,769 | $15,037 | $4,494 |
| Lifetime volume total ≈ | $11,186,422,956 | $12,392,301,313 | $12,594,259,931 |
| Volume in last 24h total ≈ | $356,841,363 | $386,988,784 | $391,637,083 |
| Lifetime volume median ≈ | $517,304 | $50,620 | $15,037 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 242 | 17 | 10 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 90 | 606 | 1081 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $2,429 | $2,103 | $1,490 |
| Lifetime deposits median, historical LPs only ≈ | $44,791 | $16,843 | $7,732 |

## Liquidity providers

Full LP history: complete. 7,605 historical owners; 4,700 owners with open shares; 4,696 positive, fully valued active portfolios.
Known active liquidity: $27,890,860. Cumulative deposits: $319,165,848; withdrawals: $291,314,993. Both token legs use synced spot quotes; repeated capital counts again in flows.
4 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $97,846 | 47 | 60.76% |
| Top 5% | $14,407 | 235 | 82.54% |
| Top 10% | $5,013 | 470 | 89.66% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $252,769 | 190 / 4,898 | 90 | $2,429 | $44,791 |
| Top 5% | $15,037 | 1,127 / 24,489 | 606 | $2,103 | $16,843 |
| Top 10% | $4,494 | 1,932 / 48,977 | 1,081 | $1,490 | $7,732 |

### LP snapshot verification

248 pools verified against pinned contract storage; 2,011 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26561499, 2026-12-05T04:12:23.000Z, hash 0x213cf3c079a66c7a119bd43f68e3e21abba1e3d81bd63b71967ef025dfecaa6d.
- BNB Chain: block 137506516, 2026-12-05T04:24:30.000Z, hash 0xffc475b908ce1bb683c9ad0dd9be7a8330e8d1655bbec1e4bfcda1f0e187fc6e.
- Robinhood: block 130385139, 2026-12-05T04:25:05.000Z, hash 0x32381a43c31292c412c2c015f12c62ede0f9c7f315aeb1b4b930f9c05e960a29.
