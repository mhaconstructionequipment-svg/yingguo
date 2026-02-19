# CLAUDE.md - AI Assistant Guide for yingguo

## Project Overview

This is a **single-page HTML application** for interactive parts visualization and assembly documentation (爆炸图编辑器). It provides an interactive exploded parts diagram viewer for the **RM-4000** construction equipment machine, with a Bill of Materials (BOM) sidebar and draggable hotspot positioning.

**Primary language:** Chinese (zh-CN)
**Tech stack:** Vanilla HTML5, CSS3, JavaScript (no frameworks, no build tools, no dependencies)

## Repository Structure

```
yingguo/
├── CLAUDE.md                              # This file - AI assistant guide
├── RM4000_hotspots_page1_1-69.html        # Exploded parts diagram viewer
├── wechat_order_tool.html                 # WeChat order text → structured table converter
└── rm4000_page1.png                       # Background image (required, not in repo)
```

Each HTML file is a self-contained single-page application with no external dependencies.

## Architecture

### File: `wechat_order_tool.html`

A standalone tool for converting raw WeChat order text into structured tables. Features:
- Paste raw text from WeChat messages
- Auto-detect field separators (space, tab, comma, semicolon)
- Configurable field mapping (11 default fields: qty, date, order no, model, source, stock type, location, color, brand x3)
- Field configuration persisted in `localStorage`
- Export to CSV (UTF-8 with BOM for Excel compatibility)
- Copy as tab-separated text or HTML table
- Print-friendly layout
- Order statistics (total rows, quantity, unique models, unique order numbers)

### File: `RM4000_hotspots_page1_1-69.html`

The file is organized in three sections:

1. **HTML structure (lines 1-72):** CSS Grid layout with header, SVG canvas (`.stage`), and sidebar BOM table (`.bom`)
2. **CSS styles (lines 7-34):** CSS custom properties, responsive grid, hotspot styling, table formatting
3. **JavaScript logic (lines 74-181):** IIFE-wrapped application code

### Key JavaScript Components

| Function/Section | Lines | Purpose |
|---|---|---|
| `parts` array | 85 | Data model - 69 parts with `num`, `x`, `y`, `w`, `h`, `name`, `pn`, `qty` |
| `renderTable()` | 87-97 | Renders BOM table rows with `contenteditable` cells |
| `setActive(num)` | 99-104 | Highlights selected part in both SVG and table |
| `drawHotspots()` | 106-131 | Creates SVG `<rect>` + `<text>` groups, attaches drag handlers |
| Search handler | 134-139 | Filters table rows by text match |
| Zoom/pan handlers | 142-157 | Wheel zoom, pointer-based panning with scale limits |
| Mode/controls | 160-163 | Edit mode toggle, view reset, zoom buttons |
| Export/Import | 166-178 | JSON serialization of hotspot positions |

### Data Model

Each part object in the `parts` array:
```json
{
  "num": "1",        // Part number (string)
  "x": 1468,         // SVG x position
  "y": 120,          // SVG y position
  "w": 36,           // Hotspot width (default 36)
  "h": 24,           // Hotspot height (default 24)
  "name": "",        // Part name (editable in table)
  "pn": "",          // Part number / catalog number (editable)
  "qty": 1           // Quantity (editable)
}
```

### UI Features

- **Interactive hotspots:** Click to select, drag in edit mode
- **Bidirectional linking:** Clicking a hotspot highlights the table row and vice versa
- **Zoom/pan:** Mouse wheel zoom (0.5x-8x), pointer drag to pan
- **Search:** Real-time text filtering of BOM table
- **Edit mode:** Toggle between browse/edit; edit mode enables hotspot dragging
- **Import/Export:** JSON-based hotspot configuration via copy/paste

## Development Workflow

### No Build System

This project has **no build step, no package manager, no dependencies**. To develop:

1. Open `RM4000_hotspots_page1_1-69.html` directly in a browser
2. Ensure `rm4000_page1.png` is in the same directory
3. Edit the HTML file directly

### No Tests

There is no test framework or test suite. Manual testing in a browser is the only verification method.

### No CI/CD

There are no automated pipelines configured.

### No Linting/Formatting

There are no linter or formatter configurations (`.eslintrc`, `.prettierrc`, etc.).

## Code Conventions

- **Naming:** camelCase for variables and functions (`editMode`, `drawHotspots`, `isPanning`)
- **DOM IDs:** Semantic names (`canvas`, `viewport`, `hotspots`, `tbody`, `bom`), `btn*` prefix for buttons, `part-*` / `row-*` prefix for dynamic elements
- **Pattern:** Entire app wrapped in an IIFE for scope isolation
- **SVG:** Created programmatically with `document.createElementNS`
- **Events:** Pointer events for cross-platform touch/mouse support
- **Inline editing:** HTML5 `contenteditable` attribute on table cells
- **No external libraries:** Everything is vanilla JS
- **UI language:** Chinese (button labels, prompts, alerts)

## Important Notes for AI Assistants

1. **Single-file app:** All changes go in `RM4000_hotspots_page1_1-69.html`. Do not split into multiple files unless explicitly requested.
2. **No dependencies:** Do not add npm, CDN, or any external dependencies unless explicitly asked.
3. **Missing image:** The background image `rm4000_page1.png` is referenced but not committed to the repo. The app will work without it but display a blank SVG canvas.
4. **SVG coordinate system:** The SVG viewBox is `0 0 1600 1100`. Hotspots are pre-positioned in a 3-column grid on the right edge (x: 1468/1514/1560).
5. **Chinese UI:** All user-facing text is in Chinese. Maintain this convention unless instructed otherwise.
6. **State is ephemeral:** Part positions are stored in the JS `parts` array. Changes are lost on page reload unless exported via JSON.
7. **Browser requirements:** Requires modern browser with ES6, SVG, CSS Grid, and Pointer Events support.
