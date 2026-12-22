# Kairos cross-venue report, 2026-12-22

Generated 2026-12-22 18:49 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 876 | 485 | 0 of 248 | 0.4¢ (16 pairs) | 3 of 3 |
| Sports | 1,089 | 860 | 1 of 553 | 1.0¢ (382 pairs) | 4,312 of 4,398 |
| Crypto | 1,231 | 1,231 | 0 of 347 | 2.0¢ (26 pairs) | 5,101 of 5,850 |
| Economics & Finance | 411 | 365 | 0 of 227 | 1.0¢ (19 pairs) | 206 of 212 |
| Tech & Science | 682 | 680 | 0 of 228 | 2.0¢ (44 pairs) | 934 of 934 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 307 pairs fall outside the six divisions (Culture 307, Entertainment 140, Science and Technology 1).

## Pairs

Kairos listed 4,596 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 3,787 (82%), 69 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 485 of 486 |
| Elections & Politics | Kalshi–Polymarket | 0 of 202 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 188 |
| Sports | Polymarket–Predict.fun | 416 of 416 |
| Sports | Kalshi–Polymarket | 278 of 281 |
| Sports | Kalshi–Predict.fun | 113 of 144 |
| Sports | Kalshi–Hyperliquid | 0 of 84 |
| Sports | Polymarket–Hyperliquid | 0 of 84 |
| Sports | Predict.fun–Hyperliquid | 53 of 80 |
| Crypto | Polymarket–Predict.fun | 1,231 of 1,231 |
| Economics & Finance | Polymarket–Predict.fun | 365 of 365 |
| Economics & Finance | Kalshi–Polymarket | 0 of 23 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 23 |
| Tech & Science | Polymarket–Predict.fun | 680 of 680 |
| Tech & Science | Kalshi–Polymarket | 0 of 1 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 166 of 166 |
| Other | Kalshi–Polymarket | 0 of 74 |
| Other | Kalshi–Predict.fun | 0 of 67 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 579 |
| different dates | 169 |
| could not confirm both markets ask about the same team | 29 |
| could not line up the outcomes | 28 |
| different start times | 2 |
| could not tell which outcome is the Kalshi YES outcome | 1 |
| Polymarket market not found | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 248 | 197 | 13 | 0 |
| Sports | 278 | 2 | 1 | 275 | 66 | 8 | 0 |
| Crypto | 0 | 0 | 0 | 347 | 185 | 5 | 0 |
| Economics & Finance | 0 | 0 | 0 | 227 | 165 | 12 | 0 |
| Tech & Science | 0 | 0 | 0 | 228 | 193 | 6 | 0 |
| Other | 0 | 0 | 0 | 39 | 31 | 6 | 1 |

