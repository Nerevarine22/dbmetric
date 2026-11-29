# Metric trader analysis

Indexed cutoff: 2026-11-29T13:13:59.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 29,120 | 218,359 | $151,501,977 | 74.53% | 18.47% |
| 7d | 121,212 | 1,545,780 | $1,825,733,242 | 85.81% | 22.96% |
| all | 426,822 | 7,445,000 | $11,061,125,828 | 86.55% | 10.70% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x2e5ef37ade8afb712b8be858fec7389fe32857e2](https://bscscan.com/address/0x2e5ef37ade8afb712b8be858fec7389fe32857e2) | $4,932,013 | 45 | 33 | 88.9% | WETH/USDC |
| 2 | [0x54e1d0283cbc300030b83cb1cec8c9f70db5e6e7](https://bscscan.com/address/0x54e1d0283cbc300030b83cb1cec8c9f70db5e6e7) | $4,518,788 | 2,401 | 1,352 | 0.0% | ANTB/USDT |
| 3 | [0x171b88caa4c33fd6a97dd6aeb057b6b26ba56d58](https://bscscan.com/address/0x171b88caa4c33fd6a97dd6aeb057b6b26ba56d58) | $3,078,685 | 1,572 | 824 | 0.0% | ANTB/USDT |
| 4 | [0x638260cf240236b2714b59b1a18ddf06ee4b767b](https://etherscan.io/address/0x638260cf240236b2714b59b1a18ddf06ee4b767b) | $2,985,673 | 13 | 13 | 0.0% | USDC/USDT |
| 5 | [0xdf5efc8d625d7b8ef36e6b210322147a9a68cc42](https://bscscan.com/address/0xdf5efc8d625d7b8ef36e6b210322147a9a68cc42) | $2,503,205 | 405 | 268 | 0.0% | NVDAB/USDT |
| 6 | [0x0963545d05996d4b6deb88704ce25cbb3a73e52e](https://robinhoodchain.blockscout.com/address/0x0963545d05996d4b6deb88704ce25cbb3a73e52e) | $2,263,481 | 66 | 66 | 0.0% | WETH/USDG |
| 7 | [0xd5e25a80c867f04318d28a0e10b12a2d4fd08c19](https://etherscan.io/address/0xd5e25a80c867f04318d28a0e10b12a2d4fd08c19) | $2,191,666 | 1 | 1 | 100.0% | USDC/USDT |
| 8 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $2,018,378 | 245 | 211 | 0.0% | USDC/USDT |
| 9 | [0x1d1c9af80c618ad7a9fd3ef07c0aa3fa789b9baf](https://etherscan.io/address/0x1d1c9af80c618ad7a9fd3ef07c0aa3fa789b9baf) | $1,831,994 | 8 | 5 | 100.0% | WETH/USDC |
| 10 | [0x6109d1e3d8056a19841528ed7385fdbf92f17bde](https://bscscan.com/address/0x6109d1e3d8056a19841528ed7385fdbf92f17bde) | $1,659,947 | 1,835 | 1,031 | 0.0% | ANTB/USDT |

## Interpretation

The top-volume cohort contains 292 addresses and accounts for 74.53% of estimated 24-hour pool turnover. Its entry cutoff is $127,280, compared with median wallet volume of $56.
Of 218,359 swaps, 218,359 have a USD estimate; 30,893 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 4,269 | 21,342 | 42,683 |
| Trading volume entry cutoff ≈ | $265,021 | $16,112 | $4,903 |
| Lifetime volume total ≈ | $9,573,582,206 | $10,717,620,518 | $10,908,028,540 |
| Volume in last 24h total ≈ | $124,885,446 | $144,715,115 | $147,320,209 |
| Lifetime volume median ≈ | $518,447 | $56,174 | $16,112 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 258 | 18 | 10 |
| Active UTC days median | 14 | 4 | 2 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 92 | 607 | 1098 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $2,494 | $2,736 | $1,679 |
| Lifetime deposits median, historical LPs only ≈ | $32,966 | $15,682 | $7,782 |

## Liquidity providers

Full LP history: complete. 7,371 historical owners; 4,917 owners with open shares; 4,916 positive, fully valued active portfolios.
Known active liquidity: $32,695,064. Cumulative deposits: $308,186,589; withdrawals: $275,707,380. Both token legs use synced spot quotes; repeated capital counts again in flows.
1 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $109,779 | 50 | 59.01% |
| Top 5% | $15,829 | 246 | 82.32% |
| Top 10% | $5,914 | 492 | 89.78% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $265,021 | 167 / 4,269 | 92 | $2,494 | $32,966 |
| Top 5% | $16,112 | 1,009 / 21,342 | 607 | $2,736 | $15,682 |
| Top 10% | $4,903 | 1,747 / 42,683 | 1,098 | $1,679 | $7,782 |

### LP snapshot verification

237 pools verified against pinned contract storage; 1,781 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26521139, 2026-11-29T13:13:59.000Z, hash 0x52fbf66b8ca70106ece0c843cd8f878f533cf409be6ee01ae67b307ed906391a.
- BNB Chain: block 136430182, 2026-11-29T13:26:13.000Z, hash 0x012497a16e856bcfc16286c7c7dd21e8815b9df683819cb468a9232b6f8fe196.
- Robinhood: block 125774483, 2026-11-29T13:26:47.000Z, hash 0x468ca3fc443684a9b4080310c93fd26876b15678b0b11d8964d2bc45bedcd05c.
