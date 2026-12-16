# Kairos cross-venue report, 2026-12-16

Generated 2026-12-16 20:51 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 882 | 488 | 0 of 244 | 1.4¢ (22 pairs) | 9 of 9 |
| Sports | 2,258 | 1,953 | 2 of 1,021 | 1.0¢ (418 pairs) | 3,909 of 3,920 |
| Crypto | 1,231 | 1,231 | 0 of 338 | 2.0¢ (43 pairs) | 4,956 of 5,616 |
| Economics & Finance | 414 | 368 | 0 of 217 | 1.8¢ (33 pairs) | 208 of 222 |
| Tech & Science | 681 | 679 | 0 of 218 | 2.0¢ (74 pairs) | 946 of 946 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 329 pairs fall outside the six divisions (Culture 329, Entertainment 140, Science and Technology 1).

## Pairs

Kairos listed 5,795 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 4,907 (85%), 93 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 488 of 490 |
| Elections & Politics | Kalshi–Polymarket | 0 of 203 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 189 |
| Sports | Polymarket–Predict.fun | 1,112 of 1,118 |
| Sports | Kalshi–Polymarket | 554 of 560 |
| Sports | Kalshi–Predict.fun | 234 of 340 |
| Sports | Kalshi–Hyperliquid | 0 of 82 |
| Sports | Polymarket–Hyperliquid | 0 of 79 |
| Sports | Predict.fun–Hyperliquid | 53 of 79 |
| Crypto | Polymarket–Predict.fun | 1,231 of 1,231 |
| Economics & Finance | Polymarket–Predict.fun | 368 of 368 |
| Economics & Finance | Kalshi–Polymarket | 0 of 23 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 23 |
| Tech & Science | Polymarket–Predict.fun | 679 of 679 |
| Tech & Science | Kalshi–Polymarket | 0 of 1 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 188 of 188 |
| Other | Kalshi–Polymarket | 0 of 74 |
| Other | Kalshi–Predict.fun | 0 of 67 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 581 |
| different dates | 165 |
| could not confirm both markets ask about the same team | 98 |
| could not line up the outcomes | 27 |
| Kalshi market is determined | 7 |
| Polymarket market not found | 7 |
| different start times | 2 |
| could not tell which outcome is the Kalshi YES outcome | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 244 | 186 | 12 | 0 |
| Sports | 554 | 3 | 2 | 467 | 116 | 10 | 0 |
| Crypto | 0 | 0 | 0 | 338 | 185 | 4 | 0 |
| Economics & Finance | 0 | 0 | 0 | 217 | 154 | 13 | 0 |
| Tech & Science | 0 | 0 | 0 | 218 | 182 | 5 | 0 |
| Other | 0 | 0 | 0 | 61 | 55 | 6 | 1 |

