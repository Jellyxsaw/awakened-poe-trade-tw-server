# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Awakened PoE Trade is an Electron-based trading overlay for Path of Exile. It uses a **two-process architecture**:
- **Main process** (Electron): System integration, keyboard hooks, window overlays, OCR
- **Renderer process** (Vue.js): UI, item parsing, price checking, game data management

Communication between processes is **strictly typed** and happens exclusively via **WebSocket IPC** (port 8584+).

### Taiwan Traditional Chinese Fork

**This is a fork specifically designed for the Taiwan server (currently operated by Hotcool) with Traditional Chinese language support.**

**Operator History:**
- Previously operated by Garena
- Currently operated by Hotcool
- The internal realm code `pc-garena` is retained for backward compatibility
- The trade API endpoint `pathofexile.tw` remains unchanged
- UI displays "Hotcool" to users

Key differences from the original:
- **Language:** Full Traditional Chinese (`cmn-Hant`) support with localized game data
- **Trade API:** Uses Taiwan's trading website (`pathofexile.tw`) instead of the international site (`www.pathofexile.com`)
  - Example trade URL: `https://pathofexile.tw/trade/search/看守者/6OvoO9uG`
  - API structure is identical to international site
- **Realm:** Supports both `pc-ggg` (international) and `pc-garena` (Taiwan) realms
  - Note: The realm code `pc-garena` refers to Taiwan/Hotcool servers (legacy naming from Garena era)
  - UI displays "Hotcool" to users (see `renderer/src/web/settings/general.vue:16`)
- **League names:** Supports Traditional Chinese league names (e.g., "標準模式" for Standard, "專家模式" for Hardcore, "看守者" for current league)

**Configuration:**
- Language setting: `Config.language = 'cmn-Hant'`
- Realm setting: `Config.realm = 'pc-garena'` (Taiwan/Hotcool) or `Config.realm = 'pc-ggg'` (International/GGG)
- Trade endpoint: Determined by `poeWebApi()` function in `renderer/src/web/Config.ts`:
  - `'cmn-Hant'` + `useIntlSite: false` → `pathofexile.tw`
  - `'cmn-Hant'` + `useIntlSite: true` → `www.pathofexile.com` (for Taiwan players on international realm)

## Development Commands

### Setup and Development

```bash
# Renderer (Terminal 1)
cd renderer
yarn install
yarn make-index-files    # REQUIRED: Generate binary indices for game data
yarn dev                 # Starts Vite dev server on localhost:5173

# Main (Terminal 2)
cd main
yarn install
yarn dev                 # Starts esbuild watch + Electron app
```

**Critical:** Always run `yarn make-index-files` in renderer after:
- Fresh clone
- Changes to game data files (`renderer/src/assets/data/*.ndjson`)
- Updates to data indexing system

### Production Build

```bash
cd renderer
yarn build               # Type check + Vite bundle

cd ../main
yarn build               # Type check + esbuild bundle
yarn package             # Create distributable with electron-builder
```

### Testing and Quality

```bash
# Renderer only
cd renderer
yarn lint                # ESLint for .ts and .vue files
```

**Note:** This project does not have automated tests. Testing is manual via the Electron app.

## Architecture

### Two-Process Model

```
┌─────────────────────────────────┐         ┌──────────────────────────────────┐
│   MAIN PROCESS (Electron)       │         │   RENDERER PROCESS (Vue.js)      │
│                                 │         │                                  │
│  • Electron app (main.ts)       │         │  • Vue 3 app (main.ts)           │
│  • WebSocket server (server.ts) │◄───────►│  • Overlay UI components         │
│  • Global hotkeys (uiohook)     │  IPC    │  • Item parser                   │
│  • Window overlays              │         │  • Price checking                │
│  • OCR processing (WebWorker)   │         │  • Game data management          │
│  • Game window detection        │         │  • Settings & configuration      │
└─────────────────────────────────┘         └──────────────────────────────────┘
```

### IPC Communication System

**Location:** `ipc/types.ts`

All inter-process communication is strictly typed. Messages follow the pattern:

```typescript
{
  name: "MAIN->CLIENT::event-name" | "CLIENT->MAIN::..." | "OVERLAY->MAIN::...",
  payload: { ... }
}
```

**Key event flows:**

- **Item text capture:** Main captures clipboard → sends `MAIN->CLIENT::item-text` → Renderer parses and displays
- **Configuration updates:** Renderer sends `CLIENT->MAIN::update-host-config` → Main updates hotkeys/settings → broadcasts `MAIN->CLIENT::config-changed`
- **Overlay control:** Main sends `MAIN->OVERLAY::visibility`, `MAIN->OVERLAY::focus-change`

**Rule:** Any communication between main and renderer MUST go through `ipc/types.ts`. Direct Electron IPC is not used.

