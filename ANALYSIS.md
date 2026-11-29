# Metric trader analysis

Indexed cutoff: 2026-11-29T03:34:23.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 27,850 | 184,927 | $158,662,016 | 76.40% | 21.59% |
| 7d | 121,624 | 1,629,293 | $1,906,370,978 | 84.65% | 22.17% |
| all | 420,797 | 7,333,638 | $10,990,121,368 | 86.48% | 10.74% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x54e1d0283cbc300030b83cb1cec8c9f70db5e6e7](https://bscscan.com/address/0x54e1d0283cbc300030b83cb1cec8c9f70db5e6e7) | $7,956,464 | 3,916 | 2,529 | 0.0% | ANTB/USDT |
| 2 | [0x638260cf240236b2714b59b1a18ddf06ee4b767b](https://etherscan.io/address/0x638260cf240236b2714b59b1a18ddf06ee4b767b) | $4,963,795 | 23 | 23 | 0.0% | USDC/USDT |
| 3 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $3,267,377 | 17 | 17 | 100.0% | USDC/USDT |
| 4 | [0x4378ea8ab36a309ee2fbba9de6f5ff5e27c6a50a](https://bscscan.com/address/0x4378ea8ab36a309ee2fbba9de6f5ff5e27c6a50a) | $3,032,510 | 533 | 533 | 100.0% | USDC/USDT |
| 5 | [0xdf5efc8d625d7b8ef36e6b210322147a9a68cc42](https://bscscan.com/address/0xdf5efc8d625d7b8ef36e6b210322147a9a68cc42) | $2,984,279 | 450 | 317 | 0.0% | NVDAB/USDT |
| 6 | [0x0963545d05996d4b6deb88704ce25cbb3a73e52e](https://robinhoodchain.blockscout.com/address/0x0963545d05996d4b6deb88704ce25cbb3a73e52e) | $2,752,839 | 77 | 77 | 0.0% | WETH/USDG |
| 7 | [0x171b88caa4c33fd6a97dd6aeb057b6b26ba56d58](https://bscscan.com/address/0x171b88caa4c33fd6a97dd6aeb057b6b26ba56d58) | $2,751,604 | 1,341 | 754 | 0.0% | ANTB/USDT |
| 8 | [0x84e8004bd8984101aa62d4a433393019547b90d3](https://robinhoodchain.blockscout.com/address/0x84e8004bd8984101aa62d4a433393019547b90d3) | $2,237,783 | 75 | 75 | 0.0% | WETH/USDG |
| 9 | [0xffb36ca005d09f4bb9808232aba9da5d7fb3ddcb](https://robinhoodchain.blockscout.com/address/0xffb36ca005d09f4bb9808232aba9da5d7fb3ddcb) | $2,164,272 | 65 | 65 | 0.0% | WETH/USDG |
| 10 | [0x1d1c9af80c618ad7a9fd3ef07c0aa3fa789b9baf](https://etherscan.io/address/0x1d1c9af80c618ad7a9fd3ef07c0aa3fa789b9baf) | $2,140,673 | 23 | 15 | 100.0% | WETH/USDC |

## Interpretation

The top-volume cohort contains 279 addresses and accounts for 76.40% of estimated 24-hour pool turnover. Its entry cutoff is $111,409, compared with median wallet volume of $52.
Of 184,927 swaps, 184,927 have a USD estimate; 30,084 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 4,208 | 21,040 | 42,080 |
| Trading volume entry cutoff ≈ | $265,234 | $16,347 | $4,974 |
| Lifetime volume total ≈ | $9,504,639,765 | $10,646,482,682 | $10,837,108,330 |
| Volume in last 24h total ≈ | $133,899,075 | $152,328,955 | $154,806,508 |
| Lifetime volume median ≈ | $520,269 | $57,358 | $16,347 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 251 | 18 | 10 |
| Active UTC days median | 14 | 4 | 2 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 92 | 600 | 1093 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $2,466 | $2,513 | $1,605 |
| Lifetime deposits median, historical LPs only ≈ | $33,963 | $14,871 | $7,910 |

## Liquidity providers

Full LP history: complete. 7,342 historical owners; 4,924 owners with open shares; 4,923 positive, fully valued active portfolios.
Known active liquidity: $32,575,229. Cumulative deposits: $305,379,992; withdrawals: $272,924,054. Both token legs use synced spot quotes; repeated capital counts again in flows.
1 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $109,780 | 50 | 58.62% |
| Top 5% | $15,824 | 247 | 82.24% |
| Top 10% | $5,957 | 493 | 89.76% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $265,234 | 165 / 4,208 | 92 | $2,466 | $33,963 |
| Top 5% | $16,347 | 990 / 21,040 | 600 | $2,513 | $14,871 |
| Top 10% | $4,974 | 1,726 / 42,080 | 1,093 | $1,605 | $7,910 |

### LP snapshot verification

236 pools verified against pinned contract storage; 1,721 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26518250, 2026-11-29T03:34:23.000Z, hash 0x6fa10595d87bcab784accd52ed64dcad17af8c561ad1b02dc0fb756c62e59d1a.
- BNB Chain: block 136352955, 2026-11-29T03:46:50.000Z, hash 0x787ce14d006d1499f61960c0861ca08c05f60c8e8752a8f9e162533447db3bbc.
- Robinhood: block 125484864, 2026-11-29T03:47:24.000Z, hash 0x6f2c35594389b14d39bc71d1883d56385aff0a0ed275a2a2aee3cb7ffd0e1666.
