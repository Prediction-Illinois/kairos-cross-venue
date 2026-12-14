# Kairos cross-venue report, 2026-12-14

Generated 2026-12-14 03:22 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 885 | 490 | 0 of 235 | 0.5¢ (20 pairs) | 9 of 9 |
| Sports | 1,706 | 1,530 | 1 of 670 | 1.0¢ (324 pairs) | 4,404 of 4,421 |
| Crypto | 1,232 | 1,232 | 0 of 368 | 1.2¢ (39 pairs) | 5,127 of 5,849 |
| Economics & Finance | 420 | 374 | 0 of 212 | 1.1¢ (27 pairs) | 234 of 244 |
| Tech & Science | 693 | 691 | 0 of 213 | 1.4¢ (42 pairs) | 962 of 962 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 327 pairs fall outside the six divisions (Culture 327, Entertainment 138, Science and Technology 1).

## Pairs

Kairos listed 5,263 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 4,505 (86%), 73 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 490 of 491 |
| Elections & Politics | Kalshi–Polymarket | 0 of 204 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 190 |
| Sports | Polymarket–Predict.fun | 899 of 899 |
| Sports | Kalshi–Polymarket | 422 of 424 |
| Sports | Kalshi–Predict.fun | 179 of 281 |
| Sports | Kalshi–Hyperliquid | 0 of 34 |
| Sports | Polymarket–Hyperliquid | 0 of 34 |
| Sports | Predict.fun–Hyperliquid | 30 of 34 |
| Crypto | Polymarket–Predict.fun | 1,232 of 1,232 |
| Economics & Finance | Polymarket–Predict.fun | 374 of 374 |
| Economics & Finance | Kalshi–Polymarket | 0 of 23 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 23 |
| Tech & Science | Polymarket–Predict.fun | 691 of 691 |
| Tech & Science | Kalshi–Polymarket | 0 of 1 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 188 of 188 |
| Other | Kalshi–Polymarket | 0 of 73 |
| Other | Kalshi–Predict.fun | 0 of 66 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 581 |
| could not confirm both markets ask about the same team | 98 |
| different dates | 71 |
| could not line up the outcomes | 5 |
| different start times | 2 |
| could not tell which outcome is the Kalshi YES outcome | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 235 | 185 | 14 | 0 |
| Sports | 422 | 6 | 1 | 248 | 48 | 1 | 0 |
| Crypto | 0 | 0 | 0 | 368 | 188 | 7 | 0 |
| Economics & Finance | 0 | 0 | 0 | 212 | 150 | 14 | 0 |
| Tech & Science | 0 | 0 | 0 | 213 | 177 | 5 | 0 |
| Other | 0 | 0 | 0 | 55 | 47 | 9 | 1 |

