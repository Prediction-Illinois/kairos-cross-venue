# Kairos cross-venue report, 2026-12-21

Generated 2026-12-21 20:52 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 878 | 485 | 0 of 247 | 0.3¢ (12 pairs) | 3 of 3 |
| Sports | 1,099 | 865 | 1 of 447 | 1.0¢ (326 pairs) | 4,490 of 4,570 |
| Crypto | 1,228 | 1,228 | 0 of 322 | 1.5¢ (29 pairs) | 4,923 of 5,619 |
| Economics & Finance | 412 | 366 | 0 of 224 | 1.4¢ (23 pairs) | 194 of 200 |
| Tech & Science | 681 | 679 | 0 of 226 | 2.0¢ (45 pairs) | 934 of 934 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 311 pairs fall outside the six divisions (Culture 311, Entertainment 140, Science and Technology 1).

## Pairs

Kairos listed 4,609 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 3,793 (82%), 69 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 485 of 486 |
| Elections & Politics | Kalshi–Polymarket | 0 of 203 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 189 |
| Sports | Polymarket–Predict.fun | 470 of 470 |
| Sports | Kalshi–Polymarket | 222 of 225 |
| Sports | Kalshi–Predict.fun | 120 of 154 |
| Sports | Polymarket–Hyperliquid | 0 of 84 |
| Sports | Kalshi–Hyperliquid | 0 of 83 |
| Sports | Predict.fun–Hyperliquid | 53 of 83 |
| Crypto | Polymarket–Predict.fun | 1,228 of 1,228 |
| Economics & Finance | Polymarket–Predict.fun | 366 of 366 |
| Economics & Finance | Kalshi–Polymarket | 0 of 23 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 23 |
| Tech & Science | Polymarket–Predict.fun | 679 of 679 |
| Tech & Science | Kalshi–Polymarket | 0 of 1 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 170 of 170 |
| Other | Kalshi–Polymarket | 0 of 74 |
| Other | Kalshi–Predict.fun | 0 of 67 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 581 |
| different dates | 168 |
| could not confirm both markets ask about the same team | 32 |
| could not line up the outcomes | 31 |
| different start times | 2 |
| could not tell which outcome is the Kalshi YES outcome | 1 |
| Polymarket market not found | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 247 | 187 | 12 | 0 |
| Sports | 222 | 1 | 1 | 225 | 73 | 9 | 0 |
| Crypto | 0 | 0 | 0 | 322 | 185 | 5 | 0 |
| Economics & Finance | 0 | 0 | 0 | 224 | 161 | 12 | 0 |
| Tech & Science | 0 | 0 | 0 | 226 | 183 | 5 | 0 |
| Other | 0 | 0 | 0 | 43 | 36 | 7 | 1 |

