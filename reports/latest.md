# Kairos cross-venue report, 2026-12-03

Generated 2026-12-03 14:35 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 912 | 554 | 0 of 219 | 1.1¢ (23 pairs) | 18 of 18 |
| Sports | 2,683 | 2,313 | 2 of 1,277 | 1.0¢ (566 pairs) | 5,221 of 5,263 |
| Crypto | 1,237 | 1,237 | 0 of 300 | 2.3¢ (48 pairs) | 5,283 of 5,918 |
| Economics & Finance | 424 | 386 | 0 of 205 | 0.6¢ (36 pairs) | 280 of 287 |
| Tech & Science | 835 | 828 | 0 of 182 | 2.5¢ (52 pairs) | 841 of 841 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 516 pairs fall outside the six divisions (Culture 516, Entertainment 257, Science and Technology 1).

## Pairs

Kairos listed 6,607 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 5,576 (84%), 136 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 554 of 555 |
| Elections & Politics | Kalshi–Polymarket | 0 of 179 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 178 |
| Sports | Polymarket–Predict.fun | 1,243 of 1,243 |
| Sports | Kalshi–Polymarket | 744 of 751 |
| Sports | Kalshi–Predict.fun | 280 of 419 |
| Sports | Polymarket–Hyperliquid | 0 of 91 |
| Sports | Predict.fun–Hyperliquid | 46 of 91 |
| Sports | Kalshi–Hyperliquid | 0 of 88 |
| Crypto | Polymarket–Predict.fun | 1,237 of 1,237 |
| Economics & Finance | Polymarket–Predict.fun | 386 of 386 |
| Economics & Finance | Kalshi–Polymarket | 0 of 19 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 19 |
| Tech & Science | Polymarket–Predict.fun | 828 of 828 |
| Tech & Science | Kalshi–Polymarket | 0 of 6 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 258 of 258 |
| Other | Kalshi–Polymarket | 0 of 130 |
| Other | Kalshi–Predict.fun | 0 of 128 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 660 |
| different dates | 184 |
| could not confirm both markets ask about the same team | 130 |
| could not line up the outcomes | 46 |
| Kalshi market is inactive | 6 |
| Kalshi market is finalized | 2 |
| different start times | 2 |
| Polymarket asks about the other team | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 219 | 179 | 15 | 0 |
| Sports | 744 | 10 | 2 | 533 | 141 | 6 | 0 |
| Crypto | 0 | 0 | 0 | 300 | 153 | 4 | 0 |
| Economics & Finance | 0 | 0 | 0 | 205 | 131 | 15 | 0 |
| Tech & Science | 0 | 0 | 0 | 182 | 130 | 4 | 0 |
| Other | 0 | 0 | 0 | 65 | 51 | 6 | 0 |

