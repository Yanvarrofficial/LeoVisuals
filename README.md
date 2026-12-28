<div align="center">

<img src="logo.png" width="128" alt="Логотип LeoVisuals">

# LeoVisuals

**Визуальный мод для Minecraft от 1.20.1 до 1.21.11: свой HUD, эффекты, шейдеры, косметика и приложения прямо в игре**

![Minecraft 1.20.1–1.21.11](https://img.shields.io/badge/Minecraft-1.20.1%E2%80%931.21.11-8FDCFF?style=flat-square)
![Fabric](https://img.shields.io/badge/Fabric-0.16.9%2B-8FDCFF?style=flat-square)
![Java 17 или 21](https://img.shields.io/badge/Java-17%20%2F%2021-8FDCFF?style=flat-square)

[**Скачать последнюю версию**](https://github.com/Yanvarrofficial/LeoVisuals/releases/latest) · [Сообщить об ошибке](https://github.com/Yanvarrofficial/LeoVisuals/issues)

[English](#english)

</div>

> [!NOTE]
> Нашёл ошибку — напиши в [Issues](https://github.com/Yanvarrofficial/LeoVisuals/issues) или нажми на кнопку с жуком в главном меню.

## Поддерживаемые версии

Мод работает на Fabric, от Minecraft 1.20.1 до 1.21.11. Для каждой версии игры свой файл:

| Minecraft | Файл | Java | Шейдеры |
|---|---|---|---|
| **1.21.11** | `LeoVisuals-…-mc1.21.11.jar` | 21 | нет |
| **1.21.4** | `LeoVisuals-…-mc1.21.4.jar` | 21 | есть |
| **1.21.1** | `LeoVisuals-…-mc1.21.1.jar` | 21 | есть |
| **1.21** | `LeoVisuals-…-mc1.21.jar` | 21 | есть |
| **1.20.1** | `LeoVisuals-…-mc1.20.1.jar` | 17 или новее | есть |

Версий между ними, например 1.20.4 или 1.21.8, пока нет. На 1.21.11 ещё не работают фильтры для фото и размытие, а камера снаряда открывается на весь экран.

## Что внутри

Больше 120 функций. Каждая включается отдельно, у многих есть свои настройки, цвет и клавиша.

| Раздел | Что есть |
|---|---|
| **HUD** | Target HUD, броня, эффекты, кулдауны, нажатия клавиш, FPS, пинг, координаты, компас, свой прицел |
| **Мир** | Время суток, погода, небо, туман, светлячки, листопад, следы, физика предметов |
| **Бой** | Частицы и звук удара, числа урона, комбо, траектории, эффект победы, итоги боя |
| **Камера и руки** | Зум, свободный обзор, положение рук, анимация взмаха, плавная камера |
| **Утилиты** | Метки, просмотр шалкера, поиск в инвентаре, блокировка слота, режим стримера |
| **Шейдеры** | Размытие движения, цветокоррекция, свечение, небо-шейдер, стеклянные руки |
| **Оптимизация** | Режим для телефона, предел частиц, меньше лишнего вдалеке и за стенами |
| **Приложения** | LeoTune, чаты Leopulse, калькулятор крафта, фоторежим, заметки, профили |
| **Косметика** | Крылья, плащи, питомцы, ушки и хвост, рюкзаки, шляпа, нимб, аура, след |

### Примерочная

Крути персонажа и сразу смотри вещи на себе. Включи «Видно друзьям», и друзья с модом увидят твой наряд, а ты — их.

## Установка

1. Установи [Fabric Loader](https://fabricmc.net/use/installer/) для своей версии Minecraft из [таблицы](#поддерживаемые-версии).
2. Скачай [Fabric API](https://modrinth.com/mod/fabric-api) для той же версии игры.
3. Скачай мод из [последнего релиза](https://github.com/Yanvarrofficial/LeoVisuals/releases/latest). Версия игры написана в конце имени файла: `mc1.21.4` — для Minecraft 1.21.4.
4. Положи оба файла в папку `mods` и запусти игру.

Дальше мод сам проверяет, нет ли новой версии. Проверку можно выключить: Приложения → Обновление.

## Клавиши

| Клавиша | Действие |
|---|---|
| Правый Shift | Меню мода |
| C | Зум |
| Левый Alt | Свободный обзор |

Все клавиши меняются. Любой функции можно назначить свою.

## Интернет и данные

- **Обновление.** При запуске мод спрашивает у GitHub, есть ли новая версия.
- **Видно друзьям.** По умолчанию выключено. Если включить, на сервер косметики уходят твой ник, UUID, наряд и UUID игроков рядом. Свой наряд сервер хранит до 60 дней без обновления. Выключил показ — запись удаляется, когда ты в мире.
- **LeoTune.** Поиск музыки, радио и текста песен отправляет запрос в открытые каталоги музыки. Для плеера нужны аккаунт Leopulse и подписка LeoTune, первая неделя бесплатная.
- **Leopulse.** Работает только после входа в свой аккаунт Leopulse. Тогда мод раз в 10 минут проверяет, действует ли Leopulse+, чтобы сказать спасибо.
- **Вход Microsoft.** Идёт напрямую через серверы Microsoft, Xbox и Minecraft.

> [!WARNING]
> Никому не отправляй файлы `leovisuals-accounts.dat` и `.leovisuals.key`: в них данные входа.

## Поддержать проект

Все функции и косметика мода бесплатны. Помочь проекту можно подпиской [Leopulse+](https://yanvarrofficial.github.io/leopulse-messanger/#plus) в мессенджере Leopulse. Её бонусы работают в Leopulse, а в моде Лео просто скажет спасибо. Кнопку поддержки можно убрать в настройках мода.

## Правила серверов

Мод не показывает игроков сквозь стены и не бьёт за тебя. Но у каждого сервера свои правила: перед игрой проверь, разрешены ли там такие моды, и выключи то, что запрещено. Чаще всего вопросы бывают к траекториям, смене элитр, Mace Swap и предметам по клавише. Настройка «Только визуал» разом отключает все утилиты.

## Как сделан мод

Идея, выбор функций и проверка — [Yanvarr](https://github.com/Yanvarrofficial). Код и графика сделаны с помощью ИИ (Claude).

Внутри используются:

- [JavaMP3](https://github.com/delthas/JavaMP3) — лицензия MIT
- [Inter](https://github.com/rsms/inter) — лицензия SIL OFL 1.1
- [Lucide](https://github.com/lucide-icons/lucide) — лицензия ISC

Тексты лицензий лежат внутри jar в папке `licenses`.

© Yanvarr, все права защищены. LeoVisuals — не официальный продукт Minecraft, он не одобрен Mojang или Microsoft и не связан с ними.

---

## English

**LeoVisuals** is a client-side visual mod for Minecraft 1.20.1 to 1.21.11 (Fabric): custom HUD, world and combat effects, shaders, cosmetics and in-game apps. The interface is currently in Russian.

**Supported versions:** 1.20.1, 1.21, 1.21.1, 1.21.4 and 1.21.11. Each one has its own jar; versions in between are not supported yet. Shaders, photo filters and blur are not available on 1.21.11.

**Install:** get [Fabric Loader](https://fabricmc.net/use/installer/) and [Fabric API](https://modrinth.com/mod/fabric-api) for your Minecraft version, download the matching jar from the [latest release](https://github.com/Yanvarrofficial/LeoVisuals/releases/latest) and put both jars into the `mods` folder. Press **Right Shift** to open the menu.

**Network use:** the mod checks GitHub for updates. Cosmetics sharing is off by default; when enabled it sends your name, UUID, outfit and the UUIDs of nearby players to the mod's server. The music player needs a Leopulse account and a LeoTune subscription (the first week is free). Leopulse features go online only after you sign in.

**Support:** every mod feature and cosmetic is free. You can support the project with the Leopulse+ subscription in the Leopulse messenger; its perks work there, not in the mod.

**Made with AI:** the idea, feature choice and testing are by Yanvarr; the code and graphics were made with the help of AI (Claude).

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
