# OValue Exporter

A Greasemonkey/Tampermonkey script that automatically collects your OGame account data (officers, LifeForm, planets, global items) and makes it exportable to OValue in a single click.

🇮🇹 [Versione italiana](OValue-Exporter)

---

## Installation

1. Install the **[Tampermonkey](https://www.tampermonkey.net/)** extension in your browser (Chrome, Edge, Firefox, Safari)
2. Open the script page on **[Greasy Fork](https://greasyfork.org/it/users/1546037-nicolagalassi)**
3. Click **Install script** and confirm

---

## Interface

Once installed, the script adds an **OValue** entry to OGame's left navigation menu. Clicking it opens the control panel, positioned to the left of the menu in the background space.

The panel is divided into three sections, each with a badge showing the reading status:

- ✅ **READ** — data has been collected successfully
- ❌ **MISSING** — you need to visit the corresponding page

---

## How to collect data

Visit the three pages in any order — each page is read automatically on load:

### 👤 Overview
Reads the **player class** and **officer status** (active and time remaining).

→ Go to `?page=ingame&component=overview` (link available directly in the panel)

### 🧬 LifeForm
Reads the **LifeForm metal bonus** and the **class bonus** (for the Rock'tal Collector).

→ Go to `?page=ingame&component=lfbonuses`

### 🌍 Empire
Reads for each planet: mine levels, crawlers, active production items.
Also reads **global items** (fleet slots, expedition slots, expedition computer, etc.) with their remaining duration.

→ Go to `?page=empire` and wait for the full page load

---

## Exporting data

Once all three sections show ✅ **READ**:

1. Click **⬇ Export OValue Data** in the panel
2. The JSON is automatically copied to your clipboard

---

## Importing into OValue

1. Go to OValue → **Production Core**
2. Click **Import from OGame**
3. Paste the copied JSON
4. Planets, settings and items are loaded into the active profile

---

## Notes

- Data is stored locally in the browser, separated by hostname (universe)
- If you play on multiple universes, the script keeps their data separate automatically
- **Clear Universe Cache** resets the collected data for the current universe so you can start fresh
- Universe economy speed is read automatically from OGame's API on first run
