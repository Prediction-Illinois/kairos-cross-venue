# Kairos cross-venue report, 2026-12-25

Generated 2026-12-25 18:24 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 869 | 478 | 0 of 249 | 1.0¢ (13 pairs) | – |
| Sports | 1,996 | 1,444 | 0 of 902 | 0.9¢ (322 pairs) | 3,156 of 3,232 |
| Crypto | 1,228 | 1,228 | 2 of 296 | 1.4¢ (37 pairs) | 5,152 of 5,850 |
| Economics & Finance | 367 | 321 | 0 of 225 | 0.8¢ (15 pairs) | 174 of 178 |
| Tech & Science | 681 | 679 | 0 of 232 | 2.9¢ (40 pairs) | 902 of 902 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 299 pairs fall outside the six divisions (Culture 299, Entertainment 140, Science and Technology 1).

## Pairs

Kairos listed 5,440 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 4,308 (79%), 86 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 478 of 479 |
| Elections & Politics | Kalshi–Polymarket | 0 of 202 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 188 |
| Sports | Polymarket–Predict.fun | 760 of 760 |
| Sports | Kalshi–Polymarket | 271 of 581 |
| Sports | Kalshi–Predict.fun | 307 of 362 |
| Sports | Kalshi–Hyperliquid | 18 of 98 |
| Sports | Polymarket–Hyperliquid | 19 of 98 |
| Sports | Predict.fun–Hyperliquid | 69 of 97 |
| Crypto | Polymarket–Predict.fun | 1,228 of 1,228 |
| Economics & Finance | Polymarket–Predict.fun | 321 of 321 |
| Economics & Finance | Kalshi–Polymarket | 0 of 23 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 23 |
| Tech & Science | Polymarket–Predict.fun | 679 of 679 |
| Tech & Science | Kalshi–Polymarket | 0 of 1 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 158 of 158 |
| Other | Kalshi–Polymarket | 0 of 74 |
| Other | Kalshi–Predict.fun | 0 of 67 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 887 |
| different dates | 158 |
| could not confirm both markets ask about the same team | 56 |
| could not line up the outcomes | 29 |
| different start times | 1 |
| Polymarket market not found | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 249 | 195 | 11 | 0 |
| Sports | 271 | 0 | 0 | 631 | 247 | 11 | 0 |
| Crypto | 0 | 0 | 0 | 296 | 195 | 7 | 2 |
| Economics & Finance | 0 | 0 | 0 | 225 | 164 | 11 | 0 |
| Tech & Science | 0 | 0 | 0 | 232 | 196 | 5 | 0 |
| Other | 0 | 0 | 0 | 40 | 34 | 5 | 1 |

