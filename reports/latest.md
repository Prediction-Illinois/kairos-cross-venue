# Kairos cross-venue report, 2026-12-20

Generated 2026-12-20 16:54 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 880 | 487 | 0 of 248 | 0.8¢ (18 pairs) | 3 of 3 |
| Sports | 1,217 | 1,022 | 0 of 550 | 1.0¢ (397 pairs) | 4,335 of 4,375 |
| Crypto | 1,228 | 1,228 | 0 of 351 | 2.0¢ (22 pairs) | 4,958 of 5,622 |
| Economics & Finance | 366 | 320 | 0 of 223 | 1.2¢ (15 pairs) | 205 of 213 |
| Tech & Science | 687 | 685 | 0 of 221 | 2.0¢ (34 pairs) | 857 of 857 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 323 pairs fall outside the six divisions (Culture 323, Entertainment 140, Science and Technology 1).

## Pairs

Kairos listed 4,701 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 3,924 (83%), 73 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 487 of 488 |
| Elections & Politics | Kalshi–Polymarket | 0 of 203 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 189 |
| Sports | Polymarket–Predict.fun | 562 of 562 |
| Sports | Kalshi–Polymarket | 265 of 269 |
| Sports | Kalshi–Predict.fun | 145 of 196 |
| Sports | Polymarket–Hyperliquid | 0 of 64 |
| Sports | Predict.fun–Hyperliquid | 50 of 64 |
| Sports | Kalshi–Hyperliquid | 0 of 62 |
| Crypto | Polymarket–Predict.fun | 1,228 of 1,228 |
| Economics & Finance | Polymarket–Predict.fun | 320 of 320 |
| Economics & Finance | Kalshi–Polymarket | 0 of 23 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 23 |
| Tech & Science | Polymarket–Predict.fun | 685 of 685 |
| Tech & Science | Kalshi–Polymarket | 0 of 1 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 182 of 182 |
| Other | Kalshi–Polymarket | 0 of 74 |
| Other | Kalshi–Predict.fun | 0 of 67 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 581 |
| different dates | 130 |
| could not confirm both markets ask about the same team | 46 |
| could not line up the outcomes | 15 |
| different start times | 3 |
| Polymarket market not found | 1 |
| could not tell which outcome is the Kalshi YES outcome | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 248 | 184 | 12 | 0 |
| Sports | 265 | 1 | 0 | 285 | 86 | 11 | 0 |
| Crypto | 0 | 0 | 0 | 351 | 188 | 4 | 0 |
| Economics & Finance | 0 | 0 | 0 | 223 | 163 | 11 | 0 |
| Tech & Science | 0 | 0 | 0 | 221 | 182 | 6 | 0 |
| Other | 0 | 0 | 0 | 55 | 48 | 6 | 1 |

Not priced: no Predict.fun trades yet 2,226; no live quotes for Hyperliquid yet 50.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Other | Polymarket–Predict.fun | Will Wild Horse Nine win Best Picture at the 99th Academy Awards? | Will Wild Horse Nine win Best Picture at the 99th Academy Awards? | YES on A + NO on B | 250.0 | $0.1777 | Kairos fee quotes | 2027-03-14 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 18 | 43 | 0.8¢ | 2.5¢ | 16% |
| Sports | 397 | 2,944 | 1.0¢ | 2.0¢ | 12% |
| Crypto | 22 | 98 | 2.0¢ | 5.8¢ | 53% |
| Economics & Finance | 15 | 36 | 1.2¢ | 5.0¢ | 33% |
| Tech & Science | 34 | 50 | 2.0¢ | 7.0¢ | 52% |
| Other | 9 | 34 | 2.3¢ | 8.5¢ | 59% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 18 | 0.8¢ | 2.5¢ |
| Sports | Kalshi–Polymarket | 162 | 1.0¢ | 2.0¢ |
| Sports | Kalshi–Predict.fun | 66 | 1.0¢ | 2.0¢ |
| Sports | Polymarket–Predict.fun | 128 | 1.0¢ | 1.0¢ |
| Sports | Predict.fun–Hyperliquid | 41 | 0.7¢ | 1.3¢ |
| Crypto | Polymarket–Predict.fun | 22 | 2.0¢ | 5.8¢ |
| Economics & Finance | Polymarket–Predict.fun | 15 | 1.2¢ | 5.0¢ |
| Tech & Science | Polymarket–Predict.fun | 34 | 2.0¢ | 7.0¢ |
| Other | Polymarket–Predict.fun | 9 | 2.3¢ | 8.5¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Will Avengers: Doomsday have the best domestic opening weekend in 2026? | Other | Polymarket–Predict.fun | 5.1¢ | 4 |
| Will the highest temperature in Shanghai be 7°C on December 21? | Tech & Science | Polymarket–Predict.fun | 5.0¢ | 3 |
| Will Spider-Man: Brand New Day have the best domestic opening weekend in 2026? | Other | Polymarket–Predict.fun | 4.2¢ | 5 |
| VU of Lynchburg Dragons vs. East Carolina Pirates | Sports | Polymarket–Predict.fun | 3.9¢ | 3 |
| Rockets vs. 76ers | Sports | Kalshi–Polymarket | 3.0¢ | 4 |
| M15 Bali: Nicholas David Ionel vs Elias Julian Werner | Sports | Kalshi–Polymarket | 3.0¢ | 9 |
| Will Satoshi move any Bitcoin by December 31, 2027? | Crypto | Polymarket–Predict.fun | 3.0¢ | 4 |
| Will Variational launch a token by December 31, 2026? | Crypto | Polymarket–Predict.fun | 2.8¢ | 11 |

## Sports around game time

