# Kairos cross-venue report, 2026-12-15

Generated 2026-12-15 09:34 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 883 | 490 | 0 of 236 | 0.7¢ (14 pairs) | 9 of 9 |
| Sports | 2,125 | 1,848 | 3 of 1,014 | 1.0¢ (485 pairs) | 4,045 of 4,059 |
| Crypto | 1,232 | 1,232 | 0 of 322 | 1.8¢ (37 pairs) | 5,128 of 5,834 |
| Economics & Finance | 424 | 378 | 1 of 218 | 1.0¢ (24 pairs) | 220 of 232 |
| Tech & Science | 877 | 875 | 3 of 234 | 3.0¢ (35 pairs) | 1,014 of 1,014 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 327 pairs fall outside the six divisions (Culture 327, Entertainment 138, Science and Technology 1).

## Pairs

Kairos listed 5,868 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 5,011 (85%), 105 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 490 of 491 |
| Elections & Politics | Kalshi–Polymarket | 0 of 203 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 189 |
| Sports | Polymarket–Predict.fun | 1,028 of 1,028 |
| Sports | Kalshi–Polymarket | 563 of 563 |
| Sports | Kalshi–Predict.fun | 205 of 308 |
| Sports | Kalshi–Hyperliquid | 0 of 76 |
| Sports | Polymarket–Hyperliquid | 0 of 75 |
| Sports | Predict.fun–Hyperliquid | 52 of 75 |
| Crypto | Polymarket–Predict.fun | 1,232 of 1,232 |
| Economics & Finance | Polymarket–Predict.fun | 378 of 378 |
| Economics & Finance | Kalshi–Polymarket | 0 of 23 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 23 |
| Tech & Science | Polymarket–Predict.fun | 875 of 875 |
| Tech & Science | Kalshi–Polymarket | 0 of 1 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 188 of 188 |
| Other | Kalshi–Polymarket | 0 of 73 |
| Other | Kalshi–Predict.fun | 0 of 66 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 579 |
| different dates | 154 |
| could not confirm both markets ask about the same team | 99 |
| could not line up the outcomes | 24 |
| could not tell which outcome is the Kalshi YES outcome | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 236 | 187 | 13 | 0 |
| Sports | 563 | 9 | 3 | 451 | 75 | 1 | 0 |
| Crypto | 0 | 0 | 0 | 322 | 197 | 4 | 0 |
| Economics & Finance | 0 | 0 | 0 | 218 | 167 | 15 | 1 |
| Tech & Science | 0 | 0 | 0 | 234 | 203 | 11 | 3 |
| Other | 0 | 0 | 0 | 56 | 43 | 6 | 0 |

