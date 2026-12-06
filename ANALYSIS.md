# Metric trader analysis

Indexed cutoff: 2026-12-06T03:46:35.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 20,322 | 152,639 | $224,180,627 | 73.38% | 18.19% |
| 7d | 133,227 | 1,613,815 | $1,988,755,779 | 87.04% | 14.68% |
| all | 496,186 | 8,949,326 | $12,979,980,011 | 87.77% | 10.08% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x5d1c00b0c10d2a4cf4c0ecaf091ee6d4f4f70c4a](https://etherscan.io/address/0x5d1c00b0c10d2a4cf4c0ecaf091ee6d4f4f70c4a) | $5,892,188 | 60 | 51 | 0.0% | USDC/USDT |
| 2 | [0xa1dc78095fa86d9ae2dc9207d4ddc670ec734361](https://etherscan.io/address/0xa1dc78095fa86d9ae2dc9207d4ddc670ec734361) | $5,375,636 | 96 | 89 | 0.0% | USDC/USDT |
| 3 | [0x6d164ee84397bad84548975684b65b6f4db690a8](https://etherscan.io/address/0x6d164ee84397bad84548975684b65b6f4db690a8) | $5,045,880 | 166 | 83 | 0.0% | USDC/USDT |
| 4 | [0xf6d7c5b12ad519b7dde5dd54b188066df80bc253](https://etherscan.io/address/0xf6d7c5b12ad519b7dde5dd54b188066df80bc253) | $4,222,909 | 26 | 16 | 0.0% | USDC/USDT |
| 5 | [0x8693822376e8b4b99b7a34c765ba2ea090647f00](https://etherscan.io/address/0x8693822376e8b4b99b7a34c765ba2ea090647f00) | $3,939,359 | 84 | 50 | 0.0% | USDC/USDT |
| 6 | [0x0cab9af0ecfc663e55bb850089ebf6af1bbf46de](https://etherscan.io/address/0x0cab9af0ecfc663e55bb850089ebf6af1bbf46de) | $3,803,711 | 19 | 19 | 0.0% | USDC/USDT |
| 7 | [0xbee7c5fd94c72067d1dd447a4b7f4bc7bbf7ccce](https://etherscan.io/address/0xbee7c5fd94c72067d1dd447a4b7f4bc7bbf7ccce) | $3,344,119 | 70 | 57 | 0.0% | WETH/USDC |
| 8 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $3,157,107 | 4,394 | 2,949 | 0.0% | USDC/USDT |
| 9 | [0xbee584df29c8223df7347ada7d4de76175efcccf](https://etherscan.io/address/0xbee584df29c8223df7347ada7d4de76175efcccf) | $3,004,517 | 72 | 64 | 0.0% | WETH/USDC |
| 10 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $2,997,917 | 138 | 124 | 0.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 204 addresses and accounts for 73.38% of estimated 24-hour pool turnover. Its entry cutoff is $210,669, compared with median wallet volume of $68.
Of 152,639 swaps, 152,639 have a USD estimate; 47,111 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 4,962 | 24,810 | 49,619 |
| Trading volume entry cutoff ≈ | $252,389 | $14,982 | $4,477 |
| Lifetime volume total ≈ | $11,392,137,750 | $12,610,504,505 | $12,814,175,852 |
| Volume in last 24h total ≈ | $199,989,832 | $218,839,098 | $221,586,424 |
| Lifetime volume median ≈ | $519,007 | $50,592 | $14,982 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 235.5 | 17 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 98 | 603 | 1068 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $2,060 | $2,363 | $1,491 |
| Lifetime deposits median, historical LPs only ≈ | $44,830 | $16,691 | $7,726 |

## Liquidity providers

Full LP history: complete. 7,617 historical owners; 4,617 owners with open shares; 4,613 positive, fully valued active portfolios.
Known active liquidity: $26,856,808. Cumulative deposits: $322,116,807; withdrawals: $295,328,817. Both token legs use synced spot quotes; repeated capital counts again in flows.
4 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $95,128 | 47 | 59.63% |
| Top 5% | $14,489 | 231 | 82.01% |
| Top 10% | $5,039 | 462 | 89.50% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $252,389 | 196 / 4,962 | 98 | $2,060 | $44,830 |
| Top 5% | $14,982 | 1,133 / 24,810 | 603 | $2,363 | $16,691 |
| Top 10% | $4,477 | 1,944 / 49,619 | 1,068 | $1,491 | $7,726 |

### LP snapshot verification

248 pools verified against pinned contract storage; 2,043 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26568555, 2026-12-06T03:46:35.000Z, hash 0x9d509c9a587a7e4acc9918ca0fd5533fb24b1e55c32f575af5728dbe61399b5e.
- BNB Chain: block 137694980, 2026-12-06T03:58:40.000Z, hash 0xe754f4092954d09b0c4d8bbc59f1d682945629d83e037bfa1cf7862b486a757e.
- Robinhood: block 131173941, 2026-12-06T03:59:14.000Z, hash 0x2ba3fa07a6da0ac4939caf1c2c01064b3177b4cc34f770614313d3f5d7a114dc.