Not priced: no Predict.fun trades yet 2,722; no live quotes for Hyperliquid yet 30.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Other | Polymarket–Predict.fun | Will Inde Navarrette win Best Supporting Actress at the 99th Academy Awards? | Will Inde Navarrette win Best Actress at the 99th Academy Awards? | YES on A + NO on B | 250.0 | $2.2269 | Kairos fee quotes | 2027-07-01 |
| Sports | Kalshi–Polymarket | Lazer Cats wins | Counter-Strike: Lazer Cats vs NEXT (BO1) - Roman Imperium Cup Group A | NO on A + YES on B | 2.0 | $0.0114 | order books | 2026-12-16 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 20 | 43 | 0.5¢ | 3.0¢ | 21% |
| Sports | 324 | 1,285 | 1.0¢ | 3.0¢ | 26% |
| Crypto | 39 | 77 | 1.2¢ | 6.0¢ | 47% |
| Economics & Finance | 27 | 57 | 1.1¢ | 3.0¢ | 30% |
| Tech & Science | 42 | 71 | 1.4¢ | 5.0¢ | 46% |
| Other | 12 | 20 | 1.3¢ | 3.0¢ | 45% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 20 | 0.5¢ | 3.0¢ |
| Sports | Kalshi–Polymarket | 172 | 1.0¢ | 3.0¢ |
| Sports | Kalshi–Predict.fun | 37 | 1.0¢ | 3.0¢ |
| Sports | Polymarket–Predict.fun | 90 | 1.0¢ | 2.0¢ |
| Sports | Predict.fun–Hyperliquid | 25 | 0.8¢ | 2.4¢ |
| Crypto | Polymarket–Predict.fun | 39 | 1.2¢ | 6.0¢ |
| Economics & Finance | Polymarket–Predict.fun | 27 | 1.1¢ | 3.0¢ |
| Tech & Science | Polymarket–Predict.fun | 42 | 1.4¢ | 5.0¢ |
| Other | Polymarket–Predict.fun | 12 | 1.3¢ | 3.0¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| BNB Up or Down on December 14? | Crypto | Polymarket–Predict.fun | 7.8¢ | 3 |
| Will the highest temperature in Shanghai be 10°C on December 14? | Tech & Science | Polymarket–Predict.fun | 5.0¢ | 3 |
| AI bubble burst in 2026? | Economics & Finance | Polymarket–Predict.fun | 4.3¢ | 3 |
| Lakers vs. Timberwolves | Sports | Kalshi–Polymarket | 4.0¢ | 5 |
| Will the average Ornn H200 rental price in December 2026 be above $6.00? | Tech & Science | Polymarket–Predict.fun | 4.0¢ | 4 |
| NBA Regular Season: Charlotte Hornets v Toronto Raptors | Sports | Predict.fun–Hyperliquid | 3.1¢ | 3 |
| M15 Monastir: Mohamed Amin Oueslati vs Attila Montague | Sports | Kalshi–Polymarket | 3.0¢ | 8 |
| Ethereum Up or Down on December 14? | Crypto | Polymarket–Predict.fun | 3.0¢ | 11 |

## Sports around game time

Games that started 6 to 30 hours ago: 549 of 726 pairs traded on both venues in the same minute, 29,538 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 2.0¢; before the start the 90th percentile was 1.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 303 | 19,003 | 1.0¢ | 2.0¢ |
| Polymarket–Predict.fun | 246 | 10,535 | 1.0¢ | 2.0¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| LoL: VfB eSports vs The Bandits Prime - Game 1 Winner | Polymarket–Predict.fun | 5.0¢ | 10¢ | 12 |
| UFC 335: John Yannis vs. Malcolm Wellmaker (Featherweight, Early Prelims) | Polymarket–Predict.fun | 5.0¢ | 31¢ | 18 |
| Dota 2: Team Synapse vs Legends Gaming (BO3) - EPL Masters Play-In Group A | Kalshi–Polymarket | 4.0¢ | 16¢ | 10 |
| Dota 2: Legends Gaming vs V (BO3) - Esports Pro Circuit  Playoffs | Kalshi–Polymarket | 3.9¢ | 18¢ | 37 |
| Valorant: Sentinels vs G2 Esports - Map 2 Winner | Polymarket–Predict.fun | 3.2¢ | 19¢ | 14 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 24 of 40 | $177 |
| Elections & Politics | Predict.fun | 40 | 1 of 40 | $126 |
| Sports | Kalshi | 18 | 11 of 18 | $178 |
| Sports | Polymarket | 35 | 18 of 35 | $112 |
| Sports | Predict.fun | 27 | 6 of 27 | $63.54 |
| Crypto | Polymarket | 40 | 6 of 40 | $994 |
| Crypto | Predict.fun | 40 | 7 of 40 | $10.00 |
| Economics & Finance | Polymarket | 40 | 18 of 40 | $652 |
| Economics & Finance | Predict.fun | 40 | 4 of 40 | $87.09 |
| Tech & Science | Polymarket | 40 | 30 of 40 | $329 |
| Tech & Science | Predict.fun | 40 | 4 of 40 | $47.90 |
| Other | Polymarket | 40 | 29 of 40 | $119 |
| Other | Predict.fun | 40 | 5 of 40 | $19.01 |

