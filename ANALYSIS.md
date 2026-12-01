# Metric trader analysis

Indexed cutoff: 2026-12-01T06:42:59.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 33,371 | 264,563 | $340,434,815 | 80.22% | 30.65% |
| 7d | 126,484 | 1,606,761 | $1,709,644,197 | 87.38% | 24.00% |
| all | 447,269 | 7,969,555 | $11,584,180,349 | 86.94% | 10.68% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x52bdecf278721dc919a1510bedd21a14c6cd1495](https://etherscan.io/address/0x52bdecf278721dc919a1510bedd21a14c6cd1495) | $32,785,591 | 122 | 80 | 98.4% | WBNB/USDT |
| 2 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $18,964,961 | 56 | 56 | 100.0% | USDC/USDT |
| 3 | [0x7faeaecccfbc74c18d8d1ae4c07f33d320cc083e](https://etherscan.io/address/0x7faeaecccfbc74c18d8d1ae4c07f33d320cc083e) | $8,368,280 | 100 | 83 | 0.0% | USDC/USDT |
| 4 | [0xffb36ca005d09f4bb9808232aba9da5d7fb3ddcb](https://robinhoodchain.blockscout.com/address/0xffb36ca005d09f4bb9808232aba9da5d7fb3ddcb) | $6,878,785 | 177 | 177 | 0.0% | WETH/USDG |
| 5 | [0x84e8004bd8984101aa62d4a433393019547b90d3](https://robinhoodchain.blockscout.com/address/0x84e8004bd8984101aa62d4a433393019547b90d3) | $6,843,812 | 172 | 172 | 0.0% | WETH/USDG |
| 6 | [0x621aac8763c5d90ad8d1a07bfee887328c265e32](https://robinhoodchain.blockscout.com/address/0x621aac8763c5d90ad8d1a07bfee887328c265e32) | $6,711,133 | 169 | 169 | 0.0% | WETH/USDG |
| 7 | [0x0963545d05996d4b6deb88704ce25cbb3a73e52e](https://robinhoodchain.blockscout.com/address/0x0963545d05996d4b6deb88704ce25cbb3a73e52e) | $6,562,444 | 168 | 168 | 0.0% | WETH/USDG |
| 8 | [0x26de5022701d96c36d47f33b1d1a1c48032b1e00](https://robinhoodchain.blockscout.com/address/0x26de5022701d96c36d47f33b1d1a1c48032b1e00) | $6,358,736 | 163 | 163 | 0.0% | WETH/USDG |
| 9 | [0xf6d7c5b12ad519b7dde5dd54b188066df80bc253](https://etherscan.io/address/0xf6d7c5b12ad519b7dde5dd54b188066df80bc253) | $5,868,047 | 49 | 40 | 0.0% | USDC/USDT |
| 10 | [0x747f1f72d09605ad65d716e9b09983efdc5b4da3](https://etherscan.io/address/0x747f1f72d09605ad65d716e9b09983efdc5b4da3) | $4,999,388 | 34 | 32 | 0.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 334 addresses and accounts for 80.22% of estimated 24-hour pool turnover. Its entry cutoff is $150,981, compared with median wallet volume of $73.
Of 264,563 swaps, 264,563 have a USD estimate; 62,353 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 4,473 | 22,364 | 44,727 |
| Trading volume entry cutoff ≈ | $263,800 | $15,676 | $4,738 |
| Lifetime volume total ≈ | $10,071,717,681 | $11,235,031,129 | $11,428,336,804 |
| Volume in last 24h total ≈ | $304,544,474 | $330,428,989 | $335,074,479 |
| Lifetime volume median ≈ | $519,633 | $53,514 | $15,676 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 267 | 18 | 10 |
| Active UTC days median | 14 | 4 | 2 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 96 | 636 | 1127 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $4,382 | $2,909 | $1,590 |
| Lifetime deposits median, historical LPs only ≈ | $34,776 | $16,757 | $7,956 |

## Liquidity providers

Full LP history: complete. 7,471 historical owners; 4,934 owners with open shares; 4,933 positive, fully valued active portfolios.
Known active liquidity: $32,092,336. Cumulative deposits: $318,949,576; withdrawals: $287,418,018. Both token legs use synced spot quotes; repeated capital counts again in flows.
1 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $119,498 | 50 | 57.55% |
| Top 5% | $16,772 | 247 | 81.59% |
| Top 10% | $6,067 | 494 | 89.45% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $263,800 | 174 / 4,473 | 96 | $4,382 | $34,776 |
| Top 5% | $15,676 | 1,056 / 22,364 | 636 | $2,909 | $16,757 |
| Top 10% | $4,738 | 1,811 / 44,727 | 1,127 | $1,590 | $7,956 |

### LP snapshot verification

245 pools verified against pinned contract storage; 1,880 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26533548, 2026-12-01T06:42:59.000Z, hash 0xfded1928c8a4901e2348b1f367583809dea3dd58c4d2f755d47af2a581d70422.
- BNB Chain: block 136761767, 2026-12-01T06:55:03.000Z, hash 0x7908b252c23a1cb052f5eb70eec476dbe67b72d72e492620c1c6726247f8ddcf.
- Robinhood: block 127151874, 2026-12-01T06:55:38.000Z, hash 0x6ec2a315f1be50f0fe5f738014ab2e5e154b9d3bcfe83d1522d54aba8fad7dde.
