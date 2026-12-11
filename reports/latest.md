# Kairos cross-venue report, 2026-12-11

Generated 2026-12-11 05:24 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 886 | 495 | 0 of 237 | 1.9¢ (19 pairs) | 8 of 8 |
| Sports | 1,990 | 1,738 | 0 of 950 | 1.0¢ (411 pairs) | 5,416 of 5,444 |
| Crypto | 1,229 | 1,229 | 1 of 366 | 2.0¢ (40 pairs) | 5,190 of 5,853 |
| Economics & Finance | 429 | 383 | 0 of 222 | 1.4¢ (36 pairs) | 229 of 239 |
| Tech & Science | 849 | 847 | 2 of 308 | 2.0¢ (51 pairs) | 952 of 952 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 353 pairs fall outside the six divisions (Culture 353, Entertainment 148, Science and Technology 1).

## Pairs

Kairos listed 5,736 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 4,896 (85%), 157 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 495 of 496 |
| Elections & Politics | Kalshi–Polymarket | 0 of 202 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 188 |
| Sports | Polymarket–Predict.fun | 953 of 953 |
| Sports | Kalshi–Polymarket | 558 of 560 |
| Sports | Kalshi–Predict.fun | 189 of 297 |
| Sports | Kalshi–Hyperliquid | 0 of 60 |
| Sports | Polymarket–Hyperliquid | 0 of 60 |
| Sports | Predict.fun–Hyperliquid | 38 of 60 |
| Crypto | Polymarket–Predict.fun | 1,229 of 1,229 |
| Economics & Finance | Polymarket–Predict.fun | 383 of 383 |
| Economics & Finance | Kalshi–Polymarket | 0 of 23 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 23 |
| Tech & Science | Polymarket–Predict.fun | 847 of 847 |
| Tech & Science | Kalshi–Polymarket | 0 of 1 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 204 of 204 |
| Other | Kalshi–Polymarket | 0 of 78 |
| Other | Kalshi–Predict.fun | 0 of 71 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 587 |
| different dates | 120 |
| could not confirm both markets ask about the same team | 106 |
| could not line up the outcomes | 23 |
| Kalshi market is determined | 2 |
| could not tell which outcome is the Kalshi YES outcome | 1 |
| different start times | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 237 | 197 | 11 | 0 |
| Sports | 558 | 4 | 0 | 392 | 60 | 6 | 0 |
| Crypto | 0 | 0 | 0 | 366 | 180 | 5 | 1 |
| Economics & Finance | 0 | 0 | 0 | 222 | 153 | 14 | 0 |
| Tech & Science | 0 | 0 | 0 | 308 | 267 | 6 | 2 |
| Other | 0 | 0 | 0 | 61 | 47 | 8 | 0 |

