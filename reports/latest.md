# Kairos cross-venue report, 2026-12-05

Generated 2026-12-05 19:56 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 856 | 498 | 0 of 208 | 0.9¢ (15 pairs) | 33 of 33 |
| Sports | 2,338 | 2,018 | 2 of 962 | 1.0¢ (475 pairs) | 5,403 of 5,435 |
| Crypto | 1,234 | 1,231 | 0 of 298 | 2.0¢ (63 pairs) | 5,294 of 5,915 |
| Economics & Finance | 469 | 391 | 0 of 211 | 0.7¢ (35 pairs) | 306 of 315 |
| Tech & Science | 824 | 817 | 0 of 204 | 2.1¢ (49 pairs) | 931 of 931 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 515 pairs fall outside the six divisions (Culture 515, Entertainment 257, Science and Technology 1).

## Pairs

Kairos listed 6,236 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 5,212 (84%), 104 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 498 of 499 |
| Elections & Politics | Kalshi–Polymarket | 0 of 179 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 178 |
| Sports | Polymarket–Predict.fun | 1,195 of 1,202 |
| Sports | Kalshi–Polymarket | 557 of 562 |
| Sports | Kalshi–Predict.fun | 228 of 365 |
| Sports | Polymarket–Hyperliquid | 0 of 72 |
| Sports | Predict.fun–Hyperliquid | 38 of 72 |
| Sports | Kalshi–Hyperliquid | 0 of 65 |
| Crypto | Polymarket–Predict.fun | 1,231 of 1,234 |
| Economics & Finance | Polymarket–Predict.fun | 391 of 411 |
| Economics & Finance | Kalshi–Polymarket | 0 of 29 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 29 |
| Tech & Science | Polymarket–Predict.fun | 817 of 817 |
| Tech & Science | Kalshi–Polymarket | 0 of 6 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 257 of 257 |
| Other | Kalshi–Polymarket | 0 of 130 |
| Other | Kalshi–Predict.fun | 0 of 128 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 680 |
| different dates | 139 |
| could not confirm both markets ask about the same team | 134 |
| could not line up the outcomes | 35 |
| Polymarket market not found | 30 |
| different start times | 3 |
| Kalshi market is finalized | 2 |
| Polymarket asks about the other team | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 208 | 165 | 13 | 0 |
| Sports | 557 | 7 | 2 | 405 | 129 | 9 | 0 |
| Crypto | 0 | 0 | 0 | 298 | 168 | 4 | 0 |
| Economics & Finance | 0 | 0 | 0 | 211 | 142 | 14 | 0 |
| Tech & Science | 0 | 0 | 0 | 204 | 162 | 4 | 0 |
| Other | 0 | 0 | 0 | 66 | 47 | 6 | 1 |

