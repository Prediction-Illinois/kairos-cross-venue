# Kairos cross-venue report, 2026-12-24

Generated 2026-12-24 18:22 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 876 | 485 | 0 of 251 | 1.2¢ (20 pairs) | – |
| Sports | 1,918 | 1,378 | 0 of 854 | 1.0¢ (390 pairs) | 3,599 of 3,684 |
| Crypto | 1,228 | 1,228 | 0 of 332 | 1.3¢ (43 pairs) | 5,117 of 5,850 |
| Economics & Finance | 369 | 323 | 0 of 227 | 1.0¢ (20 pairs) | 207 of 210 |
| Tech & Science | 682 | 680 | 0 of 241 | 2.0¢ (64 pairs) | 913 of 913 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 307 pairs fall outside the six divisions (Culture 307, Entertainment 140, Science and Technology 1).

## Pairs

Kairos listed 5,380 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 4,260 (79%), 86 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 485 of 486 |
| Elections & Politics | Kalshi–Polymarket | 0 of 202 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 188 |
| Sports | Polymarket–Predict.fun | 741 of 741 |
| Sports | Kalshi–Polymarket | 224 of 533 |
| Sports | Kalshi–Predict.fun | 310 of 363 |
| Sports | Kalshi–Hyperliquid | 18 of 94 |
| Sports | Polymarket–Hyperliquid | 19 of 94 |
| Sports | Predict.fun–Hyperliquid | 66 of 93 |
| Crypto | Polymarket–Predict.fun | 1,228 of 1,228 |
| Economics & Finance | Polymarket–Predict.fun | 323 of 323 |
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
| not a sports market; questions not compared | 887 |
| different dates | 150 |
| could not confirm both markets ask about the same team | 54 |
| could not line up the outcomes | 28 |
| Polymarket market not found | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 251 | 203 | 12 | 0 |
| Sports | 224 | 0 | 0 | 630 | 252 | 7 | 0 |
| Crypto | 0 | 0 | 0 | 332 | 193 | 5 | 0 |
| Economics & Finance | 0 | 0 | 0 | 227 | 163 | 11 | 0 |
| Tech & Science | 0 | 0 | 0 | 241 | 206 | 9 | 0 |
| Other | 0 | 0 | 0 | 40 | 33 | 6 | 1 |

Not priced: no Predict.fun trades yet 2,212; no live quotes for Hyperliquid yet 103.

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
| Elections & Politics | 20 | 47 | 1.2¢ | 2.5¢ | 21% |
| Sports | 390 | 1,843 | 1.0¢ | 3.0¢ | 22% |
| Crypto | 43 | 87 | 1.3¢ | 6.1¢ | 46% |
| Economics & Finance | 20 | 49 | 1.0¢ | 5.0¢ | 33% |
| Tech & Science | 64 | 139 | 2.0¢ | 7.6¢ | 58% |
| Other | 3 | 10 | 0.1¢ | 0.8¢ | 10% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 20 | 1.2¢ | 2.5¢ |
| Sports | Kalshi–Hyperliquid | 13 | 0.8¢ | 2.1¢ |
| Sports | Kalshi–Polymarket | 116 | 1.0¢ | 2.3¢ |
| Sports | Kalshi–Predict.fun | 83 | 1.0¢ | 4.2¢ |
| Sports | Polymarket–Hyperliquid | 15 | 0.5¢ | 0.9¢ |
| Sports | Polymarket–Predict.fun | 115 | 1.0¢ | 3.0¢ |
| Sports | Predict.fun–Hyperliquid | 48 | 0.9¢ | 3.6¢ |
| Crypto | Polymarket–Predict.fun | 43 | 1.3¢ | 6.1¢ |
| Economics & Finance | Polymarket–Predict.fun | 20 | 1.0¢ | 5.0¢ |
| Tech & Science | Polymarket–Predict.fun | 64 | 2.0¢ | 7.6¢ |
| Other | Polymarket–Predict.fun | 3 | 0.1¢ | 0.8¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Will the average Ornn H200 rental price in December 2026 be above $5.50? | Tech & Science | Polymarket–Predict.fun | 12¢ | 3 |
| Counter-Strike: Team Aunkere vs Team Shadowkek (BO3) - BetBoom Streamers Battle Playoffs | Sports | Polymarket–Predict.fun | 6.4¢ | 3 |
| Cavaliers vs. Celtics | Sports | Kalshi–Predict.fun | 6.0¢ | 5 |
| NBA Regular Season: Boston Celtics v Cleveland Cavaliers | Sports | Predict.fun–Hyperliquid | 4.9¢ | 6 |
| Will the highest temperature in Shenzhen be 19°C on December 25? | Tech & Science | Polymarket–Predict.fun | 4.0¢ | 5 |
| Will Variational launch a token by December 31, 2026? | Crypto | Polymarket–Predict.fun | 3.5¢ | 22 |
| Will the highest temperature in Shenzhen be 18°C on December 25? | Tech & Science | Polymarket–Predict.fun | 2.9¢ | 4 |
| Will Anthropic have a #1 AI model by December 31, 2026? | Economics & Finance | Polymarket–Predict.fun | 2.8¢ | 6 |

## Sports around game time

