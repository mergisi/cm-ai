# Team and player data

Contribute complete squad databases as JSON packs. Each pack contains teams and their players in CM AI's existing team-export format; individual player files are not directly importable.

## Where to put a pack

- `current/`: current league squads, for example `current/turkey-super-lig-2026-27.json`
- `historical/`: past-season or classic squad snapshots, for example `historical/england-2001-02.json`
- `fictional/`: fictional, fantasy or challenge squads; see [the fictional example](fictional/cm-ai-fictional-clubs.json).

Use lowercase, hyphenated filenames. A historical or fantasy pack is a collection of squads, not a new competition format: CM AI still uses its existing league rules.

## Format

In the Team Editor, use **Export teams** as the authoritative template. Keep a top-level `teams` array, each team's `name` and `players`, and each player's `name`, `pos` and numeric `rating`. Keep every player inside a team and one complete, playable database in each JSON file. Do not add unsupported fields.

For a playable pack: include 2–24 teams with unique names of 1–32 characters; each team needs 11–30 players with names of 1–32 characters. Positions are `GK`, `DF`, `MF` or `FW`; ratings are integers from 1 to 99. The first 11 players are the starting lineup, with a goalkeeper first.

## Contribute

1. Fork the repository and create a branch. Export a team database and edit it into a valid JSON pack using the format above.
2. Back up your editor database. Import the pack with **Import teams**, check teams, players, positions, ratings and starting lineups, and try starting a season.
3. Add the file in the appropriate folder and open a pull request. Describe the pack, season or version, sources, rating method, permission to share and how you tested it. Maintainers review contributions before merging.

Submit only original data or data you have permission to share. Do not include private information. Metadata belongs in the PR or documentation, not in new JSON fields.

## Use a pack

Download the raw JSON from GitHub and import it in the Team Editor. Export your existing editor database first: importing replaces that database, while the current season remains intact. Then select a team and start a new season. Packs are not loaded automatically when a PR is merged and imports are not merged together.
