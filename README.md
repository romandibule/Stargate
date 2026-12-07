# Stargate – Hytale Mod
<p align="center">
  <img src="https://raw.githubusercontent.com/romandibule/Stargate/refs/heads/main/Stargate_Banner.png" />
</p>
A Hytale mod that adds multi-world capable Gate/Portal teleportation, inspired by the *Stargate* Franchise.

Build a Stargate, place it on your world, pick a destination, and step through !

> ⚠️ This mod is in active development. Tested on Hytale **0.8.0-pre.8**. Backup your world and server before updating to a newer release.
---
## Features

- **Stargate block** and **DHD block** (dialing device), both craftable
- **Quick dial**: a custom interface listing every reachable gate, with search
- **38-second connection**, one-way only, just like in the show
- **Travel** for players and NPCs, including players riding a mount, a boat or minecart
- **Map markers** for every gate
- **Status HUD** Showing info on the nearest active gate
- **Translations**: English (en-US)
- **Admin commands**
- **Permissions**: LuckPerms compatible
- **Config file**

## Installation

1. Download the latest version from [CurseForge](https://www.curseforge.com/hytale/mods/stargate) or from the ingame Mod Browser.
2. Put the `.jar` file in the `mods` folder of your server or world.
3. Launch the game.


## How to use

1. Craft a **Stargate** and a **DHD**.
2. Place the gate, then place the DHD nearby: they link automatically.
3. Press **F** on the DHD and pick a destination from the list.
4. Walk through the gate . it stays active for 38 seconds.

## Commands

| Command | Purpose | Permission |
|---|---|---|
| `/stargate list` | List all gates | Everyone |
| `/stargate info` | Show information about a gate | Everyone |
| `/stargate remove`, `rename`, `tp`, `dial`, `close`, `menu`, `purge`, `reload` | Administration | `stargate.admin` |

## Configuration

The config file is generated on first launch. Among other things, it lets you adjust:
the travel fade, the exit distance, the one-gate-per-chunk limit, the maximum number of gates per player,
travel between worlds, sounds, notifications and map markers.

After editing it, run `/stargate reload`.

## Roadmap

- [x] Gate and DHD blocks, quick dial, 38-second travel
- [x] Gate Status HUD HUD
- [x] NPCs and mounts can travel through Gates
- [x] Minecarts and boats can traver through Gates
- [x] Kawoosh __(wip)__
- [x] Event horizon VFX __(wip)__

## Community

- 🐛Bugs and 💡suggestions: the [Issues](../../issues) tab
