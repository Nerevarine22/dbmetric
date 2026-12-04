# Metric trader analysis

Indexed cutoff: 2026-12-04T14:40:47.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 25,234 | 192,444 | $322,351,826 | 74.66% | 22.09% |
| 7d | 137,231 | 1,626,235 | $1,853,086,407 | 87.73% | 16.18% |
| all | 485,065 | 8,677,930 | $12,516,827,399 | 87.59% | 10.27% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0xf6d7c5b12ad519b7dde5dd54b188066df80bc253](https://etherscan.io/address/0xf6d7c5b12ad519b7dde5dd54b188066df80bc253) | $25,708,952 | 137 | 93 | 0.0% | USDC/USDT |
| 2 | [0x5c3593481cba011737e36ded62f1797c9f6afce1](https://etherscan.io/address/0x5c3593481cba011737e36ded62f1797c9f6afce1) | $7,835,988 | 164 | 129 | 92.1% | WETH/USDC |
| 3 | [0xbee242d3a94420551c65f5b16d9a1c918910cccd](https://etherscan.io/address/0xbee242d3a94420551c65f5b16d9a1c918910cccd) | $7,636,881 | 44 | 36 | 0.0% | WETH/USDC |
| 4 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $5,728,931 | 4,366 | 3,213 | 0.0% | USDC/USDT |
| 5 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $5,183,202 | 143 | 127 | 0.0% | USDC/USDT |
| 6 | [0x7faeaecccfbc74c18d8d1ae4c07f33d320cc083e](https://etherscan.io/address/0x7faeaecccfbc74c18d8d1ae4c07f33d320cc083e) | $4,292,287 | 56 | 51 | 0.0% | USDC/USDT |
| 7 | [0xdae3fff7f6f4cd9d6d370fa3327950aa7587337b](https://etherscan.io/address/0xdae3fff7f6f4cd9d6d370fa3327950aa7587337b) | $4,284,871 | 2 | 1 | 0.0% | USDC/USDT |
| 8 | [0xa1dc78095fa86d9ae2dc9207d4ddc670ec734361](https://etherscan.io/address/0xa1dc78095fa86d9ae2dc9207d4ddc670ec734361) | $3,981,987 | 42 | 39 | 0.0% | USDC/USDT |
| 9 | [0xb47ed46cd19905df324967f7c9f29eada97c5a33](https://etherscan.io/address/0xb47ed46cd19905df324967f7c9f29eada97c5a33) | $3,522,114 | 15 | 15 | 100.0% | USDC/USDT |
| 10 | [0xbee355e5a9b1c5359796cf907138448b27f0ccca](https://etherscan.io/address/0xbee355e5a9b1c5359796cf907138448b27f0ccca) | $3,040,914 | 35 | 28 | 0.0% | WETH/USDC |

## Interpretation

The top-volume cohort contains 253 addresses and accounts for 74.66% of estimated 24-hour pool turnover. Its entry cutoff is $239,280, compared with median wallet volume of $70.
Of 192,444 swaps, 192,444 have a USD estimate; 45,131 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 4,851 | 24,254 | 48,507 |
| Trading volume entry cutoff ≈ | $252,703 | $14,996 | $4,481 |
| Lifetime volume total ≈ | $10,963,778,114 | $12,155,070,144 | $12,354,518,927 |
| Volume in last 24h total ≈ | $288,755,432 | $315,122,049 | $318,776,644 |
| Lifetime volume median ≈ | $513,215 | $50,366 | $14,996 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 245 | 17 | 10 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 101 | 650 | 1141 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $2,591 | $2,549 | $1,518 |
| Lifetime deposits median, historical LPs only ≈ | $45,353 | $16,844 | $7,750 |

## Liquidity providers

Full LP history: complete. 7,588 historical owners; 4,854 owners with open shares; 4,852 positive, fully valued active portfolios.
Known active liquidity: $31,044,428. Cumulative deposits: $325,060,274; withdrawals: $294,421,702. Both token legs use synced spot quotes; repeated capital counts again in flows.
2 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $99,888 | 49 | 60.99% |
| Top 5% | $15,045 | 243 | 82.39% |
| Top 10% | $5,527 | 486 | 89.72% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $252,703 | 190 / 4,851 | 101 | $2,591 | $45,353 |
| Top 5% | $14,996 | 1,123 / 24,254 | 650 | $2,549 | $16,844 |
| Top 10% | $4,481 | 1,921 / 48,507 | 1,141 | $1,518 | $7,750 |

### LP snapshot verification

248 pools verified against pinned contract storage; 1,994 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26557449, 2026-12-04T14:40:47.000Z, hash 0x1b0a3161a240377e327660581d33b4ba4fdcacc954a9fcb77cbe2ef8d8432f27.
- BNB Chain: block 137398360, 2026-12-04T14:53:02.000Z, hash 0x2c55398e78635df73f39b8cc92e5b6b3328040d8aad7610b1d637b72b5985839.
- Robinhood: block 129906932, 2026-12-04T14:53:37.000Z, hash 0x38a202e98d391d92532618bbea97326bf9361386c9126ffad2b1f0b4b9698eef.
