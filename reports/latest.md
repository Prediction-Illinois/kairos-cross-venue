# Kairos cross-venue report, 2026-12-19

Generated 2026-12-19 16:36 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 880 | 487 | 0 of 248 | 1.0¢ (14 pairs) | 4 of 4 |
| Sports | 1,701 | 1,420 | 1 of 751 | 1.0¢ (485 pairs) | 4,351 of 4,391 |
| Crypto | 1,222 | 1,222 | 0 of 351 | 1.0¢ (32 pairs) | 4,957 of 5,622 |
| Economics & Finance | 366 | 320 | 0 of 223 | 0.8¢ (18 pairs) | 205 of 213 |
| Tech & Science | 682 | 680 | 0 of 228 | 2.2¢ (45 pairs) | 868 of 868 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 329 pairs fall outside the six divisions (Culture 329, Entertainment 140, Science and Technology 1).

## Pairs

Kairos listed 5,180 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 4,317 (83%), 72 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 487 of 488 |
| Elections & Politics | Kalshi–Polymarket | 0 of 203 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 189 |
| Sports | Polymarket–Predict.fun | 784 of 788 |
| Sports | Kalshi–Polymarket | 401 of 403 |
| Sports | Kalshi–Predict.fun | 179 of 255 |
| Sports | Kalshi–Hyperliquid | 0 of 85 |
| Sports | Polymarket–Hyperliquid | 0 of 85 |
| Sports | Predict.fun–Hyperliquid | 56 of 85 |
| Crypto | Polymarket–Predict.fun | 1,222 of 1,222 |
| Economics & Finance | Polymarket–Predict.fun | 320 of 320 |
| Economics & Finance | Kalshi–Polymarket | 0 of 23 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 23 |
| Tech & Science | Polymarket–Predict.fun | 680 of 680 |
| Tech & Science | Kalshi–Polymarket | 0 of 1 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 188 of 188 |
| Other | Kalshi–Polymarket | 0 of 74 |
| Other | Kalshi–Predict.fun | 0 of 67 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 581 |
| different dates | 174 |
| could not confirm both markets ask about the same team | 71 |
| could not line up the outcomes | 30 |
| Polymarket market is not accepting orders | 5 |
| Polymarket market not found | 1 |
| could not tell which outcome is the Kalshi YES outcome | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 248 | 186 | 13 | 0 |
| Sports | 401 | 6 | 1 | 350 | 81 | 3 | 0 |
| Crypto | 0 | 0 | 0 | 351 | 193 | 5 | 0 |
| Economics & Finance | 0 | 0 | 0 | 223 | 168 | 13 | 0 |
| Tech & Science | 0 | 0 | 0 | 228 | 184 | 9 | 0 |
| Other | 0 | 0 | 0 | 61 | 52 | 7 | 2 |

