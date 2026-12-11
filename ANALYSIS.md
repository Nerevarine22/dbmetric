# Metric trader analysis

Indexed cutoff: 2026-12-11T14:56:23.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 24,370 | 150,520 | $114,460,307 | 71.03% | 17.04% |
| 7d | 103,365 | 1,017,274 | $1,271,714,780 | 84.55% | 14.97% |
| all | 538,762 | 9,697,702 | $13,795,009,531 | 88.15% | 9.74% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $3,964,327 | 18 | 18 | 0.0% | USDC/USDT |
| 2 | [0xd0a6db95f52d2a0285bf2f920c9bd527407b47a8](https://etherscan.io/address/0xd0a6db95f52d2a0285bf2f920c9bd527407b47a8) | $3,243,230 | 5 | 5 | 100.0% | USDC/USDT |
| 3 | [0x3a2db3c1fc55e855acd3267fb18e71a0d5506667](https://robinhoodchain.blockscout.com/address/0x3a2db3c1fc55e855acd3267fb18e71a0d5506667) | $1,949,248 | 11 | 10 | 100.0% | USDC/USDT |
| 4 | [0xb4fb31e7b1471a8e52dd1e962a281a732ead59c1](https://etherscan.io/address/0xb4fb31e7b1471a8e52dd1e962a281a732ead59c1) | $1,869,474 | 2 | 2 | 0.0% | USDC/USDT |
| 5 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://bscscan.com/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $1,857,619 | 155 | 110 | 83.2% | USDC/USDT |
| 6 | [0x6214f59748490c92424706a66c4f21f959909623](https://etherscan.io/address/0x6214f59748490c92424706a66c4f21f959909623) | $1,448,776 | 15 | 15 | 0.0% | USDC/USDT |
| 7 | [0x5c3593481cba011737e36ded62f1797c9f6afce1](https://etherscan.io/address/0x5c3593481cba011737e36ded62f1797c9f6afce1) | $1,404,963 | 81 | 64 | 86.4% | USDC/USDT |
| 8 | [0x73303f700e8457f777fe8139373a271e674f3ea0](https://robinhoodchain.blockscout.com/address/0x73303f700e8457f777fe8139373a271e674f3ea0) | $1,318,249 | 34 | 33 | 100.0% | USDC/USDT |
| 9 | [0x8f4f3abce1c65cd5207f480172da4b580b0f205a](https://etherscan.io/address/0x8f4f3abce1c65cd5207f480172da4b580b0f205a) | $1,294,056 | 7 | 7 | 0.0% | USDC/USDT |
| 10 | [0xc57bf2ca2ed5f1db60a5d5be97af5aa13d651b9e](https://etherscan.io/address/0xc57bf2ca2ed5f1db60a5d5be97af5aa13d651b9e) | $1,155,697 | 7 | 7 | 0.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 244 addresses and accounts for 71.03% of estimated 24-hour pool turnover. Its entry cutoff is $90,697, compared with median wallet volume of $55.
Of 150,520 swaps, 150,520 have a USD estimate; 36,528 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,388 | 26,939 | 53,877 |
| Trading volume entry cutoff ≈ | $243,241 | $14,257 | $4,224 |
| Lifetime volume total ≈ | $12,160,241,992 | $13,414,174,285 | $13,624,185,681 |
| Volume in last 24h total ≈ | $94,038,873 | $109,508,479 | $111,638,318 |
| Lifetime volume median ≈ | $503,504 | $48,613 | $14,257 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 216 | 16 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 95 | 578 | 1023 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $5,012 | $2,014 | $1,495 |
| Lifetime deposits median, historical LPs only ≈ | $34,908 | $17,606 | $7,782 |

## Liquidity providers

Full LP history: complete. 7,740 historical owners; 4,397 owners with open shares; 4,395 positive, fully valued active portfolios.
Known active liquidity: $27,659,960. Cumulative deposits: $342,865,509; withdrawals: $315,281,895. Both token legs use synced spot quotes; repeated capital counts again in flows.
2 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $98,618 | 44 | 61.50% |
| Top 5% | $14,641 | 220 | 83.14% |
| Top 10% | $5,098 | 440 | 90.15% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $243,241 | 213 / 5,388 | 95 | $5,012 | $34,908 |
| Top 5% | $14,257 | 1,208 / 26,939 | 578 | $2,014 | $17,606 |
| Top 10% | $4,224 | 2,049 / 53,877 | 1,023 | $1,495 | $7,782 |

### LP snapshot verification

280 pools verified against pinned contract storage; 2,201 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26607711, 2026-12-11T14:56:23.000Z, hash 0xe707e40ff88f92595215d7011996555e6d936881df85107d656d8ae2403e7840.
- BNB Chain: block 138743659, 2026-12-11T15:08:35.000Z, hash 0xd31468578817e384abe9a84a1e94584b33fb1ab0869919ae647d90ba0f71db1d.
- Robinhood: block 135615112, 2026-12-11T15:09:10.000Z, hash 0xd4cab0835440b574938b3f62e4b6e02408f9247a27270ff6ebec80e549a168fa.
