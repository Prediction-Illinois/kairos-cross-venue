# Kairos cross-venue report, 2026-12-04

Generated 2026-12-04 20:24 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 887 | 529 | 0 of 212 | 0.6¢ (13 pairs) | 33 of 33 |
| Sports | 2,707 | 2,330 | 2 of 1,178 | 1.0¢ (558 pairs) | 5,367 of 5,403 |
| Crypto | 1,245 | 1,243 | 0 of 283 | 1.8¢ (60 pairs) | 5,291 of 5,915 |
| Economics & Finance | 474 | 396 | 0 of 208 | 0.5¢ (40 pairs) | 298 of 306 |
| Tech & Science | 824 | 817 | 0 of 184 | 1.6¢ (39 pairs) | 933 of 933 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 515 pairs fall outside the six divisions (Culture 515, Entertainment 257, Science and Technology 1).

## Pairs

Kairos listed 6,652 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 5,572 (84%), 102 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 529 of 530 |
| Elections & Politics | Kalshi–Polymarket | 0 of 179 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 178 |
| Sports | Polymarket–Predict.fun | 1,339 of 1,339 |
| Sports | Kalshi–Polymarket | 684 of 693 |
| Sports | Kalshi–Predict.fun | 262 of 414 |
| Sports | Polymarket–Hyperliquid | 0 of 88 |
| Sports | Predict.fun–Hyperliquid | 45 of 88 |
| Sports | Kalshi–Hyperliquid | 0 of 85 |
| Crypto | Polymarket–Predict.fun | 1,243 of 1,243 |
| Crypto | Kalshi–Polymarket | 0 of 1 |
| Crypto | Kalshi–Predict.fun | 0 of 1 |
| Economics & Finance | Polymarket–Predict.fun | 396 of 416 |
| Economics & Finance | Kalshi–Polymarket | 0 of 29 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 29 |
| Tech & Science | Polymarket–Predict.fun | 817 of 817 |
| Tech & Science | Kalshi–Polymarket | 0 of 6 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 257 of 257 |
| Other | Kalshi–Polymarket | 0 of 130 |
| Other | Kalshi–Predict.fun | 0 of 128 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 682 |
| different dates | 175 |
| could not confirm both markets ask about the same team | 149 |
| could not line up the outcomes | 44 |
| Polymarket market not found | 20 |
| Kalshi market is finalized | 3 |
| different start times | 3 |
| Kalshi market is inactive | 2 |
| Kalshi market is determined | 1 |
| Polymarket asks about the other team | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 212 | 167 | 15 | 0 |
| Sports | 684 | 9 | 2 | 494 | 130 | 6 | 0 |
| Crypto | 0 | 0 | 0 | 283 | 147 | 4 | 0 |
| Economics & Finance | 0 | 0 | 0 | 208 | 137 | 14 | 0 |
| Tech & Science | 0 | 0 | 0 | 184 | 143 | 5 | 0 |
| Other | 0 | 0 | 0 | 66 | 53 | 6 | 0 |

