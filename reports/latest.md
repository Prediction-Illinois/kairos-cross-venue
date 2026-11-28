# Kairos cross-venue report, 2026-11-28

Generated 2026-11-28 19:37 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 911 | 561 | 0 of 227 | 1.0¢ (24 pairs) | 47 of 47 |
| Sports | 2,487 | 2,171 | 0 of 1,117 | 1.0¢ (400 pairs) | 4,890 of 4,930 |
| Crypto | 1,230 | 1,228 | 0 of 297 | 1.1¢ (28 pairs) | 4,757 of 5,346 |
| Economics & Finance | 431 | 393 | 0 of 222 | 0.6¢ (24 pairs) | 169 of 173 |
| Tech & Science | 667 | 658 | 0 of 179 | 2.0¢ (62 pairs) | 800 of 802 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 387 pairs fall outside the six divisions (Culture 387, Entertainment 157, Science and Technology 1).

## Pairs

Kairos listed 6,113 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 5,240 (86%), 74 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 561 of 562 |
| Elections & Politics | Kalshi–Polymarket | 0 of 175 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 174 |
| Sports | Polymarket–Predict.fun | 1,204 of 1,208 |
| Sports | Kalshi–Polymarket | 647 of 655 |
| Sports | Kalshi–Predict.fun | 279 of 430 |
| Sports | Polymarket–Hyperliquid | 0 of 65 |
| Sports | Predict.fun–Hyperliquid | 41 of 65 |
| Sports | Kalshi–Hyperliquid | 0 of 64 |
| Crypto | Polymarket–Predict.fun | 1,228 of 1,230 |
| Economics & Finance | Polymarket–Predict.fun | 393 of 393 |
| Economics & Finance | Kalshi–Polymarket | 0 of 19 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 19 |
| Tech & Science | Polymarket–Predict.fun | 658 of 658 |
| Tech & Science | Kalshi–Polymarket | 0 of 8 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 229 of 229 |
| Other | Kalshi–Polymarket | 0 of 81 |
| Other | Kalshi–Predict.fun | 0 of 77 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 554 |
| could not confirm both markets ask about the same team | 146 |
| different dates | 137 |
| could not line up the outcomes | 25 |
| Polymarket market not found | 6 |
| different start times | 3 |
| could not tell which outcome is the Kalshi YES outcome | 2 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 227 | 185 | 15 | 0 |
| Sports | 647 | 10 | 0 | 470 | 146 | 2 | 0 |
| Crypto | 0 | 0 | 0 | 297 | 195 | 6 | 0 |
| Economics & Finance | 0 | 0 | 0 | 222 | 167 | 14 | 0 |
| Tech & Science | 0 | 0 | 0 | 179 | 131 | 7 | 0 |
| Other | 0 | 0 | 0 | 58 | 45 | 6 | 0 |

