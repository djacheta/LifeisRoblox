# LifeisRoblox

A Roblox game written in Luau and synced into Roblox Studio with [Rojo](https://rojo.space).

## First-time setup (on your computer)

1. Install [Rokit](https://github.com/rojo-rbx/rokit), then in this folder run `rokit install`. That installs Rojo.
2. In Roblox Studio, install the **Rojo** plugin (search "Rojo" in the Creator Store, by Rojo).
3. In this folder, run `rojo serve`.
4. Open a place in Studio, click the **Rojo** button in the Plugins tab, then **Connect**.

Your scripts now appear in Studio and update live when the files change.

## Getting new changes from Claude

1. `git pull` in this folder.
2. Keep `rojo serve` running, and Studio picks up the changes.
3. Press **Play** in Studio to test.

## Project layout

- `src/server` – server scripts (ServerScriptService)
- `src/client` – player scripts (StarterPlayerScripts)
- `src/shared` – modules both sides use (ReplicatedStorage)
- `CLAUDE.md` – instructions Claude reads every session
- `.claude/skills` – step-by-step recipes Claude follows for common jobs
