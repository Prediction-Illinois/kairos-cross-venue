# Kairos cross-venue report, 2026-12-01

Generated 2026-12-01 01:13 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 860 | 510 | 0 of 216 | 1.9¢ (17 pairs) | 47 of 47 |
| Sports | 2,621 | 2,284 | 1 of 1,120 | 1.0¢ (264 pairs) | 3,152 of 3,183 |
| Crypto | 1,235 | 1,235 | 0 of 335 | 1.1¢ (41 pairs) | 3,027 of 3,414 |
| Economics & Finance | 429 | 391 | 0 of 200 | 0.5¢ (28 pairs) | 132 of 135 |
| Tech & Science | 689 | 682 | 0 of 171 | 2.0¢ (43 pairs) | 497 of 499 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 426 pairs fall outside the six divisions (Culture 426, Entertainment 181, Science and Technology 1).

## Pairs

Kairos listed 6,260 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 5,346 (85%), 106 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 510 of 511 |
| Elections & Politics | Kalshi–Polymarket | 0 of 175 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 174 |
| Sports | Polymarket–Predict.fun | 1,157 of 1,160 |
| Sports | Kalshi–Polymarket | 795 of 801 |
| Sports | Kalshi–Predict.fun | 282 of 410 |
| Sports | Polymarket–Hyperliquid | 0 of 84 |
| Sports | Kalshi–Hyperliquid | 0 of 83 |
| Sports | Predict.fun–Hyperliquid | 50 of 83 |
| Crypto | Polymarket–Predict.fun | 1,235 of 1,235 |
| Economics & Finance | Polymarket–Predict.fun | 391 of 391 |
| Economics & Finance | Kalshi–Polymarket | 0 of 19 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 19 |
| Tech & Science | Polymarket–Predict.fun | 682 of 682 |
| Tech & Science | Kalshi–Polymarket | 0 of 6 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 244 of 244 |
| Other | Kalshi–Polymarket | 0 of 92 |
| Other | Kalshi–Predict.fun | 0 of 90 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 576 |
| different dates | 169 |
| could not confirm both markets ask about the same team | 126 |
| could not line up the outcomes | 34 |
| different start times | 5 |
| Polymarket market not found | 3 |
| Polymarket asks about the other team | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 216 | 175 | 15 | 0 |
| Sports | 795 | 5 | 1 | 325 | 60 | 2 | 0 |
| Crypto | 0 | 0 | 0 | 335 | 185 | 6 | 0 |
| Economics & Finance | 0 | 0 | 0 | 200 | 137 | 15 | 0 |
| Tech & Science | 0 | 0 | 0 | 171 | 133 | 6 | 0 |
| Other | 0 | 0 | 0 | 55 | 43 | 6 | 0 |