Not priced: no Predict.fun trades yet 2,258; no live quotes for Hyperliquid yet 106.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Crypto | Polymarket–Predict.fun | Ethereum Up or Down - December 25, 1:20PM-1:25PM ET | Ethereum Up or Down - December 25, 1:20PM-1:25PM ET | NO on A + YES on B | 250.0 | $247.1975 | Kairos fee quotes | 2026-12-25 |
| Crypto | Polymarket–Predict.fun | BNB Up or Down - December 25, 1:20PM-1:25PM ET | BNB Up or Down - December 25, 1:20PM-1:25PM ET | NO on A + YES on B | 250.0 | $244.9253 | Kairos fee quotes | 2026-12-25 |
| Other | Polymarket–Predict.fun | Will Inde Navarrette win Best Supporting Actress at the 99th Academy Awards? | Will Inde Navarrette win Best Actress at the 99th Academy Awards? | YES on A + NO on B | 100.0 | $2.1859 | Kairos fee quotes | 2027-07-01 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 13 | 36 | 1.0¢ | 2.1¢ | 14% |
| Sports | 322 | 2,049 | 0.9¢ | 2.0¢ | 14% |
| Crypto | 37 | 61 | 1.4¢ | 10¢ | 44% |
| Economics & Finance | 15 | 39 | 0.8¢ | 2.9¢ | 10% |
| Tech & Science | 40 | 100 | 2.9¢ | 6.0¢ | 75% |
| Other | 5 | 12 | 0.2¢ | 1.8¢ | 8% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 13 | 1.0¢ | 2.1¢ |
| Sports | Kalshi–Hyperliquid | 10 | 0.8¢ | 2.2¢ |
| Sports | Kalshi–Polymarket | 107 | 1.0¢ | 2.0¢ |
| Sports | Kalshi–Predict.fun | 53 | 1.0¢ | 2.0¢ |
| Sports | Polymarket–Hyperliquid | 12 | 0.4¢ | 0.9¢ |
| Sports | Polymarket–Predict.fun | 99 | 1.0¢ | 2.0¢ |
| Sports | Predict.fun–Hyperliquid | 41 | 0.6¢ | 1.6¢ |
| Crypto | Polymarket–Predict.fun | 37 | 1.4¢ | 10¢ |
| Economics & Finance | Polymarket–Predict.fun | 15 | 0.8¢ | 2.9¢ |
| Tech & Science | Polymarket–Predict.fun | 40 | 2.9¢ | 6.0¢ |
| Other | Polymarket–Predict.fun | 5 | 0.2¢ | 1.8¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Will Variational launch a token by December 31, 2026? | Crypto | Polymarket–Predict.fun | 4.0¢ | 5 |
| Will the highest temperature in Shenzhen be 15°C on December 26? | Tech & Science | Polymarket–Predict.fun | 4.0¢ | 4 |
| Will the highest temperature in Shanghai be 4°C on December 26? | Tech & Science | Polymarket–Predict.fun | 4.0¢ | 4 |
| Will the highest temperature in Shanghai be 3°C on December 26? | Tech & Science | Polymarket–Predict.fun | 4.0¢ | 5 |
| Warriors vs. Suns | Sports | Kalshi–Polymarket | 3.0¢ | 6 |
| Timberwolves vs. Warriors | Sports | Kalshi–Polymarket | 3.0¢ | 3 |
| Pacers vs. Nuggets | Sports | Kalshi–Polymarket | 3.0¢ | 5 |
| Bitcoin Up or Down on December 26? | Crypto | Polymarket–Predict.fun | 2.9¢ | 4 |

## Sports around game time

Games that started 6 to 30 hours ago: 161 of 237 pairs traded on both venues in the same minute, 8,033 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 4.0¢; before the start the 90th percentile was 3.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 64 | 5,462 | 1.0¢ | 4.0¢ |
| Polymarket–Predict.fun | 97 | 2,571 | 1.0¢ | 5.8¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Dota 2: Eclipse vs Troll Division - Game 1 Winner | Polymarket–Predict.fun | 5.4¢ | 16¢ | 15 |
| Counter-Strike: The Huns Esports vs Wept Xyloid Melancholy (BO3) - VOID Masters Group B | Polymarket–Predict.fun | 5.0¢ | 8.0¢ | 26 |
| Counter-Strike: Team Aunkere vs Team Shadowkek - Map 2 Winner | Polymarket–Predict.fun | 4.3¢ | 23¢ | 15 |
| KHL: Lokomotiv Yaroslavl vs. CSKA Moscow | Kalshi–Polymarket | 4.0¢ | 25¢ | 47 |
| Dota 2: Eclipse vs Troll Division - Game 2 Winner | Polymarket–Predict.fun | 4.0¢ | 11¢ | 29 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 21 of 40 | $231 |
| Elections & Politics | Predict.fun | 40 | 5 of 40 | $300 |
| Sports | Kalshi | 17 | 9 of 17 | $903 |
| Sports | Polymarket | 27 | 15 of 27 | $177 |
| Sports | Predict.fun | 31 | 9 of 31 | $76.63 |
| Sports | Hyperliquid | 5 | 5 of 5 | $104,049 |
| Crypto | Polymarket | 40 | 7 of 40 | $525 |
| Crypto | Predict.fun | 40 | 4 of 40 | $527 |
| Economics & Finance | Polymarket | 40 | 14 of 40 | $1,525 |
| Economics & Finance | Predict.fun | 40 | 5 of 40 | $6,311 |
| Tech & Science | Polymarket | 40 | 30 of 40 | $341 |
| Tech & Science | Predict.fun | 40 | 5 of 40 | $4,755 |
| Other | Polymarket | 40 | 16 of 40 | $14.09 |
| Other | Predict.fun | 40 | 2 of 40 | $20,269 |

