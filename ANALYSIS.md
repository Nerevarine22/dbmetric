# Metric trader analysis

Indexed cutoff: 2026-12-08T16:33:35.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 21,998 | 127,403 | $171,251,870 | 72.04% | 22.77% |
| 7d | 115,890 | 1,213,437 | $1,733,032,361 | 85.95% | 14.53% |
| all | 515,055 | 9,289,641 | $13,411,213,592 | 87.95% | 9.92% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x6214f59748490c92424706a66c4f21f959909623](https://etherscan.io/address/0x6214f59748490c92424706a66c4f21f959909623) | $8,571,139 | 52 | 51 | 0.0% | USDC/USDT |
| 2 | [0xf6d7c5b12ad519b7dde5dd54b188066df80bc253](https://etherscan.io/address/0xf6d7c5b12ad519b7dde5dd54b188066df80bc253) | $7,950,559 | 118 | 53 | 0.0% | USDC/USDT |
| 3 | [0x8542f5820e5e42d8ba5ed6c2edf185cdb0abcac4](https://robinhoodchain.blockscout.com/address/0x8542f5820e5e42d8ba5ed6c2edf185cdb0abcac4) | $5,744,390 | 4,011 | 4,011 | 0.0% | WETH/USDG |
| 4 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $4,142,100 | 19 | 19 | 0.0% | USDC/USDT |
| 5 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $3,756,634 | 2,299 | 1,858 | 0.0% | USDC/USDT |
| 6 | [0xad68296a8076a7d64344fdace8e32fe038c15c33](https://etherscan.io/address/0xad68296a8076a7d64344fdace8e32fe038c15c33) | $1,862,845 | 68 | 37 | 0.0% | USDC/USDT |
| 7 | [0x787d3f89ea90bc37fb854bf301046ed1d859db9e](https://etherscan.io/address/0x787d3f89ea90bc37fb854bf301046ed1d859db9e) | $1,853,793 | 5 | 4 | 0.0% | USDC/USDT |
| 8 | [0x41f6a54a627d31d7744cdf4a470cb3a32d6cb114](https://etherscan.io/address/0x41f6a54a627d31d7744cdf4a470cb3a32d6cb114) | $1,763,738 | 6 | 6 | 100.0% | USDC/USDT |
| 9 | [0x4bddad8237dc173b26f798628426fe4fac7db448](https://etherscan.io/address/0x4bddad8237dc173b26f798628426fe4fac7db448) | $1,675,506 | 13 | 13 | 0.0% | USDC/USDT |
| 10 | [0x51497124089abdec0d3749d6db082f66ca03750a](https://etherscan.io/address/0x51497124089abdec0d3749d6db082f66ca03750a) | $1,665,017 | 18 | 16 | 100.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 220 addresses and accounts for 72.04% of estimated 24-hour pool turnover. Its entry cutoff is $152,212, compared with median wallet volume of $60.
Of 127,403 swaps, 127,403 have a USD estimate; 37,256 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,151 | 25,753 | 51,506 |
| Trading volume entry cutoff ≈ | $248,166 | $14,762 | $4,382 |
| Lifetime volume total ≈ | $11,795,797,838 | $13,034,367,757 | $13,242,217,303 |
| Volume in last 24h total ≈ | $147,545,794 | $165,967,382 | $168,645,192 |
| Lifetime volume median ≈ | $510,918 | $49,953 | $14,761 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 224 | 17 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 94 | 597 | 1066 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $2,834 | $2,367 | $1,527 |
| Lifetime deposits median, historical LPs only ≈ | $39,513 | $16,843 | $7,761 |

## Liquidity providers

Full LP history: complete. 7,670 historical owners; 4,485 owners with open shares; 4,483 positive, fully valued active portfolios.
Known active liquidity: $26,728,027. Cumulative deposits: $328,134,147; withdrawals: $301,455,440. Both token legs use synced spot quotes; repeated capital counts again in flows.
2 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $96,578 | 45 | 58.80% |
| Top 5% | $14,788 | 225 | 82.04% |
| Top 10% | $5,130 | 449 | 89.44% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $248,166 | 201 / 5,151 | 94 | $2,834 | $39,513 |
| Top 5% | $14,762 | 1,167 / 25,753 | 597 | $2,367 | $16,843 |
| Top 10% | $4,382 | 1,985 / 51,506 | 1,066 | $1,527 | $7,761 |

### LP snapshot verification

267 pools verified against pinned contract storage; 2,119 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26586692, 2026-12-08T16:33:35.000Z, hash 0x14513a762313dd9f39f12ca0bf3692feb4c1d6ead1aab9142e63fc6da111163d.
- BNB Chain: block 138181069, 2026-12-08T16:46:00.000Z, hash 0x61c37c21a5336b4cdc087a89e29b8132dbb95dc22eeb53468ce246b5408a71f4.
- Robinhood: block 133217480, 2026-12-08T16:46:35.000Z, hash 0x4970dc9a926d46d02983b07ded33f8b2e0bafa55f78f2a68e9f24632fa077738.