Not priced: no Predict.fun trades yet 3,282; no live quotes for Hyperliquid yet 46.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Sports | Kalshi–Polymarket | Israel Adesanya wins | UFC Fight Night: Israel Adesanya vs. Shara Magomedov (Middleweight, Main Card) | NO on A + YES on B | 12279.67 | $95.6856 | order books | 2026-12-06 |
| Sports | Kalshi–Polymarket | Raul Garcia wins | M25 Port St. Lucie, FL: Raul Garcia vs Evan Bynoe | NO on A + YES on B | 15.41 | $0.0030 | order books | 2026-12-10 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 23 | 50 | 1.1¢ | 4.7¢ | 38% |
| Sports | 566 | 2,374 | 1.0¢ | 3.0¢ | 23% |
| Crypto | 48 | 105 | 2.3¢ | 8.0¢ | 61% |
| Economics & Finance | 36 | 162 | 0.6¢ | 1.8¢ | 10% |
| Tech & Science | 52 | 85 | 2.5¢ | 7.7¢ | 55% |
| Other | 26 | 48 | 1.5¢ | 5.2¢ | 31% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 23 | 1.1¢ | 4.7¢ |
| Sports | Kalshi–Polymarket | 289 | 1.0¢ | 3.0¢ |
| Sports | Kalshi–Predict.fun | 74 | 1.0¢ | 3.0¢ |
| Sports | Polymarket–Predict.fun | 183 | 1.0¢ | 2.0¢ |
| Sports | Predict.fun–Hyperliquid | 20 | 0.6¢ | 1.7¢ |
| Crypto | Polymarket–Predict.fun | 48 | 2.3¢ | 8.0¢ |
| Economics & Finance | Polymarket–Predict.fun | 36 | 0.6¢ | 1.8¢ |
| Tech & Science | Polymarket–Predict.fun | 52 | 2.5¢ | 7.7¢ |
| Other | Polymarket–Predict.fun | 26 | 1.5¢ | 5.2¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Counter-Strike: Lunacy Team vs Drama eSports (BO3) - CCT Europe Series #15 Group Stage | Sports | Kalshi–Predict.fun | 19¢ | 3 |
| Will the RSA-1024 challenge number be factored by March 31, 2027? | Tech & Science | Polymarket–Predict.fun | 14¢ | 3 |
| Clippers vs. Timberwolves | Sports | Kalshi–Predict.fun | 13¢ | 3 |
| UFC Fight Night: Israel Adesanya vs. Shara Magomedov (Middleweight, Main Card) | Sports | Kalshi–Polymarket | 6.0¢ | 23 |
| Will "Dune: Part Three" score at least 85 on the Rotten Tomatoes Tomatometer? | Other | Polymarket–Predict.fun | 6.0¢ | 3 |
| Tesla and SpaceX merger officially announced by December 31? | Tech & Science | Polymarket–Predict.fun | 5.2¢ | 7 |
| Will the highest temperature in New York City be between 56-57°F on December 3? | Tech & Science | Polymarket–Predict.fun | 5.0¢ | 3 |
| Will the Democrats win the 2028 US Presidential Election? | Elections & Politics | Polymarket–Predict.fun | 4.7¢ | 3 |

## Sports around game time

Games that started 6 to 30 hours ago: 688 of 876 pairs traded on both venues in the same minute, 28,327 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 3.0¢; before the start the 90th percentile was 1.6¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 377 | 17,930 | 1.0¢ | 3.0¢ |
| Polymarket–Predict.fun | 311 | 10,397 | 1.0¢ | 3.0¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Counter-Strike: TROPA DO MICHA vs BORRACHEIROS (BO1) - Gamers Club Liga Série A Group B | Kalshi–Polymarket | 6.0¢ | 28¢ | 21 |
| Overwatch: Twisted Minds vs ZETA DIVISION (BO5) - OCS World Finals Playoffs | Kalshi–Polymarket | 4.3¢ | 18¢ | 18 |
| Counter-Strike: FORZE Reload vs Lunacy Team - Map 2 Winner | Polymarket–Predict.fun | 4.0¢ | 20¢ | 13 |
| Counter-Strike: TTG Esports vs Falcons Force (BO3) - ESEA Advanced Europe Playoffs | Kalshi–Polymarket | 4.0¢ | 24¢ | 33 |
| Games Total: O/U 2.5 | Polymarket–Predict.fun | 4.0¢ | 9.0¢ | 10 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 24 of 40 | $1,268 |
| Elections & Politics | Predict.fun | 40 | 2 of 40 | $1,392 |
| Sports | Kalshi | 21 | 14 of 21 | $545 |
| Sports | Polymarket | 33 | 19 of 33 | $185 |
| Sports | Predict.fun | 24 | 7 of 24 | $272 |
| Sports | Hyperliquid | 2 | 2 of 2 | $90,988 |
| Crypto | Polymarket | 40 | 9 of 40 | $1,378 |
| Crypto | Predict.fun | 40 | 8 of 40 | $216 |
| Economics & Finance | Polymarket | 40 | 19 of 40 | $503 |
| Economics & Finance | Predict.fun | 40 | 6 of 40 | $151 |
| Tech & Science | Polymarket | 40 | 33 of 40 | $347 |
| Tech & Science | Predict.fun | 40 | 4 of 40 | $47.05 |
| Other | Polymarket | 40 | 30 of 40 | $95.10 |
| Other | Predict.fun | 40 | 6 of 40 | $374 |