Not priced: no Predict.fun trades yet 2,399; no live quotes for Hyperliquid yet 56.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Other | Polymarket–Predict.fun | Will Inde Navarrette win Best Supporting Actress at the 99th Academy Awards? | Will Inde Navarrette win Best Actress at the 99th Academy Awards? | YES on A + NO on B | 100.0 | $1.6959 | Kairos fee quotes | 2027-07-01 |
| Other | Polymarket–Predict.fun | Will Wild Horse Nine win Best Picture at the 99th Academy Awards? | Will Wild Horse Nine win Best Picture at the 99th Academy Awards? | YES on A + NO on B | 250.0 | $0.1777 | Kairos fee quotes | 2027-03-14 |
| Sports | Kalshi–Polymarket | Mukkesh Sabaresh Vijay Shankar wins | M15 Bali: Mukkesh Sabaresh Vijay Shankar vs Gunawan Trismuwantara | NO on A + YES on B | 0.02 | $0.0001 | order books | 2026-12-27 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 14 | 33 | 1.0¢ | 2.9¢ | 15% |
| Sports | 485 | 3,088 | 1.0¢ | 2.0¢ | 13% |
| Crypto | 32 | 94 | 1.0¢ | 6.0¢ | 44% |
| Economics & Finance | 18 | 53 | 0.8¢ | 3.0¢ | 30% |
| Tech & Science | 45 | 73 | 2.2¢ | 8.0¢ | 68% |
| Other | 11 | 32 | 1.2¢ | 5.3¢ | 31% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 14 | 1.0¢ | 2.9¢ |
| Sports | Kalshi–Polymarket | 206 | 1.0¢ | 2.0¢ |
| Sports | Kalshi–Predict.fun | 81 | 1.0¢ | 3.0¢ |
| Sports | Polymarket–Predict.fun | 158 | 0.0¢ | 1.0¢ |
| Sports | Predict.fun–Hyperliquid | 40 | 0.6¢ | 1.4¢ |
| Crypto | Polymarket–Predict.fun | 32 | 1.0¢ | 6.0¢ |
| Economics & Finance | Polymarket–Predict.fun | 18 | 0.8¢ | 3.0¢ |
| Tech & Science | Polymarket–Predict.fun | 45 | 2.2¢ | 8.0¢ |
| Other | Polymarket–Predict.fun | 11 | 1.2¢ | 5.3¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Dota 2: Zero Tenacity vs Team Synapse (BO3) - CIS Battle Group Stage | Sports | Polymarket–Predict.fun | 9.0¢ | 5 |
| Game Handicap: Z10 (-1.5) vs Team Synapse (+1.5) | Sports | Polymarket–Predict.fun | 7.0¢ | 3 |
| Dota 2: Zero Tenacity vs Team Synapse (BO3) - CIS Battle Group Stage | Sports | Kalshi–Predict.fun | 6.0¢ | 4 |
| Will Revolut launch a USD stablecoin in 2026? | Crypto | Polymarket–Predict.fun | 4.4¢ | 3 |
| Will the highest temperature in New York City be between 40°F and 41°F on December 19? | Tech & Science | Polymarket–Predict.fun | 4.0¢ | 3 |
| Will the highest temperature in Shenzhen be 14°C on December 20? | Tech & Science | Polymarket–Predict.fun | 4.0¢ | 4 |
| BNB Up or Down on December 19? | Crypto | Polymarket–Predict.fun | 3.0¢ | 7 |
| Will "Avengers: Doomsday" Opening Weekend Box Office be between 340m and 360m? | Other | Polymarket–Predict.fun | 2.6¢ | 3 |

## Sports around game time

Games that started 6 to 30 hours ago: 480 of 769 pairs traded on both venues in the same minute, 20,630 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 3.0¢; before the start the 90th percentile was 2.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 187 | 12,995 | 1.0¢ | 3.0¢ |
| Polymarket–Predict.fun | 293 | 7,635 | 1.0¢ | 4.0¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Dota 2: Level UP vs Legends Gaming (BO3) - CIS Battle Group Stage | Polymarket–Predict.fun | 18¢ | 30¢ | 30 |
| Counter-Strike: LAG Gaming vs kairo (BO3) - ESEA North American Finals Playoffs | Polymarket–Predict.fun | 7.9¢ | 39¢ | 14 |
| Valorant: Fnatic vs 100 Thieves - Map 2 Winner | Polymarket–Predict.fun | 7.5¢ | 23¢ | 14 |
| Valorant: YFP Gaming vs Leones - Map 1 Winner | Polymarket–Predict.fun | 4.7¢ | 15¢ | 10 |
| Games Total: O/U 2.5 | Polymarket–Predict.fun | 5.0¢ | 21¢ | 11 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 25 of 40 | $204 |
| Elections & Politics | Predict.fun | 40 | 4 of 40 | $87.86 |
| Sports | Kalshi | 15 | 12 of 15 | $94.47 |
| Sports | Polymarket | 36 | 23 of 36 | $1,058 |
| Sports | Predict.fun | 28 | 11 of 28 | $13.30 |
| Sports | Hyperliquid | 1 | 1 of 1 | $3,274 |
| Crypto | Polymarket | 40 | 5 of 40 | $447 |
| Crypto | Predict.fun | 40 | 6 of 40 | $10.03 |
| Economics & Finance | Polymarket | 40 | 24 of 40 | $183 |
| Economics & Finance | Predict.fun | 40 | 2 of 40 | $150 |
| Tech & Science | Polymarket | 40 | 35 of 40 | $210 |
| Tech & Science | Predict.fun | 40 | 3 of 40 | $110 |
| Other | Polymarket | 40 | 23 of 40 | $154 |
| Other | Predict.fun | 40 | 4 of 40 | $15.03 |

