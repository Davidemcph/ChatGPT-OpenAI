# 2026 AFL SuperCoach reference data

## Files
- `data/2026_players_played.csv`: source rows filtered to players with at least one game in 2026.

## Source and limitations
Source: `GMcLaughlin95/Supercoach_draft_2026`, file `supercoach_data.csv` (public GitHub repository; retrieved 13 December 2026).

The source file identifies itself as a SuperCoach draft generator dataset, but its README does not document its upstream data provider, scoring validation, price history, or field definitions. Accordingly, this is retained as an **unverified community dataset**, not represented as official Champion Data / SuperCoach data.

It includes player name, club abbreviation, position field, games played, average, high/low score and a range of additional performance fields. It does **not** include opening/closing 2026 prices or a total SuperCoach points field. Do not infer total points by multiplying a rounded average by games played.

Official SuperCoach scores are proprietary. Some public analytics sites calculate their own proxy scores; those must be labelled as estimates/proxies, not official SuperCoach scores. Historical price data can be sourced separately from Speccy Nightly, whose methodology page describes its 2026 price-history data as sourced from public SuperCoach game data.

## Intended next steps
1. Cross-check player averages, games played, total points and position eligibility against official/public SuperCoach feeds.
2. Import the 2026 round-by-round price history and calculate opening-to-closing price movement.
3. Build the workbook and role-based top-20 sheets only once the relevant fields have been validated. Missing fields should remain blank and be explicitly flagged.
