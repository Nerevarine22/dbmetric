# Metric trader analysis

Indexed cutoff: 2026-12-07T15:12:11.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 23,192 | 142,329 | $197,987,163 | 71.84% | 18.20% |
| 7d | 123,042 | 1,348,275 | $1,869,664,838 | 86.73% | 15.83% |
| all | 507,658 | 9,155,403 | $13,228,421,583 | 87.88% | 9.97% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0xf6d7c5b12ad519b7dde5dd54b188066df80bc253](https://etherscan.io/address/0xf6d7c5b12ad519b7dde5dd54b188066df80bc253) | $9,428,994 | 126 | 49 | 0.0% | USDC/USDT |
| 2 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $4,523,352 | 17 | 17 | 0.0% | USDC/USDT |
| 3 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $3,641,988 | 3,042 | 2,479 | 0.0% | USDC/USDT |
| 4 | [0x5da653887e24138ed983e906599a219daf596617](https://robinhoodchain.blockscout.com/address/0x5da653887e24138ed983e906599a219daf596617) | $3,340,548 | 2,814 | 2,814 | 0.0% | WETH/USDG |
| 5 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $3,238,035 | 185 | 158 | 0.0% | USDC/USDT |
| 6 | [0x2819070ed008633a8fc6c642144b14861516c5d2](https://etherscan.io/address/0x2819070ed008633a8fc6c642144b14861516c5d2) | $3,029,863 | 10 | 10 | 0.0% | USDC/USDT |
| 7 | [0x7faeaecccfbc74c18d8d1ae4c07f33d320cc083e](https://etherscan.io/address/0x7faeaecccfbc74c18d8d1ae4c07f33d320cc083e) | $2,359,430 | 47 | 41 | 0.0% | USDC/USDT |
| 8 | [0xad68296a8076a7d64344fdace8e32fe038c15c33](https://etherscan.io/address/0xad68296a8076a7d64344fdace8e32fe038c15c33) | $2,317,931 | 95 | 45 | 0.0% | USDC/USDT |
| 9 | [0x5d1c00b0c10d2a4cf4c0ecaf091ee6d4f4f70c4a](https://etherscan.io/address/0x5d1c00b0c10d2a4cf4c0ecaf091ee6d4f4f70c4a) | $2,211,209 | 47 | 37 | 0.0% | USDC/USDT |
| 10 | [0x6b605d4c3ca127053bb6e06dd2858dbcc0ce09c4](https://bscscan.com/address/0x6b605d4c3ca127053bb6e06dd2858dbcc0ce09c4) | $1,932,723 | 418 | 418 | 0.0% | SOXLB/USDT |

## Interpretation

The top-volume cohort contains 232 addresses and accounts for 71.84% of estimated 24-hour pool turnover. Its entry cutoff is $166,450, compared with median wallet volume of $73.
Of 142,329 swaps, 142,329 have a USD estimate; 43,786 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,077 | 25,383 | 50,766 |
| Trading volume entry cutoff ≈ | $249,258 | $14,839 | $4,417 |
| Lifetime volume total ≈ | $11,625,403,321 | $12,854,193,889 | $13,060,468,231 |
| Volume in last 24h total ≈ | $170,948,323 | $191,305,880 | $194,637,219 |
| Lifetime volume median ≈ | $512,345 | $50,025 | $14,839 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 228 | 17 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 98 | 595 | 1071 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $4,197 | $2,481 | $1,497 |
| Lifetime deposits median, historical LPs only ≈ | $43,658 | $16,657 | $7,763 |

## Liquidity providers

Full LP history: complete. 7,639 historical owners; 4,507 owners with open shares; 4,503 positive, fully valued active portfolios.
Known active liquidity: $27,204,034. Cumulative deposits: $327,492,299; withdrawals: $300,431,332. Both token legs use synced spot quotes; repeated capital counts again in flows.
4 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $94,659 | 46 | 59.24% |
| Top 5% | $14,785 | 226 | 82.01% |
| Top 10% | $5,195 | 451 | 89.46% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $249,258 | 200 / 5,077 | 98 | $4,197 | $43,658 |
| Top 5% | $14,839 | 1,152 / 25,383 | 595 | $2,481 | $16,657 |
| Top 10% | $4,417 | 1,970 / 50,766 | 1,071 | $1,497 | $7,763 |

### LP snapshot verification

262 pools verified against pinned contract storage; 2,085 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26579156, 2026-12-07T15:12:11.000Z, hash 0xcc93bc7c870c544d09540e561bc30ea970d09e34b8604b07cc5400d18349bc3e.
- BNB Chain: block 137978310, 2026-12-07T15:24:29.000Z, hash 0xb5bff43eac2ba6946475534c113b16a9411753db1fee0cd1d48d8f2c3834544d.
- Robinhood: block 132355099, 2026-12-07T15:25:04.000Z, hash 0xa5d04caba2a1afb3f983232073b462c8ad63fda5ee31fad47c01376115af89cc.
