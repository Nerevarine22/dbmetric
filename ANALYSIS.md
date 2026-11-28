# Metric trader analysis

Indexed cutoff: 2026-11-28T22:37:47.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 28,093 | 178,974 | $158,999,439 | 76.43% | 20.21% |
| 7d | 122,079 | 1,666,079 | $1,931,140,746 | 83.97% | 21.88% |
| all | 418,939 | 7,297,832 | $10,963,399,942 | 86.45% | 10.77% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x54e1d0283cbc300030b83cb1cec8c9f70db5e6e7](https://bscscan.com/address/0x54e1d0283cbc300030b83cb1cec8c9f70db5e6e7) | $5,769,492 | 3,177 | 2,100 | 0.0% | ANTB/USDT |
| 2 | [0x638260cf240236b2714b59b1a18ddf06ee4b767b](https://etherscan.io/address/0x638260cf240236b2714b59b1a18ddf06ee4b767b) | $4,355,805 | 24 | 24 | 0.0% | USDC/USDT |
| 3 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $3,267,377 | 17 | 17 | 100.0% | USDC/USDT |
| 4 | [0x4378ea8ab36a309ee2fbba9de6f5ff5e27c6a50a](https://bscscan.com/address/0x4378ea8ab36a309ee2fbba9de6f5ff5e27c6a50a) | $3,032,510 | 533 | 533 | 100.0% | USDC/USDT |
| 5 | [0x0963545d05996d4b6deb88704ce25cbb3a73e52e](https://robinhoodchain.blockscout.com/address/0x0963545d05996d4b6deb88704ce25cbb3a73e52e) | $2,939,377 | 83 | 83 | 0.0% | WETH/USDG |
| 6 | [0xdf5efc8d625d7b8ef36e6b210322147a9a68cc42](https://bscscan.com/address/0xdf5efc8d625d7b8ef36e6b210322147a9a68cc42) | $2,767,076 | 393 | 295 | 0.0% | NVDAB/USDT |
| 7 | [0xffb36ca005d09f4bb9808232aba9da5d7fb3ddcb](https://robinhoodchain.blockscout.com/address/0xffb36ca005d09f4bb9808232aba9da5d7fb3ddcb) | $2,552,219 | 75 | 75 | 0.0% | WETH/USDG |
| 8 | [0x84e8004bd8984101aa62d4a433393019547b90d3](https://robinhoodchain.blockscout.com/address/0x84e8004bd8984101aa62d4a433393019547b90d3) | $2,514,980 | 81 | 81 | 0.0% | WETH/USDG |
| 9 | [0x26de5022701d96c36d47f33b1d1a1c48032b1e00](https://robinhoodchain.blockscout.com/address/0x26de5022701d96c36d47f33b1d1a1c48032b1e00) | $2,486,622 | 70 | 70 | 0.0% | WETH/USDG |
| 10 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $2,455,498 | 240 | 202 | 0.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 281 addresses and accounts for 76.43% of estimated 24-hour pool turnover. Its entry cutoff is $110,883, compared with median wallet volume of $51.
Of 178,974 swaps, 178,974 have a USD estimate; 30,199 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 4,190 | 20,947 | 41,894 |
| Trading volume entry cutoff ≈ | $265,518 | $16,421 | $4,991 |
| Lifetime volume total ≈ | $9,478,089,674 | $10,619,665,189 | $10,810,377,928 |
| Volume in last 24h total ≈ | $134,065,187 | $152,599,769 | $155,096,045 |
| Lifetime volume median ≈ | $521,143 | $57,658 | $16,420 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 252 | 18 | 10 |
| Active UTC days median | 14 | 4 | 2 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 92 | 599 | 1090 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $2,457 | $2,516 | $1,607 |
| Lifetime deposits median, historical LPs only ≈ | $33,232 | $14,909 | $7,764 |

## Liquidity providers

Full LP history: complete. 7,335 historical owners; 4,928 owners with open shares; 4,927 positive, fully valued active portfolios.
Known active liquidity: $32,529,593. Cumulative deposits: $304,899,939; withdrawals: $272,472,894. Both token legs use synced spot quotes; repeated capital counts again in flows.
1 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $109,788 | 50 | 58.66% |
| Top 5% | $15,631 | 247 | 82.24% |
| Top 10% | $6,012 | 493 | 89.73% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $265,518 | 164 / 4,190 | 92 | $2,457 | $33,232 |
| Top 5% | $16,421 | 985 / 20,947 | 599 | $2,516 | $14,909 |
| Top 10% | $4,991 | 1,720 / 41,894 | 1,090 | $1,607 | $7,764 |

### LP snapshot verification

235 pools verified against pinned contract storage; 1,715 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26516771, 2026-11-28T22:37:47.000Z, hash 0x319d1c8d09c127ecb54a654eab55e3d6034e36e3ffb4fa9949e45e7c8311dffe.
- BNB Chain: block 136313393, 2026-11-28T22:50:01.000Z, hash 0xdc3c0ef28b8d57e824d0d0e18dc58c6184adc81cb4c5354da4ea63ac37f58963.
- Robinhood: block 125345073, 2026-11-28T22:50:34.000Z, hash 0xd6994b00f00908c2e6b88ecf76b6489bbde774ad8574380b3e0b49e9a0f99119.
