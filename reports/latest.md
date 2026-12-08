# Kairos cross-venue report, 2026-12-08

Generated 2026-12-08 23:12 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 876 | 506 | 0 of 213 | 1.7¢ (26 pairs) | – |
| Sports | 2,120 | 1,907 | 0 of 1,077 | 1.0¢ (418 pairs) | 5,764 of 5,788 |
| Crypto | 1,250 | 1,250 | 0 of 304 | 2.0¢ (27 pairs) | 5,191 of 5,853 |
| Economics & Finance | 495 | 447 | 0 of 229 | 0.5¢ (41 pairs) | 212 of 220 |
| Tech & Science | 881 | 874 | 5 of 250 | 2.0¢ (58 pairs) | 920 of 920 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 517 pairs fall outside the six divisions (Culture 517, Entertainment 259, Science and Technology 1).

## Pairs

Kairos listed 6,139 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 5,241 (85%), 124 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 506 of 507 |
| Elections & Politics | Kalshi–Polymarket | 0 of 185 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 184 |
| Sports | Polymarket–Predict.fun | 1,038 of 1,038 |
| Sports | Kalshi–Polymarket | 638 of 642 |
| Sports | Kalshi–Predict.fun | 213 of 340 |
| Sports | Polymarket–Hyperliquid | 0 of 35 |
| Sports | Predict.fun–Hyperliquid | 18 of 35 |
| Sports | Kalshi–Hyperliquid | 0 of 30 |
| Crypto | Polymarket–Predict.fun | 1,250 of 1,250 |
| Economics & Finance | Polymarket–Predict.fun | 447 of 447 |
| Economics & Finance | Kalshi–Polymarket | 0 of 24 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 24 |
| Tech & Science | Polymarket–Predict.fun | 874 of 874 |
| Tech & Science | Kalshi–Polymarket | 0 of 6 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 257 of 257 |
| Other | Kalshi–Polymarket | 0 of 131 |
| Other | Kalshi–Predict.fun | 0 of 129 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 684 |
| could not confirm both markets ask about the same team | 124 |
| different dates | 67 |
| could not line up the outcomes | 18 |
| Kalshi market is finalized | 1 |
| different start times | 1 |
| could not tell which outcome is the Kalshi YES outcome | 1 |
| Polymarket asks about the other team | 1 |
| Kalshi market is initialized | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 213 | 175 | 13 | 0 |
| Sports | 638 | 0 | 0 | 439 | 84 | 2 | 0 |
| Crypto | 0 | 0 | 0 | 304 | 182 | 5 | 0 |
| Economics & Finance | 0 | 0 | 0 | 229 | 155 | 14 | 0 |
| Tech & Science | 0 | 0 | 0 | 250 | 205 | 10 | 5 |
| Other | 0 | 0 | 0 | 75 | 57 | 6 | 1 |

