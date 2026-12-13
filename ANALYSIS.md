# Metric trader analysis

Indexed cutoff: 2026-12-12T23:58:47.000Z. Networks: Ethereum, BNB Chain, Robinhood.
All-time registry coverage: complete.

| Window | Traders | Swaps | Estimated volume | Top 1% share | Top 10 share |
| --- | ---: | ---: | ---: | ---: | ---: |
| 24h | 25,712 | 153,401 | $73,668,827 | 71.10% | 16.24% |
| 7d | 104,325 | 981,089 | $1,002,789,032 | 84.53% | 16.66% |
| all | 549,802 | 9,914,284 | $13,963,648,332 | 88.29% | 9.66% |

## Top addresses over 24 hours

| Rank | Address | Estimated volume | Swaps | Transactions | Direct router | Favorite pool |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | [0x68e7e72938db36a5cbbca7b52c71dbbaadfb8264](https://etherscan.io/address/0x68e7e72938db36a5cbbca7b52c71dbbaadfb8264) | $2,830,742 | 7 | 5 | 0.0% | USDC/USDT |
| 2 | [0x6b28fb12ee41baa9d1df16971de53adde6d1be5b](https://etherscan.io/address/0x6b28fb12ee41baa9d1df16971de53adde6d1be5b) | $1,691,271 | 1 | 1 | 0.0% | USDC/USDT |
| 3 | [0xef8afb58887f84ccb6910fa9fb7db3dd2671ab7a](https://bscscan.com/address/0xef8afb58887f84ccb6910fa9fb7db3dd2671ab7a) | $1,575,544 | 2,317 | 2,317 | 100.0% | USDC/USDT |
| 4 | [0x55357e5e82b62079fa1a399143e1ea15de2773c1](https://etherscan.io/address/0x55357e5e82b62079fa1a399143e1ea15de2773c1) | $1,133,967 | 5 | 5 | 0.0% | USDC/USDT |
| 5 | [0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3](https://bscscan.com/address/0x0b4923a701357fb4b33574e76b9be43ccb9bc4e3) | $961,278 | 2,487 | 2,207 | 0.0% | USDC/USDT |
| 6 | [0x9cbf099ff424979439dfba03f00b5961784c06ce](https://etherscan.io/address/0x9cbf099ff424979439dfba03f00b5961784c06ce) | $809,160 | 4 | 3 | 100.0% | USDC/USDT |
| 7 | [0xf70da97812cb96acdf810712aa562db8dfa3dbef](https://bscscan.com/address/0xf70da97812cb96acdf810712aa562db8dfa3dbef) | $785,908 | 116 | 72 | 61.2% | USDC/USDT |
| 8 | [0x840e3f5213de6e8a5a284d35611eac1c997e06f4](https://bscscan.com/address/0x840e3f5213de6e8a5a284d35611eac1c997e06f4) | $765,233 | 2,206 | 1,851 | 0.0% | USDC/USDT |
| 9 | [0xee74fd4a91f18ed4f609de5b8b51a56298dff8c6](https://bscscan.com/address/0xee74fd4a91f18ed4f609de5b8b51a56298dff8c6) | $707,361 | 1,711 | 1,711 | 100.0% | USDC/USDT |
| 10 | [0xfb4f294f514fe7d12b5c45370bbebf1070d2f314](https://etherscan.io/address/0xfb4f294f514fe7d12b5c45370bbebf1070d2f314) | $702,035 | 2 | 2 | 0.0% | USDC/USDT |

## Interpretation

The top-volume cohort contains 258 addresses and accounts for 71.10% of estimated 24-hour pool turnover. Its entry cutoff is $46,706, compared with median wallet volume of $51.
Of 153,401 swaps, 153,401 have a USD estimate; 34,257 use current metadata prices rather than a stable-unit estimate.
Swaps and transaction counts are intentionally separate: multi-pool routes can inflate swap counts and sum turnover across several pools in one transaction. High volume alone does not establish profitability or identify an individual user.

Trader analysis covers transaction senders in registered canonical-factory pools. LP analysis below separately identifies position owners. Neither measures profits or wash-trading-adjusted end-user notional. USD values are estimates, not historical execution prices.

## Combined top-trader cohorts

All columns describe the same lifetime-volume-ranked addresses. Top 1% is nested in Top 5% and Top 10%; ties are included. Medians are group descriptions, not additional entry requirements. LP balances use the separate disclosed chain cutoffs.

| Metric | Top 1% | Top 5% | Top 10% |
| --- | ---: | ---: | ---: |
| Wallets | 5,499 | 27,491 | 54,981 |
| Trading volume entry cutoff ≈ | $239,207 | $13,934 | $4,137 |
| Lifetime volume total ≈ | $12,328,611,296 | $13,582,082,072 | $13,792,295,403 |
| Volume in last 24h total ≈ | $58,005,729 | $68,600,915 | $70,637,604 |
| Lifetime volume median ≈ | $502,952 | $47,369 | $13,934 |
| Volume in last 24h median ≈ | $0 | $0 | $0 |
| Swap transactions median | 215 | 16 | 9 |
| Active UTC days median | 14 | 4 | 3 |
| Pools created median | 0 | 0 | 0 |
| Active LPs | 98 | 587 | 1018 |
| Active liquidity median, all traders ≈ | $0 | $0 | $0 |
| Lifetime deposits median, all traders ≈ | Unavailable | Unavailable | Unavailable |
| Active liquidity median, active LPs only ≈ | $3,330 | $2,046 | $1,467 |
| Lifetime deposits median, historical LPs only ≈ | $34,048 | $17,815 | $7,766 |

## Liquidity providers

Full LP history: complete. 7,771 historical owners; 4,379 owners with open shares; 4,377 positive, fully valued active portfolios.
Known active liquidity: $27,513,907. Cumulative deposits: $347,406,656; withdrawals: $320,090,935. Both token legs use synced spot quotes; repeated capital counts again in flows.
2 active portfolios excluded from ranking; 0 pools failed valuation checks. Thresholds apply to positive, fully valued portfolios.

| LP cohort | Active capital entry cutoff | Wallets including ties | Share of valued capital |
| --- | ---: | ---: | ---: |
| Top 1% | $98,629 | 44 | 61.19% |
| Top 5% | $14,661 | 219 | 82.96% |
| Top 10% | $5,193 | 438 | 89.99% |

### Deposits of top traders

Groups are selected by lifetime swap volume. Medians describe LP participants in each trader group, not every trader. Active-value medians exclude unpriced portfolios; deposit medians include fully withdrawn historical LPs with priced flows.

| Trader group | Trader volume entry | Ever LP / traders | Active LPs | Median active LP | Median cumulative deposits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Top 1% | $239,207 | 219 / 5,499 | 98 | $3,330 | $34,048 |
| Top 5% | $13,934 | 1,221 / 27,491 | 587 | $2,046 | $17,815 |
| Top 10% | $4,137 | 2,073 / 54,981 | 1,018 | $1,467 | $7,766 |

### LP snapshot verification

281 pools verified against pinned contract storage; 2,229 pools reconstructed from complete LP and BinSwapped events.
- Ethereum: block 26617598, 2026-12-12T23:58:47.000Z, hash 0xf67ec4a00428f040fe549a34d04083d4699cc88b911858b9535d5ec98f777813.
- BNB Chain: block 139007743, 2026-12-13T00:10:54.000Z, hash 0x650bfe97813ace6ee4ff21a455d34e7f40beb6ff9ede2d0849221b102c8c0d4a.
- Robinhood: block 136698550, 2026-12-13T00:11:28.000Z, hash 0x1cee2be5b19451496952b3ad6d2ba0f9d96cb8a65ced9da86dedbb9f10d73fd2.