### Directory Structure

#### Main Process (`main/src/`)

- `host-files/` - Game file management (config, logs, clipboard)
- `shortcuts/` - Global hotkey handling via `uiohook-napi`
- `windowing/` - Overlay window management, game window detection
- `vision/` - OCR processing with WebWorker pattern
- `server.ts` - HTTP + WebSocket server for IPC
- `main.ts` - App initialization and subsystem setup

#### Renderer Process (`renderer/src/`)

- `web/` - All UI components and application logic
  - `background/` - IPC connection, price data, league management
  - `overlay/` - Widget system, menu, layout management
  - `price-check/` - Main price checking UI and trading API integration
  - `item-check/` - Item information display
  - `map-check/` - Map mod analysis
  - `settings/` - Configuration UI
  - `ui/` - Reusable components
- `parser/` - Item text parsing (clipboard → structured data)
- `assets/data/` - Game data loading and binary indices

#### Shared (`ipc/`)

- `types.ts` - IPC event definitions (imported by both processes)
- `KeyToCode.ts` - Keyboard key mapping

### Game Data System

**Location:** `renderer/src/assets/data/index.ts`

The app pre-processes all Path of Exile game data into **optimized binary formats** for fast lookups:

- **Data sources:** `items.ndjson`, `stats.ndjson`, `client_strings.js`
- **Binary indices:** `.bin` files map FNV1a hashes to byte offsets
- **Loading:** `init()` loads English data, `loadForLang()` switches languages dynamically
- **Lookup performance:** O(1) hash-based lookups using 32-bit FNV1a

**Key functions:**
```typescript
ITEM_BY_TRANSLATED(namespace, name) → BaseType[]   // Find items by translated name
STAT_BY_MATCH_STR(matchString) → Stat | undefined  // Parse stat modifiers
ITEMS_ITERATOR(includes, andIncludes?) → Generator // Memory-efficient iteration
```

**Data flow:**
1. User hovers item in game
2. Main captures clipboard text
3. Renderer's parser (`parser/Parser.ts`) uses game data to convert text → structured `ParsedItem`
4. Price check uses parsed item to query trading APIs

### Widget System

**Location:** `renderer/src/web/overlay/widget-registry.ts`

The overlay uses a **plugin-like widget system**. Each widget is a Vue component with a `.widget` property:

```typescript
export default {
  name: 'WidgetName',
  widget: {
    type: 'widget-type',
    enabled: true
  }
}
```

**Core widgets:** Menu, Settings
**Extra widgets:** Price Check, Item Check, Stash Search, Map Check, Timers, etc.

**Adding a new feature:** Typically becomes a new widget registered in `widget-registry.ts`.

### Item Parser

**Location:** `renderer/src/parser/Parser.ts`

The parser is a **sequential, typed parser** that converts game clipboard text into structured data:

```
Raw game text → Parser.parse() → 100+ specialized parsers → ParsedItem
```

**Handles:**
- Item rarity, level, base type
- Modifiers (explicit, implicit, enchantments, crafted)
- Sockets and links
- Corruption, influence, synthesis
- Gem levels, quality, experience

**Error handling:** Uses `neverthrow` Result type (Rust-like). Parse failures don't crash; they return errors gracefully.

**Note:** Most bugs and feature requests relate to parser accuracy. The parser must match game text exactly.

### Price Data

**Location:** `renderer/src/web/background/Prices.ts`

Uses **poe.ninja API** for item and currency pricing:

- Updates every 31 minutes (configurable)
- Caches by league + item namespace
- Provides chaos/divine exchange rates
- Returns `CurrencyValue { min, max, currency }`

### Language and Realm Configuration

**Location:** `renderer/src/web/Config.ts`

The app supports multiple languages and realms with automatic API endpoint selection:

**Supported Languages:**
- `'en'` - English (International)
- `'ru'` - Russian
- `'cmn-Hant'` - Traditional Chinese (Taiwan)
- `'ko'` - Korean

**Supported Realms:**
- `'pc-ggg'` - International servers (operated by GGG)
- `'pc-garena'` - Taiwan servers (currently operated by Hotcool, previously Garena; realm code unchanged for compatibility)

**API Endpoint Mapping** (`poeWebApi()` function):
```typescript
// Config.ts:86-97
export function poeWebApi () {
  const { language, useIntlSite } = AppConfig()
  if (useIntlSite) {
    return 'www.pathofexile.com'
  }
  switch (language) {
    case 'en': return 'www.pathofexile.com'
    case 'ru': return 'ru.pathofexile.com'
    case 'cmn-Hant': return 'pathofexile.tw'  // Taiwan trade site
    case 'ko': return 'poe.game.daum.net'
  }
}
```

