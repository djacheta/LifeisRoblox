---
name: add-feature
description: Add a new gameplay feature to this Roblox game (e.g. a shop, a checkpoint, a power-up, a pet). Use when the owner asks for a new thing in the game.
---

# Adding a feature

1. **Understand it.** If the request is unclear, ask one short question. Otherwise pick sensible defaults and say what you picked.
2. **Plan the split.** Decide what runs on the server (anything that changes coins, items, health or saved data) and what runs on the client (UI, effects, input).
3. **Settings first.** Add any numbers the owner might want to tweak to `src/shared/Config.luau`.
4. **Remotes.** If the client and server need to talk, create the RemoteEvent from a server script inside a `Remotes` folder in `ReplicatedStorage`, and validate every request on the server.
5. **Write the scripts** following the rules in `CLAUDE.md`, one feature per file where possible.
6. **Studio steps.** If the feature needs parts or UI built in Studio, list exactly what to create, its name, and its location.
7. **How to test.** End with 2–4 simple steps for the owner to try it in Studio, and what they should see.
