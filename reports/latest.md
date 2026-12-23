# Kairos cross-venue report, 2026-12-23

Generated 2026-12-23 18:44 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 876 | 485 | 0 of 250 | 1.4¢ (21 pairs) | 3 of 3 |
| Sports | 1,105 | 868 | 0 of 477 | 1.0¢ (316 pairs) | 4,083 of 4,171 |
| Crypto | 1,228 | 1,228 | 0 of 342 | 1.0¢ (44 pairs) | 5,103 of 5,850 |
| Economics & Finance | 427 | 381 | 2 of 230 | 0.8¢ (27 pairs) | 206 of 210 |
| Tech & Science | 756 | 754 | 6 of 295 | 2.0¢ (41 pairs) | 913 of 913 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 307 pairs fall outside the six divisions (Culture 307, Entertainment 140, Science and Technology 1).

## Pairs

Kairos listed 4,699 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 3,882 (83%), 127 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 485 of 486 |
| Elections & Politics | Kalshi–Polymarket | 0 of 202 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 188 |
| Sports | Polymarket–Predict.fun | 452 of 452 |
| Sports | Kalshi–Polymarket | 255 of 259 |
| Sports | Kalshi–Predict.fun | 109 of 146 |
| Sports | Kalshi–Hyperliquid | 0 of 83 |
| Sports | Polymarket–Hyperliquid | 0 of 83 |
| Sports | Predict.fun–Hyperliquid | 52 of 82 |
| Crypto | Polymarket–Predict.fun | 1,228 of 1,228 |
| Economics & Finance | Polymarket–Predict.fun | 381 of 381 |
| Economics & Finance | Kalshi–Polymarket | 0 of 23 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 23 |
| Tech & Science | Polymarket–Predict.fun | 754 of 754 |
| Tech & Science | Kalshi–Polymarket | 0 of 1 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 166 of 166 |
| Other | Kalshi–Polymarket | 0 of 74 |
| Other | Kalshi–Predict.fun | 0 of 67 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 579 |
| different dates | 166 |
| could not confirm both markets ask about the same team | 36 |
| could not line up the outcomes | 31 |
| different start times | 3 |
| could not tell which outcome is the Kalshi YES outcome | 1 |
| Polymarket market not found | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 250 | 195 | 11 | 0 |
| Sports | 255 | 2 | 0 | 222 | 39 | 2 | 0 |
| Crypto | 0 | 0 | 0 | 342 | 187 | 7 | 0 |
| Economics & Finance | 0 | 0 | 0 | 230 | 159 | 14 | 2 |
| Tech & Science | 0 | 0 | 0 | 295 | 254 | 11 | 6 |
| Other | 0 | 0 | 0 | 40 | 33 | 5 | 1 |