Not priced: no Predict.fun trades yet 2,231; no live quotes for Hyperliquid yet 53.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Other | Polymarket–Predict.fun | Will Inde Navarrette win Best Supporting Actress at the 99th Academy Awards? | Will Inde Navarrette win Best Actress at the 99th Academy Awards? | YES on A + NO on B | 100.0 | $2.1859 | Kairos fee quotes | 2027-07-01 |
| Sports | Kalshi–Polymarket | Alexander Gschiel wins | M15 Antalya: Alexander Gschiel vs Luca Ugel | YES on A + NO on B | 0.63 | $0.0016 | order books | 2026-12-29 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 12 | 41 | 0.3¢ | 1.7¢ | 10% |
| Sports | 326 | 2,383 | 1.0¢ | 2.0¢ | 17% |
| Crypto | 29 | 78 | 1.5¢ | 6.0¢ | 45% |
| Economics & Finance | 23 | 52 | 1.4¢ | 4.8¢ | 40% |
| Tech & Science | 45 | 66 | 2.0¢ | 5.0¢ | 61% |
| Other | 3 | 15 | 0.1¢ | 1.5¢ | 7% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 12 | 0.3¢ | 1.7¢ |
| Sports | Kalshi–Polymarket | 136 | 1.0¢ | 2.0¢ |
| Sports | Kalshi–Predict.fun | 49 | 1.0¢ | 2.0¢ |
| Sports | Polymarket–Predict.fun | 104 | 0.9¢ | 1.0¢ |
| Sports | Predict.fun–Hyperliquid | 37 | 0.6¢ | 1.4¢ |
| Crypto | Polymarket–Predict.fun | 29 | 1.5¢ | 6.0¢ |
| Economics & Finance | Polymarket–Predict.fun | 23 | 1.4¢ | 4.8¢ |
| Tech & Science | Polymarket–Predict.fun | 45 | 2.0¢ | 5.0¢ |
| Other | Polymarket–Predict.fun | 3 | 0.1¢ | 1.5¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Will Revolut launch a USD stablecoin in 2026? | Crypto | Polymarket–Predict.fun | 8.8¢ | 3 |
| Counter-Strike: Team buster vs Team Shadowkek (BO3) - BetBoom Streamers Battle Group B | Sports | Kalshi–Predict.fun | 6.0¢ | 4 |
| M15 Antalya: Alexander Wagner vs Evangelos Kypriotis | Sports | Kalshi–Polymarket | 6.0¢ | 3 |
| M15 Antalya: Aril Kayra Tuna vs Riccardo DI VITA | Sports | Kalshi–Polymarket | 6.0¢ | 3 |
| Ethereum Up or Down on December 22? | Crypto | Polymarket–Predict.fun | 5.0¢ | 5 |
| Jensen Huang announced resignation or removal again by March 31, 2027? | Economics & Finance | Polymarket–Predict.fun | 3.0¢ | 4 |
| Will Variational launch a token by December 31, 2026? | Crypto | Polymarket–Predict.fun | 2.6¢ | 12 |
| Will Anthropic have a #1 AI model by December 31, 2026? | Economics & Finance | Polymarket–Predict.fun | 2.6¢ | 8 |

## Sports around game time

Games that started 6 to 30 hours ago: 320 of 474 pairs traded on both venues in the same minute, 19,386 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 2.3¢; before the start the 90th percentile was 1.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 124 | 12,110 | 1.0¢ | 2.0¢ |
| Polymarket–Predict.fun | 196 | 7,276 | 1.0¢ | 3.0¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Counter-Strike: LA FALCONETA vs PAPAGAIO - Map 2 Winner | Polymarket–Predict.fun | 6.0¢ | 27¢ | 12 |
| Counter-Strike: Falcons Force vs TTG Esports - Map 1 Winner | Polymarket–Predict.fun | 4.0¢ | 18¢ | 23 |
| Dota 2: Stariy Bog Club vs Recrent Club (BO3) - Winline Star Series Group A | Polymarket–Predict.fun | 4.0¢ | 22¢ | 13 |
| Counter-Strike: Fortress vs ENCELADE - Map 1 Winner | Polymarket–Predict.fun | 3.9¢ | 23¢ | 25 |
| Dota 2: gpk Team vs Avice Team - Game 2 Winner | Polymarket–Predict.fun | 3.1¢ | 30¢ | 14 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 21 of 40 | $113 |
| Elections & Politics | Predict.fun | 40 | 2 of 40 | $12,510 |
| Sports | Kalshi | 20 | 15 of 20 | $144 |
| Sports | Polymarket | 34 | 21 of 34 | $306 |
| Sports | Predict.fun | 25 | 12 of 25 | $816 |
| Sports | Hyperliquid | 1 | 1 of 1 | $5,584 |
| Crypto | Polymarket | 40 | 6 of 40 | $777 |
| Crypto | Predict.fun | 40 | 6 of 40 | $44.21 |
| Economics & Finance | Polymarket | 40 | 18 of 40 | $81.39 |
| Economics & Finance | Predict.fun | 40 | 3 of 40 | $44.09 |
| Tech & Science | Polymarket | 40 | 24 of 40 | $528 |
| Tech & Science | Predict.fun | 40 | 3 of 40 | $10.05 |
| Other | Polymarket | 40 | 17 of 40 | $615 |
| Other | Predict.fun | 40 | 2 of 40 | $44.46 |

