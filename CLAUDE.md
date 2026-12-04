# LifeisRoblox

A Roblox game. Code is written in **Luau** and synced into Roblox Studio with **Rojo**.
Claude can't open Roblox Studio: it writes scripts here, and the owner syncs and playtests them in Studio.

## Where code goes

| Folder        | Ends up in Roblox at                         | Runs on        |
|---------------|----------------------------------------------|----------------|
| `src/server`  | `ServerScriptService.Server`                 | Server         |
| `src/client`  | `StarterPlayer.StarterPlayerScripts.Client`  | Each player    |
| `src/shared`  | `ReplicatedStorage.Shared`                   | Both (modules) |

File names decide the script type:
- `Name.server.luau` = Script (server)
- `Name.client.luau` = LocalScript (client)
- `Name.luau` = ModuleScript

The folder mapping lives in `default.project.json`.

## Rules for writing code

- Start every file with `--!strict`.
- Get services with `game:GetService(...)`.
- Put tunable numbers (prices, timers, rewards) in `src/shared/Config.luau`, not inside scripts.
- Never trust the client: coins, damage, purchases and anything else that matters are decided on the server.
  The client asks through a RemoteEvent/RemoteFunction, and the server checks the request before acting.
- Use `task.wait`, `task.spawn`, `task.delay`, not the old `wait`, `spawn`, `delay`.
- Handle players who joined before a script ran (loop over `Players:GetPlayers()` as well as `PlayerAdded`).
- Use a short comment at the top of each file saying what it does.

## Talking to the owner

- The owner is learning. Explain changes in simple words.
- After a change, say what to do in Studio to see it, e.g. "Sync with Rojo, press Play, and watch the leaderboard."
- If something needs to be built by hand in Studio (parts, maps, models, UI layout), say exactly what to create, its name, and where it goes.