Not priced: no Predict.fun trades yet 2,876; no live quotes for Hyperliquid yet 52; polymarket market not found 3.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Economics & Finance | Polymarket–Predict.fun | Will OpenAI have the second highest private market valuation at the end of December? | Will OpenAI have the highest private market valuation at the end of December? | YES on A + NO on B | 250.0 | $221.4932 | Kairos fee quotes | 2027-01-01 |
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn B300 rental price in January 2027 be above $10.00? | Will the average Ornn B300 rental price in January 2027 be above $15.50? | NO on A + YES on B | 250.0 | $159.3818 | Kairos fee quotes | 2027-02-01 |
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn B300 rental price in February 2027 be above $10.00? | Will the average Ornn B300 rental price in January 2027 be above $15.50? | NO on A + YES on B | 250.0 | $149.3818 | Kairos fee quotes | 2027-03-01 |
| Tech & Science | Polymarket–Predict.fun | Will the average Ornn B300 rental price in January 2027 be above $10.00? | Will the average Ornn B300 rental price in January 2027 be above $13.00? | NO on A + YES on B | 250.0 | $141.9500 | Kairos fee quotes | 2027-02-01 |
| Sports | Kalshi–Polymarket | Galaxy Gaming wins | Counter-Strike: Galaxy Gaming vs JOBMENS (BO3) - ESEA European Finals Playoffs | YES on A + NO on B | 18.06 | $0.0232 | order books | 2026-12-16 |
| Sports | Kalshi–Polymarket | Mohamed Amin Oueslati wins | M15 Monastir: Mohamed Amin Oueslati vs Tomasz Berkieta | NO on A + YES on B | 5.18 | $0.0032 | order books | 2026-12-22 |
| Sports | Kalshi–Polymarket | Vito Antonio Darderi wins | M25 Lima: Vito Antonio Darderi vs Vicente Monge | YES on A + NO on B | 0.99 | $0.0015 | order books | 2026-12-22 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 14 | 40 | 0.7¢ | 2.6¢ | 20% |
| Sports | 485 | 1,668 | 1.0¢ | 3.0¢ | 26% |
| Crypto | 37 | 85 | 1.8¢ | 7.0¢ | 48% |
| Economics & Finance | 24 | 68 | 1.0¢ | 5.0¢ | 35% |
| Tech & Science | 35 | 64 | 3.0¢ | 7.0¢ | 62% |
| Other | 9 | 41 | 1.5¢ | 5.0¢ | 41% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 14 | 0.7¢ | 2.6¢ |
| Sports | Kalshi–Polymarket | 237 | 1.0¢ | 3.0¢ |
| Sports | Kalshi–Predict.fun | 59 | 1.0¢ | 2.9¢ |
| Sports | Polymarket–Predict.fun | 155 | 1.0¢ | 2.0¢ |
| Sports | Predict.fun–Hyperliquid | 34 | 0.8¢ | 2.2¢ |
| Crypto | Polymarket–Predict.fun | 37 | 1.8¢ | 7.0¢ |
| Economics & Finance | Polymarket–Predict.fun | 24 | 1.0¢ | 5.0¢ |
| Tech & Science | Polymarket–Predict.fun | 35 | 3.0¢ | 7.0¢ |
| Other | Polymarket–Predict.fun | 9 | 1.5¢ | 5.0¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Will OpenAI's IPO valuation be between $1.25T and $1.5T? | Economics & Finance | Polymarket–Predict.fun | 9.8¢ | 3 |
| Will Xiaomi have the best Chinese AI model at the end of December 2026? | Tech & Science | Polymarket–Predict.fun | 6.4¢ | 3 |
| Valorant: BBL Esports vs PEAKY (BO3) - TESFED Turkish Cup Group B | Sports | Kalshi–Polymarket | 6.0¢ | 3 |
| Will the highest temperature in Shanghai be 8°C on December 15? | Tech & Science | Polymarket–Predict.fun | 6.0¢ | 4 |
| W15 Antalya: Alice Soulie vs Patricia Maria Tig | Sports | Kalshi–Polymarket | 5.0¢ | 3 |
| Will the highest temperature in Tokyo be 9°C on December 15? | Tech & Science | Polymarket–Predict.fun | 5.0¢ | 5 |
| M15 Santiago: Lautaro Correa Beguerie vs Tomas Tischner | Sports | Kalshi–Polymarket | 3.0¢ | 4 |
| Ethereum Up or Down on December 15? | Crypto | Polymarket–Predict.fun | 3.0¢ | 17 |

## Sports around game time

Games that started 6 to 30 hours ago: 279 of 436 pairs traded on both venues in the same minute, 14,893 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 3.0¢; before the start the 90th percentile was 1.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 140 | 9,740 | 1.0¢ | 3.0¢ |
| Polymarket–Predict.fun | 139 | 5,153 | 1.0¢ | 3.1¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Dota 2: 4ikibamboni vs old blood - Game 1 Winner | Polymarket–Predict.fun | 7.0¢ | 28¢ | 13 |
| Dota 2: PuckChamp vs Legends Gaming - Game 2 Winner | Polymarket–Predict.fun | 4.1¢ | 13¢ | 17 |
| Dota 2: 7Hope eSports vs Level UP - Game 2 Winner | Polymarket–Predict.fun | 4.0¢ | 9.0¢ | 11 |
| Games Total: O/U 2.5 | Polymarket–Predict.fun | 4.0¢ | 11¢ | 11 |
| Counter-Strike: The Chosen Few vs THE GRIT - Map 2 Winner | Polymarket–Predict.fun | 4.0¢ | 9.2¢ | 17 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 19 of 40 | $74.31 |
| Elections & Politics | Predict.fun | 40 | 0 of 40 | – |
| Sports | Kalshi | 19 | 13 of 19 | $83.22 |
| Sports | Polymarket | 37 | 15 of 37 | $400 |
| Sports | Predict.fun | 24 | 6 of 24 | $28.75 |
| Crypto | Polymarket | 40 | 5 of 40 | $11.76 |
| Crypto | Predict.fun | 40 | 5 of 40 | $5.00 |
| Economics & Finance | Polymarket | 40 | 18 of 40 | $223 |
| Economics & Finance | Predict.fun | 40 | 4 of 40 | $57.45 |
| Tech & Science | Polymarket | 40 | 24 of 40 | $96.90 |
| Tech & Science | Predict.fun | 40 | 1 of 40 | $6.81 |
| Other | Polymarket | 40 | 23 of 40 | $1,300 |
| Other | Predict.fun | 40 | 0 of 40 | – |

