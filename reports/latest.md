# Kairos cross-venue report, 2026-12-06

Generated 2026-12-06 19:56 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 856 | 498 | 0 of 212 | 1.2¢ (15 pairs) | 33 of 33 |
| Sports | 2,072 | 1,795 | 3 of 796 | 1.0¢ (401 pairs) | 5,449 of 5,473 |
| Crypto | 1,237 | 1,237 | 0 of 288 | 2.6¢ (34 pairs) | 5,283 of 5,915 |
| Economics & Finance | 469 | 391 | 0 of 217 | 0.5¢ (32 pairs) | 306 of 315 |
| Tech & Science | 829 | 822 | 0 of 210 | 2.2¢ (58 pairs) | 929 of 929 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 515 pairs fall outside the six divisions (Culture 515, Entertainment 257, Science and Technology 1).

## Pairs

Kairos listed 5,978 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 5,000 (84%), 105 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 498 of 499 |
| Elections & Politics | Kalshi–Polymarket | 0 of 179 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 178 |
| Sports | Polymarket–Predict.fun | 1,084 of 1,086 |
| Sports | Kalshi–Polymarket | 471 of 477 |
| Sports | Kalshi–Predict.fun | 208 of 342 |
| Sports | Polymarket–Hyperliquid | 0 of 56 |
| Sports | Predict.fun–Hyperliquid | 32 of 56 |
| Sports | Kalshi–Hyperliquid | 0 of 55 |
| Crypto | Polymarket–Predict.fun | 1,237 of 1,237 |
| Economics & Finance | Polymarket–Predict.fun | 391 of 411 |
| Economics & Finance | Kalshi–Polymarket | 0 of 29 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 29 |
| Tech & Science | Polymarket–Predict.fun | 822 of 822 |
| Tech & Science | Kalshi–Polymarket | 0 of 6 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 257 of 257 |
| Other | Kalshi–Polymarket | 0 of 130 |
| Other | Kalshi–Predict.fun | 0 of 128 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 680 |
| could not confirm both markets ask about the same team | 132 |
| different dates | 113 |
| could not line up the outcomes | 25 |
| Polymarket market not found | 22 |
| Kalshi market is inactive | 3 |
| different start times | 2 |
| Polymarket asks about the other team | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 212 | 172 | 13 | 0 |
| Sports | 471 | 6 | 3 | 325 | 106 | 6 | 0 |
| Crypto | 0 | 0 | 0 | 288 | 158 | 4 | 0 |
| Economics & Finance | 0 | 0 | 0 | 217 | 140 | 14 | 0 |
| Tech & Science | 0 | 0 | 0 | 210 | 169 | 7 | 0 |
| Other | 0 | 0 | 0 | 73 | 54 | 6 | 1 |