Not priced: no Predict.fun trades yet 3,199; no live quotes for Hyperliquid yet 50.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Sports | Kalshi–Polymarket | Laxmisiri Dandu wins | W15 Gurugram: Laxmisiri Dandu vs Amodini Naik | YES on A + NO on B | 0.98 | $0.0007 | order books | 2026-12-08 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 17 | 57 | 1.9¢ | 5.8¢ | 49% |
| Sports | 264 | 1,317 | 1.0¢ | 2.0¢ | 18% |
| Crypto | 41 | 68 | 1.1¢ | 7.3¢ | 43% |
| Economics & Finance | 28 | 115 | 0.5¢ | 1.9¢ | 10% |
| Tech & Science | 43 | 80 | 2.0¢ | 9.6¢ | 60% |
| Other | 6 | 13 | 0.4¢ | 2.5¢ | 15% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 17 | 1.9¢ | 5.8¢ |
| Sports | Kalshi–Polymarket | 102 | 1.0¢ | 2.0¢ |
| Sports | Kalshi–Predict.fun | 56 | 1.0¢ | 2.5¢ |
| Sports | Polymarket–Predict.fun | 66 | 1.0¢ | 2.0¢ |
| Sports | Predict.fun–Hyperliquid | 40 | 0.8¢ | 1.9¢ |
| Crypto | Polymarket–Predict.fun | 41 | 1.1¢ | 7.3¢ |
| Economics & Finance | Polymarket–Predict.fun | 28 | 0.5¢ | 1.9¢ |
| Tech & Science | Polymarket–Predict.fun | 43 | 2.0¢ | 9.6¢ |
| Other | Polymarket–Predict.fun | 6 | 0.4¢ | 2.5¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Will Nicolás Maduro be the leader of Venezuela end of 2026? | Elections & Politics | Polymarket–Predict.fun | 5.8¢ | 3 |
| Will the highest temperature in Shenzhen be 28°C on December 1? | Tech & Science | Polymarket–Predict.fun | 5.1¢ | 3 |
| Will Jensen Huang publicly testify before Congress by December 31, 2026? | Elections & Politics | Polymarket–Predict.fun | 4.5¢ | 3 |
| Counter-Strike: FarmVille vs Elusive (BO3) - CROSSFIRE Playoffs | Sports | Kalshi–Predict.fun | 4.0¢ | 5 |
| Will 4 Jensen Huang affairs be reported by December 31? | Tech & Science | Polymarket–Predict.fun | 4.0¢ | 3 |
| Will the highest temperature in Seoul (Incheon) be 12°C on December 1? | Tech & Science | Polymarket–Predict.fun | 4.0¢ | 4 |
| Will Delcy Rodríguez be the leader of Venezuela end of 2026? | Elections & Politics | Polymarket–Predict.fun | 3.6¢ | 3 |
| Bitcoin Up or Down on December 1? | Crypto | Polymarket–Predict.fun | 3.0¢ | 9 |

## Sports around game time

Games that started 6 to 30 hours ago: 373 of 672 pairs traded on both venues in the same minute, 12,806 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 3.5¢; before the start the 90th percentile was 2.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 191 | 7,715 | 1.0¢ | 3.8¢ |
| Polymarket–Predict.fun | 182 | 5,091 | 1.0¢ | 3.0¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Counter-Strike: maybe vs SAW Youngsters (BO3) - CCT Europe Closed Qualifier: Series #16 Play-In | Polymarket–Predict.fun | 4.0¢ | 27¢ | 16 |
| Counter-Strike: Hype Tech vs Lunacy Team - Map 2 Winner | Polymarket–Predict.fun | 3.8¢ | 13¢ | 18 |
| Counter-Strike: Betclic Apogee Esports vs Alliance - Map 2 Winner | Polymarket–Predict.fun | 3.0¢ | 12¢ | 10 |
| M15 Gwalior: Debasis Sahoo vs Mayand Tewary | Kalshi–Polymarket | 3.1¢ | 7.4¢ | 11 |
| Dota 2: Red John vs old blood (BO3) - Esports Pro Circuit  Group B | Kalshi–Polymarket | 3.0¢ | 13¢ | 15 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 0 of 40 | – |
| Elections & Politics | Predict.fun | 40 | 1 of 40 | $84.77 |
| Sports | Kalshi | 18 | 11 of 18 | $71.97 |
| Sports | Polymarket | 38 | 0 of 38 | – |
| Sports | Predict.fun | 24 | 3 of 24 | $60.92 |
| Crypto | Polymarket | 40 | 0 of 40 | – |
| Crypto | Predict.fun | 40 | 5 of 40 | $15.00 |
| Economics & Finance | Polymarket | 40 | 0 of 40 | – |
| Economics & Finance | Predict.fun | 40 | 2 of 40 | $30.84 |
| Tech & Science | Polymarket | 40 | 0 of 40 | – |
| Tech & Science | Predict.fun | 40 | 2 of 40 | $35.65 |
| Other | Polymarket | 40 | 0 of 40 | – |
| Other | Predict.fun | 40 | 1 of 40 | $8.31 |

## Settlement