**Important:** The `useIntlSite` flag allows Traditional Chinese users to use the international site if they play on GGG servers instead of Hotcool/Taiwan servers.

**Game Data Files:**
- Located in `renderer/public/data/{language}/`
- Files: `items.ndjson`, `stats.ndjson`, `client_strings.js`, `app_i18n.json`
- Traditional Chinese data: `renderer/public/data/cmn-Hant/`

**League Name Localization:**
- Traditional Chinese league names defined in `Leagues.ts:7-8`
- Standard: "標準模式", Hardcore: "專家模式"
- These are used to filter and display correct leagues for Taiwan players

## Tech Stack

**Main:**
- Electron 39.0.0
- TypeScript 5.9
- esbuild (bundler)
- uiohook-napi (global hotkeys)
- electron-overlay-window (overlay rendering)
- ws (WebSocket server)

**Renderer:**
- Vue 3.2.37
- Vite 5.0 (dev server & bundler)
- TypeScript 5.6
- TailwindCSS 3
- vue-i18n (internationalization)
- neverthrow (Result type)
- ApexCharts (charting)

## Key Patterns and Conventions

### Error Handling

Use `neverthrow` Result type instead of throwing exceptions:

```typescript
import { Result, Ok, Err } from 'neverthrow'

function parseItem(text: string): Result<ParsedItem, string> {
  if (!text) return Err('Empty text')
  return Ok(parsedItem)
}
```

### Performance Optimization

- **Binary indices:** Game data uses FNV1a hash indices for O(1) lookups
- **Generators:** Use generators for iterating large datasets to avoid loading all into memory
- **WebWorkers:** Heavy processing (OCR) runs in separate threads via `comlink`
- **Lazy loading:** Game data loads on-demand per language

### WebWorker Pattern

**Location:** `main/src/vision/`

- `link-worker.ts` - Actual worker code (OCR processing)
- `link-main.ts` - Main thread bridge using `comlink`
- Prevents blocking the UI thread during expensive operations

### Service Locator Pattern

Global singletons accessed via imports:
- `Host` - IPC communication singleton
- `usePoeninja()` - Vue composable for price data
- `useLeagues()` - League management state

## Important Development Notes

1. **IPC is the contract:** All changes between main and renderer must be defined in `ipc/types.ts`

2. **Binary indices are critical:** After modifying game data files, always run `yarn make-index-files` in renderer/

3. **Language support is dynamic:** Users can switch languages without restarting. Ensure all game data lookups respect the current language.

4. **Parser is the heart:** Item parsing accuracy is critical. Test parser changes against many item types (rares, uniques, gems, currency, maps, etc.)

5. **Minimal dependencies:** The project uses minimal dependencies and prefers low-level APIs (e.g., `ws` over `socket.io`). Consider carefully before adding new packages.

6. **Widget extensibility:** New overlay features should be implemented as widgets and registered in `widget-registry.ts`

7. **Type safety:** Both processes use TypeScript with strict mode. Type errors must be resolved before builds succeed.

8. **No automated tests:** All testing is manual via running the Electron app. Test thoroughly across different item types and scenarios.

### Taiwan Fork Specific Notes

9. **Trade endpoint routing:** When modifying trade API calls, remember that `poeWebApi()` returns different endpoints based on language. Taiwan uses `pathofexile.tw`, not `www.pathofexile.com`. All trade API calls should use `getTradeEndpoint()` or `poeWebApi()`.

10. **Traditional Chinese game data:** The `cmn-Hant` language files in `renderer/public/data/cmn-Hant/` must match the Taiwan server's game text exactly. When updating item or stat translations, test against actual in-game clipboard text.

11. **League name localization:** Traditional Chinese league names (like "標準模式") are hardcoded in `Leagues.ts:7-8`. When new league types are added by GGG, ensure Chinese translations are added.

12. **Realm vs Language:** Taiwan players may use either `pc-garena` (Hotcool/Taiwan servers) or `pc-ggg` (international servers). The `useIntlSite` config option allows Chinese language users on GGG servers to trade via `www.pathofexile.com` instead of `pathofexile.tw`. Note: The realm code `pc-garena` is retained for backward compatibility even though Taiwan is now operated by Hotcool.

13. **API compatibility:** Taiwan's trade API (`pathofexile.tw`) uses the same API structure as the international site and should be fully compatible. The API endpoints include:
   - League list: `https://pathofexile.tw/api/leagues?type=main&realm=pc`
   - Trade search: `https://pathofexile.tw/trade/search/{league}/{query}`
   - Always test trade searches, bulk exchanges, and fetch endpoints when making changes to trade functionality.

14. **Testing with Taiwan data:** When testing, set `Config.language = 'cmn-Hant'` and `Config.realm = 'pc-garena'` to simulate Taiwan server environment. Use actual Traditional Chinese item text from the game for parser testing.

