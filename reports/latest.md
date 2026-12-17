# Kairos cross-venue report, 2026-12-17

Generated 2026-12-17 17:42 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 880 | 486 | 0 of 247 | 1.2¢ (24 pairs) | 4 of 4 |
| Sports | 2,136 | 1,839 | 0 of 1,006 | 1.0¢ (534 pairs) | 4,065 of 4,101 |
| Crypto | 1,228 | 1,228 | 0 of 318 | 1.5¢ (34 pairs) | 4,931 of 5,616 |
| Economics & Finance | 415 | 369 | 0 of 223 | 1.4¢ (34 pairs) | 190 of 201 |
| Tech & Science | 686 | 684 | 0 of 228 | 2.0¢ (58 pairs) | 879 of 879 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 329 pairs fall outside the six divisions (Culture 329, Entertainment 140, Science and Technology 1).

## Pairs

Kairos listed 5,674 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 4,794 (84%), 79 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 486 of 488 |
| Elections & Politics | Kalshi–Polymarket | 0 of 203 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 189 |
| Sports | Polymarket–Predict.fun | 1,038 of 1,040 |
| Sports | Kalshi–Polymarket | 533 of 536 |
| Sports | Kalshi–Predict.fun | 223 of 327 |
| Sports | Kalshi–Hyperliquid | 0 of 79 |
| Sports | Polymarket–Hyperliquid | 0 of 77 |
| Sports | Predict.fun–Hyperliquid | 45 of 77 |
| Crypto | Polymarket–Predict.fun | 1,228 of 1,228 |
| Economics & Finance | Polymarket–Predict.fun | 369 of 369 |
| Economics & Finance | Kalshi–Polymarket | 0 of 23 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 23 |
| Tech & Science | Polymarket–Predict.fun | 684 of 684 |
| Tech & Science | Kalshi–Polymarket | 0 of 1 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 188 of 188 |
| Other | Kalshi–Polymarket | 0 of 74 |
| Other | Kalshi–Predict.fun | 0 of 67 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 581 |
| different dates | 160 |
| could not confirm both markets ask about the same team | 98 |
| could not line up the outcomes | 33 |
| Kalshi market is finalized | 4 |
| Polymarket market not found | 2 |
| could not tell which outcome is the Kalshi YES outcome | 1 |
| Polymarket market is not accepting orders | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 247 | 188 | 13 | 0 |
| Sports | 533 | 4 | 0 | 473 | 120 | 4 | 0 |
| Crypto | 0 | 0 | 0 | 318 | 189 | 7 | 0 |
| Economics & Finance | 0 | 0 | 0 | 223 | 166 | 12 | 0 |
| Tech & Science | 0 | 0 | 0 | 228 | 173 | 7 | 0 |
| Other | 0 | 0 | 0 | 61 | 51 | 7 | 0 |

Not priced: no Predict.fun trades yet 2,666; no live quotes for Hyperliquid yet 45.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 24 | 52 | 1.2¢ | 5.5¢ | 33% |
| Sports | 534 | 2,459 | 1.0¢ | 2.0¢ | 17% |
| Crypto | 34 | 53 | 1.5¢ | 15¢ | 45% |
| Economics & Finance | 34 | 79 | 1.4¢ | 5.0¢ | 43% |
| Tech & Science | 58 | 112 | 2.0¢ | 6.0¢ | 64% |
| Other | 21 | 51 | 1.7¢ | 6.5¢ | 49% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 24 | 1.2¢ | 5.5¢ |
| Sports | Kalshi–Polymarket | 226 | 1.0¢ | 2.0¢ |
| Sports | Kalshi–Predict.fun | 76 | 1.0¢ | 2.1¢ |
| Sports | Polymarket–Predict.fun | 199 | 1.0¢ | 2.0¢ |
| Sports | Predict.fun–Hyperliquid | 33 | 0.7¢ | 1.5¢ |
| Crypto | Polymarket–Predict.fun | 34 | 1.5¢ | 15¢ |
| Economics & Finance | Polymarket–Predict.fun | 34 | 1.4¢ | 5.0¢ |
| Tech & Science | Polymarket–Predict.fun | 58 | 2.0¢ | 6.0¢ |
| Other | Polymarket–Predict.fun | 21 | 1.7¢ | 6.5¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Dota 2: casinOK vs Team Lynx - Game 1 Winner | Sports | Polymarket–Predict.fun | 12¢ | 4 |
| Dota 2: Greece vs South Africa (BO1) - IESF World Championship Group B | Sports | Kalshi–Polymarket | 8.0¢ | 3 |
| Will Alice Huang be federally charged by March 31, 2027? | Elections & Politics | Polymarket–Predict.fun | 6.0¢ | 3 |
| Will the average Ornn B300 rental price in December 2026 be above $10.50? | Tech & Science | Polymarket–Predict.fun | 5.0¢ | 3 |
| Will "Avengers: Doomsday" Opening Weekend Box Office be between 300m and 340m? | Other | Polymarket–Predict.fun | 4.6¢ | 3 |
| Will "Avengers: Doomsday" Opening Weekend Box Office be between 360m and 400m? | Other | Polymarket–Predict.fun | 4.5¢ | 7 |
| Will the highest temperature in Shanghai be 10°C on December 18? | Tech & Science | Polymarket–Predict.fun | 4.0¢ | 7 |
| Variational FDV above $800M one day after launch? | Crypto | Polymarket–Predict.fun | 3.4¢ | 3 |

## Sports around game time

