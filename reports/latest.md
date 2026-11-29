# Kairos cross-venue report, 2026-11-29

Generated 2026-11-29 19:59 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | – | – | 47 of 47 |
| Sports | 0 | 0 | – | – | 3,982 of 4,014 |
| Crypto | 6 | 6 | – | – | 3,979 of 4,464 |
| Economics & Finance | 0 | 0 | – | – | 169 of 173 |
| Tech & Science | 0 | 0 | – | – | 647 of 649 |
| Climate & Weather | 0 | 0 | – | – | – |

## Pairs

Kairos listed 6 matched pairs across 1 venue combinations; oracle3-extras lined up the outcomes of 6 (100%), 0 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Crypto | Polymarket–Predict.fun | 6 of 6 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Crypto | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

Not priced: no Predict.fun trades yet 6.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

No pair traded on both venues in the same hour.

## Sports around game time

Games that started 6 to 30 hours ago: 547 of 1,055 pairs traded on both venues in the same minute, 13,912 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 3.0¢; before the start the 90th percentile was 1.2¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 296 | 8,401 | 1.0¢ | 3.0¢ |
| Kalshi–Predict.fun | 1 | 1 | 5.0¢ | 5.0¢ |
| Polymarket–Predict.fun | 250 | 5,510 | 1.0¢ | 3.0¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Kennesaw State vs. Western Kentucky | Polymarket–Predict.fun | 5.0¢ | 16¢ | 10 |
| Dota 2: V vs Zero Tenacity - Game 2 Winner | Polymarket–Predict.fun | 5.0¢ | 22¢ | 15 |
| Dota 2: V vs Zero Tenacity (BO3) - Esports Pro Circuit  Group A | Kalshi–Polymarket | 4.0¢ | 12¢ | 46 |
| W50 Selva Gardena: SARA NICOLE SITAR vs Sara Mikaca | Kalshi–Polymarket | 3.0¢ | 6.0¢ | 20 |
| Qatar vs. Japan | Polymarket–Predict.fun | 3.0¢ | 7.0¢ | 21 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Crypto | Polymarket | 6 | 0 of 6 | – |
| Crypto | Predict.fun | 6 | 0 of 6 | – |

## Settlement

Events that started in the last seven days: 9,403 pairs have settled on both venues and 8,880 settled the same way (94%); 3,012 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 47 | 47 | 0 |
| Sports | 4,014 | 3,982 | 1,284 |
| Crypto | 4,464 | 3,979 | 1,386 |
| Economics & Finance | 173 | 169 | 7 |
| Tech & Science | 649 | 647 | 330 |
| Other | 56 | 56 | 5 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 2,608 | 2,601 |
| Polymarket | 11,728 | 8,741 |
| Predict.fun | 10,470 | 10,358 |
| Hyperliquid | 24 | 0 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Tomas Martin Etcheverry wins | BNP Paribas Nordic Open: Tomas Etcheverry vs Thiago Agustin Tirante | kalshi + predictfun | 0.54 | 0.5 |
| AXE wins | Counter-Strike: AXE vs ZOTIX (BO3) - CCT Europe Contenders #11 Playoffs | kalshi + predictfun | 0.21 | 0.5 |
| Phantom Academy wins | Counter-Strike: Phantom Academy vs MOUZ NXT (BO3) - CCT Europe Closed Qualifier: Series #15 Group C | kalshi + predictfun | 0.48 | 0.5 |
| BNB Up or Down - November 22, 3:05PM-3:10PM ET | BNB Up or Down - November 22, 3:05PM-3:10PM ET | polymarket + predictfun | 1.0 | 0.0 |
| Bitcoin Up or Down - November 22, 3:10PM-3:15PM ET | Bitcoin Up or Down - November 22, 3:10PM-3:15PM ET | polymarket + predictfun | 1.0 | 0.0 |
| Ethereum Up or Down - November 22, 3:30PM-3:35PM ET | Ethereum Up or Down - November 22, 3:30PM-3:35PM ET | polymarket + predictfun | 1.0 | 0.0 |
| BNB Up or Down - November 22, 3:30PM-3:35PM ET | BNB Up or Down - November 22, 3:30PM-3:35PM ET | polymarket + predictfun | 1.0 | 0.0 |
| Bitcoin Up or Down - November 22, 3:40PM-3:45PM ET | Bitcoin Up or Down - November 22, 3:40PM-3:45PM ET | polymarket + predictfun | 1.0 | 0.0 |
| BNB Up or Down - November 22, 4:15PM-4:20PM ET | BNB Up or Down - November 22, 4:15PM-4:20PM ET | polymarket + predictfun | 1.0 | 0.5 |
| BNB Up or Down - November 22, 4:15PM-4:30PM ET | BNB Up or Down - November 22, 4:15PM-4:30PM ET | polymarket + predictfun | 1.0 | 0.0 |

## Notes for Kairos

- No matched pairs in Elections & Politics, Sports, Economics & Finance, Tech & Science, and Climate & Weather.
- Every Polymarket pair (6) is Crypto.
- Every Predict.fun pair (6) is Crypto.
- 6 of 6 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.
- No resolutions came back for Hyperliquid (24 markets whose events started 6 hours to 7 days before the report).

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
