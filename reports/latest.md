# Kairos cross-venue report, 2026-12-16

Generated 2026-12-16 05:38 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 882 | 489 | 0 of 244 | 0.9¢ (16 pairs) | 9 of 9 |
| Sports | 2,366 | 2,080 | 2 of 1,074 | 1.0¢ (465 pairs) | 3,961 of 3,972 |
| Crypto | 1,231 | 1,231 | 0 of 299 | 1.0¢ (35 pairs) | 4,946 of 5,619 |
| Economics & Finance | 416 | 370 | 0 of 217 | 1.5¢ (28 pairs) | 208 of 220 |
| Tech & Science | 755 | 753 | 0 of 230 | 3.0¢ (76 pairs) | 958 of 958 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 329 pairs fall outside the six divisions (Culture 329, Entertainment 140, Science and Technology 1).

## Pairs

Kairos listed 5,979 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 5,111 (85%), 102 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 489 of 490 |
| Elections & Politics | Kalshi–Polymarket | 0 of 203 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 189 |
| Sports | Polymarket–Predict.fun | 1,153 of 1,156 |
| Sports | Kalshi–Polymarket | 617 of 619 |
| Sports | Kalshi–Predict.fun | 258 of 365 |
| Sports | Kalshi–Hyperliquid | 0 of 76 |
| Sports | Polymarket–Hyperliquid | 0 of 75 |
| Sports | Predict.fun–Hyperliquid | 52 of 75 |
| Crypto | Polymarket–Predict.fun | 1,231 of 1,231 |
| Economics & Finance | Polymarket–Predict.fun | 370 of 370 |
| Economics & Finance | Kalshi–Polymarket | 0 of 23 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 23 |
| Tech & Science | Polymarket–Predict.fun | 753 of 753 |
| Tech & Science | Kalshi–Polymarket | 0 of 1 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 188 of 188 |
| Other | Kalshi–Polymarket | 0 of 74 |
| Other | Kalshi–Predict.fun | 0 of 67 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 581 |
| different dates | 157 |
| could not confirm both markets ask about the same team | 101 |
| could not line up the outcomes | 24 |
| Polymarket market not found | 3 |
| different start times | 2 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 244 | 192 | 13 | 0 |
| Sports | 617 | 8 | 2 | 457 | 97 | 7 | 0 |
| Crypto | 0 | 0 | 0 | 299 | 182 | 4 | 0 |
| Economics & Finance | 0 | 0 | 0 | 217 | 159 | 13 | 0 |
| Tech & Science | 0 | 0 | 0 | 230 | 180 | 6 | 0 |
| Other | 0 | 0 | 0 | 61 | 52 | 7 | 0 |