Not priced: no Predict.fun trades yet 3,099; no live quotes for Hyperliquid yet 41.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 24 | 48 | 1.0¢ | 3.6¢ | 35% |
| Sports | 400 | 1,440 | 1.0¢ | 2.0¢ | 18% |
| Crypto | 28 | 33 | 1.1¢ | 5.9¢ | 48% |
| Economics & Finance | 24 | 94 | 0.6¢ | 1.6¢ | 10% |
| Tech & Science | 62 | 96 | 2.0¢ | 6.2¢ | 59% |
| Other | 5 | 12 | 0.4¢ | 1.1¢ | 0% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 24 | 1.0¢ | 3.6¢ |
| Sports | Kalshi–Polymarket | 165 | 1.0¢ | 2.0¢ |
| Sports | Kalshi–Predict.fun | 102 | 1.0¢ | 3.0¢ |
| Sports | Polymarket–Predict.fun | 116 | 1.0¢ | 2.2¢ |
| Sports | Predict.fun–Hyperliquid | 17 | 0.8¢ | 1.5¢ |
| Crypto | Polymarket–Predict.fun | 28 | 1.1¢ | 5.9¢ |
| Economics & Finance | Polymarket–Predict.fun | 24 | 0.6¢ | 1.6¢ |
| Tech & Science | Polymarket–Predict.fun | 62 | 2.0¢ | 6.2¢ |
| Other | Polymarket–Predict.fun | 5 | 0.4¢ | 1.1¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Will AI solve the Riemann Hypothesis in 2026? | Tech & Science | Polymarket–Predict.fun | 14¢ | 3 |
| Harvard vs. Monmouth | Sports | Kalshi–Predict.fun | 10¢ | 3 |
| Navy vs. Charlotte | Sports | Kalshi–Predict.fun | 6.0¢ | 3 |
| Ethereum Up or Down on November 29? | Crypto | Polymarket–Predict.fun | 5.0¢ | 3 |
| Will Pedro Sánchez be the next Prime Minister of Spain? | Elections & Politics | Polymarket–Predict.fun | 2.6¢ | 5 |
| Netanyahu out by end of 2026? | Elections & Politics | Polymarket–Predict.fun | 2.0¢ | 3 |
| Will the highest temperature in Shanghai be 15°C on November 29? | Tech & Science | Polymarket–Predict.fun | 2.0¢ | 4 |
| Will the average Ornn H200 rental price in December 2026 be above $6.50? | Tech & Science | Polymarket–Predict.fun | 2.0¢ | 4 |

## Sports around game time

Games that started 6 to 30 hours ago: 429 of 648 pairs traded on both venues in the same minute, 17,897 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 3.0¢; before the start the 90th percentile was 2.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 210 | 11,946 | 1.0¢ | 3.0¢ |
| Polymarket–Predict.fun | 219 | 5,951 | 1.0¢ | 3.0¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Counter-Strike: Butterfly vs maybe - Map 1 Winner | Polymarket–Predict.fun | 8.0¢ | 17¢ | 10 |
| Valorant: MeatZn vs Finishers (BO3) - VCT Pacific Kickoff: Oceania - Qualifier Playoffs | Kalshi–Polymarket | 4.8¢ | 13¢ | 11 |
| Counter-Strike: ex-Copenhagen Wolves vs ENCELADE (BO3) - CCT Europe Contenders #11 Playoffs | Polymarket–Predict.fun | 3.0¢ | 69¢ | 12 |
| Valorant: Aurora Gaming vs Mandatory (BO3) - VCT EMEA Kickoff: Europe - Qualifier Swiss Stage | Kalshi–Polymarket | 3.1¢ | 23¢ | 121 |
| Counter-Strike: Lunacy Team vs megoshort - Map 2 Winner | Polymarket–Predict.fun | 3.0¢ | 35¢ | 11 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 8 of 40 | $566 |
| Elections & Politics | Predict.fun | 40 | 1 of 40 | $6.54 |
| Sports | Kalshi | 13 | 7 of 13 | $197 |
| Sports | Polymarket | 36 | 5 of 36 | $32.98 |
| Sports | Predict.fun | 30 | 11 of 30 | $360 |
| Sports | Hyperliquid | 1 | 1 of 1 | $1,285 |
| Crypto | Polymarket | 40 | 1 of 40 | $1,406 |
| Crypto | Predict.fun | 40 | 4 of 40 | $103 |
| Economics & Finance | Polymarket | 40 | 8 of 40 | $24.62 |
| Economics & Finance | Predict.fun | 40 | 6 of 40 | $46.98 |
| Tech & Science | Polymarket | 40 | 7 of 40 | $103 |
| Tech & Science | Predict.fun | 40 | 7 of 40 | $50.00 |
| Other | Polymarket | 40 | 8 of 40 | $286 |
| Other | Predict.fun | 40 | 2 of 40 | $0.20 |

## Settlement