## Settlement

Events that started in the last seven days: 11,490 pairs have settled on both venues and 10,741 settled the same way (93%); 64 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 9 | 9 | 0 |
| Sports | 4,421 | 4,404 | 7 |
| Crypto | 5,849 | 5,127 | 1 |
| Economics & Finance | 244 | 234 | 0 |
| Tech & Science | 962 | 962 | 56 |
| Other | 5 | 5 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 2,267 | 2,264 |
| Polymarket | 11,021 | 10,959 |
| Predict.fun | 9,820 | 9,762 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Israel Adesanya wins | UFC Fight Night: Israel Adesanya vs. Shara Magomedov (Middleweight, Main Card) | kalshi + predictfun | 0.58 | 0.5 |
| Teletubisie wins | Counter-Strike: Teletubisie vs Inner Circle Academy (BO3) - United21 Playoffs | kalshi + predictfun | 0.42 | 0.5 |
| NEXVOID wins | Counter-Strike: NEXVOID vs THE GRIT (BO3) - ESL Challenger League Asia Cup #4 Playoffs | kalshi + predictfun | 0.8 | 0.5 |
| Bitcoin Up or Down - December 6, 10:30PM-10:35PM ET | Bitcoin Up or Down - December 6, 10:30PM-10:35PM ET | polymarket + predictfun | 1.0 | 0.0 |
| Ethereum Up or Down - December 6, 10:35PM-10:40PM ET | Ethereum Up or Down - December 6, 10:35PM-10:40PM ET | polymarket + predictfun | 0.0 | 1.0 |
| BNB Up or Down - December 6, 10:35PM-10:40PM ET | BNB Up or Down - December 6, 10:35PM-10:40PM ET | polymarket + predictfun | 0.0 | 1.0 |
| BNB Up or Down - December 6, 10:45PM-10:50PM ET | BNB Up or Down - December 6, 10:45PM-10:50PM ET | polymarket + predictfun | 0.0 | 1.0 |
| Bitcoin Up or Down - December 6, 11:50PM-11:55PM ET | Bitcoin Up or Down - December 6, 11:50PM-11:55PM ET | polymarket + predictfun | 0.0 | 1.0 |
| BNB Up or Down - December 7, 12:15AM-12:30AM ET | BNB Up or Down - December 7, 12:15AM-12:30AM ET | polymarket + predictfun | 1.0 | 0.0 |
| BNB Up or Down - December 7, 12:25AM-12:30AM ET | BNB Up or Down - December 7, 12:25AM-12:30AM ET | polymarket + predictfun | 1.0 | 0.0 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (102) is Sports.
- 897 pairs carry a different category on each side (178 of them point to different divisions); for example "Ledger IPO closing market cap above $1B?" is Crypto on Polymarket and Finance on Predict.fun; "Will SpaceX have the highest IPO Market Cap 2026?" is Science on Polymarket and Finance on Predict.fun; "US national Bitcoin reserve before 2027?" is Politics on Polymarket and Crypto on Predict.fun.
- 34 Kalshi–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: Green Bay Packers v Buffalo Bills" and "Buffalo wins" (Kalshi 2026-12-13, Hyperliquid 2027-03-13).
- 34 Polymarket–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: Green Bay Packers v Buffalo Bills" and "Bills vs. Packers" (Polymarket 2026-12-13, Hyperliquid 2027-03-13).
- 3 Kalshi–Predict.fun pairs are matched across different dates; for example "Al Hilal wins" and "Will Al Hilal Saudi Club win on 2026-10-16?" (Kalshi 2026-12-21, Predict.fun 2026-10-16).
- 685 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 2,722 of 4,083 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
