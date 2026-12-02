# GrimKeep - Dice Cup / Чаша Костей v1.1 (EN | RU, 0 .exe)

In-game mod menu for **GrimKeep** (`v1.0.4973+`, Steam), plus Cheat Engine table (`.CT`) and starter save (`PlayerSaveData.json`). Zero `.exe` files, instant `EN | RU` toggle inside the overlay, Steam Deck `80% / 100% / 125%` scale, gamepad `L3 + R3`, and full `Alt+0` rollback.

![Dice Cup v1.1 for GrimKeep](docs/screenshots/mod_01_dice_live.png)

## Features (v1.1)

- **Live Dice Table & Combo Calculator**: click any die to set face `1-6`, 4 one-click combo presets (`Six 6s / Royal`, `1-6 Straight`, `Full House`, `Four Sixes`), live `Select Best ATK` / `Select Best DEF` optimal hand calculator, 4 themed Bowl Presets (`Crit Sixes`, `Poison Bowl`, `Fortress`, `Gold Rush`) + 3 persistent custom bowl slots, and 10 special dice types for hand or bag.
- **Grimoire (296 items)**: search (`ё -> е`), type/rarity filters (`Legendary`, `Rare`, `Uncommon`, `Common`), direct spawn of relics, consumables, and skills into active run slots, `+1` relic/consumable slots, and skill tree unlock.
- **Combat & Map Director**: override enemy intents (`Guard`, `Flee`, `Feint`, `Reroll`), apply/clear statuses, revive on Death Die, reveal all map nodes, boost rare (`+30%`) / legendary (`+50%`) reward weights, unlock all 7 profile heroes (`0` achievements triggered), god mode (`Alt+1`), gold freeze (`Alt+2`), infinite rerolls (`Alt+3`), enemy `1 HP` (`Alt+4`), and game speed `0.5x-3x`.
- **Extras in GitHub Release**: `GrimKeep_RU_v1.1.CT` (5 reversible Cheat Engine scripts) and `GrimKeep-Save-RU-v1.1.zip` (7 heroes, 2,000 skill points, 0 achievements).

## Screenshots

| Live Dice Table, Combo Calc & Bowl Presets | Grimoire (296 relics, consumables, skills) |
| :---: | :---: |
| ![Live Dice Table and Combo Calc](docs/screenshots/mod_01_dice_live.png) | ![Grimoire 296 items](docs/screenshots/mod_02_grimoire_ru.png) |

| Combat & Map Director | Steam Deck 80% scale (1280x800) |
| :---: | :---: |
| ![Combat and Map Director](docs/screenshots/mod_03_combat_director.png) | ![Steam Deck 80% UI](docs/screenshots/mod_04_deck_80.png) |

## Install / Установка

### Windows
1. Close `GrimKeep`.
2. Extract `GrimKeep-DiceCup-Nexus-v1.1.zip` and copy `payload/files/winhttp.dll` next to `GrimKeep.exe`.
3. Launch the game and press `F1` (or `L3 + R3` on gamepad). Press `ESC` to close the window, `Alt+0` to reset active modes.

### Steam Deck / Linux (Proton)
1. Extract the archive and run `sh install-steamdeck.sh`.
2. Set Steam launch options:
   ```text
   WINEDLLOVERRIDES="winhttp=n,b" %command%
   ```

### Uninstall / Удаление
Delete `winhttp.dll` (and optional `grimkeep_dicecup.ini`) from the game folder.

### Cheat Table & Starter Save
- **Cheat Engine**: open `GrimKeep_RU_v1.1.CT` in Cheat Engine `7.5+`, attach to `GrimKeep.exe`, and toggle scripts (God Mode, Gold +1000, Infinite Rerolls, Enemy 1 HP, Speed x2).
- **Save**: back up your `Profile1` folder and copy `Profile1/PlayerSaveData.json` to `%USERPROFILE%\AppData\LocalLow\Resolution Games\GrimKeep\GrimKeepSaves\`.

## VirusTotal

| File | Result | Report |
| :--- | :---: | :--- |
| `GrimKeep-DiceCup-Nexus-v1.1.zip` | 1 / 67 | [Open](https://www.virustotal.com/gui/file/a42b256206cec871a65cf3d4f909272432bcee359aa29a410b812ed4ae634d59) |
| `GrimKeep-CheatTable-RU-v1.1.zip` | 0 / 63 | [Open](https://www.virustotal.com/gui/file/71bd91c4db38bade0deaa372422257b583a7b21ef05dd82d063dd118b18aea23) |
| `GrimKeep_RU_v1.1.CT` | 0 / 55 | [Open](https://www.virustotal.com/gui/file/e2bc457b7eab6248b95e8e16c91df5ee73e09cfa7cd7ef0eadb388a78a8a3d43) |
| `GrimKeep-Save-RU-v1.1.zip` | 0 / 63 | [Open](https://www.virustotal.com/gui/file/319fb1caafb2a4be38991b7426cf8b317840bedbae94f5df04149f494b576164) |
