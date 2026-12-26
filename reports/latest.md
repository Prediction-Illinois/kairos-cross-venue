# Kairos cross-venue report, 2026-12-26

Generated 2026-12-26 17:24 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 870 | 479 | 0 of 249 | 0.6¢ (10 pairs) | 7 of 7 |
| Sports | 2,076 | 1,530 | 0 of 993 | 1.0¢ (378 pairs) | 2,557 of 2,612 |
| Crypto | 1,228 | 1,228 | 0 of 301 | 1.0¢ (37 pairs) | 5,134 of 5,850 |
| Economics & Finance | 367 | 321 | 0 of 225 | 0.9¢ (11 pairs) | 165 of 169 |
| Tech & Science | 688 | 686 | 0 of 235 | 2.0¢ (37 pairs) | 836 of 836 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 299 pairs fall outside the six divisions (Culture 299, Entertainment 140, Science and Technology 1).

## Pairs

Kairos listed 5,528 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 4,402 (80%), 83 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 479 of 480 |
| Elections & Politics | Kalshi–Polymarket | 0 of 202 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 188 |
| Sports | Polymarket–Predict.fun | 786 of 786 |
| Sports | Kalshi–Polymarket | 313 of 624 |
| Sports | Kalshi–Predict.fun | 327 of 399 |
| Sports | Polymarket–Hyperliquid | 19 of 93 |
| Sports | Predict.fun–Hyperliquid | 67 of 92 |
| Sports | Kalshi–Hyperliquid | 18 of 82 |
| Crypto | Polymarket–Predict.fun | 1,228 of 1,228 |
| Economics & Finance | Polymarket–Predict.fun | 321 of 321 |
| Economics & Finance | Kalshi–Polymarket | 0 of 23 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 23 |
| Tech & Science | Polymarket–Predict.fun | 686 of 686 |
| Tech & Science | Kalshi–Polymarket | 0 of 1 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 158 of 158 |
| Other | Kalshi–Polymarket | 0 of 74 |
| Other | Kalshi–Predict.fun | 0 of 67 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 887 |
| different dates | 137 |
| could not confirm both markets ask about the same team | 73 |
| could not line up the outcomes | 26 |
| different start times | 2 |
| Polymarket market not found | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 249 | 199 | 11 | 0 |
| Sports | 313 | 1 | 0 | 680 | 302 | 11 | 0 |
| Crypto | 0 | 0 | 0 | 301 | 198 | 5 | 0 |
| Economics & Finance | 0 | 0 | 0 | 225 | 169 | 11 | 0 |
| Tech & Science | 0 | 0 | 0 | 235 | 195 | 7 | 0 |
| Other | 0 | 0 | 0 | 40 | 30 | 5 | 1 |