Not priced: no Predict.fun trades yet 2,089; no live quotes for Hyperliquid yet 53; polymarket market not found 3.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Other | Polymarket–Predict.fun | Will Inde Navarrette win Best Supporting Actress at the 99th Academy Awards? | Will Inde Navarrette win Best Actress at the 99th Academy Awards? | YES on A + NO on B | 100.0 | $2.1859 | Kairos fee quotes | 2027-07-01 |
| Sports | Kalshi–Polymarket | Miroslav Morozov wins | M15 Antalya: Miroslav Morozov vs Arda Azkara | NO on A + YES on B | 0.04 | $0.0001 | order books | 2026-12-30 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 16 | 48 | 0.4¢ | 2.2¢ | 12% |
| Sports | 382 | 2,068 | 1.0¢ | 2.0¢ | 17% |
| Crypto | 26 | 68 | 2.0¢ | 6.8¢ | 57% |
| Economics & Finance | 19 | 45 | 1.0¢ | 2.4¢ | 27% |
| Tech & Science | 44 | 80 | 2.0¢ | 8.0¢ | 52% |
| Other | 6 | 22 | 0.2¢ | 1.7¢ | 9% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 16 | 0.4¢ | 2.2¢ |
| Sports | Kalshi–Polymarket | 160 | 1.0¢ | 2.0¢ |
| Sports | Kalshi–Predict.fun | 62 | 1.0¢ | 2.0¢ |
| Sports | Polymarket–Predict.fun | 122 | 1.0¢ | 2.0¢ |
| Sports | Predict.fun–Hyperliquid | 38 | 0.7¢ | 1.4¢ |
| Crypto | Polymarket–Predict.fun | 26 | 2.0¢ | 6.8¢ |
| Economics & Finance | Polymarket–Predict.fun | 19 | 1.0¢ | 2.4¢ |
| Tech & Science | Polymarket–Predict.fun | 44 | 2.0¢ | 8.0¢ |
| Other | Polymarket–Predict.fun | 6 | 0.2¢ | 1.7¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Counter-Strike: Team Solo vs Team Aunkere (BO3) - BetBoom Streamers Battle Playoffs | Sports | Kalshi–Predict.fun | 6.0¢ | 3 |
| Dota 2: HULIGANI vs Team Synapse (BO3) - EPL Masters Group A | Sports | Polymarket–Predict.fun | 5.0¢ | 7 |
| Will Bitcoin dip to $40,000 in December? | Crypto | Polymarket–Predict.fun | 4.1¢ | 3 |
| Base FDV above $1B one day after launch? | Crypto | Polymarket–Predict.fun | 3.4¢ | 3 |
| Will Variational launch a token by December 31, 2026? | Crypto | Polymarket–Predict.fun | 3.1¢ | 13 |
| Will Anthropic have a #1 AI model by December 31, 2026? | Economics & Finance | Polymarket–Predict.fun | 2.4¢ | 5 |
| Will OpenAI have the best AI model at the end of December 2026? | Tech & Science | Polymarket–Predict.fun | 2.3¢ | 6 |
| Counter-Strike: Team Solo vs Team Aunkere (BO3) - BetBoom Streamers Battle Playoffs | Sports | Kalshi–Polymarket | 2.0¢ | 4 |

## Sports around game time

Games that started 6 to 30 hours ago: 246 of 393 pairs traded on both venues in the same minute, 13,326 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 3.0¢; before the start the 90th percentile was 2.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 101 | 8,578 | 1.0¢ | 3.0¢ |
| Polymarket–Predict.fun | 145 | 4,748 | 1.0¢ | 4.0¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Dota 2: Eclipse vs V - Game 1 Winner | Polymarket–Predict.fun | 7.5¢ | 17¢ | 23 |
| Dota 2: Troll Division vs V - Game 1 Winner | Polymarket–Predict.fun | 6.0¢ | 17¢ | 13 |
| Valorant: Eternal Fire vs Pcific Esports - Map 1 Winner | Polymarket–Predict.fun | 5.1¢ | 30¢ | 33 |
| Dota 2: Stariy Bog Club vs Recrent Club (BO3) - Winline Star Series Group A | Polymarket–Predict.fun | 4.0¢ | 22¢ | 13 |
| Dota 2: Team Synapse vs Team Lynx (BO3) - Esports Pro Circuit Seed Stage Group A | Polymarket–Predict.fun | 4.0¢ | 9.0¢ | 42 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 23 of 40 | $230 |
| Elections & Politics | Predict.fun | 40 | 1 of 40 | $447 |
| Sports | Kalshi | 23 | 20 of 23 | $1,996 |
| Sports | Polymarket | 30 | 23 of 30 | $515 |
| Sports | Predict.fun | 25 | 14 of 25 | $292 |
| Sports | Hyperliquid | 2 | 2 of 2 | $5,636 |
| Crypto | Polymarket | 40 | 5 of 40 | $304 |
| Crypto | Predict.fun | 40 | 4 of 40 | $129 |
| Economics & Finance | Polymarket | 40 | 14 of 40 | $19.98 |
| Economics & Finance | Predict.fun | 40 | 5 of 40 | $43.43 |
| Tech & Science | Polymarket | 40 | 31 of 40 | $426 |
| Tech & Science | Predict.fun | 40 | 5 of 40 | $23.27 |
| Other | Polymarket | 40 | 24 of 40 | $172 |
| Other | Predict.fun | 40 | 0 of 40 | – |