Events that started in the last seven days: 11,354 pairs have settled on both venues and 10,719 settled the same way (94%); 1,102 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 47 | 47 | 0 |
| Sports | 4,930 | 4,890 | 393 |
| Crypto | 5,346 | 4,757 | 504 |
| Economics & Finance | 173 | 169 | 7 |
| Tech & Science | 802 | 800 | 198 |
| Other | 56 | 56 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 2,664 | 2,655 |
| Polymarket | 11,757 | 10,685 |
| Predict.fun | 10,462 | 10,350 |
| Hyperliquid | 29 | 0 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Tomas Martin Etcheverry wins | BNP Paribas Nordic Open: Tomas Etcheverry vs Thiago Agustin Tirante | kalshi + predictfun | 0.54 | 0.5 |
| DISFARCADOS wins | Counter-Strike: DISFARÇADOS vs RED Canids Academy (BO3) - Gamers Club Liga Série A Group B | kalshi + predictfun | 0.32 | 0.5 |
| Without a Roof wins | Counter-Strike: Without a Roof vs NuTorious (BO3) - CROSSFIRE Playoffs | kalshi + predictfun | 0.81 | 0.5 |
| Spirit Academy wins | Dota 2: Spirit Academy vs Team Allied (BO3) - European Pro League Group A | kalshi + polymarket | 0.64 | 0.5 |
| Misa Esports wins | Counter-Strike: Misa Esports vs Prestige (BO3) - Exort Fiesta Group Stage | kalshi + predictfun | 0.4 | 0.5 |
| Honvéd wins | Counter-Strike: Honvéd vs Revise (BO3) - Exort Fiesta Group Stage | kalshi + predictfun | 0.55 | 0.5 |
| AXE wins | Counter-Strike: AXE vs ZOTIX (BO3) - CCT Europe Contenders #11 Playoffs | kalshi + predictfun | 0.21 | 0.5 |
| Bitcoin Up or Down - November 21, 2:35PM-2:40PM ET | Bitcoin Up or Down - November 21, 2:35PM-2:40PM ET | polymarket + predictfun | 0.0 | 1.0 |
| Ethereum Up or Down - November 21, 2:35PM-2:40PM ET | Ethereum Up or Down - November 21, 2:35PM-2:40PM ET | polymarket + predictfun | 0.0 | 1.0 |
| Ethereum Up or Down - November 21, 3:25PM-3:30PM ET | Ethereum Up or Down - November 21, 3:25PM-3:30PM ET | polymarket + predictfun | 1.0 | 0.0 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (194) is Sports.
- 1,051 pairs carry a different category on each side (350 of them point to different divisions); for example "Will no Fed rate cuts happen in 2026?" is Finance on Polymarket and Politics on Predict.fun; "Will the Fed cut rates 1 times?" is Economics on Kalshi and Politics on Predict.fun; "Ledger IPO closing market cap above $1B?" is Crypto on Polymarket and Finance on Predict.fun.
- 65 Polymarket–Hyperliquid pairs are matched across different dates; for example "Spanish La Liga Matchday 14: Real Madrid v Deportivo Alavés: Real Madrid" and "Will Real Madrid CF win on 2026-11-28?" (Polymarket 2026-11-28, Hyperliquid 2027-02-28).
- 64 Kalshi–Hyperliquid pairs are matched across different dates; for example "Spanish La Liga Matchday 14: Real Madrid v Deportivo Alavés: Real Madrid" and "Real Madrid wins" (Kalshi 2026-11-28, Hyperliquid 2027-02-28).
- 5 Kalshi–Polymarket pairs are matched across different dates; for example "Zemun wins" and "Will FK Zemun win on 2026-11-28?" (Kalshi 2026-11-28, Polymarket starts 2026-11-30 13:00Z).
- 733 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 3,099 of 4,593 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.
- No resolutions came back for Hyperliquid (29 markets whose events started 6 hours to 7 days before the report).

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
