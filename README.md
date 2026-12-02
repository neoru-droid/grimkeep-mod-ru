# GrimKeep - Чаша Костей (Lite + Full, .CT и сохранение)

[Видео-демо и файлы на сайте](https://neoru-droid.github.io/games/grimkeep/) · [Полная версия на Boosty (ранний доступ до 16.12.2026)](https://boosty.to/cd_tixo/posts/df614f99-f1d8-4de7-bbf2-9179d3002e81) · [Lite, .CT и сейв на Boosty](https://boosty.to/cd_tixo/posts/ac8b2b04-c136-4dc1-bd39-1ac0ff356d04) · [Telegram @neoru_droid](https://t.me/neoru_droid)

Внутриигровое мод-меню на русском языке для **GrimKeep** (`v1.0.4973`, Steam): живой стол костей, 10 видов особых костей, русский Гримуар из 296 реликвий и навыков, режиссёр боя и карты.

![Чаша Костей для GrimKeep](docs/screenshots/cover_playground.png)

## Что входит в бесплатный Lite

Всё из таблицы `.CT` прямо в окне игры плюс быстрые удобства:

- **Бой и ресурсы:** Бессмертие героя (`Alt+1`), Полное лечение, Макс. HP `+50`, Заморозка золота (`Alt+2`), Золото `+250` / `+1 000`, Щит `+100`, Бесконечные перебросы (`Alt+3`), Множитель урона `1x / 2x / 5x`, Враг `1 HP` (`Alt+4`), Очки навыков профиля `+25` и пресет «Комфорт» в 1 клик.
- **Удобство и экраны:** мини-HUD активных режимов, масштаб `80 / 100 / 125%` (Steam Deck / 1080p / 4K), офлайн-бэкап `PlayerSaveData.json`, паник-сброс `Alt+0` и геймпад `L3 + R3`.

## Что добавляет полная версия (Full)

- **Живой стол костей:** клик по любой из 6 костей задаёт грань `1-6`, 4 пресета комбо в 1 клик (`Шесть 6-к / Королевский`, `Шесть подряд`, `Фулл-хаус`, `Каре`) и выдача 10 видов особых костей в руку или мешок (`Ядовитая`, `Сильная`, `Смертельная`, `Бронированная`, `Золотая`, `Целебная`, `Шестёрки`, `Высокая`, `Низкая`, `Заменить на 6`), расширение руки и мешка, снятие выгорания комбо.
- **Русский Гримуар (296 предметов):** поиск по названию (`ё -> е`), фильтры по типу и редкости (`Легендарная`, `Редкая`, `Необычная`, `Обычная`), выдача реликвий, расходников и навыков прямо в слоты забега, `+1` слот реликвий и расходников, открытие всех навыков дерева.
- **Режиссёр боя и карты:** подмена намерения врага (`Защита`, `Побег`, `Финт`, `Переброс`), наложение и снятие статусов (врагу и герою), воскрешение на Кости смерти, открытие всех узлов карты, шанс редких (`+30%`) и легендарных (`+50%`) наград, открытие всех 7 героев профиля (`0` достижений) и скорость игры `0.5x-3x`.
- В открытом релизе на GitHub также доступны таблица `GrimKeep_RU_v1.0.CT` (5 обратимых скриптов для Cheat Engine) и стартовое сохранение `PlayerSaveData.json` (7 открытых героев, 2 000 очков навыков, 0 достижений).

## Скриншоты из игры

| Живой стол костей 1-6 и особые кости | Русский Гримуар (296 предметов) |
| :---: | :---: |
| ![Живой стол костей 1-6](docs/screenshots/mod_01_dice_live.png) | ![Русский Гримуар 296 предметов](docs/screenshots/mod_02_grimoire_ru.png) |

| Бой и карта (враг 1 HP, реликвия в слоте) | Таблица Cheat Engine (5 скриптов) |
| :---: | :---: |
| ![Бой и карта в активном забеге](docs/screenshots/mod_03_combat_director.png) | ![Таблица Cheat Engine для GrimKeep](docs/screenshots/ce_live.png) |

## Установка

### Windows

1. Закрой игру `GrimKeep`.
2. Распакуй архив целиком в отдельную папку и запусти `GrimKeep-Trainer-Setup.exe` (для Full) или `install-manual.bat` (для Lite / ручной установки). Либо скопируй `payload\files\winhttp.dll` в папку с `GrimKeep.exe`.
3. В игре открой меню клавишей `F1` (или `L3 + R3` на геймпаде), `ESC` закрывает окно, `Alt+0` сбрасывает режимы.

### Steam Deck / Linux (Proton)

1. Распакуй архив и выполни `sh install-steamdeck.sh`.
2. Добавь в параметры запуска игры в Steam:
   ```text
   WINEDLLOVERRIDES="winhttp=n,b" %command%
   ```

### Таблица `.CT` и стартовое сохранение

- **Таблица Cheat Engine:** открой `GrimKeep_RU_v1.0.CT` в Cheat Engine `7.5+`, выбери процесс `GrimKeep.exe` и включай нужные строки (бессмертие, золото `+1 000`, бесконечные перебросы, враг `1 HP`, скорость `x2`).
- **Стартовое сохранение:** сделай резервную копию своей папки `Profile1` и скопируй `Profile1/PlayerSaveData.json` в `%USERPROFILE%\AppData\LocalLow\Resolution Games\GrimKeep\GrimKeepSaves\` (Windows) или `<compatdata>/3509380/pfx/drive_c/users/steamuser/AppData/LocalLow/Resolution Games/GrimKeep/GrimKeepSaves/` (Steam Deck).

### Удаление

Запусти установщик снова и нажми «Удалить мод-меню» (или удали `winhttp.dll` из папки с игрой).

## Проверка VirusTotal

| Файл | Результат | Отчёт |
| :--- | :---: | :--- |
| `GrimKeep-Trainer-RU-v1.0.zip` | 6 / 67 | [Открыть](https://www.virustotal.com/gui/file/74da6fa8741e4453d70bd59c4a513f11652dbde958dfce70298366fc32581755) |
| `GrimKeep-Lite-RU-v1.0.zip` | 1 / 67 | [Открыть](https://www.virustotal.com/gui/file/ec4afbb2218aa031f44736fe2258c29d69756c2dd64b831a6f68cdbef70a0687) |
| `GrimKeep-CheatTable-RU-v1.0.zip` | 0 / 63 | [Открыть](https://www.virustotal.com/gui/file/71bd91c4db38bade0deaa372422257b583a7b21ef05dd82d063dd118b18aea23) |
| `GrimKeep_RU_v1.0.CT` | 0 / 55 | [Открыть](https://www.virustotal.com/gui/file/e2bc457b7eab6248b95e8e16c91df5ee73e09cfa7cd7ef0eadb388a78a8a3d43) |
| `GrimKeep-Save-RU-v1.0.zip` | 0 / 63 | [Открыть](https://www.virustotal.com/gui/file/319fb1caafb2a4be38991b7426cf8b317840bedbae94f5df04149f494b576164) |

## Ссылки

- Страница игры и видео-демо: https://neoru-droid.github.io/games/grimkeep/
- Полная версия «Чаша Костей Full» на Boosty (ранний доступ 14 дней, откроется 16.12.2026): https://boosty.to/cd_tixo/posts/df614f99-f1d8-4de7-bbf2-9179d3002e81
- Открытый пост Boosty (Lite, таблица `.CT` и сейв): https://boosty.to/cd_tixo/posts/ac8b2b04-c136-4dc1-bd39-1ac0ff356d04
- Новости и обновления под патчи в Telegram: https://t.me/neoru_droid
