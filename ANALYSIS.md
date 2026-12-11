# Metric trader analysis

Indexed cutoff: 2026-12-11T00:01:11.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 22,213 | 127,308 | $123,916,195 | 72.59% | 19.50% |
| 7d | 102,900 | 1,031,204 | $1,411,982,354 | 84.75% | 15.75% |
| all | 531,731 | 9,592,995 | $13,730,060,889 | 88.08% | 9.78% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x6214f59748490c92424706a66c4f21f959909623](https://etherscan.io/address/0x6214f59748490c92424706a66c4f21f959909623) | $4,838,600 | 13 | 13 | 0.0% | USDC/USDT |
| 2 | [0xb4fb31e7b1471a8e52dd1e962a281a732ead59c1](https://etherscan.io/address/0xb4fb31e7b1471a8e52dd1e962a281a732ead59c1) | $3,738,689 | 3 | 3 | 33.3% | USDC/USDT |
| 3 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $3,545,565 | 17 | 17 | 0.0% | USDC/USDT |
| 4 | [0xd0a6db95f52d2a0285bf2f920c9bd527407b47a8](https://etherscan.io/address/0xd0a6db95f52d2a0285bf2f920c9bd527407b47a8) | $3,250,455 | 6 | 6 | 100.0% | USDC/USDT |
| 5 | [0xace00000a77b2d4f503692f4c6c9e0b1d5469c42](https://etherscan.io/address/0xace00000a77b2d4f503692f4c6c9e0b1d5469c42) | $1,876,330 | 2 | 2 | 0.0% | USDC/USDT |
| 6 | [0x8f4f3abce1c65cd5207f480172da4b580b0f205a](https://etherscan.io/address/0x8f4f3abce1c65cd5207f480172da4b580b0f205a) | $1,768,272 | 14 | 11 | 0.0% | USDC/USDT |
| 7 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://robinhoodchain.blockscout.com/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $1,529,825 | 135 | 93 | 81.5% | USDC/USDT |
| 8 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $1,456,117 | 2,309 | 2,009 | 0.0% | USDC/USDT |
| 9 | [0xa0508ef7f5939b09108c50952f4b0d299a0d78e1](https://etherscan.io/address/0xa0508ef7f5939b09108c50952f4b0d299a0d78e1) | $1,138,298 | 28 | 27 | 0.0% | USDC/USDT |
| 10 | [0x2ee7a685bedf18bb2667e4cd7848595e92d68587](https://etherscan.io/address/0x2ee7a685bedf18bb2667e4cd7848595e92d68587) | $1,021,076 | 2 | 2 | 100.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 223 addresses and accounts for 72.59% of estimated 24-hour pool turnover. Its entry cutoff is $106,577, compared with median wallet volume of $54.
Of 127,308 swaps, 127,308 have a USD estimate; 39,155 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,318 | 26,587 | 53,174 |
| Trading volume entry cutoff ≈ | $245,523 | $14,442 | $4,289 |
| Lifetime volume total ≈ | $12,092,870,465 | $13,349,170,226 | $13,559,238,653 |
| Volume in last 24h total ≈ | $104,921,777 | $119,270,220 | $121,401,836 |
| Lifetime volume median ≈ | $507,063 | $49,280 | $14,442 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 218 | 17 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 95 | 587 | 1046 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $5,009 | $2,099 | $1,544 |
| Lifetime deposits median, historical LPs only ≈ | $42,131 | $17,479 | $7,862 |

## Liquidity providers

Full LP history: complete. 7,731 historical owners; 4,430 owners with open shares; 4,428 positive, fully valued active portfolios.
Known active liquidity: $25,405,288. Cumulative deposits: $338,358,271; withdrawals: $313,027,521. Both token legs use synced spot quotes; repeated capital counts again in flows.
2 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $97,923 | 45 | 57.84% |
| Top 5% | $14,678 | 222 | 81.21% |
| Top 10% | $5,180 | 443 | 88.98% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $245,523 | 210 / 5,318 | 95 | $5,009 | $42,131 |
| Top 5% | $14,442 | 1,195 / 26,587 | 587 | $2,099 | $17,479 |
| Top 10% | $4,289 | 2,029 / 53,174 | 1,046 | $1,544 | $7,862 |

### LP snapshot verification

280 pools verified against pinned contract storage; 2,184 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26603255, 2026-12-11T00:01:11.000Z, hash 0x21e892edd02ab12a777048ebf6d57f03e3d3391268c23d2598e480d0bd8d0066.
- BNB Chain: block 138624446, 2026-12-11T00:13:28.000Z, hash 0x7952d556bf54d232fb2027f4cbf3e6e69445d929c479b2eda6ae9e42f0749b73.
- Robinhood: block 135112629, 2026-12-11T00:14:03.000Z, hash 0xb370eb5d260669d2d1b1f24b50fc785c157e2858d36e6d2d0cd958a3984b32bd.