Not priced: no Predict.fun trades yet 2,254; no live quotes for Hyperliquid yet 104; polymarket market not found 1.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Other | Polymarket–Predict.fun | Will Inde Navarrette win Best Supporting Actress at the 99th Academy Awards? | Will Inde Navarrette win Best Actress at the 99th Academy Awards? | YES on A + NO on B | 100.0 | $2.1859 | Kairos fee quotes | 2027-07-01 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 10 | 38 | 0.6¢ | 2.0¢ | 8% |
| Sports | 378 | 2,721 | 1.0¢ | 2.0¢ | 14% |
| Crypto | 37 | 56 | 1.0¢ | 6.9¢ | 38% |
| Economics & Finance | 11 | 28 | 0.9¢ | 4.8¢ | 29% |
| Tech & Science | 37 | 60 | 2.0¢ | 4.8¢ | 57% |
| Other | 4 | 8 | 0.2¢ | 2.4¢ | 12% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 10 | 0.6¢ | 2.0¢ |
| Sports | Kalshi–Hyperliquid | 10 | 0.8¢ | 1.4¢ |
| Sports | Kalshi–Polymarket | 115 | 1.0¢ | 2.0¢ |
| Sports | Kalshi–Predict.fun | 69 | 1.0¢ | 2.0¢ |
| Sports | Polymarket–Hyperliquid | 13 | 0.4¢ | 1.1¢ |
| Sports | Polymarket–Predict.fun | 125 | 1.0¢ | 2.0¢ |
| Sports | Predict.fun–Hyperliquid | 46 | 0.6¢ | 1.4¢ |
| Crypto | Polymarket–Predict.fun | 37 | 1.0¢ | 6.9¢ |
| Economics & Finance | Polymarket–Predict.fun | 11 | 0.9¢ | 4.8¢ |
| Tech & Science | Polymarket–Predict.fun | 37 | 2.0¢ | 4.8¢ |
| Other | Polymarket–Predict.fun | 4 | 0.2¢ | 2.4¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Counter-Strike: Wept Xyloid Melancholy vs Beast Gaming (BO3) - VOID Masters Group B | Sports | Kalshi–Polymarket | 4.0¢ | 6 |
| Rockets vs. Lakers | Sports | Kalshi–Polymarket | 4.0¢ | 3 |
| W15 Antalya: Andreea Prisacariu vs Sara Victoria Balan | Sports | Kalshi–Polymarket | 4.0¢ | 3 |
| Bitcoin Up or Down on December 27? | Crypto | Polymarket–Predict.fun | 3.0¢ | 3 |
| Variational FDV above $800M one day after launch? | Crypto | Polymarket–Predict.fun | 2.4¢ | 3 |
| Will OpenAI's IPO valuation be less than $1T? | Economics & Finance | Polymarket–Predict.fun | 2.2¢ | 6 |
| Will Satoshi move any Bitcoin by June 30, 2027? | Crypto | Polymarket–Predict.fun | 2.0¢ | 3 |
| Will 4 Jensen Huang affairs be reported by December 31? | Tech & Science | Polymarket–Predict.fun | 2.0¢ | 6 |

## Sports around game time

Games that started 6 to 30 hours ago: 141 of 256 pairs traded on both venues in the same minute, 8,560 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 3.1¢; before the start the 90th percentile was 2.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 39 | 4,597 | 1.0¢ | 3.0¢ |
| Polymarket–Predict.fun | 102 | 3,963 | 1.0¢ | 4.0¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Dota 2: Team Lynx vs Pandilo Brothers (BO3) - Esports Pro Circuit Seed Stage Group A | Polymarket–Predict.fun | 14¢ | 29¢ | 10 |
| Counter-Strike: Beast Gaming vs The Huns Esports (BO3) - VOID Masters Group B | Polymarket–Predict.fun | 13¢ | 17¢ | 19 |
| Dota 2: Rostikfacekid Club vs Stariy Bog Club - Game 1 Winner | Polymarket–Predict.fun | 6.2¢ | 23¢ | 10 |
| Counter-Strike: Lunacy Team vs JUMBO TEAM (BO3) - GLuck Community RAVE Playoffs | Polymarket–Predict.fun | 6.0¢ | 9.9¢ | 12 |
| Dota 2: Zero Tenacity vs Monaspa - Game 1 Winner | Polymarket–Predict.fun | 4.0¢ | 9.0¢ | 14 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 16 of 40 | $1,671 |
| Elections & Politics | Predict.fun | 40 | 4 of 40 | $2.60 |
| Sports | Kalshi | 15 | 10 of 15 | $960 |
| Sports | Polymarket | 32 | 15 of 32 | $95.44 |
| Sports | Predict.fun | 31 | 9 of 31 | $51.83 |
| Sports | Hyperliquid | 2 | 1 of 2 | $1,637 |
| Crypto | Polymarket | 40 | 3 of 40 | $5.14 |
| Crypto | Predict.fun | 40 | 2 of 40 | $96.67 |
| Economics & Finance | Polymarket | 40 | 13 of 40 | $178 |
| Economics & Finance | Predict.fun | 40 | 1 of 40 | $10.47 |
| Tech & Science | Polymarket | 40 | 31 of 40 | $302 |
| Tech & Science | Predict.fun | 40 | 6 of 40 | $36.81 |
| Other | Polymarket | 40 | 25 of 40 | $109 |
| Other | Predict.fun | 40 | 0 of 40 | – |

