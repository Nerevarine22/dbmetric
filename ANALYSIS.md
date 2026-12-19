# Metric trader analysis

Indexed cutoff: 2026-12-19T18:16:35.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 25,070 | 168,948 | $162,464,616 | 70.82% | 20.06% |
| 7d | 111,168 | 1,128,380 | $1,284,771,332 | 85.85% | 20.10% |
| all | 605,472 | 11,015,770 | $15,234,495,260 | 88.71% | 9.73% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $11,096,001 | 27 | 27 | 77.8% | USDC/USDT |
| 2 | [0x4022983d508537c9d4057d5a68dd0b6f91641c1e](https://etherscan.io/address/0x4022983d508537c9d4057d5a68dd0b6f91641c1e) | $3,068,508 | 20 | 12 | 0.0% | USDC/USDT |
| 3 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $2,989,115 | 13 | 13 | 0.0% | USDC/USDT |
| 4 | [0x4219cda0b930e73f8e4f507365d9072dcbf4b685](https://robinhoodchain.blockscout.com/address/0x4219cda0b930e73f8e4f507365d9072dcbf4b685) | $2,983,956 | 44 | 44 | 0.0% | WETH/USDG |
| 5 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $2,571,620 | 175 | 145 | 0.0% | USDC/USDT |
| 6 | [0xcbb6ae51eb69f0a86421462e52549c6bfab43d2e](https://etherscan.io/address/0xcbb6ae51eb69f0a86421462e52549c6bfab43d2e) | $2,193,066 | 32 | 19 | 0.0% | USDC/USDT |
| 7 | [0x777cc339592d1949af3fd355f8df408472171e21](https://etherscan.io/address/0x777cc339592d1949af3fd355f8df408472171e21) | $2,109,450 | 241 | 79 | 0.0% | WETH/USDC |
| 8 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://robinhoodchain.blockscout.com/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $2,014,783 | 167 | 113 | 40.7% | USDC/USDT |
| 9 | [0xef8afb58887f84ccb6910fa9fb7db3dd2671ab7a](https://bscscan.com/address/0xef8afb58887f84ccb6910fa9fb7db3dd2671ab7a) | $1,811,843 | 2,253 | 2,253 | 100.0% | USDC/USDT |
| 10 | [0x99b7a4af8b00b75dad637bca070dedf54011199b](https://etherscan.io/address/0x99b7a4af8b00b75dad637bca070dedf54011199b) | $1,757,769 | 52 | 44 | 0.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 251 addresses and accounts for 70.82% of estimated 24-hour pool turnover. Its entry cutoff is $112,001, compared with median wallet volume of $100.
Of 168,948 swaps, 168,948 have a USD estimate; 38,693 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 6,055 | 30,274 | 60,548 |
| Trading volume entry cutoff ≈ | $228,782 | $13,362 | $3,929 |
| Lifetime volume total ≈ | $13,515,238,157 | $14,832,132,578 | $15,053,157,738 |
| Volume in last 24h total ≈ | $131,420,882 | $155,794,665 | $158,954,738 |
| Lifetime volume median ≈ | $514,336 | $45,636 | $13,361 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 206 | 16 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 103 | 622 | 1043 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $4,993 | $2,266 | $1,410 |
| Lifetime deposits median, historical LPs only ≈ | $44,405 | $18,336 | $8,015 |

## Liquidity providers

Full LP history: complete. 7,997 historical owners; 4,306 owners with open shares; 4,298 positive, fully valued active portfolios.
Known active liquidity: $31,097,929. Cumulative deposits: $374,167,240; withdrawals: $344,013,694. Both token legs use synced spot quotes; repeated capital counts again in flows.
8 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $113,888 | 43 | 64.27% |
| Top 5% | $14,899 | 215 | 84.29% |
| Top 10% | $5,668 | 430 | 90.78% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $228,782 | 235 / 6,055 | 103 | $4,993 | $44,405 |
| Top 5% | $13,362 | 1,313 / 30,274 | 622 | $2,266 | $18,336 |
| Top 10% | $3,929 | 2,199 / 60,548 | 1,043 | $1,410 | $8,015 |

### LP snapshot verification

313 pools verified against pinned contract storage; 2,493 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26666147, 2026-12-19T18:16:35.000Z, hash 0x0eec64ec55bfd1fcf465a8045547c9406ba8fd3478e3d35ffc870b78e06fe3a3.
- BNB Chain: block 140305099, 2026-12-19T18:28:48.000Z, hash 0x07729e7acf2eded86db05608b39ac4959cf0a97d7454740df46c834e0933c6e2.
- Robinhood: block 142089783, 2026-12-19T18:29:20.000Z, hash 0x4fa7483db59aba83722808537d7897613f6b9229107be720934178a604523fc6.