## File Locations Reference

| Component | Path |
|-----------|------|
| IPC definitions | `ipc/types.ts` |
| Main entry point | `main/src/main.ts` |
| IPC server | `main/src/server.ts` |
| Renderer entry | `renderer/src/main.ts` |
| App root component | `renderer/src/web/App.vue` |
| Item parser | `renderer/src/parser/Parser.ts` |
| Game data system | `renderer/src/assets/data/index.ts` |
| Widget registry | `renderer/src/web/overlay/widget-registry.ts` |
| Price system | `renderer/src/web/background/Prices.ts` |
| Build scripts | `main/build/script.mjs`, `renderer/vite.config.ts` |
| **Taiwan Fork Specific** | |
| Config & API endpoint routing | `renderer/src/web/Config.ts` (line 86-97: `poeWebApi()`) |
| League management | `renderer/src/web/background/Leagues.ts` |
| Trade API (search) | `renderer/src/web/price-check/trade/pathofexile-trade.ts` |
| Trade API (bulk) | `renderer/src/web/price-check/trade/pathofexile-bulk.ts` |
| Trade common utilities | `renderer/src/web/price-check/trade/common.ts` |
| Traditional Chinese game data | `renderer/public/data/cmn-Hant/` |
| - Items database | `renderer/public/data/cmn-Hant/items.ndjson` |
| - Stats/mods database | `renderer/public/data/cmn-Hant/stats.ndjson` |
| - UI translations | `renderer/public/data/cmn-Hant/client_strings.js` |
| - App translations | `renderer/public/data/cmn-Hant/app_i18n.json` |

## Git Workflow

- **Main branch:** `master` (use for PRs)
- **Current branch:** `dev`
- Recent commits show work on filters, bug fixes, and poe.ninja URL updates

## Common Development Tasks

When working on this codebase:

1. **Adding a new item type:** Update parser in `renderer/src/parser/Parser.ts`, add game data to `renderer/src/assets/data/*.ndjson`, run `yarn make-index-files`

2. **Adding a new overlay feature:** Create a widget component, register in `renderer/src/web/overlay/widget-registry.ts`

3. **Adding IPC communication:** Define events in `ipc/types.ts`, implement handlers in `main/src/server.ts` and `renderer/src/web/background/IPC.ts`

4. **Updating game data:** Modify NDJSON files in `renderer/src/assets/data/`, then run `yarn make-index-files` in renderer/

5. **Adding hotkeys:** Register in `main/src/shortcuts/Shortcuts.ts`, handle actions based on `ShortcutAction` enum

6. **Debugging IPC:** Check WebSocket messages in browser DevTools (Network tab) and main process logs

7. **Performance issues:** Check binary index usage, generator usage, and consider WebWorker for heavy processing

### Taiwan Fork Specific Tasks

8. **Updating Traditional Chinese translations:**
   - Update item names: `renderer/public/data/cmn-Hant/items.ndjson`
   - Update stat/mod descriptions: `renderer/public/data/cmn-Hant/stats.ndjson`
   - Update UI strings: `renderer/public/data/cmn-Hant/client_strings.js`
   - Update app interface: `renderer/public/data/cmn-Hant/app_i18n.json`
   - **Always run `yarn make-index-files` after updating NDJSON files**

9. **Testing Taiwan trade API:**
   - Set config: `language: 'cmn-Hant'`, `realm: 'pc-garena'`, `useIntlSite: false`
   - Verify `poeWebApi()` returns `'pathofexile.tw'`
   - Test price check with actual Taiwan server items
   - Verify trade search and bulk exchange work correctly

10. **Adding support for new leagues:**
   - Add Traditional Chinese league name to `Leagues.ts:7-8` constants if it's a permanent league
   - Test league selection in the UI with Chinese names
   - Verify league API calls work with both Chinese and English league names

11. **Fixing parser issues with Chinese text:**
   - Get actual clipboard text from Taiwan game client
   - Add debug logging in `Parser.ts` to see what's failing
   - Compare item structure between English and Chinese versions
   - Update regex patterns in parser to handle Chinese characters if needed

12. **Switching between Taiwan and International servers:**
   - Taiwan Hotcool server: `language: 'cmn-Hant'`, `realm: 'pc-garena'`, `useIntlSite: false`
     - Trade URL: `https://pathofexile.tw/trade/search/...`
   - Taiwan players on GGG international servers: `language: 'cmn-Hant'`, `realm: 'pc-ggg'`, `useIntlSite: true`
     - Trade URL: `https://www.pathofexile.com/trade/search/...`
   - Test both configurations to ensure trade API routing works correctly
   - Note: `pc-garena` realm code refers to Taiwan servers (currently Hotcool)