Not priced: no Predict.fun trades yet 3,172; no live quotes for Hyperliquid yet 32.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Sports | Kalshi–Polymarket | Tie is the result | Will ADO Den Haag vs. SBV Excelsior end in a draw? | YES on A + NO on B | 11069.06 | $2772.4562 | order books | 2026-12-06 |
| Sports | Kalshi–Polymarket | Den Haag wins | Will ADO Den Haag win on 2026-12-06? | NO on A + YES on B | 11170.23 | $1577.5616 | order books | 2026-12-06 |
| Sports | Kalshi–Polymarket | Excelsior wins | Will SBV Excelsior win on 2026-12-06? | NO on A + YES on B | 12022.26 | $1023.2380 | order books | 2026-12-06 |
| Other | Polymarket–Predict.fun | Will Inde Navarrette win Best Supporting Actress at the 99th Academy Awards? | Will Inde Navarrette win Best Actress at the 99th Academy Awards? | YES on A + NO on B | 250.0 | $2.5064 | Kairos fee quotes | 2027-07-01 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 15 | 25 | 1.2¢ | 6.0¢ | 48% |
| Sports | 401 | 2,169 | 1.0¢ | 2.0¢ | 18% |
| Crypto | 34 | 87 | 2.6¢ | 10¢ | 66% |
| Economics & Finance | 32 | 143 | 0.5¢ | 3.0¢ | 15% |
| Tech & Science | 58 | 81 | 2.2¢ | 8.0¢ | 70% |
| Other | 9 | 15 | 0.3¢ | 3.0¢ | 27% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 15 | 1.2¢ | 6.0¢ |
| Sports | Kalshi–Polymarket | 181 | 1.0¢ | 3.0¢ |
| Sports | Kalshi–Predict.fun | 54 | 1.0¢ | 2.0¢ |
| Sports | Polymarket–Predict.fun | 140 | 0.9¢ | 2.0¢ |
| Sports | Predict.fun–Hyperliquid | 26 | 0.6¢ | 1.2¢ |
| Crypto | Polymarket–Predict.fun | 34 | 2.6¢ | 10¢ |
| Economics & Finance | Polymarket–Predict.fun | 32 | 0.5¢ | 3.0¢ |
| Tech & Science | Polymarket–Predict.fun | 58 | 2.2¢ | 8.0¢ |
| Other | Polymarket–Predict.fun | 9 | 0.3¢ | 3.0¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Will ADO Den Haag vs. SBV Excelsior end in a draw? | Sports | Kalshi–Polymarket | 67¢ | 3 |
| Will ADO Den Haag win on 2026-12-06? | Sports | Kalshi–Polymarket | 34¢ | 6 |
| Will SBV Excelsior win on 2026-12-06? | Sports | Kalshi–Polymarket | 28¢ | 4 |
| Will Thomas Aeschi win the Swiss Federal Council by-election? | Elections & Politics | Polymarket–Predict.fun | 6.0¢ | 3 |
| Arc FDV above $1B one day after launch? | Crypto | Polymarket–Predict.fun | 6.0¢ | 4 |
| Will Bitcoin dip to $37,500 in December? | Crypto | Polymarket–Predict.fun | 5.6¢ | 3 |
| Jensen Huang divorce by March 31, 2027? | Economics & Finance | Polymarket–Predict.fun | 5.0¢ | 4 |
| Variational FDV above $800M one day after launch? | Crypto | Polymarket–Predict.fun | 4.4¢ | 4 |

## Sports around game time

Games that started 6 to 30 hours ago: 798 of 1,082 pairs traded on both venues in the same minute, 35,220 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 3.0¢; before the start the 90th percentile was 2.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 360 | 21,767 | 1.0¢ | 3.0¢ |
| Polymarket–Predict.fun | 438 | 13,453 | 1.0¢ | 3.0¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Counter-Strike: BESTIA Academy vs QUINTESSÊNCIA (BO3) - Gamers Club Liga Série A Group C | Kalshi–Polymarket | 6.2¢ | 33¢ | 46 |
| Valorant: Fnatic vs Bilibili Gaming - Map 1 Winner | Polymarket–Predict.fun | 5.0¢ | 25¢ | 12 |
| AHL: Ontario Reign vs. Bakersfield Condors | Kalshi–Polymarket | 4.0¢ | 27¢ | 13 |
| Counter-Strike: KZG vs Staqued - Map 2 Winner | Polymarket–Predict.fun | 3.7¢ | 27¢ | 15 |
| Counter-Strike: Iowa Stormboar vs Desi Boyz - Map 1 Winner | Polymarket–Predict.fun | 3.0¢ | 10¢ | 14 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 19 of 40 | $948 |
| Elections & Politics | Predict.fun | 40 | 3 of 40 | $274 |
| Sports | Kalshi | 12 | 10 of 12 | $71.98 |
| Sports | Polymarket | 35 | 18 of 35 | $889 |
| Sports | Predict.fun | 33 | 10 of 33 | $67.33 |
| Crypto | Polymarket | 40 | 8 of 40 | $320 |
| Crypto | Predict.fun | 40 | 1 of 40 | $0.00 |
| Economics & Finance | Polymarket | 40 | 15 of 40 | $178 |
| Economics & Finance | Predict.fun | 40 | 9 of 40 | $221 |
| Tech & Science | Polymarket | 40 | 30 of 40 | $376 |
| Tech & Science | Predict.fun | 40 | 2 of 40 | $1,830 |
| Other | Polymarket | 40 | 27 of 40 | $397 |
| Other | Predict.fun | 40 | 5 of 40 | $1.14 |