Not priced: no Predict.fun trades yet 3,396; no live quotes for Hyperliquid yet 45.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Sports | Kalshi–Polymarket | Tie is the result | Will FK Radnicki 1923 Kragujevac vs. FK Partizan Belgrade end in a draw? | YES on A + NO on B | 405.49 | $26.2821 | order books | 2026-12-06 |
| Sports | Kalshi–Polymarket | Partizan Belgrade wins | Will FK Partizan Belgrade win on 2026-12-06? | NO on A + YES on B | 238.57 | $0.3686 | order books | 2026-12-06 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 13 | 28 | 0.6¢ | 3.8¢ | 32% |
| Sports | 558 | 2,961 | 1.0¢ | 2.0¢ | 16% |
| Crypto | 60 | 96 | 1.8¢ | 8.5¢ | 48% |
| Economics & Finance | 40 | 187 | 0.5¢ | 3.0¢ | 14% |
| Tech & Science | 39 | 65 | 1.6¢ | 7.0¢ | 46% |
| Other | 9 | 26 | 0.2¢ | 2.0¢ | 12% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 13 | 0.6¢ | 3.8¢ |
| Sports | Kalshi–Polymarket | 233 | 1.0¢ | 2.0¢ |
| Sports | Kalshi–Predict.fun | 83 | 1.0¢ | 2.0¢ |
| Sports | Polymarket–Predict.fun | 204 | 1.0¢ | 2.0¢ |
| Sports | Predict.fun–Hyperliquid | 38 | 0.7¢ | 1.6¢ |
| Crypto | Polymarket–Predict.fun | 60 | 1.8¢ | 8.5¢ |
| Economics & Finance | Polymarket–Predict.fun | 40 | 0.5¢ | 3.0¢ |
| Tech & Science | Polymarket–Predict.fun | 39 | 1.6¢ | 7.0¢ |
| Other | Polymarket–Predict.fun | 9 | 0.2¢ | 2.0¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Will FK Radnicki 1923 Kragujevac vs. FK Partizan Belgrade end in a draw? | Sports | Kalshi–Polymarket | 16¢ | 3 |
| Counter-Strike: MIBR fe vs TROPA DO MICHA (BO3) - Gamers Club Liga Série A Group B | Sports | Kalshi–Polymarket | 12¢ | 3 |
| Counter-Strike: Kappa Bar vs Minkens finest (BO3) - Svenska Elitserien Playoffs | Sports | Kalshi–Predict.fun | 11¢ | 3 |
| Will the highest temperature in Hong Kong be 26°C on December 5? | Tech & Science | Polymarket–Predict.fun | 7.0¢ | 3 |
| Ethereum Up or Down on December 5? | Crypto | Polymarket–Predict.fun | 4.0¢ | 5 |
| Will Jon Ossoff win the 2028 Democratic presidential nomination? | Elections & Politics | Polymarket–Predict.fun | 3.5¢ | 3 |
| Variational FDV above $800M one day after launch? | Crypto | Polymarket–Predict.fun | 3.1¢ | 3 |
| Will Anthropic's valuation hit (HIGH) $1.75T by December 31? | Economics & Finance | Polymarket–Predict.fun | 2.9¢ | 4 |

## Sports around game time

Games that started 6 to 30 hours ago: 602 of 907 pairs traded on both venues in the same minute, 19,485 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 4.0¢; before the start the 90th percentile was 2.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 281 | 11,948 | 1.0¢ | 4.0¢ |
| Polymarket–Predict.fun | 321 | 7,537 | 1.0¢ | 4.0¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| W15 Lousada: Mariia Makarova vs Jialin Tian | Kalshi–Polymarket | 8.0¢ | 15¢ | 17 |
| Valorant: Eintracht Frankfurt vs Mandatory - Map 1 Winner | Polymarket–Predict.fun | 5.6¢ | 10¢ | 14 |
| Dota 2: Hokori vs old blood - Game 1 Winner | Polymarket–Predict.fun | 4.0¢ | 15¢ | 16 |
| Dota 2: Hokori vs old blood - Game 2 Winner | Polymarket–Predict.fun | 5.0¢ | 14¢ | 17 |
| Counter-Strike: maybe vs Nice Try - Map 1 Winner | Polymarket–Predict.fun | 4.7¢ | 20¢ | 13 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 23 of 40 | $112 |
| Elections & Politics | Predict.fun | 40 | 4 of 40 | $553 |
| Sports | Kalshi | 18 | 9 of 18 | $18.76 |
| Sports | Polymarket | 36 | 11 of 36 | $1,055 |
| Sports | Predict.fun | 26 | 5 of 26 | $179 |
| Crypto | Polymarket | 40 | 3 of 40 | $2,334 |
| Crypto | Predict.fun | 40 | 3 of 40 | $2,336 |
| Economics & Finance | Polymarket | 40 | 18 of 40 | $351 |
| Economics & Finance | Predict.fun | 40 | 4 of 40 | $17.49 |
| Tech & Science | Polymarket | 40 | 33 of 40 | $101 |
| Tech & Science | Predict.fun | 40 | 0 of 40 | – |
| Other | Polymarket | 40 | 27 of 40 | $449 |
| Other | Predict.fun | 40 | 3 of 40 | $87.48 |