Not priced: no Predict.fun trades yet 3,075; no live quotes for Hyperliquid yet 18.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn B300 rental price in January 2027 be above $10.00? | Will the average Ornn B300 rental price in January 2027 be above $15.50? | NO on A + YES on B | 250.0 | $38.4810 | Kairos fee quotes | 2027-02-01 |
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn B300 rental price in January 2027 be above $10.00? | Will the average Ornn B300 rental price in January 2027 be above $13.00? | NO on A + YES on B | 250.0 | $28.6320 | Kairos fee quotes | 2027-02-01 |
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn B300 rental price in February 2027 be above $10.00? | Will the average Ornn B300 rental price in January 2027 be above $15.50? | NO on A + YES on B | 250.0 | $28.4810 | Kairos fee quotes | 2027-03-01 |
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn B300 rental price in February 2027 be above $10.00? | Will the average Ornn B300 rental price in January 2027 be above $13.00? | NO on A + YES on B | 250.0 | $18.6320 | Kairos fee quotes | 2027-03-01 |
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn B300 rental price in January 2027 be above $10.00? | Will the average Ornn B300 rental price in January 2027 be above $12.00? | NO on A + YES on B | 250.0 | $17.4600 | Kairos fee quotes | 2027-02-01 |
| Other | Polymarket–Predict.fun | Will Inde Navarrette win Best Supporting Actress at the 99th Academy Awards? | Will Inde Navarrette win Best Actress at the 99th Academy Awards? | YES on A + NO on B | 250.0 | $6.8184 | Kairos fee quotes | 2027-07-01 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 26 | 48 | 1.7¢ | 7.0¢ | 46% |
| Sports | 418 | 1,919 | 1.0¢ | 3.0¢ | 27% |
| Crypto | 27 | 45 | 2.0¢ | 7.0¢ | 58% |
| Economics & Finance | 41 | 177 | 0.5¢ | 2.7¢ | 17% |
| Tech & Science | 58 | 100 | 2.0¢ | 11¢ | 57% |
| Other | 19 | 38 | 1.3¢ | 3.4¢ | 39% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 26 | 1.7¢ | 7.0¢ |
| Sports | Kalshi–Polymarket | 208 | 1.0¢ | 3.0¢ |
| Sports | Kalshi–Predict.fun | 63 | 1.0¢ | 4.0¢ |
| Sports | Polymarket–Predict.fun | 134 | 1.0¢ | 3.0¢ |
| Sports | Predict.fun–Hyperliquid | 13 | 0.8¢ | 2.2¢ |
| Crypto | Polymarket–Predict.fun | 27 | 2.0¢ | 7.0¢ |
| Economics & Finance | Polymarket–Predict.fun | 41 | 0.5¢ | 2.7¢ |
| Tech & Science | Polymarket–Predict.fun | 58 | 2.0¢ | 11¢ |
| Other | Polymarket–Predict.fun | 19 | 1.3¢ | 3.4¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Will the highest temperature in Taipei be 24°C on December 9? | Tech & Science | Polymarket–Predict.fun | 24¢ | 3 |
| VCU Rams vs. Florida Atlantic Owls | Sports | Polymarket–Predict.fun | 23¢ | 3 |
| Counter-Strike: Los Niños vs 840 - Map 2 Winner | Sports | Polymarket–Predict.fun | 15¢ | 3 |
| Will the highest temperature in Hong Kong be 25°C on December 9? | Tech & Science | Polymarket–Predict.fun | 6.0¢ | 3 |
| Mercer vs. Montana State | Sports | Kalshi–Polymarket | 4.5¢ | 3 |
| Will Jensen Huang rank in Google’s Top 5 Most Searched People of 2026? | Other | Polymarket–Predict.fun | 3.4¢ | 3 |
| Will Alexandria Ocasio-Cortez win the 2028 US Presidential Election? | Elections & Politics | Polymarket–Predict.fun | 3.1¢ | 3 |
| Bitcoin Up or Down on December 9? | Crypto | Polymarket–Predict.fun | 3.0¢ | 9 |

## Sports around game time

Games that started 6 to 30 hours ago: 486 of 721 pairs traded on both venues in the same minute, 18,442 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 4.0¢; before the start the 90th percentile was 2.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 301 | 14,178 | 1.0¢ | 3.3¢ |
| Polymarket–Predict.fun | 185 | 4,264 | 1.0¢ | 4.6¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Valorant: Fancy United vs M&M - Map 2 Winner | Polymarket–Predict.fun | 9.0¢ | 30¢ | 10 |
| Dota 2: Hokori vs Troll Division - Game 1 Winner | Polymarket–Predict.fun | 4.9¢ | 36¢ | 23 |
| Dota 2: old blood vs Troll Division - Game 1 Winner | Polymarket–Predict.fun | 4.6¢ | 18¢ | 13 |
| Dota 2: Team Synapse vs 4ikibamboni - Game 2 Winner | Polymarket–Predict.fun | 4.2¢ | 19¢ | 13 |
| Counter-Strike: Kaleido Gaming vs Wept Xyloid Melancholy - Map 1 Winner | Polymarket–Predict.fun | 4.0¢ | 22¢ | 13 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 27 of 40 | $1,539 |
| Elections & Politics | Predict.fun | 40 | 4 of 40 | $319 |
| Sports | Kalshi | 21 | 12 of 21 | $103 |
| Sports | Polymarket | 34 | 16 of 34 | $218 |
| Sports | Predict.fun | 24 | 7 of 24 | $86.41 |
| Sports | Hyperliquid | 1 | 1 of 1 | $470 |
| Crypto | Polymarket | 40 | 6 of 40 | $2,274 |
| Crypto | Predict.fun | 40 | 2 of 40 | $111 |
| Economics & Finance | Polymarket | 40 | 23 of 40 | $704 |
| Economics & Finance | Predict.fun | 40 | 6 of 40 | $1,170 |
| Tech & Science | Polymarket | 40 | 30 of 40 | $602 |
| Tech & Science | Predict.fun | 40 | 6 of 40 | $132 |
| Other | Polymarket | 40 | 21 of 40 | $219 |
| Other | Predict.fun | 40 | 1 of 40 | $1.34 |

