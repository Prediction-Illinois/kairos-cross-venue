# Kairos cross-venue report, 2026-12-18

Generated 2026-12-18 17:28 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 880 | 486 | 0 of 247 | 1.1¢ (15 pairs) | 4 of 4 |
| Sports | 2,043 | 1,742 | 2 of 919 | 1.0¢ (504 pairs) | 4,145 of 4,179 |
| Crypto | 1,225 | 1,225 | 0 of 314 | 1.0¢ (32 pairs) | 4,945 of 5,616 |
| Economics & Finance | 378 | 332 | 0 of 225 | 1.0¢ (20 pairs) | 192 of 201 |
| Tech & Science | 684 | 682 | 1 of 232 | 2.0¢ (53 pairs) | 879 of 879 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 329 pairs fall outside the six divisions (Culture 329, Entertainment 140, Science and Technology 1).

## Pairs

Kairos listed 5,539 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 4,655 (84%), 69 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 486 of 488 |
| Elections & Politics | Kalshi–Polymarket | 0 of 203 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 189 |
| Sports | Polymarket–Predict.fun | 990 of 991 |
| Sports | Kalshi–Polymarket | 482 of 487 |
| Sports | Kalshi–Predict.fun | 216 of 305 |
| Sports | Kalshi–Hyperliquid | 0 of 88 |
| Sports | Polymarket–Hyperliquid | 0 of 86 |
| Sports | Predict.fun–Hyperliquid | 54 of 86 |
| Crypto | Polymarket–Predict.fun | 1,225 of 1,225 |
| Economics & Finance | Polymarket–Predict.fun | 332 of 332 |
| Economics & Finance | Kalshi–Polymarket | 0 of 23 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 23 |
| Tech & Science | Polymarket–Predict.fun | 682 of 682 |
| Tech & Science | Kalshi–Polymarket | 0 of 1 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 188 of 188 |
| Other | Kalshi–Polymarket | 0 of 74 |
| Other | Kalshi–Predict.fun | 0 of 67 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 581 |
| different dates | 178 |
| could not confirm both markets ask about the same team | 83 |
| could not line up the outcomes | 33 |
| Kalshi market is finalized | 2 |
| Polymarket market not found | 2 |
| Kalshi market is inactive | 2 |
| different start times | 1 |
| Kalshi market is determined | 1 |
| could not tell which outcome is the Kalshi YES outcome | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 247 | 188 | 12 | 0 |
| Sports | 482 | 5 | 2 | 437 | 98 | 6 | 0 |
| Crypto | 0 | 0 | 0 | 314 | 186 | 5 | 0 |
| Economics & Finance | 0 | 0 | 0 | 225 | 164 | 12 | 0 |
| Tech & Science | 0 | 0 | 0 | 232 | 185 | 9 | 1 |
| Other | 0 | 0 | 0 | 61 | 53 | 6 | 2 |

