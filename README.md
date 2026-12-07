# ibot2 — бот для Tiles Survive на Windows

**ibot2 автоматизирует повторяющиеся действия в Tiles Survive:** сбор ресурсов, рейды, рудник, задачи базы и управление с телефона через Telegram.

[Скачать ibot2](https://ibot2.ru/skachat.html?utm_source=github&utm_medium=organic&utm_campaign=repository) · [Посмотреть возможности](https://ibot2.ru/?utm_source=github&utm_medium=organic&utm_campaign=repository) · [Инструкция](docs/INSTALLATION.md) · [Telegram](https://t.me/ibot2_ts) · [Releases](https://github.com/1gaSPb/Tiles-Survive-Auto-Bot/releases/latest)

> Windows 10/11 · один EXE без установки · ПК-клиент и эмуляторы (LDPlayer, MSI App Player) · песочница Sandboxie · Telegram-пульт · пробный период · интерфейс на русском

![Главное окно ibot2 — автоматизация Tiles Survive](https://ibot2.ru/assets/screenshot-ui.png?v=20261116)

## Что автоматизирует ibot2

| Сценарий | Что делает программа |
|---|---|
| Сбор ресурсов | Назначает до пяти маршей на еду, древесину, металл или топливо, возвращает и переотправляет отряды по таймеру |
| Рейды и зомби | Вступает в выбранные рейды, создаёт рейды или атакует зомби в отдельных режимах |
| Рудник | Ищет место, выбирает уровень и обновляет попытку по заданному интервалу |
| Задачи базы | Помощь союзу, книги, конверты, подарки, лечение, уголь и другие повторяющиеся действия |
| Дополнительные задачи | Питомцы, VIP-награды, технологии и подарки союза, электростанция, усиление сбора |
| Telegram-пульт | Старт, пауза, остановка, статус, скриншоты, марши, уведомления и часть настроек с телефона |

[Все функции и ограничения](docs/FEATURES.md)

## Почему ibot2

- **Полный охват в одном EXE.** База, рейды и зомби, рудник, сбор с плит, энергия, питомцы, VIP и альянс — включаются по отдельности, без набора разных утилит.
- **Управление с телефона.** Telegram-пульт: старт, пауза, статус, скриншоты, марши и часть настроек без доступа к ПК.
- **Быстрый цикл.** Лёгкий нативный EXE работает по видимому окну игры, поэтому реакция и распознавание быстрые.
- **ПК-клиент и эмуляторы.** Официальный клиент Tiles Survive, LDPlayer и MSI App Player находятся автоматически; другие эмуляторы — по ручному заголовку. Опционально — запуск в песочнице Sandboxie.
- **Дёшево и без автосписаний.** Пробный период, затем простая оплата: 7 дней — 300 ₽ · 14 дней — 500 ₽ · 30 дней — 700 ₽; ключ добавляет срок к подписке.
- **Без Python и установщика.** Готовый ibot2.exe.

Подробное и честное сравнение с другими ботами для Tiles Survive — в [docs/COMPARISON.md](docs/COMPARISON.md).


## Быстрый старт

1. Установите официальный ПК-клиент Tiles Survive или подготовьте совместимый эмулятор.
2. [Скачайте ibot2 с официального сайта](https://ibot2.ru/skachat.html?utm_source=github&utm_medium=organic&utm_campaign=quick_start).
3. Запустите EXE от имени администратора при включённом интернете.
4. Оставьте окно игры видимым, выберите задачи и нажмите **«Старт»**.
5. Проверьте первые действия программы, прежде чем оставлять её без наблюдения.

Пробный период запрашивается автоматически при первом успешном запуске на новом ПК. После него требуется продление доступа; актуальные условия и доступность оплаты указаны на [официальном сайте](https://ibot2.ru/?utm_source=github&utm_medium=organic&utm_campaign=trial) и в [Telegram](https://t.me/ibot2_ts).

[Подробная установка](docs/INSTALLATION.md) · [Решение проблем](docs/TROUBLESHOOTING.md)

## Telegram-управление

После привязки ibot2 можно контролировать с телефона: запускать, ставить на паузу, останавливать, смотреть статус и скриншоты, управлять маршами и получать уведомления.

ПК, Tiles Survive и ibot2 должны оставаться включёнными. Команда `/start` открывает Telegram-бота и привязку; автоматизацию запускает `/run`.

[Команды и привязка Telegram](docs/TELEGRAM.md) · [Открыть @ibot2tobi_bot](https://t.me/ibot2tobi_bot)

## Интерфейс

**Вкладка «Управление»**

![Управление сбором, рейдами и рудником в ibot2](https://ibot2.ru/assets/screenshot-ui.png?v=20261116)

**Вкладка «Дополнительно»**

![Дополнительная автоматизация Tiles Survive в ibot2](https://ibot2.ru/assets/screenshot-additional.png?v=20261116)

Снимки относятся к тестовой сборке. Публичная PROD-версия по `/version` на 16 ноября 2026 года — **2.5.0.25**; она может отличаться от версии, видимой на снимках. Выбранные параметры показаны как пример, а не как рекомендация.

## Требования

- Windows 10/11 и права администратора.
- Интернет для активации, обновлений и Telegram.
- Официальный ПК-клиент Tiles Survive либо эмулятор: LDPlayer и MSI App Player находятся автоматически, другие — по ручному заголовку окна.
- Видимое и доступное окно игры; заблокированный или свёрнутый рабочий стол мешает автоматизации.
- Опционально — песочница Sandboxie; для неё нужны проверка заголовка окна и корректная команда запуска игры.
- Python не требуется.

## Безопасное скачивание

Используйте только [ibot2.ru](https://ibot2.ru/skachat.html?utm_source=github&utm_medium=organic&utm_campaign=safe_download) или [GitHub Releases](https://github.com/1gaSPb/Tiles-Survive-Auto-Bot/releases/latest). Не отключайте защиту Windows вслепую.

Последний проверенный публичный asset релиза `v2.5.0.7`:

- имя в существующем GitHub Release: `VPN.exe`;
- размер: `102 694 400` байт;
- SHA-256: `9ce6a3d8eedcd29ea6dfe0d54c869de219de0083aa6c47f2b712f39ac74295cc`.

Имя asset сохранено ради совместимости существующего релиза. На официальном сайте файл предлагается как `ibot2.exe`. Перед запуском сверяйте источник и данные актуального релиза.

## Важно знать

- ibot2 управляет видимым окном игры на вашем ПК; это не официальный продукт разработчиков Tiles Survive.
- Автоматизация может противоречить правилам игры. Использование — решение и риск пользователя.
- Функции снижения шаблонности действий не гарантируют отсутствие санкций.
- Программа не требует логин и пароль от игрового аккаунта, но использует технические данные лицензии и состояния клиента, описанные в документах официального сайта.

## Документация и поддержка

- [Возможности](docs/FEATURES.md)
- [Установка и первый запуск](docs/INSTALLATION.md)
- [Telegram-пульт](docs/TELEGRAM.md)
- [Решение проблем](docs/TROUBLESHOOTING.md)
- [FAQ](docs/FAQ.md)
- [Сравнение с другими ботами для Tiles Survive](docs/COMPARISON.md)
- [Официальный сайт](https://ibot2.ru/?utm_source=github&utm_medium=organic&utm_campaign=documentation)
- [Telegram-группа](https://t.me/ibot2_ts)

## English

**ibot2 is a Windows automation assistant for Tiles Survive.** It handles repetitive base tasks, resource gathering, raids, mine routines and optional remote control through Telegram. It works with the official PC client and emulators (LDPlayer, MSI App Player), can run inside the Sandboxie sandbox, ships as a single lightweight EXE, and stays inexpensive (7 days — 300 ₽ · 30 days — 700 ₽) with a free trial and no auto-renewals. See a feature-by-feature comparison with other Tiles Survive bots in docs/COMPARISON.md (Russian).

[Download from the official website](https://ibot2.ru/skachat.html?utm_source=github&utm_medium=organic&utm_campaign=readme_en) · [Latest release](https://github.com/1gaSPb/Tiles-Survive-Auto-Bot/releases/latest) · [Support](https://t.me/ibot2_ts)

Requirements: Windows 10/11, administrator access, internet for activation and updates, and a visible game window. The current app interface and detailed documentation are primarily in Russian. Game automation may violate the game's terms and does not guarantee protection from sanctions.

---

Tiles Survive is a trademark of its respective owner. ibot2 is an independent third-party project and is not affiliated with or endorsed by the game developer.


