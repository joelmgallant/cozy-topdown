# cozy-topdown

A cozy, pixel-art, top-down 2D game, built in [Godot](https://godotengine.org).

Right now it is a playable starting point: walk around two small levels, talk to
NPCs, pick up coins, and take on a simple quest. Everything else is ours to decide.

![The main floor](docs/screenshot-main-floor.png)

## Start here

- **New to Godot or GitHub?** Read [GETTING_STARTED.md](GETTING_STARTED.md). It walks
  through installing everything and making your first five changes. No coding needed.
- **Want to learn more?** [LEARNING.md](LEARNING.md) lists the best free tutorials.

## Requirements

- **Godot 4.7.x** (standard version, not .NET). Both of us should stay on the same
  version, so Godot doesn't rewrite files back and forth between versions.

## Controls

| Key | Action |
|---|---|
| WASD | Move |
| Space | Dash |
| Left mouse | Punch |
| Right mouse | Spinning kick |

## What's in the project

| Folder | What lives there |
|---|---|
| `Art/` | Tilesets, fonts, icons, music (`Art/Audio`), and sound effects |
| `Scenes/Levels/` | The two levels: `MainFloor` (where the game starts) and `Basement01` |
| `Scenes/Player/` | The player character, its animation frames, and its scripts |
| `Scenes/NPC's/` | Characters. `Npc_OfficeWorker` talks. `Enemy` is kept for reference but isn't placed in any level |
| `Scenes/Interactables/` | Coins, level exits, area blockers |
| `Scripts/` | Shared code: game manager, audio, quests, and the state machine |

## Credits

This project started from **[TopdownStarter](https://github.com/ForlornU/TopdownStarter)
v1.5 by ForlornU** (MIT License). ForlornU's walkthrough videos explain how it is put
together. They're linked in [LEARNING.md](LEARNING.md).

Changes since then: upgraded to Godot 4.7, enemies removed from the levels, and new docs.

- m3x6 font by Daniel Linssen: <https://managore.itch.io/m3x6>

## License

MIT. See [LICENSE](LICENSE). The original copyright notice from ForlornU stays in place
as the license requires.