Not priced: no Predict.fun trades yet 2,196; no live quotes for Hyperliquid yet 52.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Economics & Finance | Polymarket–Predict.fun | Will OpenAI have the second highest private market valuation at the end of December? | Will OpenAI have the highest private market valuation at the end of December? | YES on A + NO on B | 250.0 | $234.3508 | Kairos fee quotes | 2027-01-01 |
| Economics & Finance | Polymarket–Predict.fun | Will OpenAI have the third highest private market valuation at the end of December? | Will OpenAI have the highest private market valuation at the end of December? | YES on A + NO on B | 250.0 | $226.2483 | Kairos fee quotes | 2027-01-01 |
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn B300 rental price in January 2027 be above $14.00? | Will the average Ornn B300 rental price in January 2027 be above $10.00? | YES on A + NO on B | 250.0 | $128.3812 | Kairos fee quotes | 2027-02-01 |
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn B300 rental price in January 2027 be above $15.50? | Will the average Ornn B300 rental price in January 2027 be above $10.00? | YES on A + NO on B | 250.0 | $127.9850 | Kairos fee quotes | 2027-02-01 |
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn B300 rental price in February 2027 be above $15.00? | Will the average Ornn B300 rental price in January 2027 be above $10.00? | YES on A + NO on B | 250.0 | $121.3752 | Kairos fee quotes | 2027-03-01 |
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn B300 rental price in January 2027 be above $10.00? | Will the average Ornn B300 rental price in January 2027 be above $15.50? | NO on A + YES on B | 250.0 | $119.3134 | Kairos fee quotes | 2027-02-01 |
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn B300 rental price in February 2027 be above $10.00? | Will the average Ornn B300 rental price in January 2027 be above $15.50? | NO on A + YES on B | 250.0 | $119.3134 | Kairos fee quotes | 2027-03-01 |
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn H100 rental price in February 2027 be above $3.40? | Will the average Ornn H100 rental price in January 2027 be above $2.40? | YES on A + NO on B | 250.0 | $92.9672 | Kairos fee quotes | 2027-03-01 |
| Other | Polymarket–Predict.fun | Will Inde Navarrette win Best Supporting Actress at the 99th Academy Awards? | Will Inde Navarrette win Best Actress at the 99th Academy Awards? | YES on A + NO on B | 100.0 | $2.1859 | Kairos fee quotes | 2027-07-01 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 21 | 49 | 1.4¢ | 4.4¢ | 47% |
| Sports | 316 | 2,272 | 1.0¢ | 2.0¢ | 15% |
| Crypto | 44 | 83 | 1.0¢ | 5.8¢ | 37% |
| Economics & Finance | 27 | 61 | 0.8¢ | 4.0¢ | 28% |
| Tech & Science | 41 | 78 | 2.0¢ | 6.0¢ | 56% |
| Other | 7 | 12 | 0.2¢ | 2.7¢ | 17% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 21 | 1.4¢ | 4.4¢ |
| Sports | Kalshi–Polymarket | 142 | 1.0¢ | 2.0¢ |
| Sports | Kalshi–Predict.fun | 48 | 1.0¢ | 2.0¢ |
| Sports | Polymarket–Predict.fun | 92 | 1.0¢ | 2.0¢ |
| Sports | Predict.fun–Hyperliquid | 34 | 0.6¢ | 1.4¢ |
| Crypto | Polymarket–Predict.fun | 44 | 1.0¢ | 5.8¢ |
| Economics & Finance | Polymarket–Predict.fun | 27 | 0.8¢ | 4.0¢ |
| Tech & Science | Polymarket–Predict.fun | 41 | 2.0¢ | 6.0¢ |
| Other | Polymarket–Predict.fun | 7 | 0.2¢ | 2.7¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| M15 Antalya: Raffael Gasanov vs Nikita Mashtakov | Sports | Kalshi–Polymarket | 9.0¢ | 3 |
| Counter-Strike: WW Team vs LUNTIKI - Map 1 Winner | Sports | Polymarket–Predict.fun | 7.0¢ | 4 |
| Dota 2: HULIGANI vs Team Synapse - Game 1 Winner | Sports | Polymarket–Predict.fun | 7.0¢ | 9 |
| Will the average Ornn H100 rental price in December 2026 be above $2.80? | Tech & Science | Polymarket–Predict.fun | 5.8¢ | 5 |
| Will the highest temperature in Shanghai be 10°C on December 24? | Tech & Science | Polymarket–Predict.fun | 5.0¢ | 3 |
| Will Anthropic have a #1 AI model by December 31, 2026? | Economics & Finance | Polymarket–Predict.fun | 4.0¢ | 13 |
| Will 4 Jensen Huang affairs be reported by December 31? | Tech & Science | Polymarket–Predict.fun | 4.0¢ | 3 |
| Variational FDV above $800M one day after launch? | Crypto | Polymarket–Predict.fun | 3.9¢ | 5 |

## Sports around game time

Games that started 6 to 30 hours ago: 279 of 429 pairs traded on both venues in the same minute, 11,728 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 4.0¢; before the start the 90th percentile was 2.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 115 | 7,779 | 1.0¢ | 3.0¢ |
| Polymarket–Predict.fun | 164 | 3,949 | 1.0¢ | 5.0¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Dota 2: Kalmychata vs Spirit Academy (BO3) - EPL Masters Group B | Polymarket–Predict.fun | 16¢ | 33¢ | 14 |
| Dota 2: Kalmychata vs Spirit Academy - Game 2 Winner | Polymarket–Predict.fun | 8.0¢ | 18¢ | 13 |
| Dota 2: Team Lynx vs Legends Gaming - Game 2 Winner | Polymarket–Predict.fun | 5.0¢ | 48¢ | 22 |
| Dota 2: NS Club vs Daxak Club - Game 2 Winner | Polymarket–Predict.fun | 4.9¢ | 19¢ | 14 |
| Dota 2: NS Club vs Rostik999 Club (BO3) - Winline Star Series Group B | Polymarket–Predict.fun | 4.0¢ | 19¢ | 12 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 23 of 40 | $99.24 |
| Elections & Politics | Predict.fun | 40 | 2 of 40 | $5.91 |
| Sports | Kalshi | 13 | 8 of 13 | $1,056 |
| Sports | Polymarket | 34 | 15 of 34 | $93.45 |
| Sports | Predict.fun | 31 | 10 of 31 | $99.12 |
| Sports | Hyperliquid | 2 | 2 of 2 | $102,896 |
| Crypto | Polymarket | 40 | 7 of 40 | $574 |
| Crypto | Predict.fun | 40 | 4 of 40 | $166 |
| Economics & Finance | Polymarket | 40 | 15 of 40 | $105 |
| Economics & Finance | Predict.fun | 40 | 5 of 40 | $341 |
| Tech & Science | Polymarket | 40 | 24 of 40 | $444 |
| Tech & Science | Predict.fun | 40 | 4 of 40 | $20.67 |
| Other | Polymarket | 40 | 21 of 40 | $95.94 |
| Other | Predict.fun | 40 | 4 of 40 | $84.80 |

