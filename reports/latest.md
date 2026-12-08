# Kairos cross-venue report, 2026-12-08

Generated 2026-12-08 01:24 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 859 | 499 | 0 of 216 | 1.0¢ (19 pairs) | 26 of 26 |
| Sports | 2,110 | 1,860 | 1 of 979 | 1.0¢ (398 pairs) | 5,814 of 5,839 |
| Crypto | 1,237 | 1,237 | 0 of 328 | 1.4¢ (37 pairs) | 5,271 of 5,918 |
| Economics & Finance | 495 | 437 | 0 of 225 | 0.4¢ (34 pairs) | 307 of 316 |
| Tech & Science | 814 | 807 | 0 of 197 | 2.0¢ (53 pairs) | 971 of 971 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 514 pairs fall outside the six divisions (Culture 514, Entertainment 257, Science and Technology 1).

## Pairs

Kairos listed 6,029 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 5,096 (85%), 102 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 499 of 500 |
| Elections & Politics | Kalshi–Polymarket | 0 of 180 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 179 |
| Sports | Polymarket–Predict.fun | 1,018 of 1,018 |
| Sports | Kalshi–Polymarket | 613 of 617 |
| Sports | Kalshi–Predict.fun | 209 of 341 |
| Sports | Polymarket–Hyperliquid | 0 of 47 |
| Sports | Predict.fun–Hyperliquid | 20 of 47 |
| Sports | Kalshi–Hyperliquid | 0 of 40 |
| Crypto | Polymarket–Predict.fun | 1,237 of 1,237 |
| Economics & Finance | Polymarket–Predict.fun | 437 of 437 |
| Economics & Finance | Kalshi–Polymarket | 0 of 29 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 29 |
| Tech & Science | Polymarket–Predict.fun | 807 of 807 |
| Tech & Science | Kalshi–Polymarket | 0 of 6 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 256 of 256 |
| Other | Kalshi–Polymarket | 0 of 130 |
| Other | Kalshi–Predict.fun | 0 of 128 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 682 |
| could not confirm both markets ask about the same team | 130 |
| different dates | 89 |
| could not line up the outcomes | 28 |
| Kalshi market is finalized | 2 |
| name and team-code checks point to different outcomes | 1 |
| Polymarket asks about the other team | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 216 | 176 | 14 | 0 |
| Sports | 613 | 3 | 1 | 366 | 71 | 7 | 0 |
| Crypto | 0 | 0 | 0 | 328 | 172 | 4 | 0 |
| Economics & Finance | 0 | 0 | 0 | 225 | 154 | 14 | 0 |
| Tech & Science | 0 | 0 | 0 | 197 | 154 | 5 | 0 |
| Other | 0 | 0 | 0 | 74 | 59 | 6 | 1 |

