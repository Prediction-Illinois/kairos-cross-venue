# Kairos cross-venue report, 2026-12-13

Generated 2026-12-13 03:59 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 882 | 491 | 0 of 236 | 1.0¢ (20 pairs) | 8 of 8 |
| Sports | 1,857 | 1,590 | 2 of 841 | 1.0¢ (454 pairs) | 4,617 of 4,640 |
| Crypto | 1,232 | 1,232 | 0 of 356 | 1.3¢ (24 pairs) | 5,126 of 5,850 |
| Economics & Finance | 373 | 327 | 0 of 211 | 1.3¢ (21 pairs) | 239 of 250 |
| Tech & Science | 692 | 690 | 0 of 230 | 2.0¢ (63 pairs) | 930 of 930 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 332 pairs fall outside the six divisions (Culture 332, Entertainment 138, Science and Technology 1).

## Pairs

Kairos listed 5,368 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 4,523 (84%), 68 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 491 of 492 |
| Elections & Politics | Kalshi–Polymarket | 0 of 202 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 188 |
| Sports | Polymarket–Predict.fun | 861 of 862 |
| Sports | Kalshi–Polymarket | 520 of 525 |
| Sports | Kalshi–Predict.fun | 167 of 273 |
| Sports | Kalshi–Hyperliquid | 0 of 67 |
| Sports | Polymarket–Hyperliquid | 0 of 65 |
| Sports | Predict.fun–Hyperliquid | 42 of 65 |
| Crypto | Polymarket–Predict.fun | 1,232 of 1,232 |
| Economics & Finance | Polymarket–Predict.fun | 327 of 327 |
| Economics & Finance | Kalshi–Polymarket | 0 of 23 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 23 |
| Tech & Science | Polymarket–Predict.fun | 690 of 690 |
| Tech & Science | Kalshi–Polymarket | 0 of 1 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 193 of 193 |
| Other | Kalshi–Polymarket | 0 of 73 |
| Other | Kalshi–Predict.fun | 0 of 66 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 577 |
| different dates | 132 |
| could not confirm both markets ask about the same team | 104 |
| could not line up the outcomes | 24 |
| Kalshi market is determined | 2 |
| different start times | 2 |
| Kalshi market is initialized | 2 |
| Polymarket market not found | 1 |
| could not tell which outcome is the Kalshi YES outcome | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 236 | 181 | 13 | 0 |
| Sports | 520 | 4 | 2 | 321 | 57 | 4 | 0 |
| Crypto | 0 | 0 | 0 | 356 | 177 | 5 | 0 |
| Economics & Finance | 0 | 0 | 0 | 211 | 149 | 14 | 0 |
| Tech & Science | 0 | 0 | 0 | 230 | 184 | 7 | 0 |
| Other | 0 | 0 | 0 | 55 | 41 | 7 | 0 |

