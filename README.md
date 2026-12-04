# Shi Death Roll

Death Roll, Strip and Spill tournaments, High Noon Roulette, Sixfold Requiem and traditional 90-ball Bingo for Dalamud API 15.

## Install

Add this URL to Dalamud's custom plugin repositories:

https://raw.githubusercontent.com/Skieden/DeathRoll/main/pluginmaster.json

Install **Death Roll**, then open `/dr` or `/deathroll`.

Direct download: [latest.zip](https://raw.githubusercontent.com/Skieden/DeathRoll/main/latest.zip).

## Current release — 1.6.3

- Strip and Spill announces each match's winner and loser by name. A first loss means the winner asks a Truth and the loser removes their top. A second loss means a Dare, bottoms removal and elimination.
- Each completed Strip and Spill match has a two-minute break before the next match starts automatically. The countdown persists through plugin reloads. Cancellation and undo invalidate a pending break.
- New High Noon Roulette games give each player one life. Older saved games retain their original rules.
- Includes the host's 90-ball Bingo features. Players can use the separate [Bingo Companion](https://github.com/Skieden/BingoCompanion).

Public announcements use the plugin's existing Shout setting. Loading the plugin does not itself announce a new game.

This repository distributes the tested plugin binaries. Player histories, scoreboards, configuration, logs and development control files are not included.

Validation: 25 deterministic checks passed for the timer, reload persistence, consequences and roulette compatibility; the running plugin reloaded successfully through CLI.

## Installer identity

Version 1.6.3 uses the unique internal identifier ShiDeathRoll to avoid a collision with the official DeathRoll plugin. The installer displays **Shi Death Roll**. The repository URL remains unchanged.

If an older local DeathRoll build is loaded, disable it before enabling this build to avoid duplicate /dr commands. Existing local installs are not automatically replaced. To retain an older local history, copy its scoreboard.json into the new plugin configuration directory while both plugins are stopped.