## Settlement

Events that started in the last seven days: 11,169 pairs have settled on both venues and 10,330 settled the same way (92%); 107 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 3 | 3 | 0 |
| Sports | 4,171 | 4,083 | 19 |
| Crypto | 5,850 | 5,103 | 0 |
| Economics & Finance | 210 | 206 | 0 |
| Tech & Science | 913 | 913 | 88 |
| Other | 22 | 22 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 1,762 | 1,751 |
| Polymarket | 10,693 | 10,587 |
| Predict.fun | 10,096 | 10,006 |
| Hyperliquid | 1 | 0 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Oleksii Krutykh wins | Hersonissos 5: Oleksii Krutykh vs Alexander Vasilev | kalshi + predictfun | 0.78 | 0.5 |
| Nicolas Jarry wins | Bogota 2: Nicolas Jarry vs Felipe Meligeni Alves | kalshi + predictfun | 0.54 | 0.5 |
| Rise Esports wins | Counter-Strike: Rise Esports vs TravaMonaco (BO3) - CCT Europe Contenders #12 Playoffs | kalshi + predictfun | 0.3 | 0.5 |
| Honor of Kings: FPT Polytechnic vs ONE Team - Game 4 Winner | Honor of Kings: FPT Polytechnic vs ONE Team - Game 4 Winner | polymarket + predictfun | 0.67 | 0.5 |
| Counter-Strike: ENCELADE vs Y23 - Map 2 Winner | Counter-Strike: ENCELADE vs Y23 - Map 2 Winner | polymarket + predictfun | 0.61 | 0.5 |
| Counter-Strike: ENCELADE vs Y23 (BO3) - CCT Europe Contenders #12 Playoffs | Counter-Strike: ENCELADE vs Y23 (BO3) - CCT Europe Contenders #12 Playoffs | polymarket + predictfun | 0.64 | 0.5 |
| Counter-Strike: ENCELADE vs Y23 - Map 1 Winner | Counter-Strike: ENCELADE vs Y23 - Map 1 Winner | polymarket + predictfun | 0.61 | 0.5 |
| Games Total: O/U 2.5 | Games Total: O/U 2.5 | polymarket + predictfun | 0.42 | 0.5 |
| WBT Academy wins | Counter-Strike: WBT Academy vs Inner Circle Academy (BO3) - ESL Challenger League Europe Finals Playoffs | kalshi + predictfun | 0.61 | 0.5 |
| Dota 2: Dawn Bulls vs MODUS - Game 2 Winner | Dota 2: Dawn Bulls vs MODUS - Game 2 Winner | polymarket + predictfun | 0.4 | 0.5 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (248) is Sports.
- 801 pairs carry a different category on each side (169 of them point to different divisions); for example "Will the 10-year Treasury yield dip below 3.5% before 2027?" is Politics on Polymarket and Finance on Predict.fun; "Will Bloomberg IPO by December 31, 2026?" is Tech on Polymarket and Finance on Predict.fun; "Will the U.S. confirm that aliens exist before 2027?" is Science and Technology on Kalshi and Politics on Polymarket.
- 83 Kalshi–Hyperliquid pairs are matched across different dates; for example "NBA Regular Season: New Orleans Pelicans v Oklahoma City Thunder" and "Oklahoma City wins" (Kalshi 2026-12-23, Hyperliquid 2027-03-23).
- 83 Polymarket–Hyperliquid pairs are matched across different dates; for example "NBA Regular Season: New Orleans Pelicans v Oklahoma City Thunder" and "Thunder vs. Pelicans" (Polymarket 2026-12-23, Hyperliquid 2027-03-23).
- 3 Kalshi–Polymarket pairs are matched across different start times; for example "GPK Club wins" and "Dota 2: GPK Club vs Stariy Bog Club (BO3) - Winline Star Series Group A" (Kalshi 2026-12-21 16:00Z, Polymarket 2026-12-23 16:00Z).
- 648 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 2,196 of 3,627 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.
- No resolutions came back for Hyperliquid (1 markets whose events started 6 hours to 7 days before the report).

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