Not priced: no Predict.fun trades yet 3,225; no live quotes for Hyperliquid yet 38.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Sports | Kalshi–Polymarket | Tie is the result | Will FK Radnicki 1923 Kragujevac vs. FK Partizan Belgrade end in a draw? | YES on A + NO on B | 2993.06 | $1324.5515 | order books | 2026-12-06 |
| Sports | Kalshi–Polymarket | Partizan Belgrade wins | Will FK Partizan Belgrade win on 2026-12-06? | NO on A + YES on B | 3126.66 | $543.5760 | order books | 2026-12-06 |
| Other | Polymarket–Predict.fun | Will Inde Navarrette win Best Supporting Actress at the 99th Academy Awards? | Will Inde Navarrette win Best Actress at the 99th Academy Awards? | YES on A + NO on B | 100.0 | $3.9050 | Kairos fee quotes | 2027-07-01 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 15 | 31 | 0.9¢ | 3.5¢ | 29% |
| Sports | 475 | 2,608 | 1.0¢ | 2.0¢ | 14% |
| Crypto | 63 | 135 | 2.0¢ | 13¢ | 56% |
| Economics & Finance | 35 | 152 | 0.7¢ | 2.9¢ | 20% |
| Tech & Science | 49 | 93 | 2.1¢ | 6.7¢ | 59% |
| Other | 10 | 26 | 0.6¢ | 2.0¢ | 12% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 15 | 0.9¢ | 3.5¢ |
| Sports | Kalshi–Polymarket | 209 | 1.0¢ | 2.0¢ |
| Sports | Kalshi–Predict.fun | 75 | 1.0¢ | 2.7¢ |
| Sports | Polymarket–Predict.fun | 160 | 0.5¢ | 2.0¢ |
| Sports | Predict.fun–Hyperliquid | 31 | 0.5¢ | 1.4¢ |
| Crypto | Polymarket–Predict.fun | 63 | 2.0¢ | 13¢ |
| Economics & Finance | Polymarket–Predict.fun | 35 | 0.7¢ | 2.9¢ |
| Tech & Science | Polymarket–Predict.fun | 49 | 2.1¢ | 6.7¢ |
| Other | Polymarket–Predict.fun | 10 | 0.6¢ | 2.0¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Will FK Radnicki 1923 Kragujevac vs. FK Partizan Belgrade end in a draw? | Sports | Kalshi–Polymarket | 64¢ | 3 |
| Will Satoshi move any Bitcoin by December 31, 2027? | Crypto | Polymarket–Predict.fun | 17¢ | 6 |
| Will Satoshi move any Bitcoin by June 30, 2027? | Crypto | Polymarket–Predict.fun | 10¢ | 5 |
| Will Ethereum dip to $900 in December? | Crypto | Polymarket–Predict.fun | 9.0¢ | 3 |
| Will Nyiregyhaza Spartacus FC win on 2026-12-05? | Sports | Kalshi–Polymarket | 6.0¢ | 3 |
| Map Handicap: ELL (-1.5) vs University War (+1.5) | Sports | Polymarket–Predict.fun | 6.0¢ | 3 |
| Will the highest temperature in Taipei be 33°C on December 6? | Tech & Science | Polymarket–Predict.fun | 5.3¢ | 3 |
| Will the highest temperature in Houston be between 82-83°F on December 5? | Tech & Science | Polymarket–Predict.fun | 5.0¢ | 3 |

## Sports around game time

Games that started 6 to 30 hours ago: 541 of 853 pairs traded on both venues in the same minute, 21,278 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 3.5¢; before the start the 90th percentile was 2.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 245 | 13,156 | 1.0¢ | 3.2¢ |
| Polymarket–Predict.fun | 296 | 8,122 | 1.0¢ | 3.8¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Counter-Strike: Mira vs NOORG (BO3) - Gamers Club Liga Série A Group C | Kalshi–Polymarket | 5.2¢ | 26¢ | 14 |
| Counter-Strike: MEIA NOITE vs Low Cortisol (BO3) - ESL Challenger League South America Cup #4 Playoffs | Kalshi–Polymarket | 5.0¢ | 8.0¢ | 24 |
| Counter-Strike: fnatic vs BIG - Map 2 Winner | Polymarket–Predict.fun | 5.0¢ | 15¢ | 15 |
| Counter-Strike: Hype Tech vs Johnny Speeds (BO3) - CCT Europe Group Stage | Kalshi–Polymarket | 4.0¢ | 8.0¢ | 19 |
| Overwatch: ZETA DIVISION vs Crazy Raccoon (BO5) - OCS World Finals Playoffs | Kalshi–Polymarket | 4.0¢ | 19¢ | 50 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 25 of 40 | $489 |
| Elections & Politics | Predict.fun | 40 | 2 of 40 | $155 |
| Sports | Kalshi | 21 | 16 of 21 | $88.37 |
| Sports | Polymarket | 32 | 16 of 32 | $3,494 |
| Sports | Predict.fun | 27 | 13 of 27 | $688 |
| Crypto | Polymarket | 40 | 6 of 40 | $1,109 |
| Crypto | Predict.fun | 40 | 3 of 40 | $38.45 |
| Economics & Finance | Polymarket | 40 | 22 of 40 | $703 |
| Economics & Finance | Predict.fun | 40 | 9 of 40 | $514 |
| Tech & Science | Polymarket | 40 | 28 of 40 | $413 |
| Tech & Science | Predict.fun | 40 | 1 of 40 | $15.15 |
| Other | Polymarket | 40 | 32 of 40 | $150 |
| Other | Predict.fun | 40 | 1 of 40 | $240 |