Not priced: no Predict.fun trades yet 2,603; no live quotes for Hyperliquid yet 54.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Other | Polymarket–Predict.fun | Will Inde Navarrette win Best Supporting Actress at the 99th Academy Awards? | Will Inde Navarrette win Best Actress at the 99th Academy Awards? | YES on A + NO on B | 100.0 | $1.6959 | Kairos fee quotes | 2027-07-01 |
| Tech & Science | Polymarket–Predict.fun | Will the highest temperature in Tokyo be 15°C on December 19? | Will the highest temperature in Tokyo be 15°C on December 19? | YES on A + NO on B | 100.0 | $0.4750 | Kairos fee quotes | 2026-12-19 |
| Other | Polymarket–Predict.fun | Will Wild Horse Nine win Best Picture at the 99th Academy Awards? | Will Wild Horse Nine win Best Picture at the 99th Academy Awards? | YES on A + NO on B | 250.0 | $0.1777 | Kairos fee quotes | 2027-03-14 |
| Sports | Kalshi–Polymarket | Yuichiro Inui wins | M15 Singapore: Yuichiro Inui vs Vignesh Gogineni | NO on A + YES on B | 4.0 | $0.0251 | order books | 2026-12-26 |
| Sports | Kalshi–Polymarket | Sarah Boussaffir wins | W15 Monastir: Sarah Boussaffir vs Matilde Paoletti | NO on A + YES on B | 8.0 | $0.0209 | order books | 2026-12-26 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 15 | 38 | 1.1¢ | 3.7¢ | 29% |
| Sports | 504 | 3,071 | 1.0¢ | 2.0¢ | 14% |
| Crypto | 32 | 40 | 1.0¢ | 4.0¢ | 30% |
| Economics & Finance | 20 | 41 | 1.0¢ | 5.6¢ | 44% |
| Tech & Science | 53 | 92 | 2.0¢ | 7.0¢ | 53% |
| Other | 14 | 57 | 2.0¢ | 7.7¢ | 49% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 15 | 1.1¢ | 3.7¢ |
| Sports | Kalshi–Polymarket | 205 | 1.0¢ | 2.0¢ |
| Sports | Kalshi–Predict.fun | 85 | 1.0¢ | 2.0¢ |
| Sports | Polymarket–Predict.fun | 173 | 1.0¢ | 1.9¢ |
| Sports | Predict.fun–Hyperliquid | 41 | 0.6¢ | 1.3¢ |
| Crypto | Polymarket–Predict.fun | 32 | 1.0¢ | 4.0¢ |
| Economics & Finance | Polymarket–Predict.fun | 20 | 1.0¢ | 5.6¢ |
| Tech & Science | Polymarket–Predict.fun | 53 | 2.0¢ | 7.0¢ |
| Other | Polymarket–Predict.fun | 14 | 2.0¢ | 7.7¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| La Paz 2: Bruno Fernandez vs Luciano Emanuel Ambrogi | Sports | Kalshi–Predict.fun | 11¢ | 3 |
| Will Spider-Man: Brand New Day have the best domestic opening weekend in 2026? | Other | Polymarket–Predict.fun | 6.3¢ | 6 |
| Counter-Strike: THE GRIT vs Invicta (BO3) - United21 Group D | Sports | Kalshi–Predict.fun | 6.0¢ | 4 |
| Will Anthropic have a #1 AI model by December 31, 2026? | Economics & Finance | Polymarket–Predict.fun | 5.0¢ | 3 |
| Will "Avengers: Doomsday" Opening Weekend Box Office be between 340m and 360m? | Other | Polymarket–Predict.fun | 4.6¢ | 6 |
| Base FDV above $1B one day after launch? | Crypto | Polymarket–Predict.fun | 4.0¢ | 3 |
| Will the highest temperature in Shanghai be 8°C on December 19? | Tech & Science | Polymarket–Predict.fun | 4.0¢ | 5 |
| Will the highest temperature in Tokyo be 12°C on December 19? | Tech & Science | Polymarket–Predict.fun | 3.1¢ | 3 |

## Sports around game time

Games that started 6 to 30 hours ago: 512 of 700 pairs traded on both venues in the same minute, 19,083 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 3.9¢; before the start the 90th percentile was 2.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 222 | 12,651 | 1.0¢ | 3.0¢ |
| Polymarket–Predict.fun | 290 | 6,432 | 1.0¢ | 4.0¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Dota 2: 7Hope eSports vs Spirit Academy - Game 2 Winner | Polymarket–Predict.fun | 13¢ | 30¢ | 26 |
| Mobile Legends Bang Bang: Leon Esports TH vs Aurevia Team (BO1) - World Championship Wildcard Group B | Kalshi–Polymarket | 5.0¢ | 36¢ | 12 |
| KHL: Avangard Omsk vs. SKA St. Petersburg | Kalshi–Polymarket | 5.0¢ | 17¢ | 16 |
| Dota 2: 7Hope eSports vs Zero Tenacity - Game 2 Winner | Polymarket–Predict.fun | 4.0¢ | 12¢ | 10 |
| Counter-Strike: Mongolia vs Argentina (BO1) - IESF World Championship Group B | Polymarket–Predict.fun | 3.8¢ | 22¢ | 20 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 29 of 40 | $175 |
| Elections & Politics | Predict.fun | 40 | 3 of 40 | $16.10 |
| Sports | Kalshi | 19 | 17 of 19 | $530 |
| Sports | Polymarket | 33 | 17 of 33 | $1,993 |
| Sports | Predict.fun | 26 | 9 of 26 | $92.96 |
| Sports | Hyperliquid | 2 | 2 of 2 | $35,016 |
| Crypto | Polymarket | 40 | 7 of 40 | $3,753 |
| Crypto | Predict.fun | 40 | 4 of 40 | $16.07 |
| Economics & Finance | Polymarket | 40 | 19 of 40 | $139 |
| Economics & Finance | Predict.fun | 40 | 6 of 40 | $82.83 |
| Tech & Science | Polymarket | 40 | 35 of 40 | $186 |
| Tech & Science | Predict.fun | 40 | 7 of 40 | $17.93 |
| Other | Polymarket | 40 | 21 of 40 | $365 |
| Other | Predict.fun | 40 | 5 of 40 | $553 |

