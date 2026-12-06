# Metric trader analysis

Indexed cutoff: 2026-12-06T13:19:23.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 20,391 | 141,416 | $150,309,192 | 72.19% | 19.12% |
| 7d | 129,954 | 1,555,149 | $1,962,593,138 | 86.85% | 14.92% |
| all | 499,201 | 9,001,694 | $13,024,294,479 | 87.80% | 10.05% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0xa1dc78095fa86d9ae2dc9207d4ddc670ec734361](https://etherscan.io/address/0xa1dc78095fa86d9ae2dc9207d4ddc670ec734361) | $4,575,627 | 72 | 68 | 0.0% | USDC/USDT |
| 2 | [0x5d1c00b0c10d2a4cf4c0ecaf091ee6d4f4f70c4a](https://etherscan.io/address/0x5d1c00b0c10d2a4cf4c0ecaf091ee6d4f4f70c4a) | $3,748,118 | 27 | 24 | 0.0% | USDC/USDT |
| 3 | [0x5da653887e24138ed983e906599a219daf596617](https://robinhoodchain.blockscout.com/address/0x5da653887e24138ed983e906599a219daf596617) | $3,594,391 | 3,324 | 3,324 | 0.0% | WETH/USDG |
| 4 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $3,378,501 | 3,390 | 2,397 | 0.0% | USDC/USDT |
| 5 | [0x0cab9af0ecfc663e55bb850089ebf6af1bbf46de](https://etherscan.io/address/0x0cab9af0ecfc663e55bb850089ebf6af1bbf46de) | $3,163,692 | 20 | 20 | 0.0% | USDC/USDT |
| 6 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $2,540,104 | 132 | 122 | 0.0% | USDC/USDT |
| 7 | [0x516ecc7e24c953aec27da8ae645b605bc8ed74e6](https://etherscan.io/address/0x516ecc7e24c953aec27da8ae645b605bc8ed74e6) | $2,306,067 | 59 | 50 | 0.0% | USDC/USDT |
| 8 | [0x8693822376e8b4b99b7a34c765ba2ea090647f00](https://etherscan.io/address/0x8693822376e8b4b99b7a34c765ba2ea090647f00) | $2,063,153 | 29 | 19 | 0.0% | USDC/USDT |
| 9 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://etherscan.io/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $1,720,117 | 107 | 81 | 53.3% | USDC/USDT |
| 10 | [0x280000f00c70cb9a08070ecb403c5b98de59ac8f](https://etherscan.io/address/0x280000f00c70cb9a08070ecb403c5b98de59ac8f) | $1,655,778 | 5 | 3 | 100.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 204 addresses and accounts for 72.19% of estimated 24-hour pool turnover. Its entry cutoff is $139,659, compared with median wallet volume of $70.
Of 141,416 swaps, 141,416 have a USD estimate; 43,582 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 4,993 | 24,961 | 49,921 |
| Trading volume entry cutoff ≈ | $251,470 | $14,907 | $4,452 |
| Lifetime volume total ≈ | $11,435,610,747 | $12,654,248,317 | $12,858,222,411 |
| Volume in last 24h total ≈ | $130,829,746 | $145,119,061 | $147,702,659 |
| Lifetime volume median ≈ | $518,447 | $50,305 | $14,907 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 233 | 17 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 97 | 596 | 1063 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $2,152 | $2,383 | $1,511 |
| Lifetime deposits median, historical LPs only ≈ | $45,114 | $16,987 | $7,791 |

## Liquidity providers

Full LP history: complete. 7,622 historical owners; 4,588 owners with open shares; 4,584 positive, fully valued active portfolios.
Known active liquidity: $27,007,484. Cumulative deposits: $325,330,187; withdrawals: $298,509,382. Both token legs use synced spot quotes; repeated capital counts again in flows.
4 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $88,410 | 46 | 59.35% |
| Top 5% | $14,527 | 230 | 82.00% |
| Top 10% | $5,133 | 459 | 89.50% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $251,470 | 196 / 4,993 | 97 | $2,152 | $45,114 |
| Top 5% | $14,907 | 1,133 / 24,961 | 596 | $2,383 | $16,987 |
| Top 10% | $4,452 | 1,949 / 49,921 | 1,063 | $1,511 | $7,791 |

### LP snapshot verification

248 pools verified against pinned contract storage; 2,058 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26571409, 2026-12-06T13:19:23.000Z, hash 0x57f337e883d8f8545ed48c633e471b17f669e7adaebf7230a0f3801121ce5fd9.
- BNB Chain: block 137771340, 2026-12-06T13:31:31.000Z, hash 0xa5ff16307de56762959c278d6a0139daedf8b14ccf78b5e8dd45884c31aafbff.
- Robinhood: block 131482242, 2026-12-06T13:32:06.000Z, hash 0xe5245a93e94f85e2ce46e87ac5408202e2c5a28fd749663b3e0f15b679358e61.
