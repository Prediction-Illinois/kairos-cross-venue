# Kairos cross-venue report, 2026-12-02

Generated 2026-12-02 10:15 UTC from Kairos's catalog of linked markets, Market Data API and fee quotes, and Kalshi and Polymarket order books. Pairs are grouped into [Prediction@Illinois](https://prediction-illinois.github.io)'s six market divisions by Kairos's own categories.

## Overview

| Division | Pairs Kairos lists | Lined up | Edge after fees, confirmed | Median gap, last 24 h | Settled the same way, last 7 days |
|---|---|---|---|---|---|
| Elections & Politics | 847 | 497 | 0 of 217 | 1.6¢ (18 pairs) | 18 of 18 |
| Sports | 2,887 | 2,569 | 1 of 1,346 | 1.0¢ (502 pairs) | 5,142 of 5,186 |
| Crypto | 1,185 | 1,182 | 0 of 324 | 2.0¢ (45 pairs) | 5,299 of 5,918 |
| Economics & Finance | 423 | 385 | 0 of 201 | 0.5¢ (32 pairs) | 253 of 259 |
| Tech & Science | 921 | 914 | 0 of 193 | 3.0¢ (60 pairs) | 984 of 986 |
| Climate & Weather | 0 | 0 | – | – | – |

Another 465 pairs fall outside the six divisions (Culture 465, Entertainment 225, Science and Technology 1).

## Pairs

Kairos listed 6,728 matched pairs across 6 venue combinations; oracle3-extras lined up the outcomes of 5,786 (86%), 155 of them with a warning such as a postponed game.

![Pairs by division](img/pairs-by-division.png)

| Division | Venues | Lined up |
|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 497 of 498 |
| Elections & Politics | Kalshi–Polymarket | 0 of 175 |
| Elections & Politics | Kalshi–Predict.fun | 0 of 174 |
| Sports | Polymarket–Predict.fun | 1,303 of 1,305 |
| Sports | Kalshi–Polymarket | 904 of 907 |
| Sports | Kalshi–Predict.fun | 324 of 475 |
| Sports | Polymarket–Hyperliquid | 0 of 67 |
| Sports | Predict.fun–Hyperliquid | 38 of 67 |
| Sports | Kalshi–Hyperliquid | 0 of 66 |
| Crypto | Polymarket–Predict.fun | 1,182 of 1,185 |
| Economics & Finance | Polymarket–Predict.fun | 385 of 385 |
| Economics & Finance | Kalshi–Polymarket | 0 of 19 |
| Economics & Finance | Kalshi–Predict.fun | 0 of 19 |
| Tech & Science | Polymarket–Predict.fun | 914 of 914 |
| Tech & Science | Kalshi–Polymarket | 0 of 6 |
| Tech & Science | Kalshi–Predict.fun | 0 of 1 |
| Other | Polymarket–Predict.fun | 239 of 239 |
| Other | Kalshi–Polymarket | 0 of 114 |
| Other | Kalshi–Predict.fun | 0 of 112 |

| Not lined up | Pairs |
|---|---|
| not a sports market; questions not compared | 620 |
| could not confirm both markets ask about the same team | 146 |
| different dates | 138 |
| could not line up the outcomes | 30 |
| Polymarket market not found | 5 |
| Kalshi market is finalized | 1 |
| different start times | 1 |
| Polymarket asks about the other team | 1 |

## Live check

Each pair is priced on both venues and checked for a basket that pays more than it costs after both venues' fees. Kalshi and Polymarket have public order books, so their edges are walked down the books. Predict.fun is priced from its last trades, which can be weeks old; the largest of those edges are confirmed with Kairos fee quotes, which walk the live Predict.fun book.

| Division | Priced on live books | Edge after fees | Left after the books | Priced from last trades | Edge on last trades | Checked with fee quotes | Confirmed |
|---|---|---|---|---|---|---|---|
| Elections & Politics | 0 | 0 | 0 | 217 | 173 | 15 | 0 |
| Sports | 904 | 18 | 1 | 442 | 90 | 1 | 0 |
| Crypto | 0 | 0 | 0 | 324 | 159 | 4 | 0 |
| Economics & Finance | 0 | 0 | 0 | 201 | 132 | 15 | 0 |
| Tech & Science | 0 | 0 | 0 | 193 | 146 | 9 | 0 |
| Other | 0 | 0 | 0 | 54 | 43 | 6 | 0 |

