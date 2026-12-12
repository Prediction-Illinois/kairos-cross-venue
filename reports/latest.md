# Kairos cross-venue report, 2026-12-12

Generated 2026-12-12 05:14 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 883 | 492 | 0 of 236 | 1.8¢ (23 pairs) | 8 of 8 |
| Sports | 1,964 | 1,661 | 0 of 923 | 1.0¢ (491 pairs) | 5,058 of 5,085 |
| Crypto | 1,236 | 1,235 | 0 of 319 | 1.0¢ (40 pairs) | 5,139 of 5,853 |
| Economics & Finance | 387 | 341 | 0 of 215 | 1.1¢ (27 pairs) | 238 of 249 |
| Tech & Science | 766 | 764 | 3 of 268 | 1.8¢ (63 pairs) | 941 of 941 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 332 pairs fall outside the six divisions (Culture 332, Entertainment 138, Science and Technology 1).

## Pairs

Kairos listed 5,568 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 4,686 (84%), 116 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 492 of 493 |
| Elections & Politics | Kalshi–Polymarket | 0 of 202 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 188 |
| Sports | Polymarket–Predict.fun | 911 of 911 |
| Sports | Kalshi–Polymarket | 527 of 531 |
| Sports | Kalshi–Predict.fun | 180 of 287 |
| Sports | Kalshi–Hyperliquid | 0 of 79 |
| Sports | Polymarket–Hyperliquid | 0 of 78 |
| Sports | Predict.fun–Hyperliquid | 43 of 78 |
| Crypto | Polymarket–Predict.fun | 1,235 of 1,236 |
| Economics & Finance | Polymarket–Predict.fun | 341 of 341 |
| Economics & Finance | Kalshi–Polymarket | 0 of 23 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 23 |
| Tech & Science | Polymarket–Predict.fun | 764 of 764 |
| Tech & Science | Kalshi–Polymarket | 0 of 1 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 193 of 193 |
| Other | Kalshi–Polymarket | 0 of 73 |
| Other | Kalshi–Predict.fun | 0 of 66 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 577 |
| different dates | 157 |
| could not confirm both markets ask about the same team | 105 |
| could not line up the outcomes | 37 |
| Kalshi market is initialized | 3 |
| different start times | 2 |
| could not tell which outcome is the Kalshi YES outcome | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 236 | 194 | 12 | 0 |
| Sports | 527 | 2 | 0 | 396 | 53 | 2 | 0 |
| Crypto | 0 | 0 | 0 | 319 | 186 | 5 | 0 |
| Economics & Finance | 0 | 0 | 0 | 215 | 152 | 15 | 0 |
| Tech & Science | 0 | 0 | 0 | 268 | 220 | 9 | 3 |
| Other | 0 | 0 | 0 | 54 | 44 | 7 | 0 |

