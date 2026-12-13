# 2026 AFL SuperCoach reference data

## Files
- `data/2026_players_played.csv`: source rows filtered to players with at least one game in 2026 (601 rows).

## Source and limitations
Source: `GMcLaughlin95/Supercoach_draft_2026`, file `supercoach_data.csv` (public GitHub repository; retrieved 13 December 2026).

The source file identifies itself as a SuperCoach draft generator dataset, but its README does not document its upstream data provider, scoring validation, price history, or field definitions. Accordingly, this is retained as an **unverified community dataset**, not represented as official Champion Data / SuperCoach data.

It includes player name, club abbreviation, position field, games played, average, high/low score and a range of additional performance fields. It does **not** include opening/closing 2026 prices or a total SuperCoach points field. Do not infer total points by multiplying a rounded average by games played.

## Price-history source identified (not yet imported)
Speccy Nightly's 2026 price tracker:
https://speccynightly.com/fantasy/prices

The page reports 2026 price curves and a 618-player sample (players with 3+ games), including start/end price and round-by-round history. Its public page currently exposes a small summary table in the accessible text view; the complete underlying dataset has not yet been retrieved into this repository. The source says its price and score series are based on public SuperCoach game data.

Important: do not treat the 2027 preseason estimates shown on that page as official 2027 prices. They are estimates until the game opens. The 2026 end-of-season prices are historical 2026 data.

## Intended next steps
1. Cross-check player averages, games played, total points and position eligibility against official/public SuperCoach feeds.
2. Import the 2026 round-by-round price history and calculate opening-to-closing price movement.
3. Build the workbook and role-based top-20 sheets only once the relevant fields have been validated. Missing fields should remain blank and be explicitly flagged.