Not priced: no Predict.fun trades yet 2,552; no live quotes for Hyperliquid yet 42.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Sports | Kalshi–Polymarket | Filip Peliwo wins | Nonthaburi 4: Filip Peliwo vs Tri Srisen | NO on A + YES on B | 3649.7 | $85.2639 | order books | 2026-12-20 |
| Sports | Kalshi–Polymarket | Will FURIA Esports win the Vitality vs. FURIA Esports Rocket League match? | Rocket League: FURIA Esports vs Vitality (BO7) - RLCS Club Championship Kick-Off Playoffs | YES on A + NO on B | 1.0 | $0.0067 | order books | 2026-12-13 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 20 | 39 | 1.0¢ | 3.1¢ | 26% |
| Sports | 454 | 2,350 | 1.0¢ | 2.0¢ | 16% |
| Crypto | 24 | 54 | 1.3¢ | 5.0¢ | 41% |
| Economics & Finance | 21 | 46 | 1.3¢ | 6.5¢ | 35% |
| Tech & Science | 63 | 123 | 2.0¢ | 7.0¢ | 57% |
| Other | 8 | 21 | 0.1¢ | 5.9¢ | 29% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 20 | 1.0¢ | 3.1¢ |
| Sports | Kalshi–Polymarket | 228 | 1.0¢ | 2.7¢ |
| Sports | Kalshi–Predict.fun | 61 | 1.0¢ | 2.0¢ |
| Sports | Polymarket–Predict.fun | 144 | 0.0¢ | 2.0¢ |
| Sports | Predict.fun–Hyperliquid | 21 | 0.8¢ | 1.8¢ |
| Crypto | Polymarket–Predict.fun | 24 | 1.3¢ | 5.0¢ |
| Economics & Finance | Polymarket–Predict.fun | 21 | 1.3¢ | 6.5¢ |
| Tech & Science | Polymarket–Predict.fun | 63 | 2.0¢ | 7.0¢ |
| Other | Polymarket–Predict.fun | 8 | 0.1¢ | 5.9¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Nonthaburi 4: Filip Peliwo vs Tri Srisen | Sports | Kalshi–Polymarket | 9.0¢ | 9 |
| W50 Tauranga: Emma Roberts vs Shiho Shibata | Sports | Kalshi–Polymarket | 8.0¢ | 3 |
| W15 Hua Hin: Phitchayaphak Srimuk vs Ksenia Meshcheryakova | Sports | Kalshi–Polymarket | 8.0¢ | 3 |
| Will the highest temperature in Shanghai be 15°C on December 13? | Tech & Science | Polymarket–Predict.fun | 7.0¢ | 4 |
| Will the highest temperature in Hong Kong be 24°C on December 13? | Tech & Science | Polymarket–Predict.fun | 7.0¢ | 3 |
| Will Anthropic's valuation hit (HIGH) $1.75T by December 31? | Economics & Finance | Polymarket–Predict.fun | 6.8¢ | 3 |
| AI bubble burst in 2026? | Economics & Finance | Polymarket–Predict.fun | 2.4¢ | 5 |
| Bitcoin Up or Down on December 13? | Crypto | Polymarket–Predict.fun | 2.0¢ | 14 |

## Sports around game time

Games that started 6 to 30 hours ago: 455 of 581 pairs traded on both venues in the same minute, 22,045 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 3.0¢; before the start the 90th percentile was 1.1¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 196 | 12,714 | 1.0¢ | 3.0¢ |
| Polymarket–Predict.fun | 259 | 9,331 | 1.0¢ | 3.0¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| AHL: Laval Rocket vs. Cleveland Monsters | Kalshi–Polymarket | 6.0¢ | 14¢ | 10 |
| Valorant: T1 vs YFP Gaming - Map 1 Winner | Polymarket–Predict.fun | 3.0¢ | 44¢ | 10 |
| Princeton Tigers vs. LIU Sharks | Polymarket–Predict.fun | 1.8¢ | 35¢ | 12 |
| Counter-Strike: Playing Ducks vs Entropy (BO3) - DACH CS Masters Playoffs | Kalshi–Polymarket | 4.0¢ | 17¢ | 71 |
| Dota 2: Zero Tenacity vs Kalmychata - Game 1 Winner | Polymarket–Predict.fun | 3.1¢ | 20¢ | 30 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 18 of 40 | $325 |
| Elections & Politics | Predict.fun | 40 | 1 of 40 | $16,946 |
| Sports | Kalshi | 18 | 13 of 18 | $1,550 |
| Sports | Polymarket | 34 | 20 of 34 | $634 |
| Sports | Predict.fun | 26 | 10 of 26 | $301 |
| Sports | Hyperliquid | 2 | 2 of 2 | $1,144 |
| Crypto | Polymarket | 40 | 3 of 40 | $280 |
| Crypto | Predict.fun | 40 | 4 of 40 | $14.23 |
| Economics & Finance | Polymarket | 40 | 24 of 40 | $103 |
| Economics & Finance | Predict.fun | 40 | 2 of 40 | $57.14 |
| Tech & Science | Polymarket | 40 | 33 of 40 | $331 |
| Tech & Science | Predict.fun | 40 | 7 of 40 | $100 |
| Other | Polymarket | 40 | 21 of 40 | $531 |
| Other | Predict.fun | 40 | 1 of 40 | $3,433 |