## Settlement

Events that started in the last seven days: 10,184 pairs have settled on both venues and 9,406 settled the same way (92%); 102 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Sports | 3,232 | 3,156 | 3 |
| Crypto | 5,850 | 5,152 | 0 |
| Economics & Finance | 178 | 174 | 0 |
| Tech & Science | 902 | 902 | 99 |
| Other | 22 | 22 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 1,398 | 1,398 |
| Polymarket | 9,737 | 9,636 |
| Predict.fun | 9,436 | 9,335 |
| Hyperliquid | 1 | 0 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Nicolas Jarry wins | Bogota 2: Nicolas Jarry vs Felipe Meligeni Alves | kalshi + predictfun | 0.54 | 0.5 |
| Dota 2: HULIGANI vs Team Synapse (BO3) - EPL Masters Group A | Dota 2: HULIGANI vs Team Synapse (BO3) - EPL Masters Group A | polymarket + predictfun | 0.69 | 0.5 |
| Dota 2: HULIGANI vs Team Synapse - Game 2 Winner | Dota 2: HULIGANI vs Team Synapse - Game 2 Winner | polymarket + predictfun | 0.61 | 0.5 |
| Game Handicap: HULIGANI (-1.5) vs Team Synapse (+1.5) | Game Handicap: HULIGANI (-1.5) vs Team Synapse (+1.5) | polymarket + predictfun | 0.4 | 0.5 |
| Games Total: O/U 2.5 | Games Total: O/U 2.5 | polymarket + predictfun | 0.47 | 0.5 |
| Dota 2: HULIGANI vs Team Synapse - Game 1 Winner | Dota 2: HULIGANI vs Team Synapse - Game 1 Winner | polymarket + predictfun | 0.67 | 0.5 |
| WIMOK wins | Counter-Strike: WIMOK vs BALU TEAM (BO3) - United21 Group C | kalshi + predictfun | 0.67 | 0.0 |
| Honor of Kings: ANK Gaming vs BOOM Esports VN - Game 6 Winner | Honor of Kings: ANK Gaming vs BOOM Esports VN - Game 6 Winner | polymarket + predictfun | 0.65 | 0.5 |
| Monaspa wins | Dota 2: Monaspa vs Team Synapse (BO3) - CIS Battle Group Stage | kalshi + predictfun | 0.67 | 0.5 |
| Bitcoin Up or Down - December 18, 1:20PM-1:25PM ET | Bitcoin Up or Down - December 18, 1:20PM-1:25PM ET | polymarket + predictfun | 1.0 | 0.0 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (293) is Sports.
- 774 pairs carry a different category on each side (159 of them point to different divisions); for example "Ledger IPO closing market cap above $1B?" is Crypto on Polymarket and Finance on Predict.fun; "US national Bitcoin reserve before 2027?" is Politics on Polymarket and Crypto on Predict.fun; "Will the 10-year Treasury yield dip below 3.5% before 2027?" is Politics on Polymarket and Finance on Predict.fun.
- 79 Kalshi–Hyperliquid pairs are matched across different dates; for example "NBA Regular Season: New York Knicks v San Antonio Spurs" and "San Antonio wins" (Kalshi 2026-12-25, Hyperliquid 2027-03-25).
- 79 Polymarket–Hyperliquid pairs are matched across different dates; for example "NBA Regular Season: New York Knicks v San Antonio Spurs" and "Spurs vs. Knicks" (Polymarket 2026-12-25, Hyperliquid 2027-03-25).
- 1 Kalshi–Polymarket pairs are matched across different start times; for example "Froglings wins" and "Dota 2: Froglings vs CyberHero (BO3) - EPL Masters Playoffs" (Kalshi 2026-12-25 13:00Z, Polymarket 2026-12-25 19:00Z).
- 973 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 2,258 of 4,000 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.
- No resolutions came back for Hyperliquid (1 markets whose events started 6 hours to 7 days before the report).

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