Not priced: no Predict.fun trades yet 2,628; no live quotes for Hyperliquid yet 43.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn B300 rental price in January 2027 be above $10.00? | Will the average Ornn B300 rental price in January 2027 be above $15.50? | NO on A + YES on B | 250.0 | $152.1500 | Kairos fee quotes | 2027-02-01 |
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn B300 rental price in February 2027 be above $10.00? | Will the average Ornn B300 rental price in January 2027 be above $15.50? | NO on A + YES on B | 250.0 | $142.1500 | Kairos fee quotes | 2027-03-01 |
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn B300 rental price in January 2027 be above $10.00? | Will the average Ornn B300 rental price in January 2027 be above $13.00? | NO on A + YES on B | 250.0 | $128.6900 | Kairos fee quotes | 2027-02-01 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 23 | 51 | 1.8¢ | 5.8¢ | 43% |
| Sports | 491 | 2,671 | 1.0¢ | 2.0¢ | 15% |
| Crypto | 40 | 87 | 1.0¢ | 5.0¢ | 40% |
| Economics & Finance | 27 | 64 | 1.1¢ | 5.5¢ | 33% |
| Tech & Science | 63 | 116 | 1.8¢ | 7.1¢ | 48% |
| Other | 6 | 12 | 0.2¢ | 4.5¢ | 25% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 23 | 1.8¢ | 5.8¢ |
| Sports | Kalshi–Polymarket | 217 | 1.0¢ | 2.0¢ |
| Sports | Kalshi–Predict.fun | 71 | 1.0¢ | 2.0¢ |
| Sports | Polymarket–Predict.fun | 186 | 0.0¢ | 1.7¢ |
| Sports | Predict.fun–Hyperliquid | 17 | 0.9¢ | 2.0¢ |
| Crypto | Polymarket–Predict.fun | 40 | 1.0¢ | 5.0¢ |
| Economics & Finance | Polymarket–Predict.fun | 27 | 1.1¢ | 5.5¢ |
| Tech & Science | Polymarket–Predict.fun | 63 | 1.8¢ | 7.1¢ |
| Other | Polymarket–Predict.fun | 6 | 0.2¢ | 4.5¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Will the highest temperature in Shenzhen be 21°C on December 12? | Tech & Science | Polymarket–Predict.fun | 9.0¢ | 3 |
| Will the highest temperature in Shanghai be 14°C on December 12? | Tech & Science | Polymarket–Predict.fun | 8.0¢ | 4 |
| Timberwolves vs. Jazz | Sports | Kalshi–Polymarket | 6.0¢ | 3 |
| W15 Hamilton: Kayo Nishimura vs Ashley Lahey | Sports | Kalshi–Polymarket | 5.0¢ | 3 |
| Will the highest temperature in Shanghai be 13°C on December 12? | Tech & Science | Polymarket–Predict.fun | 5.0¢ | 3 |
| 76ers vs. Magic | Sports | Kalshi–Polymarket | 4.7¢ | 4 |
| Will Gold (XAUUSD) hit (HIGH) $4,000 in December? | Economics & Finance | Polymarket–Predict.fun | 3.1¢ | 5 |
| AI bubble burst in 2026? | Economics & Finance | Polymarket–Predict.fun | 2.1¢ | 3 |

## Sports around game time

Games that started 6 to 30 hours ago: 383 of 546 pairs traded on both venues in the same minute, 20,464 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 3.0¢; before the start the 90th percentile was 2.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 182 | 12,737 | 1.0¢ | 3.0¢ |
| Polymarket–Predict.fun | 201 | 7,727 | 1.0¢ | 3.4¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Counter-Strike: Entropy vs Playing Ducks - Map 1 Winner | Polymarket–Predict.fun | 8.0¢ | 48¢ | 12 |
| Rocket League: NRG Esports vs Team Heretics (BO7) - RLCS Club Championship Kick-Off Playoffs | Kalshi–Polymarket | 8.0¢ | 14¢ | 11 |
| Counter-Strike: Fire Flux Esports vs JUMBO TEAM - Map 2 Winner | Polymarket–Predict.fun | 4.0¢ | 23¢ | 17 |
| Valorant: LOUD vs 100 Thieves (BO3) - Red Bull Home Ground Group Sage | Polymarket–Predict.fun | 4.0¢ | 17¢ | 11 |
| Counter-Strike: Entropy vs Playing Ducks (BO3) - DACH CS Masters Playoffs | Polymarket–Predict.fun | 3.0¢ | 22¢ | 10 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 19 of 40 | $461 |
| Elections & Politics | Predict.fun | 40 | 3 of 40 | $92.80 |
| Sports | Kalshi | 22 | 18 of 22 | $508 |
| Sports | Polymarket | 33 | 23 of 33 | $675 |
| Sports | Predict.fun | 23 | 14 of 23 | $208 |
| Sports | Hyperliquid | 2 | 2 of 2 | $9,629 |
| Crypto | Polymarket | 40 | 7 of 40 | $881 |
| Crypto | Predict.fun | 40 | 5 of 40 | $159 |
| Economics & Finance | Polymarket | 40 | 22 of 40 | $226 |
| Economics & Finance | Predict.fun | 40 | 5 of 40 | $611 |
| Tech & Science | Polymarket | 40 | 32 of 40 | $173 |
| Tech & Science | Predict.fun | 40 | 5 of 40 | $110 |
| Other | Polymarket | 40 | 20 of 40 | $48.62 |
| Other | Predict.fun | 40 | 1 of 40 | $1,306 |

