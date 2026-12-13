# 2026 AFL SuperCoach reference project

This repository is being used to stage source notes and the 2026 reference workbook.

## Sources identified

1. **Player performance, position eligibility and seasonal SuperCoach summary**
   - Public source file: https://github.com/GMcLaughlin95/Supercoach_draft_2026/blob/main/supercoach_data.csv
   - Fields include player name, club, position eligibility, games played, season average, highest/lowest score, first/second-half averages, time on ground and selected role/stat indicators.
   - Snapshot inspected 13 December 2026: 791 player records plus header; 601 players show at least one game, including 40 with only 1–2 games. 190 listed records show zero games and should be excluded.
   - The source repository has no LICENSE file. This is a source reference for research; do not assume permission to redistribute its raw dataset.

2. **Historical 2026 SuperCoach prices**
   - Speccy Nightly price tracker: https://speccynightly.com/fantasy/prices
   - The page reports end-of-2026 prices and price movements for a 618-player sample with 3+ games, with round-by-round price curves. Prices begin moving after a player's third game.
   - Methodology and source notes: https://speccynightly.com/fantasy/prices
   - Price data should be marked as unavailable for players outside the published sample; do not infer prices for 1–2 game players.
   - Speccy Nightly's data licensing page distinguishes its own calculated datasets from official match statistics and third-party data: https://speccynightly.com/data-license

3. **Match-level SuperCoach scores and game statistics**
   - DFS Australia offers a 2026 AFL SuperCoach game-log spreadsheet from its downloads page: https://dfsaustralia.com/downloads/
   - Direct download link listed on that page: https://dfsaustralia.com/wp-content/uploads/file-downloads/afl-supercoach-2026.xlsx
   - The spreadsheet download could not be retrieved through the current research tools; it remains a candidate source for later verification.

4. **Cross-check of players who took the field**
   - Footy Scores Live reports 669 players took the field in 2026: https://footyscores.live/stats/all-players/
   - This count is a coverage cross-check, not an official SuperCoach scoring source.

## Data-quality rules for the workbook

- Include players who played at least one AFL game in 2026.
- Exclude zero-game records.
- Do not treat AFL Fantasy scores or third-party calculated scores as official SuperCoach points.
- Keep official SuperCoach seasonal averages/high scores distinct from general AFL match statistics.
- Mark unavailable opening/closing prices, match logs or other fields as blank / not available; never estimate them.
- Position eligibility should be labelled as the 2026 source's position field and not silently replaced with 2027 preseason positions.
- Any merged player records should be matched conservatively using full name and club, with ambiguous matches flagged for review.

## Current status (13 December 2026)

Source discovery and coverage checks are underway. A full verified workbook is not yet complete. In particular, historical price coverage and a downloadable match-level source still need to be reconciled before final workbook production.


5. **Official SuperCoach public API (candidate for the most complete historical pull)**
   - Technical documentation: https://github.com/DanielTomaro13/sportsdata-mcp/blob/main/documentation/SuperCoach.md
   - The documentation describes public, unauthenticated 2026 AFL endpoints for player-season summaries, per-round player scores and position eligibility. Its example flow requests each round separately with the `player_match_stats` embed.
   - The endpoint is documented, but direct retrieval through the available web interface returned an access error. It has not yet been independently queried or validated in this run.