Not priced: no Predict.fun trades yet 2,934; no live quotes for Hyperliquid yet 52.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Sports | Kalshi–Polymarket | Greece wins | Dota 2: Greece vs New Zealand (BO1) - IESF World Championship Group B | NO on A + YES on B | 10.0 | $0.0075 | order books | 2026-12-16 |
| Sports | Kalshi–Polymarket | Lluc Mir Anglada wins | M15 Antalya: Lluc Mir Anglada vs Francesco Giuseppe Colasanto | YES on A + NO on B | 20.0 | $0.0044 | order books | 2026-12-22 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 16 | 35 | 0.9¢ | 3.1¢ | 23% |
| Sports | 465 | 2,097 | 1.0¢ | 2.1¢ | 24% |
| Crypto | 35 | 77 | 1.0¢ | 8.2¢ | 39% |
| Economics & Finance | 28 | 52 | 1.5¢ | 5.0¢ | 40% |
| Tech & Science | 76 | 147 | 3.0¢ | 18¢ | 70% |
| Other | 21 | 56 | 2.0¢ | 7.0¢ | 54% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 16 | 0.9¢ | 3.1¢ |
| Sports | Kalshi–Polymarket | 243 | 1.0¢ | 3.0¢ |
| Sports | Kalshi–Predict.fun | 59 | 1.0¢ | 2.0¢ |
| Sports | Polymarket–Predict.fun | 131 | 1.0¢ | 2.0¢ |
| Sports | Predict.fun–Hyperliquid | 32 | 0.7¢ | 1.7¢ |
| Crypto | Polymarket–Predict.fun | 35 | 1.0¢ | 8.2¢ |
| Economics & Finance | Polymarket–Predict.fun | 28 | 1.5¢ | 5.0¢ |
| Tech & Science | Polymarket–Predict.fun | 76 | 3.0¢ | 18¢ |
| Other | Polymarket–Predict.fun | 21 | 2.0¢ | 7.0¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Counter-Strike: FlyQuest vs Oasis Gaming (BO1) - eXTREMESLAND Stage 1 Group A | Sports | Polymarket–Predict.fun | 30¢ | 3 |
| Will the highest temperature in Hong Kong be 20°C on December 16? | Tech & Science | Polymarket–Predict.fun | 13¢ | 4 |
| Will the average Ornn H100 rental price in December 2026 be above $2.90? | Tech & Science | Polymarket–Predict.fun | 9.4¢ | 3 |
| Counter-Strike: 100RA vs Diamond Dogs (BO1) - eXTREMESLAND Stage 1 Group A | Sports | Polymarket–Predict.fun | 9.0¢ | 3 |
| Will Variational launch a token by December 31, 2026? | Crypto | Polymarket–Predict.fun | 8.2¢ | 4 |
| Dota 2: New Zealand vs South Africa (BO1) - IESF World Championship Group B | Sports | Kalshi–Polymarket | 8.0¢ | 3 |
| Will the highest temperature in Shenzhen be 19°C on December 16? | Tech & Science | Polymarket–Predict.fun | 7.3¢ | 3 |
| BNB Up or Down on December 16? | Crypto | Polymarket–Predict.fun | 7.0¢ | 4 |

## Sports around game time

Games that started 6 to 30 hours ago: 342 of 560 pairs traded on both venues in the same minute, 14,392 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 3.0¢; before the start the 90th percentile was 2.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 192 | 9,481 | 1.0¢ | 3.0¢ |
| Polymarket–Predict.fun | 150 | 4,911 | 1.0¢ | 4.0¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Dota 2: 7Hope eSports vs Legends Gaming - Game 2 Winner | Polymarket–Predict.fun | 3.3¢ | 19¢ | 38 |
| Dota 2: 7Hope eSports vs Legends Gaming - Game 1 Winner | Polymarket–Predict.fun | 3.3¢ | 10¢ | 11 |
| Map Handicap: XMETA (-1.5) vs VELQOR (+1.5) | Polymarket–Predict.fun | 3.0¢ | 11¢ | 12 |
| Counter-Strike: Australia vs Argentina (BO1) - IESF World Championship Group B | Kalshi–Polymarket | 3.0¢ | 31¢ | 36 |
| Counter-Strike: Romania vs Mongolia (BO1) - IESF World Championship Group B | Kalshi–Polymarket | 3.0¢ | 14¢ | 18 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 26 of 40 | $345 |
| Elections & Politics | Predict.fun | 40 | 4 of 40 | $1,764 |
| Sports | Kalshi | 10 | 8 of 10 | $14.20 |
| Sports | Polymarket | 31 | 16 of 31 | $44.55 |
| Sports | Predict.fun | 37 | 12 of 37 | $167 |
| Sports | Hyperliquid | 2 | 2 of 2 | $9,603 |
| Crypto | Polymarket | 40 | 4 of 40 | $48.10 |
| Crypto | Predict.fun | 40 | 2 of 40 | $114 |
| Economics & Finance | Polymarket | 40 | 18 of 40 | $165 |
| Economics & Finance | Predict.fun | 40 | 6 of 40 | $75.80 |
| Tech & Science | Polymarket | 40 | 32 of 40 | $356 |
| Tech & Science | Predict.fun | 40 | 4 of 40 | $1,058 |
| Other | Polymarket | 40 | 18 of 40 | $30.00 |
| Other | Predict.fun | 40 | 4 of 40 | $85.14 |