Not priced: no Predict.fun trades yet 2,755; no live quotes for Hyperliquid yet 53.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Other | Polymarket–Predict.fun | Will Inde Navarrette win Best Supporting Actress at the 99th Academy Awards? | Will Inde Navarrette win Best Actress at the 99th Academy Awards? | YES on A + NO on B | 100.0 | $2.6738 | Kairos fee quotes | 2027-07-01 |
| Sports | Kalshi–Polymarket | Maximilian Marterer wins | M15 Singapore: Maximilian Marterer vs Yeongseok Jeong | YES on A + NO on B | 47.98578 | $0.1764 | order books | 2026-12-24 |
| Sports | Kalshi–Polymarket | BRB SHOOTERS wins | Counter-Strike: BRB SHOOTERS vs Lilmix (BO3) - Svenska Cupen Group B | YES on A + NO on B | 35.033636 | $0.0085 | order books | 2026-12-17 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 22 | 48 | 1.4¢ | 4.1¢ | 38% |
| Sports | 418 | 2,244 | 1.0¢ | 2.0¢ | 17% |
| Crypto | 43 | 69 | 2.0¢ | 9.5¢ | 55% |
| Economics & Finance | 33 | 72 | 1.8¢ | 9.0¢ | 50% |
| Tech & Science | 74 | 154 | 2.0¢ | 9.0¢ | 61% |
| Other | 24 | 57 | 3.2¢ | 8.1¢ | 65% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 22 | 1.4¢ | 4.1¢ |
| Sports | Kalshi–Polymarket | 195 | 1.0¢ | 2.9¢ |
| Sports | Kalshi–Predict.fun | 57 | 1.0¢ | 2.0¢ |
| Sports | Polymarket–Predict.fun | 132 | 1.0¢ | 2.0¢ |
| Sports | Predict.fun–Hyperliquid | 34 | 0.6¢ | 1.3¢ |
| Crypto | Polymarket–Predict.fun | 43 | 2.0¢ | 9.5¢ |
| Economics & Finance | Polymarket–Predict.fun | 33 | 1.8¢ | 9.0¢ |
| Tech & Science | Polymarket–Predict.fun | 74 | 2.0¢ | 9.0¢ |
| Other | Polymarket–Predict.fun | 24 | 3.2¢ | 8.1¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Limoges: Greet Minnen vs Maria Timofeeva | Sports | Kalshi–Predict.fun | 9.0¢ | 3 |
| Dota 2: casinOK vs Team Lynx - Game 1 Winner | Sports | Polymarket–Predict.fun | 7.0¢ | 4 |
| Will "Avengers: Doomsday" Opening Weekend Box Office be at least 400m? | Other | Polymarket–Predict.fun | 6.0¢ | 8 |
| Unit FDV above $200M one day after launch? | Crypto | Polymarket–Predict.fun | 6.0¢ | 3 |
| Will "Avengers: Doomsday" Opening Weekend Box Office be between 360m and 400m? | Other | Polymarket–Predict.fun | 5.6¢ | 5 |
| Will David Sacks leave the Trump administration before 2027? | Elections & Politics | Polymarket–Predict.fun | 5.5¢ | 3 |
| Will OpenAI have the best AI model at the end of December 2026? | Tech & Science | Polymarket–Predict.fun | 5.2¢ | 6 |
| Counter-Strike: EYEBALLERS vs Johnny Speeds (BO3) - Svenska Cupen Group B | Sports | Kalshi–Predict.fun | 5.0¢ | 4 |

## Sports around game time

Games that started 6 to 30 hours ago: 466 of 663 pairs traded on both venues in the same minute, 14,941 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 4.0¢; before the start the 90th percentile was 2.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 258 | 9,966 | 1.0¢ | 4.0¢ |
| Polymarket–Predict.fun | 208 | 4,975 | 1.0¢ | 5.0¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Counter-Strike: Oasis Gaming vs Diamond Dogs - Map 1 Winner | Polymarket–Predict.fun | 8.0¢ | 44¢ | 10 |
| Counter-Strike: Fortress vs OldMix - Map 2 Winner | Polymarket–Predict.fun | 6.0¢ | 18¢ | 13 |
| Counter-Strike: Fortress vs OldMix - Map 1 Winner | Polymarket–Predict.fun | 4.4¢ | 17¢ | 10 |
| Dota 2: Greece vs Iran (BO1) - IESF World Championship Group B | Polymarket–Predict.fun | 4.4¢ | 27¢ | 48 |
| Dota 2: Argentina vs South Africa (BO1) - IESF World Championship Group B | Polymarket–Predict.fun | 4.2¢ | 14¢ | 14 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 25 of 40 | $400 |
| Elections & Politics | Predict.fun | 40 | 5 of 40 | $1,772 |
| Sports | Kalshi | 10 | 7 of 10 | $182 |
| Sports | Polymarket | 32 | 13 of 32 | $333 |
| Sports | Predict.fun | 36 | 11 of 36 | $147 |
| Sports | Hyperliquid | 2 | 2 of 2 | $29,164 |
| Crypto | Polymarket | 40 | 4 of 40 | $4,553 |
| Crypto | Predict.fun | 40 | 3 of 40 | $106 |
| Economics & Finance | Polymarket | 40 | 24 of 40 | $207 |
| Economics & Finance | Predict.fun | 40 | 4 of 40 | $1,068 |
| Tech & Science | Polymarket | 40 | 34 of 40 | $605 |
| Tech & Science | Predict.fun | 40 | 6 of 40 | $1,050 |
| Other | Polymarket | 40 | 29 of 40 | $22.00 |
| Other | Predict.fun | 40 | 4 of 40 | $76.54 |