## Settlement

Events that started in the last seven days: 12,692 pairs have settled on both venues and 12,027 settled the same way (95%); 187 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 33 | 33 | 38 |
| Sports | 5,473 | 5,449 | 39 |
| Crypto | 5,915 | 5,283 | 0 |
| Economics & Finance | 315 | 306 | 0 |
| Tech & Science | 929 | 929 | 110 |
| Other | 27 | 27 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 2,581 | 2,572 |
| Polymarket | 12,301 | 12,121 |
| Predict.fun | 10,876 | 10,713 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| EL LEGADO wins | Valorant: EL LEGADO vs ARG.MIX (BO3) - VCT Americas Kickoff: LATAM South - Qualifier Playoffs | kalshi + predictfun | 0.56 | 0.5 |
| MASONIC wins | Counter-Strike: MASONIC vs Donstu Esports (BO3) - European Pro League Series 11 Closed Qualifier Group B | kalshi + predictfun | 0.49 | 0.5 |
| maybe wins | Counter-Strike: maybe vs LVLT (BO3) - European Pro League Series 11 Closed Qualifier Group C | kalshi + predictfun | 0.61 | 0.5 |
| Prodigies wins | Counter-Strike: Prodigies vs Fire Flux Esports (BO3) - United21 Group C | kalshi + predictfun | 0.43 | 0.5 |
| Walczaki wins | Counter-Strike: Walczaki vs megoshort (BO3) - CCT Europe Closed Qualifier: Series #16 Group D | kalshi + predictfun | 0.58 | 0.5 |
| Vitality Academy wins | Counter-Strike: Vitality Academy vs Banger Gang (BO3) - ESEA Advanced Europe Playoffs | kalshi + polymarket | 0.49 | 0.5 |
| Vitality Academy wins | Counter-Strike: Vitality Academy vs Banger Gang (BO3) - ESEA Advanced Europe Playoffs | kalshi + predictfun | 0.49 | 0.5 |
| AX ESPORTS wins | Valorant: AX ESPORTS vs Saigon Phantom (BO3) - VCT Pacific Kickoff: Vietnam Closed Qualifier Playoffs | kalshi + predictfun | 0.55 | 0.5 |
| Ethereum Up or Down - November 29, 3:15PM-3:20PM ET | Ethereum Up or Down - November 29, 3:15PM-3:20PM ET | polymarket + predictfun | 0.0 | 1.0 |
| Bitcoin Up or Down - November 29, 3:15PM-3:30PM ET | Bitcoin Up or Down - November 29, 3:15PM-3:30PM ET | polymarket + predictfun | 0.0 | 1.0 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (167) is Sports.
- 1,129 pairs carry a different category on each side (326 of them point to different divisions); for example "Ledger IPO closing market cap above $1B?" is Crypto on Polymarket and Finance on Predict.fun; "Will SpaceX have the highest IPO Market Cap 2026?" is Science on Polymarket and Finance on Predict.fun; "US national Bitcoin reserve before 2027?" is Politics on Polymarket and Crypto on Predict.fun.
- 56 Polymarket–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: Cleveland Browns v Cincinnati Bengals" and "Bengals vs. Browns" (Polymarket 2026-12-06, Hyperliquid 2027-03-06).
- 55 Kalshi–Hyperliquid pairs are matched across different dates; for example "NFL Regular Season: Cleveland Browns v Cincinnati Bengals" and "Cincinnati wins" (Kalshi 2026-12-06, Hyperliquid 2027-03-06).
- 2 Kalshi–Polymarket pairs are matched across different start times; for example "Infinite wins" and "Counter-Strike: Infinite vs UNiTY esports (BO3) - CCT Europe Series #15 Playoffs" (Kalshi 2026-12-06 15:00Z, Polymarket 2026-12-06 19:00Z).
- 863 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 3,172 of 4,529 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
