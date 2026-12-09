# Metric trader analysis

Indexed cutoff: 2026-12-09T02:27:11.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 21,731 | 126,494 | $138,195,485 | 70.71% | 20.91% |
| 7d | 114,055 | 1,183,341 | $1,720,606,805 | 85.89% | 14.73% |
| all | 516,748 | 9,334,084 | $13,460,265,548 | 87.96% | 9.90% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x8542f5820e5e42d8ba5ed6c2edf185cdb0abcac4](https://robinhoodchain.blockscout.com/address/0x8542f5820e5e42d8ba5ed6c2edf185cdb0abcac4) | $7,357,688 | 7,835 | 7,835 | 0.0% | WETH/USDG |
| 2 | [0x6214f59748490c92424706a66c4f21f959909623](https://etherscan.io/address/0x6214f59748490c92424706a66c4f21f959909623) | $4,628,065 | 23 | 23 | 0.0% | USDC/USDT |
| 3 | [0xf6d7c5b12ad519b7dde5dd54b188066df80bc253](https://etherscan.io/address/0xf6d7c5b12ad519b7dde5dd54b188066df80bc253) | $3,629,812 | 89 | 33 | 0.0% | USDC/USDT |
| 4 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $2,730,724 | 2,380 | 1,984 | 0.0% | USDC/USDT |
| 5 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $2,610,634 | 12 | 12 | 0.0% | USDC/USDT |
| 6 | [0x842f821739d0b25a5c009ca3097b4dcb2d9ca6cf](https://etherscan.io/address/0x842f821739d0b25a5c009ca3097b4dcb2d9ca6cf) | $1,749,364 | 6 | 2 | 100.0% | WETH/USDC |
| 7 | [0x3a2db3c1fc55e855acd3267fb18e71a0d5506667](https://robinhoodchain.blockscout.com/address/0x3a2db3c1fc55e855acd3267fb18e71a0d5506667) | $1,658,604 | 21 | 19 | 100.0% | USDC/USDT |
| 8 | [0xa0508ef7f5939b09108c50952f4b0d299a0d78e1](https://etherscan.io/address/0xa0508ef7f5939b09108c50952f4b0d299a0d78e1) | $1,645,029 | 30 | 27 | 0.0% | USDC/USDT |
| 9 | [0x7f86d8b6ac42503646c3ecb9ca4940332627a8e3](https://etherscan.io/address/0x7f86d8b6ac42503646c3ecb9ca4940332627a8e3) | $1,497,112 | 32 | 32 | 0.0% | USDC/USDT |
| 10 | [0xacf0418485d2b41f37fc03a792513a819d96024b](https://etherscan.io/address/0xacf0418485d2b41f37fc03a792513a819d96024b) | $1,387,621 | 13 | 9 | 0.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 218 addresses and accounts for 70.71% of estimated 24-hour pool turnover. Its entry cutoff is $120,682, compared with median wallet volume of $56.
Of 126,494 swaps, 126,494 have a USD estimate; 38,210 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,168 | 25,838 | 51,675 |
| Trading volume entry cutoff ≈ | $248,062 | $14,748 | $4,373 |
| Lifetime volume total ≈ | $11,839,101,812 | $13,082,696,478 | $13,290,960,168 |
| Volume in last 24h total ≈ | $115,072,415 | $133,305,841 | $135,720,026 |
| Lifetime volume median ≈ | $509,838 | $49,973 | $14,748 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 223 | 17 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 94 | 599 | 1069 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $3,264 | $2,519 | $1,528 |
| Lifetime deposits median, historical LPs only ≈ | $39,451 | $16,814 | $7,761 |

## Liquidity providers

Full LP history: complete. 7,685 historical owners; 4,490 owners with open shares; 4,482 positive, fully valued active portfolios.
Known active liquidity: $26,615,673. Cumulative deposits: $331,843,413; withdrawals: $305,281,753. Both token legs use synced spot quotes; repeated capital counts again in flows.
8 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $95,419 | 45 | 58.72% |
| Top 5% | $14,820 | 225 | 81.75% |
| Top 10% | $5,185 | 449 | 89.27% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $248,062 | 201 / 5,168 | 94 | $3,264 | $39,451 |
| Top 5% | $14,748 | 1,170 / 25,838 | 599 | $2,519 | $16,814 |
| Top 10% | $4,373 | 1,990 / 51,675 | 1,069 | $1,528 | $7,761 |

### LP snapshot verification

267 pools verified against pinned contract storage; 2,138 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26589640, 2026-12-09T02:27:11.000Z, hash 0x70dacd1c79cc2bf1922643c780bfd3e39d735f9dcd74a29b72707905394b163a.
- BNB Chain: block 138260142, 2026-12-09T02:39:24.000Z, hash 0xbc9e373deb5625b8c63fa91756c632688263de30cbb09c6f4ff5978cd1ce1a36.
- Robinhood: block 133558428, 2026-12-09T02:39:59.000Z, hash 0x7a112ca03ff85326e0431991ed83f2ac6f4a0c4edb4321c66c2a8aa4da41d6fd.