Events that started in the last seven days: 7,328 pairs have settled on both venues and 6,905 settled the same way (94%); 5,170 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 47 | 47 | 45 |
| Sports | 3,183 | 3,152 | 2,185 |
| Crypto | 3,414 | 3,027 | 2,439 |
| Economics & Finance | 135 | 132 | 34 |
| Tech & Science | 499 | 497 | 462 |
| Other | 50 | 50 | 5 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 2,565 | 2,556 |
| Polymarket | 11,941 | 6,785 |
| Predict.fun | 10,478 | 10,356 |
| Hyperliquid | 12 | 0 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Tomas Martin Etcheverry wins | BNP Paribas Nordic Open: Tomas Etcheverry vs Thiago Agustin Tirante | kalshi + predictfun | 0.54 | 0.5 |
| Phantom Academy wins | Counter-Strike: Phantom Academy vs MOUZ NXT (BO3) - CCT Europe Closed Qualifier: Series #15 Group C | kalshi + predictfun | 0.48 | 0.5 |
| banda chuya wins | Counter-Strike: banda chuya vs INFURITY Gaming (BO3) - CCT Europe Closed Qualifier: Series #15 Group D | kalshi + predictfun | 0.55 | 0.5 |
| Los Ninos wins | Counter-Strike: Los Niños vs BORRACHEIROS (BO3) - Gamers Club Liga Série A Group D | kalshi + predictfun | 0.45 | 0.5 |
| Bitcoin Up or Down - November 23, 8:10PM-8:15PM ET | Bitcoin Up or Down - November 23, 8:10PM-8:15PM ET | polymarket + predictfun | 0.0 | 1.0 |
| Ethereum Up or Down - November 23, 8:10PM-8:15PM ET | Ethereum Up or Down - November 23, 8:10PM-8:15PM ET | polymarket + predictfun | 0.0 | 1.0 |
| BNB Up or Down - November 23, 8:15PM-8:20PM ET | BNB Up or Down - November 23, 8:15PM-8:20PM ET | polymarket + predictfun | 1.0 | 0.0 |
| Ethereum Up or Down - November 23, 8:15PM-8:20PM ET | Ethereum Up or Down - November 23, 8:15PM-8:20PM ET | polymarket + predictfun | 1.0 | 0.0 |
| Ethereum Up or Down - November 23, 8:35PM-8:40PM ET | Ethereum Up or Down - November 23, 8:35PM-8:40PM ET | polymarket + predictfun | 0.0 | 1.0 |
| Ethereum Up or Down - November 23, 9:10PM-9:15PM ET | Ethereum Up or Down - November 23, 9:10PM-9:15PM ET | polymarket + predictfun | 0.0 | 1.0 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (250) is Sports.
- 1,013 pairs carry a different category on each side (318 of them point to different divisions); for example "Will Bloomberg IPO by December 31, 2026?" is Tech on Polymarket and Finance on Predict.fun; "Will the U.S. confirm that aliens exist before 2027?" is Science and Technology on Kalshi and Politics on Polymarket; "Will the US confirm that aliens exist before 2027?" is Politics on Polymarket and Culture on Predict.fun.
- 84 Polymarket–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: Tampa Bay Buccaneers v Carolina Panthers" and "Panthers vs. Buccaneers" (Polymarket 2026-11-30, Hyperliquid 2027-02-28).
- 83 Kalshi–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: Tampa Bay Buccaneers v Carolina Panthers" and "Carolina wins" (Kalshi 2026-11-30, Hyperliquid 2027-02-28).
- 5 Kalshi–Polymarket pairs are matched across different start times; for example "LAG Gaming wins" and "Counter-Strike: LAG Gaming vs EMPIRE (BO3) - CROSSFIRE Playoffs" (Kalshi 2026-12-01 01:00Z, Polymarket 2026-12-02 01:00Z).
- 740 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 3,199 of 4,551 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.
- No resolutions came back for Hyperliquid (12 markets whose events started 6 hours to 7 days before the report).

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
