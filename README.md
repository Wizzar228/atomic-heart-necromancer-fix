# Atomic Heart — Necromancer (`45/46`) Fix, Save & Checker

Файлы к руководству по багу достижения **«Некромант»** (*The Necromancer*, зависание на **45/46 / 97,8%**) в **Atomic Heart**.

## В чём причина бага

В игре ровно **45 трупов людей** (в Театре два трупа «Мёртвой примы» засчитываются за одного) и **3 трупа животных** из «Друга зверей» — итого **48**.  
При разговоре с животным (корова, свинья, курица) оно заносится в общий список прогресса, но проверка выполнения «Некроманта» не вызывается. Если собрать всех 45 людей **до** животных — счётчик застревает на **45/46 (97,8%)**.

> Подробный разбор и пошаговый гайд: **[ССЫЛКА НА РУКОВОДСТВО В STEAM]**

---

## Скачать (`v1.0`)

| Файл | Назначение |
| --- | --- |
| [`4.sav.zip`](https://github.com/Wizzar228/atomic-heart-necromancer-fix/releases/download/v1.0/4.sav.zip) | Готовое сохранение `45/46` (1 труп до достижения, деревня Яблочково) |
| [`NecromancerAnimalFix_Standalone.zip`](https://github.com/Wizzar228/atomic-heart-necromancer-fix/releases/download/v1.0/NecromancerAnimalFix_Standalone.zip) | C++-фикс **всё в одном** (без UE4SS, рекомендуется) |
| [`NecromancerAnimalFix_ModOnly.zip`](https://github.com/Wizzar228/atomic-heart-necromancer-fix/releases/download/v1.0/NecromancerAnimalFix_ModOnly.zip) | C++-фикс **для уже установленного UE4SS** |
| [`AtomicHeartNecromancerChecker.exe`](https://github.com/Wizzar228/atomic-heart-necromancer-fix/releases/download/v1.0/AtomicHeartNecromancerChecker.exe) | Чекер сохранений для Windows (работает **без Python**, RU/EN, только чтение) |
| [`necromancer_checker.zip`](https://github.com/Wizzar228/atomic-heart-necromancer-fix/releases/download/v1.0/necromancer_checker.zip) | Исходный код чекера (`Python/tkinter`, RU/EN, только чтение) |

---

## Быстрая установка

### 1. Готовый сейв (`4.sav.zip`)
1. Закройте игру и отключите **Steam Cloud**.
2. Сделайте бэкап и временно уберите свои `.sav` из `%LOCALAPPDATA%\AtomicHeart\Saved\SaveGames`.
3. Распакуйте `4.sav` в `SaveGames`, загрузите сохранение в Яблочково и поговорите с «Мёртвой молочницей» или «Мёртвым бюрократом» (либо с «Упавшим трупом» в парке ВДНХ).
4. После получения достижения удалите `4.sav`, верните свой бэкап и включите Steam Cloud обратно.

*Примечание: в `4.sav` уже выполнено 37 других базовых достижений (но `progress100`, `CraftAllConsumable` и `BattleRedOctober` не закрыты).*

### 2. C++-мод (`NecromancerAnimalFix`)
Делает так, чтобы во время взаимодействия с животными достижение «Некромант» проверялось и триггерилось так же, как при взаимодействии с людьми. Файл `AtomicHeart-Win64-Shipping.exe` на диске **не изменяется**.

- **Standalone** (без UE4SS) — для большинства игроков.
- **ModOnly** — если у вас уже установлен рабочий [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS/releases).

1. Закройте игру и распакуйте архив в `<папка игры>\AtomicHeart\Binaries\Win64\`.
2. На Linux / Steam Deck (Proton) добавьте в параметры запуска Steam:
   ```text
   WINEDLLOVERRIDES="dwmapi=n,b" %command%
   ```
3. Запустите игру, загрузите сохранение и **поговорите с любым трупом или животным** (можно даже с уже проверенным раньше) — на софтлоке `45/46` достижение выпадет сразу.
4. Лог работы: `NecromancerAnimalFix\necromancer_fix.log` (ожидается строка `OK: hook installed`).
5. Для удаления уберите `dwmapi.dll` и папку `NecromancerAnimalFix` (либо `ue4ss\Mods\NecromancerAnimalFix\` для ModOnly).

### 3. Чекер сохранений
Запустите `AtomicHeartNecromancerChecker.exe` (или `python necromancer_checker.py` после `pip install -r requirements.txt`).  
Утилита работает **только на чтение**, автоматически находит `SaveGames`, показывает собранные/пропущенные ID, наличие софтлока и поддерживает переключение **RU / EN** кнопкой в правом верхнем углу.

---

## Исходный код и SHA-256

Исходный код мода (`src/`) лежит внутри обоих архивов `NecromancerAnimalFix_*.zip`, исходный код чекера — в `necromancer_checker.zip`.

- `4.sav.zip`: `4d204cd6948a443f9e43ea1ae829fd8f4cdf010e62edd1f76c0dd76b140c0075`
- `NecromancerAnimalFix_Standalone.zip`: `8925cbeb07ccfadc4c6d8100339c7bf2af9d34721f1922283b249d6e76bf2f8e`
- `NecromancerAnimalFix_ModOnly.zip`: `4673a709022050e5cf52db0511fe900f0840333e37e8ae236a79fe05e1fed8f6`
- `AtomicHeartNecromancerChecker.exe`: `0319031ee996ca7ce83b99e899d78dcbf9a3d1cfad995e2ef90842797beb90b3`
- `necromancer_checker.zip`: `d268a7f4691c827b081b6a735cb9d5f4c5c8268b4f75d364ce2882c85f181351`

---

<details>
<summary><b>English summary</b></summary>

Tools and files to fix/work around the **The Necromancer (`45/46`, `97.8%`)** achievement bug in *Atomic Heart*:

- **Cause:** There are 45 human corpses (two bodies of the Dead Prima in the Theater share one ID) + 3 dead animals = 48 total. Animal dialogues don't trigger the Necromancer completion check, so collecting all humans before animals softlocks the counter at `45/46`.
- **`4.sav.zip`** — ready save (`45/46`, 1 corpse away in Yablochkovo; disable Steam Cloud and back up `%LOCALAPPDATA%\AtomicHeart\Saved\SaveGames` first).
- **`NecromancerAnimalFix_Standalone.zip`** — runtime C++ fix (no UE4SS needed; extract to `AtomicHeart\Binaries\Win64\`, then talk to any corpse or animal). Does not modify the game `.exe` on disk. Source code included in `src/`.
- **`NecromancerAnimalFix_ModOnly.zip`** — same fix for existing UE4SS setups.
- **`AtomicHeartNecromancerChecker.exe` / `necromancer_checker.zip`** — read-only save checker with a live **RU / EN** toggle.

On Linux / Steam Deck (Proton), add `WINEDLLOVERRIDES="dwmapi=n,b" %command%` to Steam launch options.

</details>