## Settlement

Events that started in the last seven days: 11,099 pairs have settled on both venues and 10,386 settled the same way (94%); 50 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 4 | 4 | 0 |
| Sports | 4,391 | 4,351 | 39 |
| Crypto | 5,622 | 4,957 | 0 |
| Economics & Finance | 213 | 205 | 0 |
| Tech & Science | 868 | 868 | 11 |
| Other | 1 | 1 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 2,132 | 2,131 |
| Polymarket | 10,546 | 10,521 |
| Predict.fun | 9,620 | 9,573 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Alessio Vasquez wins | Temuco: Alessio Vasquez Gehrke vs Boris Arias | kalshi + predictfun | 0.77 | 0.5 |
| Leo Raquillet wins | Hersonissos 5: Leo Raquillet vs Yshai Oliel | kalshi + predictfun | 0.67 | 0.5 |
| Oleksii Krutykh wins | Hersonissos 5: Oleksii Krutykh vs Alexander Vasilev | kalshi + predictfun | 0.78 | 0.5 |
| Nicolas Jarry wins | Bogota 2: Nicolas Jarry vs Felipe Meligeni Alves | kalshi + predictfun | 0.54 | 0.5 |
| Walczaki wins | Counter-Strike: Walczaki vs Fire Flux Esports (BO3) - European Pro League Group C | kalshi + predictfun | 0.3 | 0.5 |
| Ethereum Up or Down - December 12, 11:35AM-11:40AM ET | Ethereum Up or Down - December 12, 11:35AM-11:40AM ET | polymarket + predictfun | 1.0 | 0.0 |
| BNB Up or Down - December 12, 11:35AM-11:40AM ET | BNB Up or Down - December 12, 11:35AM-11:40AM ET | polymarket + predictfun | 1.0 | 0.5 |
| BNB Up or Down - December 12, 12:20PM-12:25PM ET | BNB Up or Down - December 12, 12:20PM-12:25PM ET | polymarket + predictfun | 1.0 | 0.0 |
| Bitcoin Up or Down - December 12, 12:25PM-12:30PM ET | Bitcoin Up or Down - December 12, 12:25PM-12:30PM ET | polymarket + predictfun | 0.0 | 1.0 |
| Ethereum Up or Down - December 12, 12:25PM-12:30PM ET | Ethereum Up or Down - December 12, 12:25PM-12:30PM ET | polymarket + predictfun | 0.0 | 1.0 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (255) is Sports.
- 831 pairs carry a different category on each side (165 of them point to different divisions); for example "Will the 10-year Treasury yield dip below 3.5% before 2027?" is Politics on Polymarket and Finance on Predict.fun; "Ledger IPO closing market cap above $1B?" is Crypto on Polymarket and Finance on Predict.fun; "US national Bitcoin reserve before 2027?" is Politics on Polymarket and Crypto on Predict.fun.
- 85 Kalshi–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: Buffalo Bills v Chicago Bears" and "Chicago wins" (Kalshi 2026-12-19, Hyperliquid 2027-03-19).
- 85 Polymarket–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: Buffalo Bills v Chicago Bears" and "Bears vs. Bills" (Polymarket 2026-12-19, Hyperliquid 2027-03-19).
- 4 Kalshi–Predict.fun pairs are matched across different dates; for example "Fire Flux Esports wins" and "Valorant: Fire Flux Esports vs Snake Team (BO3) - Spike Series Convergence EMEA - Türkiye Playoffs" (Kalshi 2026-12-19, Predict.fun 2026-12-16).
- 689 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 2,399 of 3,916 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
