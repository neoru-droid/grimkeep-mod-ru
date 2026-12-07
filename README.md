<!-- NEORU_EN_START -->
[Русский ↓](#user-content-ru) · [English Showcase](https://neoru-droid.github.io/en/games/grimkeep/)

# GrimKeep - Dice Cup v1.1

In-game dice tray, combo calculator, and sandbox overlay (`winhttp.dll`) for **GrimKeep** (`v1.0.4973+`, Steam), plus a Cheat Engine table (`.CT`) and starter save (`PlayerSaveData.json`). Supports instant English and Russian language switching inside the overlay, Steam Deck `80% / 100% / 125%` scale, gamepad `L3 + R3`, and `Alt+0` full reset. All builds and updates are open to everyone; support on [Boosty](https://boosty.to/cd_tixo) is completely voluntary.

**[Video demo, screenshots & download on the Showcase](https://neoru-droid.github.io/en/games/grimkeep/)**

Mirror: [GitHub Releases](https://github.com/neoru-droid/grimkeep-mod-ru/releases/latest) · Optional support & patch alerts: [Boosty](https://boosty.to/cd_tixo/posts/df614f99-f1d8-4de7-bbf2-9179d3002e81)

![Dice Cup v1.1 - Live Dice Table and Combo Calculator](docs/screenshots/mod_01_dice_live.png)

## Features

- **Live Dice Table & Combo Calculator**: click any die to set face `1-6`, combo presets (`Six 6s / Royal`, `1-6 Straight`, `Full House`, `Four Sixes`), `Select Best ATK` and `Select Best DEF` hand calculator, themed Bowl Presets (`Crit Sixes`, `Poison Bowl`, `Fortress`, `Gold Rush`) plus 3 persistent custom bowl slots, and special dice types for hand or bag.
- **Grimoire**: search (`ё -> е`) with type and rarity filters (`Legendary`, `Rare`, `Uncommon`, `Common`), spawn relics, consumables, and skills directly into active run slots, expand relic and consumable slots, and unlock the skill tree.
- **Combat & Map Director**: override enemy intents (`Guard`, `Flee`, `Feint`, `Reroll`), apply or clear statuses, revive on Death Die, reveal all map nodes, boost rare (`+30%`) and legendary (`+50%`) reward weights, unlock all profile heroes, god mode, gold freeze, infinite rerolls, enemy `1 HP`, and game speed `0.5x-3x`.
- **Extras in Releases**: `GrimKeep_RU_v1.1.CT` (reversible Cheat Engine scripts) and `GrimKeep-Save-RU-v1.1.zip` (starter save with all heroes unlocked and `2,000` skill points).

## Screenshots

| Live Dice Table, Combo Calc & Bowl Presets | Grimoire (Relics, Consumables & Skills) |
| :---: | :---: |
| ![Live Dice Table and Combo Calculator](docs/screenshots/mod_01_dice_live.png) | ![Grimoire with search and rarity filters](docs/screenshots/mod_02_grimoire_ru.png) |

| Combat & Map Director | Steam Deck 80% Scale (1280x800) |
| :---: | :---: |
| ![Combat and Map Director controls](docs/screenshots/mod_03_combat_director.png) | ![Dice Cup at 80% scale on Steam Deck](docs/screenshots/mod_04_deck_80.png) |

## Install

### Windows
1. Close `GrimKeep`.
2. Download the mod menu archive from [GitHub Releases](https://github.com/neoru-droid/grimkeep-mod-ru/releases/latest), unpack it, and copy `payload/files/winhttp.dll` next to `GrimKeep.exe`.
3. Launch the game and press `F1` (or `L3 + R3` on gamepad). Press `ESC` to close, `Alt+0` to reset active modes.

### Steam Deck / Linux (Proton)
1. Download and unpack the mod menu archive, then run `sh install-steamdeck.sh`.
2. Add to Steam Launch Options:
   ```text
   WINEDLLOVERRIDES="winhttp=n,b" %command%
   ```

### Uninstall
Delete `winhttp.dll` (and optional `grimkeep_dicecup.ini`) from the game folder.

### Cheat Table & Starter Save
- **Cheat Engine**: open `GrimKeep_RU_v1.1.CT` in Cheat Engine `7.5+`, attach to `GrimKeep.exe`, and enable scripts one by one (God Mode, Gold `+1000`, Infinite Rerolls, Enemy `1 HP`, Speed `x2`).
- **Starter Save**: close the game, press `Win+R`, open `%USERPROFILE%\AppData\LocalLow\Resolution Games\GrimKeep\GrimKeepSaves\` (create the folder if it does not exist yet), back up your `Profile1` folder, and copy `Profile1/PlayerSaveData.json` from `GrimKeep-Save-RU-v1.1.zip`.

## VirusTotal & SHA-256

| File | Result | SHA-256 | Report |
| :--- | :---: | :--- | :--- |
| Dice Cup v1.1 | 1 / 67 | `a42b256206cec871a65cf3d4f909272432bcee359aa29a410b812ed4ae634d59` | [Open](https://www.virustotal.com/gui/file/a42b256206cec871a65cf3d4f909272432bcee359aa29a410b812ed4ae634d59) |
| `GrimKeep-CheatTable-RU-v1.1.zip` | 0 / 63 | `71bd91c4db38bade0deaa372422257b583a7b21ef05dd82d063dd118b18aea23` | [Open](https://www.virustotal.com/gui/file/71bd91c4db38bade0deaa372422257b583a7b21ef05dd82d063dd118b18aea23) |
| `GrimKeep_RU_v1.1.CT` | 0 / 55 | `e2bc457b7eab6248b95e8e16c91df5ee73e09cfa7cd7ef0eadb388a78a8a3d43` | [Open](https://www.virustotal.com/gui/file/e2bc457b7eab6248b95e8e16c91df5ee73e09cfa7cd7ef0eadb388a78a8a3d43) |
| `GrimKeep-Save-RU-v1.1.zip` | 0 / 63 | `319fb1caafb2a4be38991b7426cf8b317840bedbae94f5df04149f494b576164` | [Open](https://www.virustotal.com/gui/file/319fb1caafb2a4be38991b7426cf8b317840bedbae94f5df04149f494b576164) |

## Links

- [GitHub Releases](https://github.com/neoru-droid/grimkeep-mod-ru/releases/latest)
- [Game page with demo video and screenshots](https://neoru-droid.github.io/en/games/grimkeep/)
- [Boosty (optional voluntary support)](https://boosty.to/cd_tixo)

Author: **neoru-droid**
<!-- NEORU_EN_END -->

---

<a id="user-content-ru"></a>

# GrimKeep - Чаша Костей v1.1

Сделал Чашу Костей (`winhttp.dll`) для **GrimKeep** (`v1.0.4973+`, Steam), плюс таблицу Cheat Engine (`.CT`) и стартовое сохранение (`PlayerSaveData.json`). Внутри окна переключаются русский и английский язык, есть масштаб `80% / 100% / 125%` под Steam Deck, вызов с геймпада по `L3 + R3` и полный сброс по `Alt+0`. Все сборки и обновления открыты сразу для всех, поддержка на [Boosty](https://boosty.to/cd_tixo) полностью добровольная.

**[Видео-демо, скриншоты и файлы на витрине](https://neoru-droid.github.io/games/grimkeep/)**

Зеркало: [GitHub Releases](https://github.com/neoru-droid/grimkeep-mod-ru/releases/latest) · Обновления и поддержка: [Boosty](https://boosty.to/cd_tixo/posts/df614f99-f1d8-4de7-bbf2-9179d3002e81) · [Telegram @neoru_droid](https://t.me/neoru_droid)

![Чаша Костей v1.1 - стол костей и расчёт комбинаций](docs/screenshots/mod_01_dice_live.png)

## Что внутри

- **Стол костей и калькулятор комбинаций:** клик по любой кости меняет грань `1-6`, быстрые комбинации (шесть шестёрок, стрит `1-6`, фулл-хаус, четыре шестёрки), расчёт лучшей руки на атаку или защиту, готовые наборы Чаши (криты на шестёрках, яд, крепость, золото) и 3 своих сохраняемых слота, плюс выдача особых костей в руку или мешок.
- **Гримуар:** поиск с учётом `ё -> е`, фильтры по типу и редкости (легендарные, редкие, необычные, обычные), выдача реликвий, расходников и навыков прямо в активный забег, дополнительные слоты и открытие дерева навыков.
- **Режиссёр боя и карты:** смена намерений врагов (защита, побег, финт, переброс), наложение и снятие статусов, воскрешение на Кости Смерти, раскрытие всех узлов карты, повышение шансов редких (`+30%`) и легендарных (`+50%`) наград, открытие всех героев профиля, бессмертие, заморозка золота, бесконечные перебросы, `1 HP` у врагов и скорость игры `0.5x-3x`.
- **Дополнительно в релизе:** `GrimKeep_RU_v1.1.CT` (обратимые скрипты Cheat Engine) и `GrimKeep-Save-RU-v1.1.zip` (стартовое сохранение со всеми героями и `2 000` очков навыков).

## Скриншоты

| Стол костей, калькулятор и наборы Чаши | Гримуар (реликвии, расходники, навыки) |
| :---: | :---: |
| ![Стол костей и расчёт комбинаций](docs/screenshots/mod_01_dice_live.png) | ![Гримуар с поиском и фильтрами](docs/screenshots/mod_02_grimoire_ru.png) |

| Режиссёр боя и карты | Масштаб 80% для Steam Deck (1280x800) |
| :---: | :---: |
| ![Режиссёр боя и карты](docs/screenshots/mod_03_combat_director.png) | ![Чаша Костей на Steam Deck 80%](docs/screenshots/mod_04_deck_80.png) |

## Установка и удаление

### Windows
1. Закрой `GrimKeep`.
2. Скачай архив мод-меню из [GitHub Releases](https://github.com/neoru-droid/grimkeep-mod-ru/releases/latest), распакуй и скопируй `payload/files/winhttp.dll` рядом с `GrimKeep.exe`.
3. Запусти игру и нажми `F1` (или `L3 + R3` на геймпаде). `ESC` закрывает окно, `Alt+0` сбрасывает активные режимы.

### Steam Deck / Linux (Proton)
1. Скачай и распакуй архив, затем выполни `sh install-steamdeck.sh`.
2. Добавь в параметры запуска Steam:
   ```text
   WINEDLLOVERRIDES="winhttp=n,b" %command%
   ```

### Удаление
Удали `winhttp.dll` (и при желании `grimkeep_dicecup.ini`) из папки игры.

### Таблица Cheat Engine и стартовое сохранение
- **Cheat Engine:** открой `GrimKeep_RU_v1.1.CT` в Cheat Engine `7.5+`, подключись к `GrimKeep.exe` и включай скрипты по одному (бессмертие, золото `+1000`, бесконечные перебросы, `1 HP` у врагов, скорость `x2`).
- **Стартовое сохранение:** закрой игру, нажми `Win+R`, открой `%USERPROFILE%\AppData\LocalLow\Resolution Games\GrimKeep\GrimKeepSaves\` (создай папку, если её ещё нет), сохрани копию своей папки `Profile1` и скопируй `Profile1/PlayerSaveData.json` из архива `GrimKeep-Save-RU-v1.1.zip`.

## Ссылки

- [Скачать в GitHub Releases](https://github.com/neoru-droid/grimkeep-mod-ru/releases/latest)
- [Страница игры с видео-демо и скриншотами](https://neoru-droid.github.io/games/grimkeep/)
- [Telegram @neoru_droid - обновления и фиксы под патчи](https://t.me/neoru_droid)
- [Поддержать проект на Boosty (добровольно)](https://boosty.to/cd_tixo)

Автор: **neoru-droid**
