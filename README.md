# Droptype β

> Нативный менеджер и установщик шрифтов для **macOS 26 (Tahoe)** с мгновенным перетаскиванием, организацией библиотеки и живой синхронизацией с **Adobe Photoshop** и **Adobe Illustrator**.

[![macOS 26+](https://img.shields.io/badge/macOS-26%2B%20Tahoe-111111?style=flat-square)](https://github.com/rameoky/droptype-releases/releases)
[![Universal](https://img.shields.io/badge/Arch-Apple%20Silicon%20%26%20Intel-5B42F3?style=flat-square)](https://github.com/rameoky/droptype-releases/releases)
[![Closed Beta](https://img.shields.io/badge/Status-Closed%20Beta%20(%CE%B2)-1EC97E?style=flat-square)](https://t.me/droptypebetabot)
[![License](https://img.shields.io/badge/License-Proprietary-444444?style=flat-square)](LICENSE)

[Скачать последний `.dmg`](https://droptype-beta-backend.droptype.workers.dev/download/latest) · [Запросить доступ в Telegram](https://t.me/droptypebetabot) · [История изменений](CHANGELOG.md) · [English version](#english)

---

## Возможности

- **Быстрая установка:** перетаскивание ZIP-архивов, папок и шрифтов прямо в окно или на значок в строке меню. Автоматический приоритет `OTF > TTF` и гибкая политика для Variable Fonts.
- **Умная отмена (Undo):** полная отмена последней установки из Истории с возвратом исходных архивов из Корзины.
- **Библиотека шрифтов:** группы, цветные теги, учёт лицензий, системные шрифты macOS, многоначертательные коллекции `.ttc`/`.otc`, Умный поиск (`⌘F`), радиальное меню и Студия шрифта.
- **Плагины Adobe (в комплекте):** автопоиск установленных версий и установка в 1 клик для **Photoshop (UXP)** и **Illustrator (CEP 10–12)** — синхронизация папок, тегов, Избранного, `@2x` превью и быстрое применение шрифта.
- **Автообновление:** встроенные обновления с проверкой `SHA-256` и экраном «Что нового».

---

## Как присоединиться к закрытой бете

Приложение находится в закрытом бета-тестировании и требует персональный ключ доступа (`DT-BETA-XXXX-YYYY`, до 2 устройств на ключ).

1. **Запросите доступ** в Telegram-боте **[@droptypebetabot](https://t.me/droptypebetabot)** *(номер телефона не требуется — аккаунт нужен только для обратной связи и уведомлений об обновлениях)*.
2. **Скачайте актуальный `.dmg`** по прямой ссылке: [Droptype β (latest `.dmg`)](https://droptype-beta-backend.droptype.workers.dev/download/latest) или со страницы [Releases](https://github.com/rameoky/droptype-releases/releases).
3. **Установите и активируйте:**
   - Перетащите `Droptype.app` в папку **Программы (Applications)**.
   - При **первом запуске** (так как бета-сборка распространяется без платной подписи Apple Developer ID) выполните один раз в Терминале:
     ```bash
     xattr -dr com.apple.quarantine /Applications/Droptype.app && open /Applications/Droptype.app
     ```
     *(Либо разрешите запуск в Системные настройки → Конфиденциальность и безопасность → «Всё равно открыть».)*
   - Введите выданный ботом ключ или нажмите кнопку **«Активировать в Droptype»** в Telegram.

> Все последующие бета-обновления устанавливаются внутри приложения автоматически — без повторных предупреждений macOS.

---

## Системные требования

| Параметр | Требование |
| :--- | :--- |
| **ОС** | macOS 26 (Tahoe) или новее |
| **Архитектура** | Universal (`Apple Silicon` и `Intel`) |
| **Adobe (опционально)** | Adobe Photoshop (UXP), Adobe Illustrator (CEP 10–12) |

---

## Обратная связь и баг-репорты

Самый быстрый способ сообщить об ошибке — прямо внутри **Droptype β**:
- Нажмите **`⌥⌘B`** или кликните по значку **`β`** внизу боковой панели → **«Сообщить о проблеме»**.
- Приложение аккуратно приложит системную информацию, статус плагинов Adobe и логи (без личных имён и путей), а бот уведомит вас в Telegram, когда баг будет принят в работу и исправлен.

---

<a name="english"></a>

## English

**Droptype β** is a native font manager & installer for **macOS 26 (Tahoe)** featuring drag-and-drop archive installation, smart library organization, and live **Adobe Photoshop (UXP)** & **Illustrator (CEP)** sync.

### Quick Start
1. Request a personal closed-beta key via **[@droptypebetabot](https://t.me/droptypebetabot)** *(no phone number required)*.
2. Download the latest Universal `.dmg`: [Download Droptype β](https://droptype-beta-backend.droptype.workers.dev/download/latest) (or browse [Releases](https://github.com/rameoky/droptype-releases/releases)).
3. Drag `Droptype.app` to **Applications** and run the one-time first-launch command (unsigned closed beta):
   ```bash
   xattr -dr com.apple.quarantine /Applications/Droptype.app && open /Applications/Droptype.app
   ```
   All future beta updates install natively inside Droptype with zero Gatekeeper warnings.

---

## Лицензия и права / License

Этот репозиторий предназначен исключительно для распространения официальных бета-сборок **Droptype**. Исходный код закрыт. Все права защищены — см. [LICENSE](LICENSE).

Автор: **[@rameoky](https://t.me/rameoky)**