## Settlement

Events that started in the last seven days: 11,683 pairs have settled on both venues and 10,925 settled the same way (94%); 95 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 8 | 8 | 0 |
| Sports | 4,640 | 4,617 | 7 |
| Crypto | 5,850 | 5,126 | 0 |
| Economics & Finance | 250 | 239 | 0 |
| Tech & Science | 930 | 930 | 88 |
| Other | 5 | 5 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 2,327 | 2,326 |
| Polymarket | 11,235 | 11,140 |
| Predict.fun | 9,994 | 9,904 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Israel Adesanya wins | UFC Fight Night: Israel Adesanya vs. Shara Magomedov (Middleweight, Main Card) | kalshi + predictfun | 0.58 | 0.5 |
| Hype Tech wins | Counter-Strike: Hype Tech vs Johnny Speeds (BO3) - CCT Europe Group Stage | kalshi + predictfun | 0.56 | 0.5 |
| Tie is the result | Will FK Radnicki 1923 Kragujevac vs. FK Partizan Belgrade end in a draw? | kalshi + polymarket | 0.26 | 1.0 |
| Tie is the result | Will ADO Den Haag vs. SBV Excelsior end in a draw? | kalshi + polymarket | 0.28 | 1.0 |
| Excelsior wins | Will SBV Excelsior win on 2026-12-06? | kalshi + polymarket | 0.32 | 0.0 |
| Partizan Belgrade wins | Will FK Partizan Belgrade win on 2026-12-06? | kalshi + polymarket | 0.43 | 0.0 |
| Den Haag wins | Will ADO Den Haag win on 2026-12-06? | kalshi + polymarket | 0.4 | 0.0 |
| TYLOO wins | Counter-Strike: TYLOO vs Not A Squad Esports (BO3) - ESL Challenger League Asia Cup #4 Playoffs | kalshi + predictfun | 0.82 | 0.5 |
| MEIA NOITE wins | Counter-Strike: MEIA NOITE vs Low Cortisol (BO3) - ESL Challenger League South America Cup #4 Playoffs | kalshi + predictfun | 0.41 | 0.5 |
| Teletubisie wins | Counter-Strike: Teletubisie vs Inner Circle Academy (BO3) - United21 Playoffs | kalshi + predictfun | 0.42 | 0.5 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (197) is Sports.
- 828 pairs carry a different category on each side (178 of them point to different divisions); for example "Will SpaceX have the highest IPO Market Cap 2026?" is Science on Polymarket and Finance on Predict.fun; "US national Bitcoin reserve before 2027?" is Politics on Polymarket and Crypto on Predict.fun; "Will the 10-year Treasury yield dip below 3.5% before 2027?" is Politics on Polymarket and Finance on Predict.fun.
- 67 Kalshi–Hyperliquid pairs are matched across different dates; for example "NBA Regular Season: Miami Heat v New York Knicks" and "New York wins" (Kalshi 2026-12-12, Hyperliquid 2027-03-12).
- 65 Polymarket–Hyperliquid pairs are matched across different dates; for example "NBA Regular Season: Miami Heat v New York Knicks" and "Knicks vs. Heat" (Polymarket 2026-12-12, Hyperliquid 2027-03-12).
- 2 Kalshi–Polymarket pairs are matched across different start times; for example "regain wins" and "Counter-Strike: regain vs Marsborne (BO5) - CROSSFIRE Playoffs" (Kalshi 2026-12-13 01:00Z, Polymarket 2026-12-14 01:00Z).
- 711 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 2,552 of 4,003 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
