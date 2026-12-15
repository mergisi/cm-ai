# :soccer: CM AI

CM AI is a browser-based football management prototype inspired by classic management games.

![Match Centre showing live commentary](match-centre.png)

![Browser: local HTML](https://img.shields.io/badge/Browser-local%20HTML-1f6feb?logo=html5&logoColor=white) ![Play: offline after download](https://img.shields.io/badge/Play-offline%20after%20download-2ea44f) ![Squads: JSON import](https://img.shields.io/badge/Squads-JSON%20import-8957e5?logo=json&logoColor=white)

Choose a club, play a season and build your own squads.

This repository contains CM AI, not the original Championship Manager 01/02 game or installer.

## Get started

On this repository, choose **Code → Download ZIP**, unzip the archive and open **CM-AI-Setup.html** in a browser. Chrome has been used to test the local file. Choose **Start New Game** and follow the setup, or choose **Quick Start Game**.

The game is designed to run offline after download. You do not need an AI service to play.

## What you can do

Play a league season and see the table, fixtures and results. Follow match commentary, adjust tactics and make substitutions. Create clubs and edit player names, roles and skills in the Team Editor. Import or export team data, and save or load your progress.

## Build and import teams

Open **Team Editor** to add an empty club or one with a sample squad. Save each player row before moving on. The first 11 players start; put a goalkeeper first. Editor changes apply to new seasons. Select a club and use **Start season with this club** when ready.

Use **Export teams** to download the editor database as JSON. Keep a backup before importing: **Import teams** replaces the editor database, while the current season stays intact.

To create squads with ChatGPT or Claude, export the sample teams first. Attach the exported JSON (or paste its contents) in a new chat. Copy the prompt below, replace [your clubs] with the teams you want, and send it with the JSON. Save the response as a .json file, import it in the Team Editor, and check the clubs, roles and ratings before starting a new season. AI-generated data may contain mistakes.

Example prompt:

```
Using the attached or pasted CM AI team export as a template, create squads for [your clubs].
Preserve the exact JSON structure, field names, data types and role values.
For each club, put a goalkeeper first and the starting 11 in the first 11 positions.
Return the complete valid JSON only, without Markdown or explanations.
If no template is provided, ask me to provide it instead.
```

## Save and move your game

Local autosave is active. In **Save / Load**, use **Export save** to keep a backup before changing browsers, moving the game or clearing browser data. **Load save** restores both the editor and the season.

## Project status and license

CM AI is a prototype. No license file is currently included in this repository.

## Contributing

Fork this repository, create a branch, and open a pull request with your changes. Contributions of teams are welcome.

To contribute teams, export them as JSON from the Team Editor and add the file under `data/teams/` in your fork. Back up your editor database first, then test the file with Import teams; importing replaces the editor database. Describe the teams and your test in the pull request. Team files must be imported manually; adding a file does not automatically add clubs to the default database.

See the [team data contribution guide](data/teams/README.md) for package formats, folder paths, and the review checklist.

Share only data and assets you have permission to contribute, and do not include private information.

## Screenshots

### Team editor
![Team Editor showing the fictional Ashmere Athletic squad](team-editor.png)

### Tactics
![Ashmere Athletic in a 4-3-3 formation](tactics.png)


