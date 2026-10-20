# Installation

## 1. Pick the right file

| Your game | Download | Also needs |
|---|---|---|
| Minecraft 1.19.2 with **Forge** | [`advancedinteractions-...+1.19.2-forge.jar`](https://www.curseforge.com/minecraft/mc-mods/advanced-interactions/files/9264418) | Forge 43 or newer |
| Minecraft 1.20.1 with **Forge** | [`advancedinteractions-...+1.20.1-forge.jar`](https://www.curseforge.com/minecraft/mc-mods/advanced-interactions/files/9264429) | Forge 47 or newer |
| Minecraft 1.20.1 with **NeoForge** | the same 1.20.1 **forge** file as above | NeoForge for 1.20.1 |
| Minecraft 1.20.1 with **Fabric** | [`advancedinteractions-...+1.20.1-fabric.jar`](https://www.curseforge.com/minecraft/mc-mods/advanced-interactions/files/9264468) |  [**Fabric API**](https://www.curseforge.com/minecraft/mc-mods/fabric-api/files/8784061) |

All versions need Java 17 or newer (most launchers handle this for you).

## 2. Install it

**Singleplayer:** put the file in your game's `mods` folder and start the game.

**Multiplayer:** the mod is needed on **both** sides:
- put the file in the **server's** `mods` folder
- every player puts the **same file** in their own `mods` folder

If players don't have it, they can't join the server.

## 3. Check it works

Join a world as an operator (or with cheats on) and type:

`/aholo spawndemo`

A showcase hologram appears in front of you. If you see it, you're done! Head to [Your First Hologram](LINK: Your First Hologram page).

## Controls

| Key | What it does |
|---|---|
| **Right-Click** | Click the hologram button you're looking at |
| **H** | Open the hologram editor (operators only) |

You can change both in *Options → Controls*.

## Where the files are

| What | Where |
|---|---|
| Server settings (Forge / NeoForge) | `serverconfig/advancedinteractions-server.toml` inside the world folder |
| Server settings (Fabric) | `config/advancedinteractions-server.json` |
| Templates | `config/advancedinteractions/templates/` |
| Images for holograms | `config/advancedinteractions/images/` |
| Action log | `advancedinteractions/logs/` inside the world folder |

## Optional mods

AdvancedInteractions works on its own. These add extra features when installed:

- **Lightman's Currency**: shops and button costs can use its coins and bank (LINK: Lightman's Currency)
- **LuckPerms**: permission-based views, locks and editor access (LINK: LuckPerms)
- **FTB Quests / FTB Teams**: quest and team placeholders (LINK: FTB Quests)

## Something not working?

- **"Mod rejections" or missing-mod message when joining:** the player's file doesn't match the server's. Use the exact same file.
- **Fabric crashes on start:** Fabric API is missing.
- **More help:** [FAQ / Troubleshooting](LINK: FAQ page)