Not priced: no Predict.fun trades yet 3,057; no live quotes for Hyperliquid yet 20.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Other | Polymarket–Predict.fun | Will Inde Navarrette win Best Supporting Actress at the 99th Academy Awards? | Will Inde Navarrette win Best Actress at the 99th Academy Awards? | YES on A + NO on B | 250.0 | $1.5656 | Kairos fee quotes | 2027-07-01 |
| Sports | Kalshi–Polymarket | old blood wins | Dota 2: old blood vs Troll Division (BO3) - Esports Pro Circuit  Decider | YES on A + NO on B | 1.0 | $0.0201 | order books | 2026-12-08 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 19 | 38 | 1.0¢ | 24¢ | 37% |
| Sports | 398 | 1,972 | 1.0¢ | 3.0¢ | 22% |
| Crypto | 37 | 69 | 1.4¢ | 7.9¢ | 48% |
| Economics & Finance | 34 | 136 | 0.4¢ | 2.5¢ | 12% |
| Tech & Science | 53 | 94 | 2.0¢ | 7.0¢ | 62% |
| Other | 13 | 28 | 1.0¢ | 3.8¢ | 32% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 19 | 1.0¢ | 24¢ |
| Sports | Kalshi–Polymarket | 220 | 1.0¢ | 3.0¢ |
| Sports | Kalshi–Predict.fun | 49 | 1.0¢ | 3.0¢ |
| Sports | Polymarket–Predict.fun | 116 | 1.0¢ | 2.0¢ |
| Sports | Predict.fun–Hyperliquid | 13 | 0.7¢ | 1.2¢ |
| Crypto | Polymarket–Predict.fun | 37 | 1.4¢ | 7.9¢ |
| Economics & Finance | Polymarket–Predict.fun | 34 | 0.4¢ | 2.5¢ |
| Tech & Science | Polymarket–Predict.fun | 53 | 2.0¢ | 7.0¢ |
| Other | Polymarket–Predict.fun | 13 | 1.0¢ | 3.8¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Will Pierre Alain Schnegg win the Swiss Federal Council by-election? | Elections & Politics | Polymarket–Predict.fun | 5.0¢ | 4 |
| M15 Antalya: Alen Mujakic vs Alejandro Mateo Berge Nourescu | Sports | Kalshi–Polymarket | 4.0¢ | 4 |
| Bulls vs. Magic | Sports | Kalshi–Predict.fun | 4.0¢ | 3 |
| Pacers vs. Wizards | Sports | Kalshi–Polymarket | 4.0¢ | 4 |
| Will "Avengers: Doomsday" Opening Weekend Box Office be at least 400m? | Other | Polymarket–Predict.fun | 4.0¢ | 3 |
| Bitcoin Up or Down on December 8? | Crypto | Polymarket–Predict.fun | 3.1¢ | 11 |
| Tesla and SpaceX merger officially announced by December 31, 2027? | Tech & Science | Polymarket–Predict.fun | 3.0¢ | 10 |
| Will the highest temperature in Hong Kong be 26°C on December 8? | Tech & Science | Polymarket–Predict.fun | 3.0¢ | 5 |

## Sports around game time

Games that started 6 to 30 hours ago: 496 of 808 pairs traded on both venues in the same minute, 20,323 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 3.1¢; before the start the 90th percentile was 2.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 241 | 14,091 | 1.0¢ | 3.0¢ |
| Polymarket–Predict.fun | 255 | 6,232 | 1.0¢ | 4.0¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Counter-Strike: Voca vs Overtake - Map 2 Winner | Polymarket–Predict.fun | 5.0¢ | 8.0¢ | 10 |
| Call of Duty: Riyadh Falcons vs Vancouver Surge (BO5) - Call of Duty League Kickoff Classic Group C | Kalshi–Polymarket | 4.0¢ | 17¢ | 26 |
| Counter-Strike: Fire Flux Esports vs Teletubisie - Map 1 Winner | Polymarket–Predict.fun | 3.0¢ | 20¢ | 12 |
| Counter-Strike: WBT Academy vs Alliance (BO3) - ESL Challenger League Europe Cup #14 Group C | Polymarket–Predict.fun | 3.0¢ | 22¢ | 16 |
| Counter-Strike: Team Nemesis vs Inner Circle Academy - Map 2 Winner | Polymarket–Predict.fun | 2.0¢ | 11¢ | 10 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 27 of 40 | $903 |
| Elections & Politics | Predict.fun | 40 | 3 of 40 | $0.14 |
| Sports | Kalshi | 18 | 11 of 18 | $484 |
| Sports | Polymarket | 36 | 15 of 36 | $661 |
| Sports | Predict.fun | 25 | 8 of 25 | $258 |
| Sports | Hyperliquid | 1 | 1 of 1 | $35,775 |
| Crypto | Polymarket | 40 | 6 of 40 | $3,660 |
| Crypto | Predict.fun | 40 | 6 of 40 | $13.00 |
| Economics & Finance | Polymarket | 40 | 19 of 40 | $2,375 |
| Economics & Finance | Predict.fun | 40 | 4 of 40 | $274 |
| Tech & Science | Polymarket | 40 | 27 of 40 | $848 |
| Tech & Science | Predict.fun | 40 | 4 of 40 | $10.99 |
| Other | Polymarket | 40 | 24 of 40 | $264 |
| Other | Predict.fun | 40 | 0 of 40 | – |