Games that started 6 to 30 hours ago: 532 of 775 pairs traded on both venues in the same minute, 18,985 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 4.0¢; before the start the 90th percentile was 3.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 247 | 12,192 | 1.0¢ | 4.0¢ |
| Polymarket–Predict.fun | 285 | 6,793 | 1.0¢ | 5.0¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Counter-Strike: M80 vs ZOTIX (BO3) - Roman Imperium Cup Playoffs | Polymarket–Predict.fun | 24¢ | 38¢ | 53 |
| Counter-Strike: M80 vs ZOTIX - Map 2 Winner | Polymarket–Predict.fun | 15¢ | 32¢ | 17 |
| Map Handicap: M80 (-1.5) vs ZOTIX (+1.5) | Polymarket–Predict.fun | 13¢ | 21¢ | 29 |
| Counter-Strike: M80 vs ZOTIX - Map 1 Winner | Polymarket–Predict.fun | 12¢ | 29¢ | 28 |
| Games Total: O/U 2.5 | Polymarket–Predict.fun | 5.0¢ | 21¢ | 83 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 22 of 40 | $276 |
| Elections & Politics | Predict.fun | 40 | 4 of 40 | $32.69 |
| Sports | Kalshi | 13 | 9 of 13 | $222 |
| Sports | Polymarket | 39 | 20 of 39 | $480 |
| Sports | Predict.fun | 28 | 12 of 28 | $221 |
| Crypto | Polymarket | 40 | 8 of 40 | $6,442 |
| Crypto | Predict.fun | 40 | 6 of 40 | $20.36 |
| Economics & Finance | Polymarket | 40 | 20 of 40 | $911 |
| Economics & Finance | Predict.fun | 40 | 8 of 40 | $2,190 |
| Tech & Science | Polymarket | 40 | 33 of 40 | $414 |
| Tech & Science | Predict.fun | 40 | 6 of 40 | $60.28 |
| Other | Polymarket | 40 | 26 of 40 | $150 |
| Other | Predict.fun | 40 | 9 of 40 | $957 |

## Settlement

Events that started in the last seven days: 10,806 pairs have settled on both venues and 10,074 settled the same way (93%); 7 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 4 | 4 | 0 |
| Sports | 4,101 | 4,065 | 7 |
| Crypto | 5,616 | 4,931 | 0 |
| Economics & Finance | 201 | 190 | 0 |
| Tech & Science | 879 | 879 | 0 |
| Other | 5 | 5 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 2,008 | 2,008 |
| Polymarket | 10,297 | 10,290 |
| Predict.fun | 9,321 | 9,315 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Alessio Vasquez wins | Temuco: Alessio Vasquez Gehrke vs Boris Arias | kalshi + predictfun | 0.77 | 0.5 |
| Leo Raquillet wins | Hersonissos 5: Leo Raquillet vs Yshai Oliel | kalshi + predictfun | 0.67 | 0.5 |
| Oleksii Krutykh wins | Hersonissos 5: Oleksii Krutykh vs Alexander Vasilev | kalshi + predictfun | 0.78 | 0.5 |
| Inner Circle wins | Dota 2: Inner Circle vs Red John (BO3) - EPL Masters Play-In Group B | kalshi + predictfun | 0.73 | 1.0 |
| Walczaki wins | Counter-Strike: Walczaki vs Fire Flux Esports (BO3) - European Pro League Group C | kalshi + polymarket | 0.3 | 0.5 |
| Walczaki wins | Counter-Strike: Walczaki vs Fire Flux Esports (BO3) - European Pro League Group C | kalshi + predictfun | 0.3 | 0.5 |
| BNB Up or Down - December 10, 12:30PM-12:45PM ET | BNB Up or Down - December 10, 12:30PM-12:45PM ET | polymarket + predictfun | 1.0 | 0.0 |
| BNB Up or Down - December 10, 1:15PM-1:30PM ET | BNB Up or Down - December 10, 1:15PM-1:30PM ET | polymarket + predictfun | 0.0 | 1.0 |
| Bitcoin Up or Down - December 10, 1:50PM-1:55PM ET | Bitcoin Up or Down - December 10, 1:50PM-1:55PM ET | polymarket + predictfun | 1.0 | 0.0 |
| Ethereum Up or Down - December 10, 1:50PM-1:55PM ET | Ethereum Up or Down - December 10, 1:50PM-1:55PM ET | polymarket + predictfun | 1.0 | 0.0 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (233) is Sports.
- 888 pairs carry a different category on each side (165 of them point to different divisions); for example "US national Bitcoin reserve before 2027?" is Politics on Polymarket and Crypto on Predict.fun; "Will the 10-year Treasury yield dip below 3.5% before 2027?" is Politics on Polymarket and Finance on Predict.fun; "Will Bloomberg IPO by December 31, 2026?" is Tech on Polymarket and Finance on Predict.fun.
- 79 Kalshi–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: Green Bay Packers v Miami Dolphins" and "Miami wins" (Kalshi 2026-12-20, Hyperliquid 2027-03-20).
- 77 Polymarket–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: Green Bay Packers v Miami Dolphins" and "Dolphins vs. Packers" (Polymarket 2026-12-20, Hyperliquid 2027-03-20).
- 4 Kalshi–Predict.fun pairs are matched across different dates; for example "Al-Riyadh wins" and "Will Al Riyadh Saudi Club win on 2026-10-16?" (Kalshi 2026-12-21, Predict.fun 2026-10-16).
- 720 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 2,666 of 4,261 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