Games that started 6 to 30 hours ago: 171 of 262 pairs traded on both venues in the same minute, 11,117 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 3.0¢; before the start the 90th percentile was 1.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 79 | 7,063 | 1.0¢ | 3.0¢ |
| Kalshi–Predict.fun | 1 | 11 | 3.0¢ | 7.0¢ |
| Polymarket–Predict.fun | 91 | 4,043 | 1.0¢ | 3.8¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Counter-Strike: Team Solo vs Team OverDrive - Map 1 Winner | Polymarket–Predict.fun | 7.2¢ | 19¢ | 11 |
| Dota 2: Cooman Club vs Rostik999 Club - Game 1 Winner | Polymarket–Predict.fun | 5.9¢ | 15¢ | 13 |
| KHL: Neftekhimik Nizhnekamsk vs. Salavat Yulaev Ufa | Kalshi–Polymarket | 5.0¢ | 10¢ | 10 |
| KHL: Severstal Cherepovets vs. Avangard Omsk | Kalshi–Polymarket | 4.0¢ | 10¢ | 22 |
| Dota 2: Recrent Club vs Rostikfacekid Club (BO3) - Winline Star Series Group A | Polymarket–Predict.fun | 4.0¢ | 25¢ | 14 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 21 of 40 | $552 |
| Elections & Politics | Predict.fun | 40 | 5 of 40 | $5.96 |
| Sports | Kalshi | 18 | 14 of 18 | $1,723 |
| Sports | Polymarket | 23 | 12 of 23 | $520 |
| Sports | Predict.fun | 35 | 14 of 35 | $115 |
| Sports | Hyperliquid | 4 | 4 of 4 | $30,300 |
| Crypto | Polymarket | 40 | 3 of 40 | $3.61 |
| Crypto | Predict.fun | 40 | 2 of 40 | $2,614 |
| Economics & Finance | Polymarket | 40 | 22 of 40 | $199 |
| Economics & Finance | Predict.fun | 40 | 5 of 40 | $50.33 |
| Tech & Science | Polymarket | 40 | 31 of 40 | $322 |
| Tech & Science | Predict.fun | 40 | 8 of 40 | $103 |
| Other | Polymarket | 40 | 19 of 40 | $165 |
| Other | Predict.fun | 40 | 3 of 40 | $31.34 |

## Settlement

Events that started in the last seven days: 10,679 pairs have settled on both venues and 9,858 settled the same way (92%); 92 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Sports | 3,684 | 3,599 | 4 |
| Crypto | 5,850 | 5,117 | 0 |
| Economics & Finance | 210 | 207 | 0 |
| Tech & Science | 913 | 913 | 88 |
| Other | 22 | 22 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 1,572 | 1,572 |
| Polymarket | 10,195 | 10,105 |
| Predict.fun | 9,774 | 9,683 |
| Hyperliquid | 1 | 0 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Nicolas Jarry wins | Bogota 2: Nicolas Jarry vs Felipe Meligeni Alves | kalshi + predictfun | 0.54 | 0.5 |
| Honor of Kings: FPT Polytechnic vs ONE Team - Game 4 Winner | Honor of Kings: FPT Polytechnic vs ONE Team - Game 4 Winner | polymarket + predictfun | 0.67 | 0.5 |
| WBT Academy wins | Counter-Strike: WBT Academy vs Inner Circle Academy (BO3) - ESL Challenger League Europe Finals Playoffs | kalshi + predictfun | 0.61 | 0.5 |
| Dota 2: HULIGANI vs Team Synapse (BO3) - EPL Masters Group A | Dota 2: HULIGANI vs Team Synapse (BO3) - EPL Masters Group A | polymarket + predictfun | 0.69 | 0.5 |
| Dota 2: HULIGANI vs Team Synapse - Game 2 Winner | Dota 2: HULIGANI vs Team Synapse - Game 2 Winner | polymarket + predictfun | 0.61 | 0.5 |
| Game Handicap: HULIGANI (-1.5) vs Team Synapse (+1.5) | Game Handicap: HULIGANI (-1.5) vs Team Synapse (+1.5) | polymarket + predictfun | 0.4 | 0.5 |
| Games Total: O/U 2.5 | Games Total: O/U 2.5 | polymarket + predictfun | 0.47 | 0.5 |
| Dota 2: HULIGANI vs Team Synapse - Game 1 Winner | Dota 2: HULIGANI vs Team Synapse - Game 1 Winner | polymarket + predictfun | 0.67 | 0.5 |
| Dawn Bulls wins | Dota 2: Dawn Bulls vs Yellow Submarine (BO3) - EPL Masters Group B | kalshi + polymarket | 0.28 | 0.25 |
| Games Total: O/U 2.5 | Games Total: O/U 2.5 | polymarket + predictfun | 0.44 | 0.5 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (281) is Sports.
- 802 pairs carry a different category on each side (166 of them point to different divisions); for example "Ledger IPO closing market cap above $1B?" is Crypto on Polymarket and Finance on Predict.fun; "US national Bitcoin reserve before 2027?" is Politics on Polymarket and Crypto on Predict.fun; "Will the 10-year Treasury yield dip below 3.5% before 2027?" is Politics on Polymarket and Finance on Predict.fun.
- 75 Kalshi–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: Philadelphia Eagles v Houston Texans" and "Houston wins" (Kalshi 2026-12-24, Hyperliquid 2027-03-24).
- 75 Polymarket–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: Philadelphia Eagles v Houston Texans" and "Texans vs. Eagles" (Polymarket 2026-12-24, Hyperliquid 2027-03-24).
- 970 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 2,212 of 3,999 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.
- No resolutions came back for Hyperliquid (1 markets whose events started 6 hours to 7 days before the report).

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