## Settlement

Events that started in the last seven days: 13,096 pairs have settled on both venues and 12,415 settled the same way (95%); 107 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 26 | 26 | 0 |
| Sports | 5,839 | 5,814 | 30 |
| Crypto | 5,918 | 5,271 | 0 |
| Economics & Finance | 316 | 307 | 0 |
| Tech & Science | 971 | 971 | 77 |
| Other | 26 | 26 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 2,664 | 2,654 |
| Polymarket | 12,647 | 12,548 |
| Predict.fun | 11,095 | 11,006 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| maybe wins | Counter-Strike: maybe vs LVLT (BO3) - European Pro League Series 11 Closed Qualifier Group C | kalshi + predictfun | 0.61 | 0.5 |
| Prodigies wins | Counter-Strike: Prodigies vs Fire Flux Esports (BO3) - United21 Group C | kalshi + predictfun | 0.43 | 0.5 |
| Vitality Academy wins | Counter-Strike: Vitality Academy vs Banger Gang (BO3) - ESEA Advanced Europe Playoffs | kalshi + predictfun | 0.49 | 0.5 |
| AX ESPORTS wins | Valorant: AX ESPORTS vs Saigon Phantom (BO3) - VCT Pacific Kickoff: Vietnam Closed Qualifier Playoffs | kalshi + predictfun | 0.55 | 0.5 |
| Donstu Esports wins | Counter-Strike: Donstu Esports vs Honvéd (BO3) - CCT Europe Closed Qualifier: Series #16 Play-In | kalshi + predictfun | 0.54 | 0.5 |
| Gold Up or Down - November 30, 9:15PM-9:30PM ET | Gold Up or Down - November 30, 9:15PM-9:30PM ET | polymarket + predictfun | 0.0 | 1.0 |
| Ethereum Up or Down - November 30, 9:30PM-9:45PM ET | Ethereum Up or Down - November 30, 9:30PM-9:45PM ET | polymarket + predictfun | 1.0 | 0.0 |
| BNB Up or Down - November 30, 10:30PM-10:35PM ET | BNB Up or Down - November 30, 10:30PM-10:35PM ET | polymarket + predictfun | 1.0 | 0.0 |
| Bitcoin Up or Down - November 30, 11:15PM-11:30PM ET | Bitcoin Up or Down - November 30, 11:15PM-11:30PM ET | polymarket + predictfun | 0.0 | 1.0 |
| BNB Up or Down - November 30, 11:30PM-11:45PM ET | BNB Up or Down - November 30, 11:30PM-11:45PM ET | polymarket + predictfun | 1.0 | 0.0 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (134) is Sports.
- 1,135 pairs carry a different category on each side (326 of them point to different divisions); for example "Will the 10-year Treasury yield dip below 3.5% before 2027?" is Politics on Polymarket and Finance on Predict.fun; "Will Bloomberg IPO by December 31, 2026?" is Tech on Polymarket and Finance on Predict.fun; "Will the U.S. confirm that aliens exist before 2027?" is Science and Technology on Kalshi and Politics on Polymarket.
- 3 pairs have a category on one side only (side without one: Predict.fun 3).
- 47 Polymarket–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: Seattle Seahawks v Dallas Cowboys" and "Cowboys vs. Seahawks" (Polymarket 2026-12-07, Hyperliquid 2027-03-07).
- 40 Kalshi–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: Seattle Seahawks v Dallas Cowboys" and "Dallas wins" (Kalshi 2026-12-07, Hyperliquid 2027-03-07).
- 2 Kalshi–Predict.fun pairs are matched across different dates; for example "Vallecano wins" and "Will Rayo Vallecano de Madrid win on 2026-10-10?" (Kalshi 2026-12-09, Predict.fun 2026-10-10).
- 844 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 3,057 of 4,483 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