## Settlement

Events that started in the last seven days: 9,496 pairs have settled on both venues and 8,721 settled the same way (92%); 31 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 7 | 7 | 0 |
| Sports | 2,612 | 2,557 | 9 |
| Crypto | 5,850 | 5,134 | 0 |
| Economics & Finance | 169 | 165 | 0 |
| Tech & Science | 836 | 836 | 22 |
| Other | 22 | 22 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 1,175 | 1,175 |
| Polymarket | 9,039 | 9,009 |
| Predict.fun | 8,839 | 8,814 |
| Hyperliquid | 1 | 1 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Dota 2: HULIGANI vs Team Synapse (BO3) - EPL Masters Group A | Dota 2: HULIGANI vs Team Synapse (BO3) - EPL Masters Group A | polymarket + predictfun | 0.69 | 0.5 |
| Dota 2: HULIGANI vs Team Synapse - Game 2 Winner | Dota 2: HULIGANI vs Team Synapse - Game 2 Winner | polymarket + predictfun | 0.61 | 0.5 |
| Game Handicap: HULIGANI (-1.5) vs Team Synapse (+1.5) | Game Handicap: HULIGANI (-1.5) vs Team Synapse (+1.5) | polymarket + predictfun | 0.4 | 0.5 |
| Games Total: O/U 2.5 | Games Total: O/U 2.5 | polymarket + predictfun | 0.47 | 0.5 |
| Dota 2: HULIGANI vs Team Synapse - Game 1 Winner | Dota 2: HULIGANI vs Team Synapse - Game 1 Winner | polymarket + predictfun | 0.67 | 0.5 |
| Monaspa wins | Dota 2: Monaspa vs Team Synapse (BO3) - CIS Battle Group Stage | kalshi + predictfun | 0.67 | 0.5 |
| Team Synapse wins | Dota 2: Team Synapse vs casinOK (BO3) - EPL Masters Group A | kalshi + predictfun | 0.41 | 0.5 |
| LAG Gaming wins | Counter-Strike: LAG Gaming vs kairo (BO3) - ESEA North American Finals Playoffs | kalshi + predictfun | 0.79 | 0.5 |
| Valorant: Sentinels vs 100 Thieves (BO3) - SEN City Classic Group  Stage | Valorant: Sentinels vs 100 Thieves (BO3) - SEN City Classic Group Stage | polymarket + predictfun | 0.0 | 0.0 |
| EXODIA wins | Counter-Strike: EXODIA vs FarmVille (BO3) - ESEA North American Finals Playoffs | kalshi + predictfun | 0.4 | 0.5 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (267) is Sports.
- 778 pairs carry a different category on each side (159 of them point to different divisions); for example "Will Bloomberg IPO by December 31, 2026?" is Tech on Polymarket and Finance on Predict.fun; "Will the U.S. confirm that aliens exist before 2027?" is Science and Technology on Kalshi and Politics on Polymarket; "Will the US confirm that aliens exist before 2027?" is Politics on Polymarket and Culture on Predict.fun.
- 74 Polymarket–Hyperliquid pairs are matched across different dates; for example "English Premier League Matchday 17: Hull City v Liverpool: Liverpool" and "Will Liverpool FC win on 2026-12-26?" (Polymarket 2026-12-26, Hyperliquid 2027-03-26).
- 63 Kalshi–Hyperliquid pairs are matched across different dates; for example "English Premier League Matchday 17: Hull City v Liverpool: Liverpool" and "Liverpool wins" (Kalshi 2026-12-26, Hyperliquid 2027-03-26).
- 2 Kalshi–Polymarket pairs are matched across different start times; for example "Kalmychata wins" and "Dota 2: Kalmychata vs Yellow Submarine (BO3) - EPL Masters Playoffs" (Kalshi 2026-12-26 13:00Z, Polymarket 2026-12-26 16:10Z).
- 987 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 2,254 of 4,052 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