Not priced: no Predict.fun trades yet 2,714; no live quotes for Hyperliquid yet 38.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Crypto | Polymarket–Predict.fun | Bitcoin Up or Down - December 11, 12:20AM-12:25AM ET | Bitcoin Up or Down - December 11, 12:20AM-12:25AM ET | YES on A + NO on B | 250.0 | $247.1875 | Kairos fee quotes | 2026-12-11 |
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn B300 rental price in January 2027 be above $10.00? | Will the average Ornn B300 rental price in January 2027 be above $15.50? | NO on A + YES on B | 250.0 | $154.1900 | Kairos fee quotes | 2027-02-01 |
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn B300 rental price in February 2027 be above $10.00? | Will the average Ornn B300 rental price in January 2027 be above $15.50? | NO on A + YES on B | 250.0 | $149.1900 | Kairos fee quotes | 2027-03-01 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 19 | 38 | 1.9¢ | 9.0¢ | 50% |
| Sports | 411 | 1,843 | 1.0¢ | 2.0¢ | 17% |
| Crypto | 40 | 77 | 2.0¢ | 13¢ | 58% |
| Economics & Finance | 36 | 71 | 1.4¢ | 9.5¢ | 41% |
| Tech & Science | 51 | 99 | 2.0¢ | 7.5¢ | 58% |
| Other | 15 | 57 | 1.2¢ | 6.2¢ | 33% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 19 | 1.9¢ | 9.0¢ |
| Sports | Kalshi–Polymarket | 211 | 1.0¢ | 2.0¢ |
| Sports | Kalshi–Predict.fun | 54 | 1.0¢ | 2.0¢ |
| Sports | Polymarket–Predict.fun | 130 | 1.0¢ | 2.0¢ |
| Sports | Predict.fun–Hyperliquid | 16 | 0.5¢ | 1.2¢ |
| Crypto | Polymarket–Predict.fun | 40 | 2.0¢ | 13¢ |
| Economics & Finance | Polymarket–Predict.fun | 36 | 1.4¢ | 9.5¢ |
| Tech & Science | Polymarket–Predict.fun | 51 | 2.0¢ | 7.5¢ |
| Other | Polymarket–Predict.fun | 15 | 1.2¢ | 6.2¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Will "Avengers: Doomsday" Opening Weekend Box Office be at least 400m? | Other | Polymarket–Predict.fun | 8.3¢ | 3 |
| M15 Lima: Lorenzo Bocchi vs Luis Jose Nakamine | Sports | Kalshi–Polymarket | 5.8¢ | 5 |
| Will the highest temperature in Shenzhen be 18°C on December 11? | Tech & Science | Polymarket–Predict.fun | 5.6¢ | 3 |
| VCU Rams vs. Florida Atlantic Owls | Sports | Polymarket–Predict.fun | 5.0¢ | 3 |
| Will the highest temperature in Shenzhen be 16°C on December 11? | Tech & Science | Polymarket–Predict.fun | 4.9¢ | 7 |
| W15 Lima: Anais Gabriel vs Ava Rodriguez | Sports | Kalshi–Polymarket | 4.0¢ | 3 |
| Tesla and SpaceX merger officially announced by December 31, 2027? | Tech & Science | Polymarket–Predict.fun | 4.0¢ | 3 |
| AI bubble burst in 2026? | Economics & Finance | Polymarket–Predict.fun | 3.1¢ | 6 |

## Sports around game time

Games that started 6 to 30 hours ago: 466 of 613 pairs traded on both venues in the same minute, 17,047 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 3.8¢; before the start the 90th percentile was 2.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 233 | 10,679 | 1.0¢ | 4.0¢ |
| Polymarket–Predict.fun | 233 | 6,368 | 1.0¢ | 3.7¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Rocket League: Team Vision vs Wildcard (BO5) - RLCS Club Championship Kick-Off Playoffs | Kalshi–Polymarket | 5.0¢ | 37¢ | 10 |
| AHL: Springfield Thunderbirds vs. Hartford Wolf Pack | Kalshi–Polymarket | 6.0¢ | 20¢ | 10 |
| Rocket League: FUT Esports vs Manchester City Esports (BO5) - RLCS Club Championship Kick-Off Playoffs | Kalshi–Polymarket | 5.0¢ | 15¢ | 16 |
| AHL: Cleveland Monsters vs. Toronto Marlies | Kalshi–Polymarket | 5.3¢ | 26¢ | 13 |
| W15 Antalya: Sara Victoria Balan vs Oceane Babel | Kalshi–Polymarket | 4.0¢ | 11¢ | 14 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 26 of 40 | $611 |
| Elections & Politics | Predict.fun | 40 | 7 of 40 | $102 |
| Sports | Kalshi | 22 | 15 of 22 | $71.95 |
| Sports | Polymarket | 34 | 19 of 34 | $189 |
| Sports | Predict.fun | 24 | 6 of 24 | $269 |
| Crypto | Polymarket | 40 | 5 of 40 | $35.12 |
| Crypto | Predict.fun | 40 | 8 of 40 | $2.00 |
| Economics & Finance | Polymarket | 40 | 22 of 40 | $71.67 |
| Economics & Finance | Predict.fun | 40 | 5 of 40 | $68.10 |
| Tech & Science | Polymarket | 40 | 31 of 40 | $860 |
| Tech & Science | Predict.fun | 40 | 2 of 40 | $207 |
| Other | Polymarket | 40 | 22 of 40 | $575 |
| Other | Predict.fun | 40 | 3 of 40 | $591 |

