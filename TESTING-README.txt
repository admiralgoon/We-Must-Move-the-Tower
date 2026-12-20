WE MUST MOVE THE TOWER — TEST BUILD

Included:
- Existing playable game (daily puzzle, challenge, practice, original campaign, tutorial)
- Daily Village player-facing terminology
- Reclamation unlock gate framework (complete an original campaign)
- Updated low-poly/isometric forest + stacked-dice-tower PWA artwork
- Updated app icons and service-worker cache version

Run locally:
1. Extract this ZIP.
2. Serve the folder from a local HTTP server (service workers do not work from file://).
   Example: python -m http.server 8000
3. Open http://localhost:8000 in a browser.

For installed PWA testing, deploy the extracted folder to the same hosting location as the
current game, then reload/update the installed app. The service-worker cache has been bumped.

Important scope note:
This build is a testable update to the existing game. The Reclamation gameplay loop,
local multi-player profiles, player-specific achievements, and cross-device leaderboard
backend are not implemented in this package yet. The Reclamation button is intentionally
shown as locked/under preparation; its unlock flag is recorded after an original campaign.
Existing game save keys and core game rules are preserved.