## Settlement

Events that started in the last seven days: 12,632 pairs have settled on both venues and 11,964 settled the same way (95%); 176 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 33 | 33 | 38 |
| Sports | 5,403 | 5,367 | 50 |
| Crypto | 5,915 | 5,291 | 0 |
| Economics & Finance | 306 | 298 | 0 |
| Tech & Science | 933 | 933 | 88 |
| Other | 42 | 42 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 2,634 | 2,627 |
| Polymarket | 12,250 | 12,083 |
| Predict.fun | 10,732 | 10,576 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| TRAMITE wins | Valorant: TRAMITE vs Fracasados ny (BO3) - VCT Americas Kickoff: LATAM South - Qualifier Group Stage | kalshi + predictfun | 0.44 | 0.5 |
| Ludogorets wins | Will PFC Ludogorets 1945 Razgrad win on 2026-11-28? | kalshi + polymarket | 0.64 | 0.0 |
| Tie is the result | Will POFC Botev Vratsa vs. PFC Ludogorets 1945 Razgrad end in a draw? | kalshi + polymarket | 0.23 | 1.0 |
| Vratsa wins | Will POFC Botev Vratsa win on 2026-11-28? | kalshi + polymarket | 0.13 | 0.0 |
| Septemvri Sofia wins | Will FK Septemvri Sofia win on 2026-11-29? | kalshi + polymarket | 0.08 | 0.0 |
| Levski Sofia wins | Will PFC Levski Sofia win on 2026-11-29? | kalshi + polymarket | 0.71 | 0.0 |
| Sokerorg wins | Counter-Strike: Sökerorg vs Revise (BO3) - European Pro League Series 11 Closed Qualifier Group A | kalshi + predictfun | 0.6 | 0.5 |
| Tie is the result | Will FK Septemvri Sofia vs. PFC Levski Sofia end in a draw? | kalshi + polymarket | 0.21 | 1.0 |
| ENCELADE wins | Counter-Strike: ENCELADE vs AXE (BO3) - CCT Europe Contenders #11 Playoffs | kalshi + predictfun | 0.54 | 0.5 |
| Walczaki wins | Counter-Strike: Walczaki vs maybe (BO3) - CCT Europe Closed Qualifier: Series #16 Group D | kalshi + predictfun | 0.46 | 0.5 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (261) is Sports.
- 1,195 pairs carry a different category on each side (326 of them point to different divisions); for example "Will Bloomberg IPO by December 31, 2026?" is Tech on Polymarket and Finance on Predict.fun; "Will the U.S. confirm that aliens exist before 2027?" is Science and Technology on Kalshi and Politics on Polymarket; "Will the US confirm that aliens exist before 2027?" is Politics on Polymarket and Culture on Predict.fun.
- 88 Polymarket–Hyperliquid pairs are matched across different dates; for example "French Ligue 1 Matchday 13: Toulouse FC v Paris Saint Germain: Paris Saint Germain" and "Will Paris Saint-Germain FC win on 2026-12-04?" (Polymarket 2026-12-04, Hyperliquid 2027-03-04).
- 85 Kalshi–Hyperliquid pairs are matched across different dates; for example "Bundesliga Matchday 12: FC Bayern Munich v SC Paderborn 07: SC Paderborn 07" and "Paderborn wins" (Kalshi 2026-12-04, Hyperliquid 2027-03-04).
- 3 Kalshi–Polymarket pairs are matched across different start times; for example "Marsborne wins" and "Counter-Strike: Marsborne vs regain (BO3) - CROSSFIRE Playoffs" (Kalshi 2026-12-06 01:00Z, Polymarket 2026-12-06 23:00Z).
- 902 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 3,396 of 4,888 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