Not priced: no Predict.fun trades yet 3,410; no live quotes for Hyperliquid yet 38; polymarket market not found 3.

| Division | Venues | Market A | Market B | Basket | Contracts | Net edge | Checked with | Closes |
|---|---|---|---|---|---|---|---|---|
| Sports | Kalshi–Polymarket | Sarah Iliev wins | Angers: Sarah Iliev vs Shuai Zhang | YES on A + NO on B | 25.0 | $0.0440 | order books | 2026-12-09 |

Net edge is for all the contracts together. It assumes every leg fills at the prices used, both markets settle the same way, and money tied up until settlement costs nothing, which matters for markets that close years from now. Closes is the earlier of the two markets' closing times.

Most edges at the top of the book disappear after fees, in the order books, or once a stale last trade meets the live book.

## Price agreement, last 24 hours

For every pair, both venues' last trades in each hour of the last 24 hours, up to the event's start (a game under way is compared on its pre-game prices only).

![Gap by division](img/gap-by-division.png)

| Division | Pairs compared | Hours compared | Median gap | 90th percentile | Hours 2¢ or more apart |
|---|---|---|---|---|---|
| Elections & Politics | 18 | 48 | 1.6¢ | 4.4¢ | 35% |
| Sports | 502 | 1,728 | 1.0¢ | 2.0¢ | 19% |
| Crypto | 45 | 87 | 2.0¢ | 7.0¢ | 51% |
| Economics & Finance | 32 | 160 | 0.5¢ | 1.7¢ | 9% |
| Tech & Science | 60 | 107 | 3.0¢ | 9.0¢ | 65% |
| Other | 12 | 23 | 0.9¢ | 1.7¢ | 9% |

| Division | Venues | Pairs compared | Median gap | 90th percentile |
|---|---|---|---|---|
| Elections & Politics | Polymarket–Predict.fun | 18 | 1.6¢ | 4.4¢ |
| Sports | Kalshi–Polymarket | 278 | 1.0¢ | 3.0¢ |
| Sports | Kalshi–Predict.fun | 68 | 1.0¢ | 2.0¢ |
| Sports | Polymarket–Predict.fun | 129 | 1.0¢ | 2.0¢ |
| Sports | Predict.fun–Hyperliquid | 27 | 0.6¢ | 1.2¢ |
| Crypto | Polymarket–Predict.fun | 45 | 2.0¢ | 7.0¢ |
| Economics & Finance | Polymarket–Predict.fun | 32 | 0.5¢ | 1.7¢ |
| Tech & Science | Polymarket–Predict.fun | 60 | 3.0¢ | 9.0¢ |
| Other | Polymarket–Predict.fun | 12 | 0.9¢ | 1.7¢ |

| Most persistent gaps (at least 3 hours compared) | Division | Venues | Median gap | Hours |
|---|---|---|---|---|
| Will Anthropic's valuation hit (HIGH) $1.75T by December 31? | Economics & Finance | Polymarket–Predict.fun | 9.1¢ | 5 |
| Will SoftBank Group get a credit rating downgrade before 2028? | Tech & Science | Polymarket–Predict.fun | 6.0¢ | 3 |
| Will the highest temperature in Shanghai be 23°C on December 2? | Tech & Science | Polymarket–Predict.fun | 5.2¢ | 3 |
| Valorant: DetonatioN FocusMe vs Murash (BO3) - VCT Pacific Kickoff: Japan - Qualifier Playoffs | Sports | Kalshi–Predict.fun | 4.0¢ | 3 |
| Valorant: Eternal Fire vs Pcific Esports (BO3) - VCT EMEA Kickoff: Türkiye - Qualifier Playoffs | Sports | Kalshi–Predict.fun | 4.0¢ | 3 |
| Will the highest temperature in Tokyo be 17°C on December 2? | Tech & Science | Polymarket–Predict.fun | 4.0¢ | 6 |
| Will Marine Le Pen win the 2027 French presidential election? | Elections & Politics | Polymarket–Predict.fun | 3.7¢ | 5 |
| Ethereum Up or Down on December 2? | Crypto | Polymarket–Predict.fun | 3.0¢ | 17 |