Games that started 6 to 30 hours ago: 512 of 875 pairs traded on both venues in the same minute, 24,400 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 3.0¢; before the start the 90th percentile was 1.9¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 194 | 14,764 | 1.0¢ | 2.9¢ |
| Polymarket–Predict.fun | 318 | 9,636 | 1.0¢ | 3.0¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Valorant: Sentinels vs 100 Thieves (BO3) - SEN City Classic Group Stage | Polymarket–Predict.fun | 71¢ | 98¢ | 23 |
| Will Paksi FC win on 2026-12-19? | Kalshi–Polymarket | 6.0¢ | 33¢ | 12 |
| Valorant: Gen.G Esports vs Rex Regum Qeon - Map 2 Winner | Polymarket–Predict.fun | 6.0¢ | 20¢ | 14 |
| Counter-Strike: ENCELADE vs POOHANK - Map 2 Winner | Polymarket–Predict.fun | 6.0¢ | 17¢ | 31 |
| Valorant: Fnatic vs LOUD - Map 1 Winner | Polymarket–Predict.fun | 5.0¢ | 25¢ | 15 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 24 of 40 | $97.20 |
| Elections & Politics | Predict.fun | 40 | 0 of 40 | – |
| Sports | Kalshi | 19 | 19 of 19 | $332 |
| Sports | Polymarket | 28 | 18 of 28 | $217 |
| Sports | Predict.fun | 30 | 14 of 30 | $192 |
| Sports | Hyperliquid | 3 | 3 of 3 | $128,270 |
| Crypto | Polymarket | 40 | 10 of 40 | $341 |
| Crypto | Predict.fun | 40 | 9 of 40 | $2.98 |
| Economics & Finance | Polymarket | 40 | 19 of 40 | $112 |
| Economics & Finance | Predict.fun | 40 | 6 of 40 | $30.32 |
| Tech & Science | Polymarket | 40 | 24 of 40 | $413 |
| Tech & Science | Predict.fun | 40 | 2 of 40 | $6.92 |
| Other | Polymarket | 40 | 18 of 40 | $1,630 |
| Other | Predict.fun | 40 | 4 of 40 | $33.20 |

## Settlement

Events that started in the last seven days: 11,072 pairs have settled on both venues and 10,360 settled the same way (94%); 198 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 3 | 3 | 0 |
| Sports | 4,375 | 4,335 | 176 |
| Crypto | 5,622 | 4,958 | 0 |
| Economics & Finance | 213 | 205 | 0 |
| Tech & Science | 857 | 857 | 22 |
| Other | 2 | 2 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 2,030 | 2,028 |
| Polymarket | 10,664 | 10,499 |
| Predict.fun | 9,846 | 9,651 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Alessio Vasquez wins | Temuco: Alessio Vasquez Gehrke vs Boris Arias | kalshi + predictfun | 0.77 | 0.5 |
| Leo Raquillet wins | Hersonissos 5: Leo Raquillet vs Yshai Oliel | kalshi + predictfun | 0.67 | 0.5 |
| Oleksii Krutykh wins | Hersonissos 5: Oleksii Krutykh vs Alexander Vasilev | kalshi + predictfun | 0.78 | 0.5 |
| Nicolas Jarry wins | Bogota 2: Nicolas Jarry vs Felipe Meligeni Alves | kalshi + predictfun | 0.54 | 0.5 |
| Bitcoin Up or Down - December 13, 12:10PM-12:15PM ET | Bitcoin Up or Down - December 13, 12:10PM-12:15PM ET | polymarket + predictfun | 1.0 | 0.0 |
| Ethereum Up or Down - December 13, 12:35PM-12:40PM ET | Ethereum Up or Down - December 13, 12:35PM-12:40PM ET | polymarket + predictfun | 0.0 | 1.0 |
| Bitcoin Up or Down - December 13, 1:10PM-1:15PM ET | Bitcoin Up or Down - December 13, 1:10PM-1:15PM ET | polymarket + predictfun | 0.0 | 1.0 |
| Ethereum Up or Down - December 13, 1:10PM-1:15PM ET | Ethereum Up or Down - December 13, 1:10PM-1:15PM ET | polymarket + predictfun | 0.0 | 1.0 |
| BNB Up or Down - December 13, 1:10PM-1:15PM ET | BNB Up or Down - December 13, 1:10PM-1:15PM ET | polymarket + predictfun | 0.0 | 1.0 |
| Ethereum Up or Down - December 13, 1:15PM-1:20PM ET | Ethereum Up or Down - December 13, 1:15PM-1:20PM ET | polymarket + predictfun | 1.0 | 0.0 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (190) is Sports.
- 807 pairs carry a different category on each side (165 of them point to different divisions); for example "Will Bloomberg IPO by December 31, 2026?" is Tech on Polymarket and Finance on Predict.fun; "Will the U.S. confirm that aliens exist before 2027?" is Science and Technology on Kalshi and Politics on Polymarket; "Will the US confirm that aliens exist before 2027?" is Politics on Polymarket and Culture on Predict.fun.
- 64 Polymarket–Hyperliquid pairs are matched across different dates; for example "English Premier League Matchday 16: Arsenal v Manchester United: Arsenal" and "Will Arsenal FC win on 2026-12-20?" (Polymarket 2026-12-20, Hyperliquid 2027-03-20).
- 62 Kalshi–Hyperliquid pairs are matched across different dates; for example "English Premier League Matchday 16: Arsenal v Manchester United: Arsenal" and "Arsenal wins" (Kalshi 2026-12-20, Hyperliquid 2027-03-20).
- 4 Kalshi–Predict.fun pairs are matched across different dates; for example "HULIGANI wins" and "Dota 2: HULIGANI vs Team Synapse (BO3) - EPL Masters Group A" (Kalshi 2026-12-23, Predict.fun 2026-12-16).
- 644 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 2,226 of 3,659 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
