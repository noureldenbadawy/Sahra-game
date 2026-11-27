# Sahra

Sahra is an online multiplayer party-game platform. Players join a room and play short social games together, such as quiz, spy and stop.

## Architecture

Each game is a self-contained module built on a common `GameModule<Config, State, Action>` interface, so new games can be added without touching the core.

- `validateConfig`: rejects out-of-bounds settings
- `setup`: assigns roles and picks questions
- `onAction`: the server validates every player action
- `onTimer`: handles phase timeouts
- `onDisconnect` / `onReconnect`: handles dropped players
- `viewFor`: filters secrets per player, so nobody sees hidden info
- `results`: match scoring and unified performance stats

Each module declares its capabilities: ranked mode, teams, spectator policy, safe-mode readiness, and min/max players.

## Design principles

- Server-authoritative: clients never decide game state
- Per-player views protect hidden roles and answers
- Modular games with a unified results format