## Sports around game time

Games that started 6 to 30 hours ago: 454 of 759 pairs traded on both venues in the same minute, 11,365 minutes in all. The median gap between the two last trades was 1.0¢ and the 90th percentile 4.0¢; before the start the 90th percentile was 2.0¢.

![Gap around game time](img/gap-by-minute.png)

| Venues | Pairs compared | Minutes | Median gap | 90th percentile |
|---|---|---|---|---|
| Kalshi–Polymarket | 256 | 7,076 | 1.0¢ | 4.0¢ |
| Polymarket–Predict.fun | 198 | 4,289 | 1.0¢ | 4.0¢ |

| Most persistent gaps (at least 10 minutes compared) | Venues | Median gap | Largest | Minutes |
|---|---|---|---|---|
| Dota 2: Hokori vs Red John - Game 2 Winner | Polymarket–Predict.fun | 5.0¢ | 19¢ | 15 |
| Hersonissos 5: Alexander Vasilev vs Andres Martin | Polymarket–Predict.fun | 3.0¢ | 37¢ | 12 |
| Dota 2: Red John vs Troll Division - Game 2 Winner | Polymarket–Predict.fun | 2.1¢ | 13¢ | 10 |
| Wild vs. Ducks | Polymarket–Predict.fun | 3.0¢ | 14¢ | 15 |
| Syracuse Orange vs. Oklahoma Sooners | Polymarket–Predict.fun | 3.0¢ | 9.0¢ | 11 |

These are trade prices up to a minute apart, not quotes: a gap shows the venues disagreeing, not an arbitrage that could have been executed.

## Trading activity

24-hour volume from Kairos trade metrics for up to 40 pairs per division, chosen at random each day.

| Division | Venue | Markets sampled | Traded in the last 24 h | Median 24 h volume of those |
|---|---|---|---|---|
| Elections & Politics | Polymarket | 40 | 20 of 40 | $376 |
| Elections & Politics | Predict.fun | 40 | 2 of 40 | $151 |
| Sports | Kalshi | 13 | 10 of 13 | $54.66 |
| Sports | Polymarket | 36 | 14 of 36 | $413 |
| Sports | Predict.fun | 30 | 6 of 30 | $54.94 |
| Sports | Hyperliquid | 1 | 1 of 1 | $32,651 |
| Crypto | Polymarket | 40 | 6 of 40 | $468 |
| Crypto | Predict.fun | 40 | 3 of 40 | $20.00 |
| Economics & Finance | Polymarket | 40 | 23 of 40 | $445 |
| Economics & Finance | Predict.fun | 40 | 7 of 40 | $148 |
| Tech & Science | Polymarket | 40 | 29 of 40 | $418 |
| Tech & Science | Predict.fun | 40 | 2 of 40 | $140 |
| Other | Polymarket | 40 | 24 of 40 | $396 |
| Other | Predict.fun | 40 | 2 of 40 | $25.52 |

## Settlement

Events that started in the last seven days: 12,412 pairs have settled on both venues and 11,741 settled the same way (95%); 62 are still settling or have no result from Kairos.

| Division | Settled on both venues | Same way | Still settling |
|---|---|---|---|
| Elections & Politics | 18 | 18 | 53 |
| Sports | 5,186 | 5,142 | 9 |
| Crypto | 5,918 | 5,299 | 0 |
| Economics & Finance | 259 | 253 | 0 |
| Tech & Science | 986 | 984 | 0 |
| Other | 45 | 45 | 0 |

| Venue | Markets looked up | Resolved |
|---|---|---|
| Kalshi | 2,525 | 2,520 |
| Polymarket | 11,887 | 11,827 |
| Predict.fun | 10,536 | 10,481 |