## Settlement

Events that started in the last seven days: 12,365 pairs have settled on both venues and 11,681 settled the same way (94%); 95 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 18 | 18 | 53 |
| Sports | 5,263 | 5,221 | 28 |
| Crypto | 5,918 | 5,283 | 0 |
| Economics & Finance | 287 | 280 | 0 |
| Tech & Science | 841 | 841 | 14 |
| Other | 38 | 38 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 2,619 | 2,604 |
| Polymarket | 11,877 | 11,802 |
| Predict.fun | 10,424 | 10,351 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Chivas Esports wins | Valorant: Chivas Esports vs STREAMER ARENA (BO3) - VCT Americas Kickoff: LATAM North - Qualifier Group Stage | kalshi + predictfun | 0.72 | 0.5 |
| Fire Flux Esports wins | Counter-Strike: Fire Flux Esports vs Fortress (BO3) - United21 Group C | kalshi + predictfun | 0.86 | 0.5 |
| eternal premium wins | Counter-Strike: eternal premium vs Phantom Academy (BO3) - ESEA Advanced Europe Playoffs | kalshi + predictfun | 0.34 | 0.5 |
| TRAMITE wins | Valorant: TRAMITE vs Fracasados ny (BO3) - VCT Americas Kickoff: LATAM South - Qualifier Group Stage | kalshi + predictfun | 0.44 | 0.5 |
| Ludogorets wins | Will PFC Ludogorets 1945 Razgrad win on 2026-11-28? | kalshi + polymarket | 0.64 | 0.0 |
| Tie is the result | Will POFC Botev Vratsa vs. PFC Ludogorets 1945 Razgrad end in a draw? | kalshi + polymarket | 0.23 | 1.0 |
| Vratsa wins | Will POFC Botev Vratsa win on 2026-11-28? | kalshi + polymarket | 0.13 | 0.0 |
| ex-ENCE wins | Counter-Strike: ex-ENCE vs Leo Team (BO3) - CCT Europe Series #15 Group Stage | kalshi + predictfun | 0.49 | 0.5 |
| Bonkers wins | Valorant: Bonkers vs Finishers (BO3) - VCT Pacific Kickoff: Oceania - Qualifier Playoffs | kalshi + predictfun | 0.52 | 0.5 |
| Septemvri Sofia wins | Will FK Septemvri Sofia win on 2026-11-29? | kalshi + polymarket | 0.08 | 0.0 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (270) is Sports.
- 1,198 pairs carry a different category on each side (326 of them point to different divisions); for example "Will Bloomberg IPO by December 31, 2026?" is Tech on Polymarket and Finance on Predict.fun; "Will the U.S. confirm that aliens exist before 2027?" is Science and Technology on Kalshi and Politics on Polymarket; "Will the US confirm that aliens exist before 2027?" is Politics on Polymarket and Culture on Predict.fun.
- 91 Polymarket–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: Los Angeles Rams v Kansas City Chiefs" and "Chiefs vs. Rams" (Polymarket 2026-12-03, Hyperliquid 2027-03-03).
- 88 Kalshi–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: Los Angeles Rams v Kansas City Chiefs" and "Kansas City wins" (Kalshi 2026-12-03, Hyperliquid 2027-03-03).
- 5 Kalshi–Predict.fun pairs are matched across different dates; for example "Federico Agustin Gomez wins" and "Temuco: Federico Agustin Gomez vs Javier Barranco Cosano" (Kalshi 2026-12-03, Predict.fun 2026-12-01).
- 845 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 3,282 of 4,832 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