## Settlement

Events that started in the last seven days: 11,153 pairs have settled on both venues and 10,421 settled the same way (93%); 19 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 9 | 9 | 0 |
| Sports | 4,059 | 4,045 | 15 |
| Crypto | 5,834 | 5,128 | 1 |
| Economics & Finance | 232 | 220 | 0 |
| Tech & Science | 1,014 | 1,014 | 3 |
| Other | 5 | 5 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 2,124 | 2,122 |
| Polymarket | 10,661 | 10,647 |
| Predict.fun | 9,559 | 9,544 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Alessio Vasquez wins | Temuco: Alessio Vasquez Gehrke vs Boris Arias | kalshi + predictfun | 0.77 | 0.5 |
| Inner Circle wins | Dota 2: Inner Circle vs Red John (BO3) - EPL Masters Play-In Group B | kalshi + polymarket | 0.73 | 1.0 |
| Inner Circle wins | Dota 2: Inner Circle vs Red John (BO3) - EPL Masters Play-In Group B | kalshi + predictfun | 0.73 | 1.0 |
| Teletubisie wins | Counter-Strike: Teletubisie vs Esport Academy Copenhagen (BO3) - United21 Playoffs | kalshi + polymarket | 0.66 | 0.5 |
| Teletubisie wins | Counter-Strike: Teletubisie vs Esport Academy Copenhagen (BO3) - United21 Playoffs | kalshi + predictfun | 0.66 | 0.5 |
| Bitcoin Up or Down - December 8, 5:25AM-5:30AM ET | Bitcoin Up or Down - December 8, 5:25AM-5:30AM ET | polymarket + predictfun | 0.0 | 1.0 |
| Ethereum Up or Down - December 8, 5:25AM-5:30AM ET | Ethereum Up or Down - December 8, 5:25AM-5:30AM ET | polymarket + predictfun | 0.0 | 1.0 |
| BNB Up or Down - December 8, 5:25AM-5:30AM ET | BNB Up or Down - December 8, 5:25AM-5:30AM ET | polymarket + predictfun | 0.0 | 1.0 |
| BNB Up or Down - December 8, 5:30AM-5:35AM ET | BNB Up or Down - December 8, 5:30AM-5:35AM ET | polymarket + predictfun | 1.0 | 0.0 |
| BNB Up or Down - December 8, 6:05AM-6:10AM ET | BNB Up or Down - December 8, 6:05AM-6:10AM ET | polymarket + predictfun | 1.0 | 0.0 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (226) is Sports.
- 916 pairs carry a different category on each side (179 of them point to different divisions); for example "Will the 10-year Treasury yield dip below 3.5% before 2027?" is Politics on Polymarket and Finance on Predict.fun; "Ledger IPO closing market cap above $1B?" is Crypto on Polymarket and Finance on Predict.fun; "Will SpaceX have the highest IPO Market Cap 2026?" is Science on Polymarket and Finance on Predict.fun.
- 76 Kalshi–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: Buffalo Bills v Chicago Bears" and "Chicago wins" (Kalshi 2026-12-19, Hyperliquid 2027-03-19).
- 75 Polymarket–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: Buffalo Bills v Chicago Bears" and "Bears vs. Bills" (Polymarket 2026-12-19, Hyperliquid 2027-03-19).
- 3 Kalshi–Predict.fun pairs are matched across different dates; for example "Al Hilal wins" and "Will Al Hilal Saudi Club win on 2026-10-16?" (Kalshi 2026-12-21, Predict.fun 2026-10-16).
- 703 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 2,876 of 4,448 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