## Settlement

Events that started in the last seven days: 12,803 pairs have settled on both venues and 12,109 settled the same way (95%); 129 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Sports | 5,788 | 5,764 | 30 |
| Crypto | 5,853 | 5,191 | 0 |
| Economics & Finance | 220 | 212 | 0 |
| Tech & Science | 920 | 920 | 99 |
| Other | 22 | 22 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 2,604 | 2,597 |
| Polymarket | 12,378 | 12,267 |
| Predict.fun | 10,882 | 10,768 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Vitality Academy wins | Counter-Strike: Vitality Academy vs Banger Gang (BO3) - ESEA Advanced Europe Playoffs | kalshi + predictfun | 0.49 | 0.5 |
| Donstu Esports wins | Counter-Strike: Donstu Esports vs Honvéd (BO3) - CCT Europe Closed Qualifier: Series #16 Play-In | kalshi + predictfun | 0.54 | 0.5 |
| Israel Adesanya wins | UFC Fight Night: Israel Adesanya vs. Shara Magomedov (Middleweight, Main Card) | kalshi + polymarket | 0.58 | 0.5 |
| Israel Adesanya wins | UFC Fight Night: Israel Adesanya vs. Shara Magomedov (Middleweight, Main Card) | kalshi + predictfun | 0.58 | 0.5 |
| Bitcoin Up or Down - December 1, 6:10PM-6:15PM ET | Bitcoin Up or Down - December 1, 6:10PM-6:15PM ET | polymarket + predictfun | 1.0 | 0.0 |
| Ethereum Up or Down - December 1, 6:20PM-6:25PM ET | Ethereum Up or Down - December 1, 6:20PM-6:25PM ET | polymarket + predictfun | 0.0 | 1.0 |
| Ethereum Up or Down - December 1, 6:40PM-6:45PM ET | Ethereum Up or Down - December 1, 6:40PM-6:45PM ET | polymarket + predictfun | 0.0 | 1.0 |
| Bitcoin Up or Down - December 1, 7:20PM-7:25PM ET | Bitcoin Up or Down - December 1, 7:20PM-7:25PM ET | polymarket + predictfun | 0.0 | 1.0 |
| Bitcoin Up or Down - December 1, 7:30PM-7:45PM ET | Bitcoin Up or Down - December 1, 7:30PM-7:45PM ET | polymarket + predictfun | 0.0 | 1.0 |
| Gold Up or Down - December 2, 2:15AM-2:30AM ET | Gold Up or Down - December 2, 2:15AM-2:30AM ET | polymarket + predictfun | 0.0 | 1.0 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (100) is Sports.
- 1,124 pairs carry a different category on each side (330 of them point to different divisions); for example "Will SpaceX have the highest IPO Market Cap 2026?" is Science on Polymarket and Finance on Predict.fun; "US national Bitcoin reserve before 2027?" is Politics on Polymarket and Crypto on Predict.fun; "Will the 10-year Treasury yield dip below 3.5% before 2027?" is Politics on Polymarket and Finance on Predict.fun.
- 35 Polymarket–Hyperliquid pairs are matched across different dates; for example "UEFA Champions League Matchday 6: Arsenal v Real Madrid: Real Madrid" and "Will Real Madrid CF win on 2026-12-09?" (Polymarket 2026-12-09, Hyperliquid 2027-03-09).
- 30 Kalshi–Hyperliquid pairs are matched across different dates; for example "UEFA Champions League Matchday 6: Arsenal v Real Madrid: Real Madrid" and "Real Madrid wins" (Kalshi 2026-12-09, Hyperliquid 2027-03-09).
- 2 Kalshi–Predict.fun pairs are matched across different dates; for example "Vallecano wins" and "Will Rayo Vallecano de Madrid win on 2026-10-10?" (Kalshi 2026-12-09, Predict.fun 2026-10-10).
- 830 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 3,075 of 4,603 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
