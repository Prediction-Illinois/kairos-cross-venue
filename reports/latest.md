# Kairos cross-venue report, 2026-12-10

Generated 2026-12-10 02:31 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 887 | 496 | 0 of 215 | 1.6¢ (21 pairs) | – |
| Sports | 2,250 | 2,004 | 0 of 1,164 | 1.0¢ (504 pairs) | 5,562 of 5,591 |
| Crypto | 1,226 | 1,226 | 0 of 315 | 2.0¢ (41 pairs) | 5,192 of 5,853 |
| Economics & Finance | 457 | 411 | 0 of 225 | 1.0¢ (34 pairs) | 215 of 220 |
| Tech & Science | 889 | 887 | 5 of 320 | 2.0¢ (48 pairs) | 939 of 939 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 514 pairs fall outside the six divisions (Culture 514, Entertainment 254, Science and Technology 1).

## Pairs

Kairos listed 6,223 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 5,283 (85%), 171 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 496 of 497 |
| Elections & Politics | Kalshi–Polymarket | 0 of 202 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 188 |
| Sports | Polymarket–Predict.fun | 1,072 of 1,072 |
| Sports | Kalshi–Polymarket | 669 of 671 |
| Sports | Kalshi–Predict.fun | 222 of 342 |
| Sports | Polymarket–Hyperliquid | 0 of 56 |
| Sports | Predict.fun–Hyperliquid | 41 of 56 |
| Sports | Kalshi–Hyperliquid | 0 of 53 |
| Crypto | Polymarket–Predict.fun | 1,226 of 1,226 |
| Economics & Finance | Polymarket–Predict.fun | 411 of 411 |
| Economics & Finance | Kalshi–Polymarket | 0 of 23 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 23 |
| Tech & Science | Polymarket–Predict.fun | 887 of 887 |
| Tech & Science | Kalshi–Polymarket | 0 of 1 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 259 of 259 |
| Other | Kalshi–Polymarket | 0 of 132 |
| Other | Kalshi–Predict.fun | 0 of 123 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 693 |
| could not confirm both markets ask about the same team | 119 |
| different dates | 109 |
| could not line up the outcomes | 16 |
| Kalshi market is finalized | 1 |
| Polymarket asks about the other team | 1 |
| could not tell which outcome is the Kalshi YES outcome | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 215 | 178 | 14 | 0 |
| Sports | 669 | 2 | 0 | 495 | 91 | 4 | 0 |
| Crypto | 0 | 0 | 0 | 315 | 177 | 5 | 0 |
| Economics & Finance | 0 | 0 | 0 | 225 | 159 | 13 | 0 |
| Tech & Science | 0 | 0 | 0 | 320 | 277 | 8 | 5 |
| Other | 0 | 0 | 0 | 78 | 60 | 6 | 0 |