## Settlement

Events that started in the last seven days: 12,497 pairs have settled on both venues and 11,796 settled the same way (94%); 86 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 8 | 8 | 0 |
| Sports | 5,444 | 5,416 | 20 |
| Crypto | 5,853 | 5,190 | 0 |
| Economics & Finance | 239 | 229 | 0 |
| Tech & Science | 952 | 952 | 66 |
| Other | 1 | 1 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 2,589 | 2,586 |
| Polymarket | 11,986 | 11,903 |
| Predict.fun | 10,591 | 10,512 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Israel Adesanya wins | UFC Fight Night: Israel Adesanya vs. Shara Magomedov (Middleweight, Main Card) | kalshi + polymarket | 0.58 | 0.5 |
| Israel Adesanya wins | UFC Fight Night: Israel Adesanya vs. Shara Magomedov (Middleweight, Main Card) | kalshi + predictfun | 0.58 | 0.5 |
| YOTA wins | Counter-Strike: YOTA vs The Huns Esports (BO3) - ESL Challenger League Asia Cup #4 Playoffs | kalshi + predictfun | 0.28 | 0.5 |
| Hype Tech wins | Counter-Strike: Hype Tech vs Johnny Speeds (BO3) - CCT Europe Group Stage | kalshi + polymarket | 0.56 | 0.5 |
| Hype Tech wins | Counter-Strike: Hype Tech vs Johnny Speeds (BO3) - CCT Europe Group Stage | kalshi + predictfun | 0.56 | 0.5 |
| Oleksii Krutykh wins | Hersonissos 5: Oleksii Krutykh vs Alexander Vasilev | kalshi + polymarket | 0.78 | 0.5 |
| Tie is the result | Will FK Radnicki 1923 Kragujevac vs. FK Partizan Belgrade end in a draw? | kalshi + polymarket | 0.26 | 1.0 |
| Tie is the result | Will ADO Den Haag vs. SBV Excelsior end in a draw? | kalshi + polymarket | 0.28 | 1.0 |
| Excelsior wins | Will SBV Excelsior win on 2026-12-06? | kalshi + polymarket | 0.32 | 0.0 |
| Partizan Belgrade wins | Will FK Partizan Belgrade win on 2026-12-06? | kalshi + polymarket | 0.43 | 0.0 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (180) is Sports.
- 859 pairs carry a different category on each side (186 of them point to different divisions); for example "Will Bloomberg IPO by December 31, 2026?" is Tech on Polymarket and Finance on Predict.fun; "Will the U.S. confirm that aliens exist before 2027?" is Science and Technology on Kalshi and Politics on Polymarket; "Will the US confirm that aliens exist before 2027?" is Politics on Polymarket and Culture on Predict.fun.
- 60 Kalshi–Hyperliquid pairs are matched across different dates; for example "NBA Regular Season: Golden State Warriors v Denver Nuggets" and "Denver wins" (Kalshi 2026-12-10, Hyperliquid 2027-03-10).
- 60 Polymarket–Hyperliquid pairs are matched across different dates; for example "NBA Regular Season: Golden State Warriors v Denver Nuggets" and "Nuggets vs. Warriors" (Polymarket 2026-12-10, Hyperliquid 2027-03-10).
- 1 Kalshi–Polymarket pairs are matched across different start times; for example "Fire Flux Esports wins" and "Counter-Strike: Fire Flux Esports vs JUMBO TEAM (BO3) - ESEA Advanced Europe Playoffs" (Kalshi 2026-12-11 19:00Z, Polymarket 2026-12-11 15:00Z).
- 719 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 2,714 of 4,338 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
