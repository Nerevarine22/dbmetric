# Metric trader analysis

Indexed cutoff: 2026-12-02T04:19:23.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 32,655 | 219,247 | $216,564,390 | 76.04% | 28.95% |
| 7d | 130,180 | 1,626,408 | $1,598,063,748 | 87.19% | 22.25% |
| all | 457,737 | 8,164,038 | $11,751,855,373 | 87.12% | 10.61% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x52bdecf278721dc919a1510bedd21a14c6cd1495](https://etherscan.io/address/0x52bdecf278721dc919a1510bedd21a14c6cd1495) | $32,587,929 | 121 | 79 | 98.3% | WBNB/USDT |
| 2 | [0xc8ad355c8291cbd52e738ed1df1f5ccbbbbf00ee](https://etherscan.io/address/0xc8ad355c8291cbd52e738ed1df1f5ccbbbbf00ee) | $5,797,667 | 3 | 1 | 100.0% | WETH/USDC |
| 3 | [0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2](https://etherscan.io/address/0x7d96d9805433a9c1ea09530830f9d7bcf699a3e2) | $5,392,665 | 19 | 19 | 100.0% | USDC/USDT |
| 4 | [0xf6d7c5b12ad519b7dde5dd54b188066df80bc253](https://etherscan.io/address/0xf6d7c5b12ad519b7dde5dd54b188066df80bc253) | $4,258,820 | 37 | 25 | 0.0% | USDC/USDT |
| 5 | [0xbee242d3a94420551c65f5b16d9a1c918910cccd](https://etherscan.io/address/0xbee242d3a94420551c65f5b16d9a1c918910cccd) | $3,499,328 | 20 | 17 | 0.0% | USDC/USDT |
| 6 | [0xa7842153fde380a864726d0e91f14f6ffab7d46c](https://etherscan.io/address/0xa7842153fde380a864726d0e91f14f6ffab7d46c) | $3,340,951 | 24 | 24 | 100.0% | USDC/USDT |
| 7 | [0x7faeaecccfbc74c18d8d1ae4c07f33d320cc083e](https://etherscan.io/address/0x7faeaecccfbc74c18d8d1ae4c07f33d320cc083e) | $2,720,456 | 108 | 90 | 0.0% | USDC/USDT |
| 8 | [0x4d551d74e851bd93ce44d5f588ba14623249cdda](https://etherscan.io/address/0x4d551d74e851bd93ce44d5f588ba14623249cdda) | $1,749,183 | 1 | 1 | 0.0% | USDC/USDT |
| 9 | [0x1ae2de3785f4632e279284fd58f8f6315016cb85](https://bscscan.com/address/0x1ae2de3785f4632e279284fd58f8f6315016cb85) | $1,694,855 | 78 | 54 | 100.0% | BTCB/USDT |
| 10 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://bscscan.com/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $1,643,842 | 202 | 124 | 83.2% | USDC/USDT |

## Interpretation

The top-volume cohort contains 327 addresses and accounts for 76.04% of estimated 24-hour pool turnover. Its entry cutoff is $119,274, compared with median wallet volume of $80.
Of 219,247 swaps, 219,247 have a USD estimate; 42,835 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 4,578 | 22,887 | 45,774 |
| Trading volume entry cutoff ≈ | $259,832 | $15,395 | $4,623 |
| Lifetime volume total ≈ | $10,238,290,854 | $11,400,642,233 | $11,594,719,327 |
| Volume in last 24h total ≈ | $188,166,246 | $207,747,611 | $211,279,289 |
| Lifetime volume median ≈ | $516,675 | $52,030 | $15,393 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 262 | 18 | 10 |
| Active UTC days median | 14 | 4 | 2 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 96 | 655 | 1156 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $3,465 | $2,503 | $1,573 |
| Lifetime deposits median, historical LPs only ≈ | $38,285 | $15,845 | $7,813 |

## Liquidity providers

Full LP history: complete. 7,532 historical owners; 4,970 owners with open shares; 4,969 positive, fully valued active portfolios.
Known active liquidity: $33,031,383. Cumulative deposits: $324,113,950; withdrawals: $291,718,921. Both token legs use synced spot quotes; repeated capital counts again in flows.
1 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $115,376 | 50 | 58.39% |
| Top 5% | $16,556 | 249 | 82.02% |
| Top 10% | $6,048 | 497 | 89.66% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $259,832 | 180 / 4,578 | 96 | $3,465 | $38,285 |
| Top 5% | $15,395 | 1,078 / 22,887 | 655 | $2,503 | $15,845 |
| Top 10% | $4,623 | 1,854 / 45,774 | 1,156 | $1,573 | $7,813 |

### LP snapshot verification

245 pools verified against pinned contract storage; 1,910 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26539995, 2026-12-02T04:19:23.000Z, hash 0x220e7139849b0f02df2419620e02257ed67340da27d3c4bd10acf3fe0ab60ce8.
- BNB Chain: block 136934543, 2026-12-02T04:31:32.000Z, hash 0xe7e7285e00ad18fa123abc25f0d5f8736509c648045d8fd6be7ddb3428f56f7f.
- Robinhood: block 127892956, 2026-12-02T04:32:07.000Z, hash 0x325ee48dd09690abe88c437be9c2ce833a6c3f4eb1a2476bb632abdc4325a126.