## Settlement

Events that started in the last seven days: 12,668 pairs have settled on both venues and 12,006 settled the same way (95%); 163 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 33 | 33 | 38 |
| Sports | 5,435 | 5,403 | 26 |
| Crypto | 5,915 | 5,294 | 0 |
| Economics & Finance | 315 | 306 | 0 |
| Tech & Science | 931 | 931 | 99 |
| Other | 39 | 39 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 2,547 | 2,540 |
| Polymarket | 12,287 | 12,131 |
| Predict.fun | 10,828 | 10,683 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Septemvri Sofia wins | Will FK Septemvri Sofia win on 2026-11-29? | kalshi + polymarket | 0.08 | 0.0 |
| Levski Sofia wins | Will PFC Levski Sofia win on 2026-11-29? | kalshi + polymarket | 0.71 | 0.0 |
| Sokerorg wins | Counter-Strike: Sökerorg vs Revise (BO3) - European Pro League Series 11 Closed Qualifier Group A | kalshi + predictfun | 0.6 | 0.5 |
| Tie is the result | Will FK Septemvri Sofia vs. PFC Levski Sofia end in a draw? | kalshi + polymarket | 0.21 | 1.0 |
| Walczaki wins | Counter-Strike: Walczaki vs maybe (BO3) - CCT Europe Closed Qualifier: Series #16 Group D | kalshi + predictfun | 0.46 | 0.5 |
| EL LEGADO wins | Valorant: EL LEGADO vs ARG.MIX (BO3) - VCT Americas Kickoff: LATAM South - Qualifier Playoffs | kalshi + predictfun | 0.56 | 0.5 |
| MASONIC wins | Counter-Strike: MASONIC vs Donstu Esports (BO3) - European Pro League Series 11 Closed Qualifier Group B | kalshi + predictfun | 0.49 | 0.5 |
| maybe wins | Counter-Strike: maybe vs LVLT (BO3) - European Pro League Series 11 Closed Qualifier Group C | kalshi + polymarket | 0.61 | 0.5 |
| maybe wins | Counter-Strike: maybe vs LVLT (BO3) - European Pro League Series 11 Closed Qualifier Group C | kalshi + predictfun | 0.61 | 0.5 |
| Team Synapse wins | Dota 2: Team Synapse vs V (BO3) - Esports Pro Circuit Group A | kalshi + predictfun | 0.48 | 0.0 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (209) is Sports.
- 1,171 pairs carry a different category on each side (326 of them point to different divisions); for example "Will the 10-year Treasury yield dip below 3.5% before 2027?" is Politics on Polymarket and Finance on Predict.fun; "Ledger IPO closing market cap above $1B?" is Crypto on Polymarket and Finance on Predict.fun; "Will SpaceX have the highest IPO Market Cap 2026?" is Science on Polymarket and Finance on Predict.fun.
- 72 Polymarket–Hyperliquid pairs are matched across different dates; for example "Spanish La Liga Matchday 15: FC Barcelona v RC Celta: FC Barcelona" and "Will FC Barcelona win on 2026-12-05?" (Polymarket 2026-12-05, Hyperliquid 2027-03-05).
- 65 Kalshi–Hyperliquid pairs are matched across different dates; for example "Spanish La Liga Matchday 15: FC Barcelona v RC Celta: FC Barcelona" and "Barcelona wins" (Kalshi 2026-12-05, Hyperliquid 2027-03-05).
- 3 Kalshi–Polymarket pairs are matched across different start times; for example "Swole Patrol wins" and "Counter-Strike: Swole Patrol vs Elusive (BO3) - CROSSFIRE Playoffs" (Kalshi 2026-12-05 01:00Z, Polymarket 2026-12-06 02:00Z).
- 882 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 3,225 of 4,655 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