## Settlement

Events that started in the last seven days: 10,783 pairs have settled on both venues and 10,087 settled the same way (94%); 64 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 9 | 9 | 0 |
| Sports | 3,972 | 3,961 | 5 |
| Crypto | 5,619 | 4,946 | 0 |
| Economics & Finance | 220 | 208 | 0 |
| Tech & Science | 958 | 958 | 59 |
| Other | 5 | 5 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 2,064 | 2,062 |
| Polymarket | 10,330 | 10,270 |
| Predict.fun | 9,300 | 9,239 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Alessio Vasquez wins | Temuco: Alessio Vasquez Gehrke vs Boris Arias | kalshi + predictfun | 0.77 | 0.5 |
| Inner Circle wins | Dota 2: Inner Circle vs Red John (BO3) - EPL Masters Play-In Group B | kalshi + predictfun | 0.73 | 1.0 |
| Teletubisie wins | Counter-Strike: Teletubisie vs Esport Academy Copenhagen (BO3) - United21 Playoffs | kalshi + predictfun | 0.66 | 0.5 |
| Bitcoin Up or Down - December 9, 1:35AM-1:40AM ET | Bitcoin Up or Down - December 9, 1:35AM-1:40AM ET | polymarket + predictfun | 0.0 | 1.0 |
| Ethereum Up or Down - December 9, 1:45AM-1:50AM ET | Ethereum Up or Down - December 9, 1:45AM-1:50AM ET | polymarket + predictfun | 0.0 | 1.0 |
| BNB Up or Down - December 9, 1:45AM-1:50AM ET | BNB Up or Down - December 9, 1:45AM-1:50AM ET | polymarket + predictfun | 0.0 | 1.0 |
| BNB Up or Down - December 9, 2:15AM-2:20AM ET | BNB Up or Down - December 9, 2:15AM-2:20AM ET | polymarket + predictfun | 1.0 | 0.0 |
| BNB Up or Down - December 9, 2:30AM-2:45AM ET | BNB Up or Down - December 9, 2:30AM-2:45AM ET | polymarket + predictfun | 0.0 | 1.0 |
| Ethereum Up or Down - December 9, 3:20AM-3:25AM ET | Ethereum Up or Down - December 9, 3:20AM-3:25AM ET | polymarket + predictfun | 0.0 | 1.0 |
| Ethereum Up or Down - December 9, 3:25AM-3:30AM ET | Ethereum Up or Down - December 9, 3:25AM-3:30AM ET | polymarket + predictfun | 1.0 | 0.0 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (226) is Sports.
- 940 pairs carry a different category on each side (165 of them point to different divisions); for example "Will the 10-year Treasury yield dip below 3.5% before 2027?" is Politics on Polymarket and Finance on Predict.fun; "Ledger IPO closing market cap above $1B?" is Crypto on Polymarket and Finance on Predict.fun; "US national Bitcoin reserve before 2027?" is Politics on Polymarket and Crypto on Predict.fun.
- 76 Kalshi–Hyperliquid pairs are matched across different dates; for example "NBA Regular Season: Portland Trail Blazers v Denver Nuggets" and "Denver wins" (Kalshi 2026-12-15, Hyperliquid 2027-03-16).
- 75 Polymarket–Hyperliquid pairs are matched across different dates; for example "NBA Regular Season: Portland Trail Blazers v Denver Nuggets" and "Nuggets vs. Trail Blazers" (Polymarket 2026-12-15, Hyperliquid 2027-03-16).
- 6 Kalshi–Predict.fun pairs are matched across different dates; for example "Sara Sorribes Tormo wins" and "Limoges: Sara Sorribes Tormo vs Elsa Jacquemot" (Kalshi 2026-12-16, Predict.fun 2026-12-14).
- 709 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 2,934 of 4,494 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