| Market A | Market B | Venues | A first outcome paid | B first outcome paid |
|---|---|---|---|---|
| Esport Academy Copenhagen wins | Counter-Strike: Esport Academy Copenhagen vs gothboiclique (BO3) - CCT Europe Contenders #11 Playoffs | kalshi + predictfun | 0.56 | 0.5 |
| Chivas Esports wins | Valorant: Chivas Esports vs STREAMER ARENA (BO3) - VCT Americas Kickoff: LATAM North - Qualifier Group Stage | kalshi + predictfun | 0.72 | 0.5 |
| Fire Flux Esports wins | Counter-Strike: Fire Flux Esports vs Fortress (BO3) - United21 Group C | kalshi + polymarket | 0.86 | 0.5 |
| Fire Flux Esports wins | Counter-Strike: Fire Flux Esports vs Fortress (BO3) - United21 Group C | kalshi + predictfun | 0.86 | 0.5 |
| Will the highest temperature in New York City be between 46-47°F on November 25? | Will the highest temperature in New York City be between 46-47°F on November 24? | polymarket + predictfun | 1.0 | 0.0 |
| Will the highest temperature in New York City be between 50-51°F on November 25? | Will the highest temperature in New York City be between 50-51°F on November 24? | polymarket + predictfun | 0.0 | 1.0 |
| eternal premium wins | Counter-Strike: eternal premium vs Phantom Academy (BO3) - ESEA Advanced Europe Playoffs | kalshi + predictfun | 0.34 | 0.5 |
| TRAMITE wins | Valorant: TRAMITE vs Fracasados ny (BO3) - VCT Americas Kickoff: LATAM South - Qualifier Group Stage | kalshi + polymarket | 0.44 | 0.5 |
| TRAMITE wins | Valorant: TRAMITE vs Fracasados ny (BO3) - VCT Americas Kickoff: LATAM South - Qualifier Group Stage | kalshi + predictfun | 0.44 | 0.5 |
| Ludogorets wins | Will PFC Ludogorets 1945 Razgrad win on 2026-11-28? | kalshi + polymarket | 0.64 | 0.0 |

## Notes for Kairos

- No matched pairs in Climate & Weather.
- Every Hyperliquid pair (200) is Sports.
- 1,143 pairs carry a different category on each side (327 of them point to different divisions); for example "Ledger IPO closing market cap above $1B?" is Crypto on Polymarket and Finance on Predict.fun; "Will SpaceX have the highest IPO Market Cap 2026?" is Science on Polymarket and Finance on Predict.fun; "US national Bitcoin reserve before 2027?" is Politics on Polymarket and Crypto on Predict.fun.
- 67 Polymarket–Hyperliquid pairs are matched across different dates; for example "English Premier League MD 13: Newcastle United v Manchester United: Manchester United" and "Will Manchester United FC win on 2026-12-02?" (Polymarket 2026-12-02, Hyperliquid 2027-03-02).
- 66 Kalshi–Hyperliquid pairs are matched across different dates; for example "English Premier League MD 13: Newcastle United v Manchester United: Manchester United" and "Manchester United wins" (Kalshi 2026-12-02, Hyperliquid 2027-03-02).
- 5 Kalshi–Predict.fun pairs are matched across different dates; for example "Veronika Podrez wins" and "Angers: Veronika Podrez vs Mariam Bolkvadze" (Kalshi 2026-12-02, Predict.fun 2026-11-30).
- 803 more pairs could not be confirmed automatically and were left out (see "Not lined up" above).
- 3,410 of 4,882 pairs with a Predict.fun side have no Predict.fun trades yet (no mark), so they cannot be priced.

## Method

- Pairs come from Kairos's approved links (`/market-links`; `/matched-markets` until 11 November 2026), every two venues of a link making one pair, and outside sports from Kairos's equivalence clusters around every non-sports Predict.fun market; [oracle3-extras](https://github.com/YichengYang-Ethan/oracle3-extras) checks each one on both venues and decides which outcome of market B pays when market A's first outcome pays.
- Divisions follow Kairos's categories (Politics and World: Elections & Politics; Sports and Esports: Sports; Finance: Economics & Finance; Tech and Science: Tech & Science). When the two sides disagree, Sports comes first, then Climate & Weather, Economics & Finance, Elections & Politics, Tech & Science and Crypto.
- The live check uses each venue's published fee schedule (oracle3), Kalshi and Polymarket order books, Kairos marks for Predict.fun last trades and Kairos fee quotes to confirm them.
- Price agreement uses Kairos hourly candles; the sports section uses one-minute candles; trading activity uses `/v1/trades/metrics`; settlement uses `/v1/resolutions`.
- Only aggregates and a few example rows are published here.