## Settlement

Events that started in the last seven days: 12,141 pairs have settled on both venues and 11,389 settled the same way (94%); 84 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 8 | 8 | 0 |
| Sports | 5,085 | 5,058 | 7 |
| Crypto | 5,853 | 5,139 | 0 |
| Economics & Finance | 249 | 238 | 0 |
| Tech & Science | 941 | 941 | 77 |
| Other | 5 | 5 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 2,478 | 2,478 |
| Polymarket | 11,649 | 11,565 |
| Predict.fun | 10,323 | 10,242 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Israel Adesanya wins | UFC Fight Night: Israel Adesanya vs. Shara Magomedov (Middleweight, Main Card) | kalshi + polymarket | 0.58 | 0.5 |
| Israel Adesanya wins | UFC Fight Night: Israel Adesanya vs. Shara Magomedov (Middleweight, Main Card) | kalshi + predictfun | 0.58 | 0.5 |
| YOTA wins | Counter-Strike: YOTA vs The Huns Esports (BO3) - ESL Challenger League Asia Cup #4 Playoffs | kalshi + predictfun | 0.28 | 0.5 |
| Hype Tech wins | Counter-Strike: Hype Tech vs Johnny Speeds (BO3) - CCT Europe Group Stage | kalshi + predictfun | 0.56 | 0.5 |
| Tie is the result | Will FK Radnicki 1923 Kragujevac vs. FK Partizan Belgrade end in a draw? | kalshi + polymarket | 0.26 | 1.0 |
| Tie is the result | Will ADO Den Haag vs. SBV Excelsior end in a draw? | kalshi + polymarket | 0.28 | 1.0 |
| Excelsior wins | Will SBV Excelsior win on 2026-12-06? | kalshi + polymarket | 0.32 | 0.0 |
| Partizan Belgrade wins | Will FK Partizan Belgrade win on 2026-12-06? | kalshi + polymarket | 0.43 | 0.0 |
| Den Haag wins | Will ADO Den Haag win on 2026-12-06? | kalshi + polymarket | 0.4 | 0.0 |
| TYLOO wins | Counter-Strike: TYLOO vs Not A Squad Esports (BO3) - ESL Challenger League Asia Cup #4 Playoffs | kalshi + predictfun | 0.82 | 0.5 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (235) is Sports.
- 836 pairs carry a different category on each side (181 of them point to different divisions); for example "Will Bloomberg IPO by December 31, 2026?" is Tech on Polymarket and Finance on Predict.fun; "Will the U.S. confirm that aliens exist before 2027?" is Science and Technology on Kalshi and Politics on Polymarket; "Will the US confirm that aliens exist before 2027?" is Politics on Polymarket and Culture on Predict.fun.
- 79 Kalshi–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: Detroit Lions v Tennessee Titans" and "Tennessee wins" (Kalshi 2026-12-13, Hyperliquid 2027-03-13).
- 78 Polymarket–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: Detroit Lions v Tennessee Titans" and "Titans vs. Lions" (Polymarket 2026-12-13, Hyperliquid 2027-03-13).
- 2 Kalshi–Polymarket pairs are matched across different start times; for example "regain wins" and "Counter-Strike: regain vs Marsborne (BO5) - CROSSFIRE Playoffs" (Kalshi 2026-12-13 01:00Z, Polymarket 2026-12-14 01:00Z).
- 723 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 2,628 of 4,159 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
