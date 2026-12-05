# Metric trader analysis

Indexed cutoff: 2026-12-05T22:08:35.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 22,677 | 178,715 | $294,344,415 | 73.93% | 19.54% |
| 7d | 134,146 | 1,631,293 | $1,987,660,540 | 87.16% | 14.63% |
| all | 494,994 | 8,926,228 | $12,949,644,579 | 87.75% | 10.10% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x5d1c00b0c10d2a4cf4c0ecaf091ee6d4f4f70c4a](https://etherscan.io/address/0x5d1c00b0c10d2a4cf4c0ecaf091ee6d4f4f70c4a) | $11,825,032 | 76 | 66 | 0.0% | USDC/USDT |
| 2 | [0xf6d7c5b12ad519b7dde5dd54b188066df80bc253](https://etherscan.io/address/0xf6d7c5b12ad519b7dde5dd54b188066df80bc253) | $10,520,223 | 60 | 25 | 0.0% | USDC/USDT |
| 3 | [0x5c3593481cba011737e36ded62f1797c9f6afce1](https://etherscan.io/address/0x5c3593481cba011737e36ded62f1797c9f6afce1) | $6,273,730 | 135 | 107 | 71.9% | WETH/USDC |
| 4 | [0xa1dc78095fa86d9ae2dc9207d4ddc670ec734361](https://etherscan.io/address/0xa1dc78095fa86d9ae2dc9207d4ddc670ec734361) | $5,464,769 | 92 | 83 | 0.0% | USDC/USDT |
| 5 | [0x6d164ee84397bad84548975684b65b6f4db690a8](https://etherscan.io/address/0x6d164ee84397bad84548975684b65b6f4db690a8) | $4,808,009 | 146 | 74 | 0.0% | USDC/USDT |
| 6 | [0x8693822376e8b4b99b7a34c765ba2ea090647f00](https://etherscan.io/address/0x8693822376e8b4b99b7a34c765ba2ea090647f00) | $4,661,709 | 96 | 58 | 0.0% | USDC/USDT |
| 7 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $3,989,079 | 116 | 103 | 0.0% | USDC/USDT |
| 8 | [0xbee7c5fd94c72067d1dd447a4b7f4bc7bbf7ccce](https://etherscan.io/address/0xbee7c5fd94c72067d1dd447a4b7f4bc7bbf7ccce) | $3,340,345 | 68 | 56 | 0.0% | WETH/USDC |
| 9 | [0xcdcbe87907218f51666a8ae2e7e729cf8f094a16](https://etherscan.io/address/0xcdcbe87907218f51666a8ae2e7e729cf8f094a16) | $3,337,341 | 6 | 6 | 100.0% | USDC/USDT |
| 10 | [0xbee584df29c8223df7347ada7d4de76175efcccf](https://etherscan.io/address/0xbee584df29c8223df7347ada7d4de76175efcccf) | $3,301,832 | 71 | 64 | 0.0% | WETH/USDC |

## Interpretation

The top-volume cohort contains 227 addresses and accounts for 73.93% of estimated 24-hour pool turnover. Its entry cutoff is $244,294, compared with median wallet volume of $78.
Of 178,715 swaps, 178,715 have a USD estimate; 57,320 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 4,950 | 24,750 | 49,500 |
| Trading volume entry cutoff ≈ | $252,562 | $14,998 | $4,483 |
| Lifetime volume total ≈ | $11,363,901,593 | $12,580,613,071 | $12,784,085,800 |
| Volume in last 24h total ≈ | $262,867,904 | $287,435,321 | $291,142,569 |
| Lifetime volume median ≈ | $519,892 | $50,644 | $14,998 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 239 | 17 | 10 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 97 | 602 | 1066 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $2,074 | $2,165 | $1,480 |
| Lifetime deposits median, historical LPs only ≈ | $44,485 | $16,693 | $7,623 |

## Liquidity providers

Full LP history: complete. 7,616 historical owners; 4,618 owners with open shares; 4,614 positive, fully valued active portfolios.
Known active liquidity: $26,791,370. Cumulative deposits: $320,229,969; withdrawals: $293,406,478. Both token legs use synced spot quotes; repeated capital counts again in flows.
4 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $87,943 | 47 | 60.22% |
| Top 5% | $14,417 | 231 | 82.12% |
| Top 10% | $4,981 | 462 | 89.54% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $252,562 | 196 / 4,950 | 97 | $2,074 | $44,485 |
| Top 5% | $14,998 | 1,133 / 24,750 | 602 | $2,165 | $16,693 |
| Top 10% | $4,483 | 1,944 / 49,500 | 1,066 | $1,480 | $7,623 |

### LP snapshot verification

248 pools verified against pinned contract storage; 2,041 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26566869, 2026-12-05T22:08:35.000Z, hash 0x4efbc0d5cc3fd56930c7571bb11fc467b1a2e91283152bb6226ac44966c773f7.
- BNB Chain: block 137649961, 2026-12-05T22:20:56.000Z, hash 0x83ffa82271c27a52bba9f57025de7ad9a9a08445865eaa75450e68f79b012391.
- Robinhood: block 130991305, 2026-12-05T22:21:30.000Z, hash 0x36ec1e4d7bfb0398d03c5c57bfbb8c6147e519b2a03d556a01bf2545914934a1.
