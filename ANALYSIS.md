# Metric trader analysis

Indexed cutoff: 2026-12-14T22:30:11.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 28,054 | 173,511 | $148,287,104 | 77.22% | 17.67% |
| 7d | 111,372 | 1,034,882 | $902,839,855 | 85.40% | 16.20% |
| all | 567,773 | 10,224,862 | $14,198,959,453 | 88.47% | 9.64% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $7,143,144 | 25 | 25 | 60.0% | USDC/USDT |
| 2 | [0x5c3593481cba011737e36ded62f1797c9f6afce1](https://etherscan.io/address/0x5c3593481cba011737e36ded62f1797c9f6afce1) | $2,997,787 | 76 | 67 | 98.7% | USDC/USDT |
| 3 | [0x0dc6672a7edcc724310e5707c2094d70a6993eaf](https://etherscan.io/address/0x0dc6672a7edcc724310e5707c2094d70a6993eaf) | $2,403,760 | 17 | 17 | 0.0% | USDC/USDT |
| 4 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $2,294,520 | 3,914 | 3,261 | 0.0% | USDC/USDT |
| 5 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $2,228,804 | 149 | 116 | 0.0% | USDC/USDT |
| 6 | [0x41f6a54a627d31d7744cdf4a470cb3a32d6cb114](https://etherscan.io/address/0x41f6a54a627d31d7744cdf4a470cb3a32d6cb114) | $2,154,259 | 10 | 9 | 100.0% | USDC/USDT |
| 7 | [0x7244a9c547aa67a49eeb105f8144da57e2675d89](https://etherscan.io/address/0x7244a9c547aa67a49eeb105f8144da57e2675d89) | $1,825,110 | 24 | 20 | 0.0% | USDC/USDT |
| 8 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://robinhoodchain.blockscout.com/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $1,804,445 | 193 | 133 | 86.0% | USDC/USDT |
| 9 | [0xa87c8a3abc255ef4b69d73474b2d38dfd97bfc02](https://etherscan.io/address/0xa87c8a3abc255ef4b69d73474b2d38dfd97bfc02) | $1,727,151 | 5 | 3 | 0.0% | USDC/USDT |
| 10 | [0xef8afb58887f84ccb6910fa9fb7db3dd2671ab7a](https://bscscan.com/address/0xef8afb58887f84ccb6910fa9fb7db3dd2671ab7a) | $1,627,254 | 2,368 | 2,368 | 100.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 281 addresses and accounts for 77.22% of estimated 24-hour pool turnover. Its entry cutoff is $96,248, compared with median wallet volume of $64.
Of 173,511 swaps, 173,511 have a USD estimate; 33,608 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,678 | 28,389 | 56,778 |
| Trading volume entry cutoff ≈ | $233,891 | $13,542 | $4,014 |
| Lifetime volume total ≈ | $12,561,599,567 | $13,815,010,022 | $14,025,981,638 |
| Volume in last 24h total ≈ | $125,145,677 | $141,799,284 | $144,611,252 |
| Lifetime volume median ≈ | $503,981 | $45,583 | $13,542 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 214 | 16 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 101 | 608 | 1025 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $5,258 | $2,549 | $1,517 |
| Lifetime deposits median, historical LPs only ≈ | $41,754 | $17,300 | $7,768 |

## Liquidity providers

Full LP history: complete. 7,827 historical owners; 4,335 owners with open shares; 4,327 positive, fully valued active portfolios.
Known active liquidity: $27,627,081. Cumulative deposits: $350,104,629; withdrawals: $322,596,215. Both token legs use synced spot quotes; repeated capital counts again in flows.
8 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $99,980 | 44 | 61.06% |
| Top 5% | $14,572 | 217 | 82.57% |
| Top 10% | $5,484 | 433 | 89.85% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $233,891 | 226 / 5,678 | 101 | $5,258 | $41,754 |
| Top 5% | $13,542 | 1,260 / 28,389 | 608 | $2,549 | $17,300 |
| Top 10% | $4,014 | 2,113 / 56,778 | 1,025 | $1,517 | $7,768 |

### LP snapshot verification

287 pools verified against pinned contract storage; 2,291 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26631519, 2026-12-14T22:30:11.000Z, hash 0xc2411949b4db612594ad9dccfcf15d0c4c834c44a7783b6ad0f18b5bf4ed2770.
- BNB Chain: block 139379531, 2026-12-14T22:42:19.000Z, hash 0xed3b7f6165a55a5e0f169fc2c911a76bff1780bf6a97a04ed724be80a213a360.
- Robinhood: block 138206057, 2026-12-14T22:42:54.000Z, hash 0x47495d3a56a3b02b88a5a7e772b5994ae225104ec8b756a5a9eff3ba7ced7410.
