<div align="center">

  <img src="docs/media/app-icon.png" width="96" height="96" alt="Droptype App Icon" />

  # Droptype

  **Fast, native font manager & installer for macOS 26.**

  [Download `.dmg`](https://droptype-beta-backend.droptype.workers.dev/download/latest) · [Closed Beta (`@droptypebetabot`)](https://t.me/droptypebetabot) · [Releases](https://github.com/rameoky/droptype-releases/releases) · [Русская версия](#русская-версия)

  <br />

  <img src="docs/media/screen-library-light.png" width="100%" alt="Droptype — Native macOS 26 Font Library" />

</div>

---

## Why Droptype

Droptype is built natively in **Swift 6, SwiftUI, and CoreText** — no Electron, instant startup, minimal memory footprint in the Menu Bar tray, and native macOS 26 Liquid Glass design.

| | |
| :--- | :--- |
| **Drag & Drop Install** | Drop `.otf`, `.ttf`, `.ttc`, `.otc`, folders, or nested `.zip` / `.rar` / `.7z` archives onto the window or Menu Bar tray. Automatic `OTF > TTF` & Variable Font priority, duplicate filtering, and 1-click `⌘Z` Undo. |
| **Live Adobe Sync** | Bundled native plugins for **Adobe Photoshop (UXP)** and **Adobe Illustrator (CEP 10–12)**. Filter by Cyrillic, Favorites, Folders, or Tags and apply fonts directly to text layers over live WebSocket sync. |
| **Smart Organization** | Assign **Folders** and color **Tags** right during installation, filter in 1 click by **Cyrillic**, **Variable (`VF`)**, or **License**, and import existing **Adobe Fonts** collections locally without Adobe login. |
| **Font Studio** | Live Size, Tracking, and Leading controls, Variable Font axes, OpenType Stylistic Alternates, `Aa / AA / aa` case toggle, Waterfall scale preview, and full All Glyphs grid. |

---

## Interface

<table>
  <tr>
    <td width="50%">
      <img src="docs/media/screen-install.png" width="100%" alt="Quick Install & Custom Install Drop Zones" />
      <p align="center"><sub><b>Drag & Drop Install</b> — Quick Install vs Custom Install</sub></p>
    </td>
    <td width="50%">
      <img src="docs/media/screen-library-dark.png" width="100%" alt="Spotlight-style Smart Search (⌘F)" />
      <p align="center"><sub><b>Smart Search (⌘F)</b> — Instant search across fonts, foundries & tags</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/media/screen-studio-dark.png" width="100%" alt="Font Studio Type Tester & Waterfall" />
      <p align="center"><sub><b>Font Studio</b> — Live Type Tester, OpenType alternates & Waterfall</sub></p>
    </td>
    <td width="50%">
      <img src="docs/media/screen-glyphs.png" width="100%" alt="Full Glyphs Grid" />
      <p align="center"><sub><b>All Glyphs</b> — Inspect and copy any character or Unicode point</sub></p>
    </td>
  </tr>
</table>

---

## Installation

1. Request a personal beta key in Telegram: **[@droptypebetabot](https://t.me/droptypebetabot)**.
2. Download the latest Universal `.dmg` (Apple Silicon & Intel): **[Download Latest](https://droptype-beta-backend.droptype.workers.dev/download/latest)**.
3. Drag **Droptype.app** into **Applications**.
4. Future updates install natively inside Droptype with automatic SHA-256 verification.

<details>
<summary>First-launch Gatekeeper note (closed beta)</summary>

Because closed beta builds are distributed without a paid Apple Developer ID, macOS may show a warning on first launch. Open **System Settings → Privacy & Security → Open Anyway**, or run once in Terminal:

```bash
xattr -dr com.apple.quarantine /Applications/Droptype.app && open /Applications/Droptype.app
```

</details>

---

## Keyboard Shortcuts

| Action | Shortcut |
| :--- | :--- |
| Smart Search | `⌘ F` |
| Open Archive or Folder | `⌘ O` |
| Undo Last Action (Install, Trash, Folders, Tags) | `⌘ Z` |
| Select All Fonts | `⌘ A` |
| Toggle Inspector | `⌘ I` / `Space` |
| Open Font Studio | `Return` |
| Switch Sections (Install / Downloads / My Fonts / History) | `⌘ 1` – `⌘ 4` |

---

## Requirements

- **macOS 26.0 (Tahoe)** or later (Universal: Apple Silicon & Intel)
- Optional: **Adobe Photoshop 24+** (UXP) / **Adobe Illustrator 24+** (CEP 10–12)

---

## Русская версия

**Droptype** — нативный менеджер и установщик шрифтов для **macOS 26 (Tahoe)**, написанный на Swift 6, SwiftUI и CoreText.

- **Установка перетаскиванием:** кидайте `.otf`, `.ttf`, `.ttc`, папки и вложенные архивы (`.zip`, `.rar`, `.7z`, `.tar.gz`) в окно или в иконку строки меню. Автоматический приоритет `OTF > TTF` и Variable Fonts, фильтрация дубликатов, назначение папок и тегов прямо при установке и отмена по **`⌘Z`** по всему приложению.
- **Живые плагины для Photoshop и Illustrator:** встроенные UXP/CEP-плагины с автоустановкой в 1 клик, живым поиском по кириллице, тегам и папкам и применением шрифта на текстовый слой прямо с холста.
- **Перенос коллекций Adobe Fonts без входа в аккаунт:** локальный импорт из Creative Cloud Libraries, `.cclibs`, Illustrator и `use.typekit.net`.
- **Студия шрифта:** живой тестер текста, оси вариативности, стилистические альтернативы, Waterfall и полная таблица глифов.

**Закрытая бета:** получить ключ доступа и скачать сборку можно через бота **[@droptypebetabot](https://t.me/droptypebetabot)** или напрямую из [Releases](https://github.com/rameoky/droptype-releases/releases).

---

## Articles & Devlogs

- [Why we built a native macOS 26 font manager without Electron (VC.ru, RU)](https://vc.ru/design/3307479-pochemu-my-napisali-nativnyi-menedzher-shriftov-dlya-macos-26-bez-electron-istoriya-sozdaniya-droptype)
- [How I built Droptype in Swift 6 with Adobe Photoshop & Illustrator plugins (Teletype, RU)](https://teletype.in/@rameoky/tkPC2elXXcv)
- [Building Droptype: A Native macOS 26 Font Manager in Swift 6 (Dev.to, EN)](https://dev.to/rameoky/building-droptype-a-native-macos-26-font-manager-in-swift-6-with-photoshop-illustrator-bridges-1ep8)
- [Droptype Overview & FAQ (Telegraph, EN)](https://telegra.ph/Droptype-Native-macOS-26-Font-Manager-with-Live-Photoshop--Illustrator-Sync-12-08) · [Обзор на русском (Telegraph, RU)](https://telegra.ph/Droptype--nativnyj-menedzher-shriftov-dlya-macOS-26-s-plaginami-dlya-Photoshop-i-Illustrator-12-08)

---

<p align="center">
  <sub>Made by <a href="https://t.me/rameoky">@rameoky</a> · <a href="https://t.me/droptypebetabot">@droptypebetabot</a></sub>
</p>