## Settlement

Events that started in the last seven days: 10,880 pairs have settled on both venues and 10,166 settled the same way (93%); 24 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 4 | 4 | 0 |
| Sports | 4,179 | 4,145 | 24 |
| Crypto | 5,616 | 4,945 | 0 |
| Economics & Finance | 201 | 192 | 0 |
| Tech & Science | 879 | 879 | 0 |
| Other | 1 | 1 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 2,055 | 2,054 |
| Polymarket | 10,374 | 10,359 |
| Predict.fun | 9,379 | 9,359 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Alessio Vasquez wins | Temuco: Alessio Vasquez Gehrke vs Boris Arias | kalshi + predictfun | 0.77 | 0.5 |
| Leo Raquillet wins | Hersonissos 5: Leo Raquillet vs Yshai Oliel | kalshi + predictfun | 0.67 | 0.5 |
| Oleksii Krutykh wins | Hersonissos 5: Oleksii Krutykh vs Alexander Vasilev | kalshi + predictfun | 0.78 | 0.5 |
| Walczaki wins | Counter-Strike: Walczaki vs Fire Flux Esports (BO3) - European Pro League Group C | kalshi + predictfun | 0.3 | 0.5 |
| Gold Up or Down - December 11, 4:15PM-4:30PM ET | Gold Up or Down - December 11, 4:15PM-4:30PM ET | polymarket + predictfun | 1.0 | 0.0 |
| Bitcoin Up or Down - December 11, 12:25PM-12:30PM ET | Bitcoin Up or Down - December 11, 12:25PM-12:30PM ET | polymarket + predictfun | 0.0 | 1.0 |
| BNB Up or Down - December 11, 12:45PM-12:50PM ET | BNB Up or Down - December 11, 12:45PM-12:50PM ET | polymarket + predictfun | 1.0 | 0.0 |
| Bitcoin Up or Down - December 11, 1:20PM-1:25PM ET | Bitcoin Up or Down - December 11, 1:20PM-1:25PM ET | polymarket + predictfun | 0.0 | 1.0 |
| Ethereum Up or Down - December 11, 1:20PM-1:25PM ET | Ethereum Up or Down - December 11, 1:20PM-1:25PM ET | polymarket + predictfun | 0.0 | 1.0 |
| BNB Up or Down - December 11, 1:30PM-1:45PM ET | BNB Up or Down - December 11, 1:30PM-1:45PM ET | polymarket + predictfun | 0.0 | 1.0 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (260) is Sports.
- 866 pairs carry a different category on each side (165 of them point to different divisions); for example "Ledger IPO closing market cap above $1B?" is Crypto on Polymarket and Finance on Predict.fun; "US national Bitcoin reserve before 2027?" is Politics on Polymarket and Crypto on Predict.fun; "Will the 10-year Treasury yield dip below 3.5% before 2027?" is Politics on Polymarket and Finance on Predict.fun.
- 1 pairs have a category on one side only (side without one: Predict.fun 1).
- 88 Kalshi–Hyperliquid pairs are matched across different dates; for example "NBA Regular Season: Detroit Pistons v Cleveland Cavaliers" and "Cleveland wins" (Kalshi 2026-12-18, Hyperliquid 2027-03-18).
- 86 Polymarket–Hyperliquid pairs are matched across different dates; for example "NBA Regular Season: Detroit Pistons v Cleveland Cavaliers" and "Cavaliers vs. Pistons" (Polymarket 2026-12-18, Hyperliquid 2027-03-18).
- 4 Kalshi–Predict.fun pairs are matched across different dates; for example "Al Hilal wins" and "Will Al Hilal Saudi Club win on 2026-10-16?" (Kalshi 2026-12-21, Predict.fun 2026-10-16).
- 705 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 2,603 of 4,173 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
