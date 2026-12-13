# Metric trader analysis

Indexed cutoff: 2026-12-13T13:19:11.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 25,564 | 144,408 | $86,335,436 | 73.46% | 16.88% |
| 7d | 107,301 | 993,285 | $992,587,183 | 84.87% | 16.88% |
| all | 555,659 | 9,994,940 | $14,016,871,063 | 88.36% | 9.64% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x555ce236c0220695b68341bc48c68d52210cc35b](https://bscscan.com/address/0x555ce236c0220695b68341bc48c68d52210cc35b) | $3,972,239 | 42 | 36 | 59.5% | USDC/USDT |
| 2 | [0xb48e59f998ac3c6c1bf01a14bd9681118e658fbf](https://etherscan.io/address/0xb48e59f998ac3c6c1bf01a14bd9681118e658fbf) | $2,225,237 | 6 | 6 | 0.0% | USDC/USDT |
| 3 | [0xef8afb58887f84ccb6910fa9fb7db3dd2671ab7a](https://bscscan.com/address/0xef8afb58887f84ccb6910fa9fb7db3dd2671ab7a) | $1,633,499 | 2,395 | 2,395 | 100.0% | USDC/USDT |
| 4 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $1,105,344 | 283 | 224 | 0.0% | USDC/USDT |
| 5 | [0x5c3593481cba011737e36ded62f1797c9f6afce1](https://bscscan.com/address/0x5c3593481cba011737e36ded62f1797c9f6afce1) | $1,103,583 | 71 | 50 | 77.5% | USDC/USDT |
| 6 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://bscscan.com/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $1,094,549 | 106 | 72 | 71.7% | USDC/USDT |
| 7 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $928,587 | 2,142 | 1,841 | 0.0% | WBNB/USDT |
| 8 | [0x0fd6f65d35cf13ae51795036d0ae9af42f3cbcb4](https://etherscan.io/address/0x0fd6f65d35cf13ae51795036d0ae9af42f3cbcb4) | $878,105 | 7 | 3 | 42.9% | USDC/USDT |
| 9 | [0x840e3f5213de6e8a5a284d35611eac1c997e06f4](https://bscscan.com/address/0x840e3f5213de6e8a5a284d35611eac1c997e06f4) | $844,422 | 2,203 | 1,843 | 0.0% | USDC/USDT |
| 10 | [0x4022983d508537c9d4057d5a68dd0b6f91641c1e](https://etherscan.io/address/0x4022983d508537c9d4057d5a68dd0b6f91641c1e) | $785,004 | 11 | 7 | 18.2% | WETH/USDC |

## Interpretation

The top-volume cohort contains 256 addresses and accounts for 73.46% of estimated 24-hour pool turnover. Its entry cutoff is $50,613, compared with median wallet volume of $57.
Of 144,408 swaps, 144,408 have a USD estimate; 30,661 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,557 | 27,783 | 55,566 |
| Trading volume entry cutoff ≈ | $237,089 | $13,750 | $4,088 |
| Lifetime volume total ≈ | $12,385,183,302 | $13,635,526,848 | $13,845,373,650 |
| Volume in last 24h total ≈ | $70,390,580 | $81,087,289 | $83,176,688 |
| Lifetime volume median ≈ | $502,023 | $46,565 | $13,749 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 214 | 16 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 98 | 593 | 1014 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $4,595 | $2,259 | $1,472 |
| Lifetime deposits median, historical LPs only ≈ | $36,306 | $17,824 | $7,750 |

## Liquidity providers

Full LP history: complete. 7,781 historical owners; 4,345 owners with open shares; 4,343 positive, fully valued active portfolios.
Known active liquidity: $27,760,368. Cumulative deposits: $348,944,333; withdrawals: $321,425,330. Both token legs use synced spot quotes; repeated capital counts again in flows.
2 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $99,059 | 44 | 61.68% |
| Top 5% | $14,675 | 218 | 83.06% |
| Top 10% | $5,219 | 435 | 90.07% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $237,089 | 222 / 5,557 | 98 | $4,595 | $36,306 |
| Top 5% | $13,750 | 1,237 / 27,783 | 593 | $2,259 | $17,824 |
| Top 10% | $4,088 | 2,088 / 55,566 | 1,014 | $1,472 | $7,750 |

### LP snapshot verification

283 pools verified against pinned contract storage; 2,243 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26621591, 2026-12-13T13:19:11.000Z, hash 0x1c07e340d029af9c2e0166059947c56f876f806ba3fc664b358005bb9a9beb90.
- BNB Chain: block 139114347, 2026-12-13T13:31:21.000Z, hash 0xc3c6246486aa25b0d00d29f4a8bdc6fac0161ac1c53259b44c951d076520115c.
- Robinhood: block 137102010, 2026-12-13T13:31:55.000Z, hash 0x1765c9bf3e1d223f8bb80957091ae5b9c9c93d57b5f2bfd323ce1b91e750724d.