Not priced: no Predict.fun trades yet 2,925; no live quotes for Hyperliquid yet 41.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn B300 rental price in January 2027 be above $10.00? | Will the average Ornn B300 rental price in January 2027 be above $15.50? | NO on A + YES on B | 250.0 | $149.3318 | Kairos fee quotes | 2027-02-01 |
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn H100 rental price in February 2027 be above $3.60? | Will the average Ornn H100 rental price in January 2027 be above $2.60? | YES on A + NO on B | 250.0 | $139.9240 | Kairos fee quotes | 2027-03-01 |
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn B300 rental price in February 2027 be above $10.00? | Will the average Ornn B300 rental price in January 2027 be above $15.50? | NO on A + YES on B | 250.0 | $136.8318 | Kairos fee quotes | 2027-03-01 |
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn H100 rental price in February 2027 be above $3.40? | Will the average Ornn H100 rental price in January 2027 be above $2.60? | YES on A + NO on B | 250.0 | $127.4240 | Kairos fee quotes | 2027-03-01 |
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn B300 rental price in January 2027 be above $10.00? | Will the average Ornn B300 rental price in January 2027 be above $13.00? | NO on A + YES on B | 250.0 | $123.9236 | Kairos fee quotes | 2027-02-01 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 21 | 51 | 1.6¢ | 4.1¢ | 39% |
| Sports | 504 | 2,398 | 1.0¢ | 2.0¢ | 23% |
| Crypto | 41 | 71 | 2.0¢ | 8.0¢ | 52% |
| Economics & Finance | 34 | 110 | 1.0¢ | 6.5¢ | 35% |
| Tech & Science | 48 | 91 | 2.0¢ | 7.0¢ | 54% |
| Other | 23 | 85 | 1.9¢ | 9.0¢ | 49% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 21 | 1.6¢ | 4.1¢ |
| Sports | Kalshi–Polymarket | 251 | 1.0¢ | 3.0¢ |
| Sports | Kalshi–Predict.fun | 60 | 1.0¢ | 2.0¢ |
| Sports | Polymarket–Predict.fun | 174 | 1.0¢ | 2.0¢ |
| Sports | Predict.fun–Hyperliquid | 19 | 0.8¢ | 2.0¢ |
| Crypto | Polymarket–Predict.fun | 41 | 2.0¢ | 8.0¢ |
| Economics & Finance | Polymarket–Predict.fun | 34 | 1.0¢ | 6.5¢ |
| Tech & Science | Polymarket–Predict.fun | 48 | 2.0¢ | 7.0¢ |
| Other | Polymarket–Predict.fun | 23 | 1.9¢ | 9.0¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Will Xiaomi have the best Chinese AI model at the end of December 2026? | Tech & Science | Polymarket–Predict.fun | 6.0¢ | 3 |
| Will the highest temperature in Shanghai be 9°C on December 10? | Tech & Science | Polymarket–Predict.fun | 6.0¢ | 3 |
| Taylor Swift pregnant before 2027? | Other | Polymarket–Predict.fun | 6.0¢ | 3 |
| Will Annie Andrews be TIME Person of the Year 2026? | Other | Polymarket–Predict.fun | 5.8¢ | 4 |
| Will Scott Colom be TIME Person of the Year 2026? | Other | Polymarket–Predict.fun | 5.2¢ | 6 |
| Valorant: Team Envy vs Fnatic (BO3) - Red Bull Home Ground Group Brimstone | Sports | Kalshi–Polymarket | 4.3¢ | 3 |
| Will Jon Ossoff win the 2028 Democratic presidential nomination? | Elections & Politics | Polymarket–Predict.fun | 4.1¢ | 4 |
| M15 Hamilton: Nikolas Baker vs Kai Milburn | Sports | Kalshi–Polymarket | 4.0¢ | 5 |

## Sports around game time

Games that started 6 to 30 hours ago: 515 of 687 pairs traded on both venues in the same minute, 19,475 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 4.0¢; before the start the 90th percentile was 2.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 311 | 13,253 | 1.0¢ | 4.0¢ |
| Polymarket–Predict.fun | 204 | 6,222 | 1.0¢ | 3.6¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Dota 2: Kalmychata vs InterActive Philippines - Game 2 Winner | Polymarket–Predict.fun | 5.2¢ | 14¢ | 12 |
| Valorant: Enisorail vs Gesichtenhausen (BO3) - Spike Series Convergence EMEA - DACH Playoffs | Kalshi–Polymarket | 5.0¢ | 24¢ | 33 |
| Dota 2: Team Synapse vs Troll Division - Game 1 Winner | Polymarket–Predict.fun | 4.7¢ | 20¢ | 16 |
| Counter-Strike: Johnny Speeds vs Spectre Esports - Map 2 Winner | Polymarket–Predict.fun | 4.1¢ | 23¢ | 26 |
| Rocket League: Spacestation Gaming vs Geekay Esports (BO5) - RLCS Club Championship Kick-Off Playoffs | Kalshi–Polymarket | 4.0¢ | 19¢ | 14 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 26 of 40 | $296 |
| Elections & Politics | Predict.fun | 40 | 2 of 40 | $12,779 |
| Sports | Kalshi | 17 | 14 of 17 | $97.87 |
| Sports | Polymarket | 34 | 14 of 34 | $332 |
| Sports | Predict.fun | 27 | 9 of 27 | $20.49 |
| Sports | Hyperliquid | 2 | 2 of 2 | $80,056 |
| Crypto | Polymarket | 40 | 2 of 40 | $978 |
| Crypto | Predict.fun | 40 | 2 of 40 | $2,608 |
| Economics & Finance | Polymarket | 40 | 24 of 40 | $464 |
| Economics & Finance | Predict.fun | 40 | 3 of 40 | $7.94 |
| Tech & Science | Polymarket | 40 | 30 of 40 | $307 |
| Tech & Science | Predict.fun | 40 | 2 of 40 | $67.04 |
| Other | Polymarket | 40 | 23 of 40 | $826 |
| Other | Predict.fun | 40 | 5 of 40 | $54.70 |