## Settlement

Events that started in the last seven days: 11,420 pairs have settled on both venues and 10,579 settled the same way (93%); 106 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 3 | 3 | 0 |
| Sports | 4,398 | 4,312 | 18 |
| Crypto | 5,850 | 5,101 | 0 |
| Economics & Finance | 212 | 206 | 0 |
| Tech & Science | 934 | 934 | 88 |
| Other | 23 | 23 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 1,885 | 1,884 |
| Polymarket | 10,956 | 10,852 |
| Predict.fun | 10,210 | 10,110 |
| Hyperliquid | 1 | 0 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Leo Raquillet wins | Hersonissos 5: Leo Raquillet vs Yshai Oliel | kalshi + predictfun | 0.67 | 0.5 |
| Oleksii Krutykh wins | Hersonissos 5: Oleksii Krutykh vs Alexander Vasilev | kalshi + predictfun | 0.78 | 0.5 |
| Nicolas Jarry wins | Bogota 2: Nicolas Jarry vs Felipe Meligeni Alves | kalshi + predictfun | 0.54 | 0.5 |
| Rise Esports wins | Counter-Strike: Rise Esports vs TravaMonaco (BO3) - CCT Europe Contenders #12 Playoffs | kalshi + predictfun | 0.3 | 0.5 |
| Valorant: Pcific Esports vs Fire Flux Esports - Map 4 Winner | Valorant: Pcific Esports vs Fire Flux Esports - Map 4 Winner | polymarket + predictfun | 0.57 | 0.5 |
| Honor of Kings: FPT Polytechnic vs ONE Team - Game 4 Winner | Honor of Kings: FPT Polytechnic vs ONE Team - Game 4 Winner | polymarket + predictfun | 0.67 | 0.5 |
| Gold Up or Down - December 15, 8:30PM-8:45PM ET | Gold Up or Down - December 15, 8:30PM-8:45PM ET | polymarket + predictfun | 0.0 | 1.0 |
| Ethereum Up or Down - December 15, 1:45PM-1:50PM ET | Ethereum Up or Down - December 15, 1:45PM-1:50PM ET | polymarket + predictfun | 0.0 | 1.0 |
| Bitcoin Up or Down - December 15, 1:45PM-1:50PM ET | Bitcoin Up or Down - December 15, 1:45PM-1:50PM ET | polymarket + predictfun | 0.0 | 1.0 |
| BNB Up or Down - December 15, 1:45PM-1:50PM ET | BNB Up or Down - December 15, 1:45PM-1:50PM ET | polymarket + predictfun | 0.0 | 1.0 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (248) is Sports.
- 799 pairs carry a different category on each side (165 of them point to different divisions); for example "US national Bitcoin reserve before 2027?" is Politics on Polymarket and Crypto on Predict.fun; "Will the 10-year Treasury yield dip below 3.5% before 2027?" is Politics on Polymarket and Finance on Predict.fun; "Will Bloomberg IPO by December 31, 2026?" is Tech on Polymarket and Finance on Predict.fun.
- 84 Kalshi–Hyperliquid pairs are matched across different dates; for example "NBA Regular Season: Oklahoma City Thunder v Detroit Pistons" and "Detroit wins" (Kalshi 2026-12-22, Hyperliquid 2027-03-22).
- 84 Polymarket–Hyperliquid pairs are matched across different dates; for example "NBA Regular Season: Oklahoma City Thunder v Detroit Pistons" and "Pistons vs. Thunder" (Polymarket 2026-12-22, Hyperliquid 2027-03-22).
- 2 Kalshi–Polymarket pairs are matched across different start times; for example "GPK Club wins" and "Dota 2: GPK Club vs Stariy Bog Club (BO3) - Winline Star Series Group A" (Kalshi 2026-12-21 16:00Z, Polymarket 2026-12-23 16:00Z).
- 638 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 2,089 of 3,509 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.
- No resolutions came back for Hyperliquid (1 markets whose events started 6 hours to 7 days before the report).

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