## Settlement

Events that started in the last seven days: 10,719 pairs have settled on both venues and 10,034 settled the same way (94%); 116 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 9 | 9 | 0 |
| Sports | 3,920 | 3,909 | 24 |
| Crypto | 5,616 | 4,956 | 0 |
| Economics & Finance | 222 | 208 | 0 |
| Tech & Science | 946 | 946 | 92 |
| Other | 6 | 6 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 2,001 | 1,996 |
| Polymarket | 10,321 | 10,215 |
| Predict.fun | 9,348 | 9,241 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Alessio Vasquez wins | Temuco: Alessio Vasquez Gehrke vs Boris Arias | kalshi + predictfun | 0.77 | 0.5 |
| Leo Raquillet wins | Hersonissos 5: Leo Raquillet vs Yshai Oliel | kalshi + predictfun | 0.67 | 0.5 |
| Inner Circle wins | Dota 2: Inner Circle vs Red John (BO3) - EPL Masters Play-In Group B | kalshi + predictfun | 0.73 | 1.0 |
| Teletubisie wins | Counter-Strike: Teletubisie vs Esport Academy Copenhagen (BO3) - United21 Playoffs | kalshi + predictfun | 0.66 | 0.5 |
| Bitcoin Up or Down - December 9, 4:05PM-4:10PM ET | Bitcoin Up or Down - December 9, 4:05PM-4:10PM ET | polymarket + predictfun | 0.0 | 1.0 |
| BNB Up or Down - December 9, 4:05PM-4:10PM ET | BNB Up or Down - December 9, 4:05PM-4:10PM ET | polymarket + predictfun | 0.0 | 1.0 |
| Bitcoin Up or Down - December 9, 4:10PM-4:15PM ET | Bitcoin Up or Down - December 9, 4:10PM-4:15PM ET | polymarket + predictfun | 1.0 | 0.0 |
| BNB Up or Down - December 9, 4:30PM-4:35PM ET | BNB Up or Down - December 9, 4:30PM-4:35PM ET | polymarket + predictfun | 1.0 | 0.0 |
| Ethereum Up or Down - December 9, 4:30PM-4:35PM ET | Ethereum Up or Down - December 9, 4:30PM-4:35PM ET | polymarket + predictfun | 1.0 | 0.0 |
| Bitcoin Up or Down - December 9, 5:10PM-5:15PM ET | Bitcoin Up or Down - December 9, 5:10PM-5:15PM ET | polymarket + predictfun | 0.0 | 1.0 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (240) is Sports.
- 927 pairs carry a different category on each side (165 of them point to different divisions); for example "Ledger IPO closing market cap above $1B?" is Crypto on Polymarket and Finance on Predict.fun; "US national Bitcoin reserve before 2027?" is Politics on Polymarket and Crypto on Predict.fun; "Will the 10-year Treasury yield dip below 3.5% before 2027?" is Politics on Polymarket and Finance on Predict.fun.
- 82 Kalshi–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: Green Bay Packers v Miami Dolphins" and "Miami wins" (Kalshi 2026-12-20, Hyperliquid 2027-03-20).
- 79 Polymarket–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: Green Bay Packers v Miami Dolphins" and "Dolphins vs. Packers" (Polymarket 2026-12-20, Hyperliquid 2027-03-20).
- 4 Kalshi–Predict.fun pairs are matched across different dates; for example "Al Hilal wins" and "Will Al Hilal Saudi Club win on 2026-10-16?" (Kalshi 2026-12-21, Predict.fun 2026-10-16).
- 721 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 2,755 of 4,353 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
