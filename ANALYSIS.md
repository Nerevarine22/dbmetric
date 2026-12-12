# Metric trader analysis

Indexed cutoff: 2026-12-12T07:34:23.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 25,533 | 174,572 | $158,358,730 | 79.44% | 36.22% |
| 7d | 102,074 | 989,864 | $1,126,640,202 | 84.91% | 16.38% |
| all | 543,822 | 9,809,448 | $13,916,491,797 | 88.24% | 9.68% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0xeafef0b0683ec21c8af48b5bb6cd1888d6dd477b](https://robinhoodchain.blockscout.com/address/0xeafef0b0683ec21c8af48b5bb6cd1888d6dd477b) | $38,444,939 | 5,959 | 20 | 0.0% | WETH/USDG |
| 2 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $4,563,914 | 18 | 18 | 0.0% | USDC/USDT |
| 3 | [0x68e7e72938db36a5cbbca7b52c71dbbaadfb8264](https://etherscan.io/address/0x68e7e72938db36a5cbbca7b52c71dbbaadfb8264) | $2,769,271 | 7 | 5 | 0.0% | USDC/USDT |
| 4 | [0x92edaabf0d81bb303d8c85eb9bcd51415a5c6327](https://etherscan.io/address/0x92edaabf0d81bb303d8c85eb9bcd51415a5c6327) | $1,970,007 | 6 | 1 | 0.0% | USDC/USDT |
| 5 | [0x6214f59748490c92424706a66c4f21f959909623](https://etherscan.io/address/0x6214f59748490c92424706a66c4f21f959909623) | $1,805,795 | 18 | 18 | 0.0% | USDC/USDT |
| 6 | [0x6b28fb12ee41baa9d1df16971de53adde6d1be5b](https://etherscan.io/address/0x6b28fb12ee41baa9d1df16971de53adde6d1be5b) | $1,691,271 | 1 | 1 | 0.0% | USDC/USDT |
| 7 | [0x1d042c727d3f0b228a7438378e531773d1d8e353](https://etherscan.io/address/0x1d042c727d3f0b228a7438378e531773d1d8e353) | $1,577,181 | 189 | 157 | 0.0% | USDC/USDT |
| 8 | [0x557aaab5e7a6b6d6512fe91f30eecb4c457ea112](https://etherscan.io/address/0x557aaab5e7a6b6d6512fe91f30eecb4c457ea112) | $1,523,761 | 1 | 1 | 0.0% | USDC/USDT |
| 9 | [0xef8afb58887f84ccb6910fa9fb7db3dd2671ab7a](https://bscscan.com/address/0xef8afb58887f84ccb6910fa9fb7db3dd2671ab7a) | $1,515,677 | 2,233 | 2,233 | 100.0% | USDC/USDT |
| 10 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://bscscan.com/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $1,502,715 | 152 | 104 | 79.6% | USDC/USDT |

## Interpretation

The top-volume cohort contains 256 addresses and accounts for 79.44% of estimated 24-hour pool turnover. Its entry cutoff is $90,594, compared with median wallet volume of $52.
Of 174,572 swaps, 174,572 have a USD estimate; 42,242 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,439 | 27,192 | 54,383 |
| Trading volume entry cutoff ≈ | $242,131 | $14,119 | $4,180 |
| Lifetime volume total ≈ | $12,279,812,482 | $13,535,175,361 | $13,745,471,923 |
| Volume in last 24h total ≈ | $138,894,123 | $153,207,339 | $155,389,228 |
| Lifetime volume median ≈ | $504,332 | $48,087 | $14,119 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 216 | 16 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 97 | 583 | 1010 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $5,354 | $2,038 | $1,516 |
| Lifetime deposits median, historical LPs only ≈ | $35,198 | $17,787 | $7,826 |

## Liquidity providers

Full LP history: complete. 7,758 historical owners; 4,394 owners with open shares; 4,386 positive, fully valued active portfolios.
Known active liquidity: $28,102,158. Cumulative deposits: $346,604,285; withdrawals: $318,726,268. Both token legs use synced spot quotes; repeated capital counts again in flows.
8 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $100,008 | 44 | 61.21% |
| Top 5% | $14,735 | 220 | 83.10% |
| Top 10% | $5,266 | 439 | 90.14% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $242,131 | 215 / 5,439 | 97 | $5,354 | $35,198 |
| Top 5% | $14,119 | 1,213 / 27,192 | 583 | $2,038 | $17,787 |
| Top 10% | $4,180 | 2,054 / 54,383 | 1,010 | $1,516 | $7,826 |

### LP snapshot verification

280 pools verified against pinned contract storage; 2,211 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26612687, 2026-12-12T07:34:23.000Z, hash 0xd1033541b90e1fb8de878c14ed5ded12f1fb59c4735be55dd56128e7ab11bc33.
- BNB Chain: block 138876621, 2026-12-12T07:46:27.000Z, hash 0x1654ca6fe4ca53d91af288b9dbf3d6d26930c35e660e3329e1fbb473c2f355f3.
- Robinhood: block 136170762, 2026-12-12T07:47:00.000Z, hash 0xf5db89bf18a044b3186c24a5adec6e62531caf8033e63f6b383b8135e0f5cfce.