## Settlement

Events that started in the last seven days: 11,328 pairs have settled on both venues and 10,546 settled the same way (93%); 112 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 3 | 3 | 0 |
| Sports | 4,570 | 4,490 | 13 |
| Crypto | 5,619 | 4,923 | 0 |
| Economics & Finance | 200 | 194 | 0 |
| Tech & Science | 934 | 934 | 88 |
| Other | 2 | 2 | 11 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 1,995 | 1,995 |
| Polymarket | 10,842 | 10,731 |
| Predict.fun | 10,042 | 9,933 |
| Hyperliquid | 1 | 0 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Leo Raquillet wins | Hersonissos 5: Leo Raquillet vs Yshai Oliel | kalshi + predictfun | 0.67 | 0.5 |
| Oleksii Krutykh wins | Hersonissos 5: Oleksii Krutykh vs Alexander Vasilev | kalshi + predictfun | 0.78 | 0.5 |
| Nicolas Jarry wins | Bogota 2: Nicolas Jarry vs Felipe Meligeni Alves | kalshi + predictfun | 0.54 | 0.5 |
| Rise Esports wins | Counter-Strike: Rise Esports vs TravaMonaco (BO3) - CCT Europe Contenders #12 Playoffs | kalshi + predictfun | 0.3 | 0.5 |
| Gold Up or Down - December 14, 10:15PM-10:30PM ET | Gold Up or Down - December 14, 10:15PM-10:30PM ET | polymarket + predictfun | 0.0 | 1.0 |
| Ethereum Up or Down - December 14, 3:50PM-3:55PM ET | Ethereum Up or Down - December 14, 3:50PM-3:55PM ET | polymarket + predictfun | 1.0 | 0.0 |
| Bitcoin Up or Down - December 14, 4:10PM-4:15PM ET | Bitcoin Up or Down - December 14, 4:10PM-4:15PM ET | polymarket + predictfun | 1.0 | 0.0 |
| BNB Up or Down - December 14, 4:10PM-4:15PM ET | BNB Up or Down - December 14, 4:10PM-4:15PM ET | polymarket + predictfun | 1.0 | 0.0 |
| Bitcoin Up or Down - December 14, 4:15PM-4:20PM ET | Bitcoin Up or Down - December 14, 4:15PM-4:20PM ET | polymarket + predictfun | 1.0 | 0.0 |
| Ethereum Up or Down - December 14, 4:15PM-4:30PM ET | Ethereum Up or Down - December 14, 4:15PM-4:30PM ET | polymarket + predictfun | 0.0 | 1.0 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (250) is Sports.
- 809 pairs carry a different category on each side (165 of them point to different divisions); for example "US national Bitcoin reserve before 2027?" is Politics on Polymarket and Crypto on Predict.fun; "Will the 10-year Treasury yield dip below 3.5% before 2027?" is Politics on Polymarket and Finance on Predict.fun; "Will Bloomberg IPO by December 31, 2026?" is Tech on Polymarket and Finance on Predict.fun.
- 84 Polymarket–Hyperliquid pairs are matched across different dates; for example "English Premier League Matchday 16: Chelsea v Aston Villa: Chelsea" and "Will Chelsea FC win on 2026-12-21?" (Polymarket 2026-12-21, Hyperliquid 2027-03-21).
- 83 Kalshi–Hyperliquid pairs are matched across different dates; for example "English Premier League Matchday 16: Chelsea v Aston Villa: Chelsea" and "Chelsea wins" (Kalshi 2026-12-21, Hyperliquid 2027-03-21).
- 2 Kalshi–Polymarket pairs are matched across different start times; for example "Stray Team wins" and "Dota 2: Stray Team vs gpk Team (BO3) - 1win Streamers League #4 Playoffs" (Kalshi 2026-12-21 13:00Z, Polymarket 2026-12-21 17:40Z).
- 646 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 2,231 of 3,571 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.
- No resolutions came back for Hyperliquid (1 markets whose events started 6 hours to 7 days before the report).

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
