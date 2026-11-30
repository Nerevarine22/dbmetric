# Metric trader analysis

Indexed cutoff: 2026-11-30T15:16:47.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 34,178 | 342,378 | $280,259,022 | 74.80% | 20.46% |
| 7d | 124,370 | 1,584,065 | $1,694,543,993 | 86.92% | 24.33% |
| all | 441,100 | 7,808,272 | $11,359,405,499 | 86.78% | 10.66% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x638260cf240236b2714b59b1a18ddf06ee4b767b](https://etherscan.io/address/0x638260cf240236b2714b59b1a18ddf06ee4b767b) | $8,435,729 | 24 | 24 | 0.0% | USDC/USDT |
| 2 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $8,184,024 | 26 | 26 | 100.0% | USDC/USDT |
| 3 | [0x84e8004bd8984101aa62d4a433393019547b90d3](https://robinhoodchain.blockscout.com/address/0x84e8004bd8984101aa62d4a433393019547b90d3) | $6,487,623 | 172 | 172 | 0.0% | WETH/USDG |
| 4 | [0x621aac8763c5d90ad8d1a07bfee887328c265e32](https://robinhoodchain.blockscout.com/address/0x621aac8763c5d90ad8d1a07bfee887328c265e32) | $6,372,577 | 168 | 168 | 0.0% | WETH/USDG |
| 5 | [0x0963545d05996d4b6deb88704ce25cbb3a73e52e](https://robinhoodchain.blockscout.com/address/0x0963545d05996d4b6deb88704ce25cbb3a73e52e) | $6,068,146 | 154 | 154 | 0.0% | WETH/USDG |
| 6 | [0xffb36ca005d09f4bb9808232aba9da5d7fb3ddcb](https://robinhoodchain.blockscout.com/address/0xffb36ca005d09f4bb9808232aba9da5d7fb3ddcb) | $5,969,375 | 158 | 158 | 0.0% | WETH/USDG |
| 7 | [0x26de5022701d96c36d47f33b1d1a1c48032b1e00](https://robinhoodchain.blockscout.com/address/0x26de5022701d96c36d47f33b1d1a1c48032b1e00) | $5,659,594 | 153 | 153 | 0.0% | WETH/USDG |
| 8 | [0xdd7aabbf48791d62399b1524852e001ff6da2974](https://etherscan.io/address/0xdd7aabbf48791d62399b1524852e001ff6da2974) | $3,828,105 | 27 | 9 | 0.0% | WETH/USDC |
| 9 | [0xa7842153fde380a864726d0e91f14f6ffab7d46c](https://etherscan.io/address/0xa7842153fde380a864726d0e91f14f6ffab7d46c) | $3,395,451 | 5 | 4 | 100.0% | USDC/USDT |
| 10 | [0xfb4f294f514fe7d12b5c45370bbebf1070d2f314](https://etherscan.io/address/0xfb4f294f514fe7d12b5c45370bbebf1070d2f314) | $2,950,812 | 6 | 6 | 0.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 342 addresses and accounts for 74.80% of estimated 24-hour pool turnover. Its entry cutoff is $166,041, compared with median wallet volume of $64.
Of 342,378 swaps, 342,378 have a USD estimate; 57,851 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 4,411 | 22,055 | 44,110 |
| Trading volume entry cutoff ≈ | $265,188 | $15,718 | $4,759 |
| Lifetime volume total ≈ | $9,857,212,624 | $11,013,699,912 | $11,205,077,871 |
| Volume in last 24h total ≈ | $245,262,648 | $271,073,725 | $274,906,739 |
| Lifetime volume median ≈ | $519,633 | $54,149 | $15,717 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 267 | 18 | 10 |
| Active UTC days median | 14 | 4 | 2 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 92 | 614 | 1107 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $2,726 | $2,909 | $1,596 |
| Lifetime deposits median, historical LPs only ≈ | $33,945 | $15,538 | $7,855 |

## Liquidity providers

Full LP history: complete. 7,441 historical owners; 4,928 owners with open shares; 4,927 positive, fully valued active portfolios.
Known active liquidity: $31,875,187. Cumulative deposits: $313,544,680; withdrawals: $281,979,293. Both token legs use synced spot quotes; repeated capital counts again in flows.
1 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $114,897 | 50 | 58.01% |
| Top 5% | $16,233 | 247 | 81.87% |
| Top 10% | $5,913 | 493 | 89.51% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $265,188 | 171 / 4,411 | 92 | $2,726 | $33,945 |
| Top 5% | $15,718 | 1,040 / 22,055 | 614 | $2,909 | $15,538 |
| Top 10% | $4,759 | 1,790 / 44,110 | 1,107 | $1,596 | $7,855 |

### LP snapshot verification

242 pools verified against pinned contract storage; 1,853 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26528932, 2026-11-30T15:16:47.000Z, hash 0x394a26daf5324e7a3507667d1460296235dd8f772a926451e8af4ce1cd86bb6d.
- BNB Chain: block 136638337, 2026-11-30T15:29:02.000Z, hash 0x749f42a0a6f408cdd7e01c72006af9a23d71c0e04cc727fa2c79b6608cf5a415.
- Robinhood: block 126623445, 2026-11-30T15:29:38.000Z, hash 0xdf38b9adf1eea6d38b33aeae333510c797b6d58429f02fcd16169e5bdc859be0.