## Settlement

Events that started in the last seven days: 12,618 pairs have settled on both venues and 11,923 settled the same way (94%); 109 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Sports | 5,591 | 5,562 | 32 |
| Crypto | 5,853 | 5,192 | 0 |
| Economics & Finance | 220 | 215 | 0 |
| Tech & Science | 939 | 939 | 77 |
| Other | 15 | 15 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 2,572 | 2,568 |
| Polymarket | 12,142 | 12,037 |
| Predict.fun | 10,740 | 10,640 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Israel Adesanya wins | UFC Fight Night: Israel Adesanya vs. Shara Magomedov (Middleweight, Main Card) | kalshi + polymarket | 0.58 | 0.5 |
| Israel Adesanya wins | UFC Fight Night: Israel Adesanya vs. Shara Magomedov (Middleweight, Main Card) | kalshi + predictfun | 0.58 | 0.5 |
| Leo Raquillet wins | Hersonissos 5: Leo Raquillet vs Yshai Oliel | kalshi + polymarket | 0.67 | 0.5 |
| YOTA wins | Counter-Strike: YOTA vs The Huns Esports (BO3) - ESL Challenger League Asia Cup #4 Playoffs | kalshi + polymarket | 0.28 | 0.5 |
| YOTA wins | Counter-Strike: YOTA vs The Huns Esports (BO3) - ESL Challenger League Asia Cup #4 Playoffs | kalshi + predictfun | 0.28 | 0.5 |
| Ethereum Up or Down - December 2, 10:10PM-10:15PM ET | Ethereum Up or Down - December 2, 10:10PM-10:15PM ET | polymarket + predictfun | 1.0 | 0.0 |
| BNB Up or Down - December 2, 10:10PM-10:15PM ET | BNB Up or Down - December 2, 10:10PM-10:15PM ET | polymarket + predictfun | 1.0 | 0.0 |
| Ethereum Up or Down - December 2, 10:15PM-10:20PM ET | Ethereum Up or Down - December 2, 10:15PM-10:20PM ET | polymarket + predictfun | 0.0 | 1.0 |
| Bitcoin Up or Down - December 2, 10:15PM-10:20PM ET | Bitcoin Up or Down - December 2, 10:15PM-10:20PM ET | polymarket + predictfun | 0.0 | 1.0 |
| BNB Up or Down - December 2, 10:15PM-10:20PM ET | BNB Up or Down - December 2, 10:15PM-10:20PM ET | polymarket + predictfun | 0.0 | 1.0 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (165) is Sports.
- 995 pairs carry a different category on each side (190 of them point to different divisions); for example "Will Bloomberg IPO by December 31, 2026?" is Tech on Polymarket and Finance on Predict.fun; "Will the U.S. confirm that aliens exist before 2027?" is Science and Technology on Kalshi and Politics on Polymarket; "Will the US confirm that aliens exist before 2027?" is Politics on Polymarket and Culture on Predict.fun.
- 56 Polymarket–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: New England Patriots v Minnesota Vikings" and "Vikings vs. Patriots" (Polymarket 2026-12-10, Hyperliquid 2027-03-10).
- 53 Kalshi–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: New England Patriots v Minnesota Vikings" and "Minnesota wins" (Kalshi 2026-12-10, Hyperliquid 2027-03-10).
- 831 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 2,925 of 4,614 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
