# OValue Exporter

The script that brings your OGame account data into OValue, so you don't have to type in planets, levels and bonuses by hand.

🇮🇹 [Versione italiana](OValue-Exporter)

> ✅ **Tool approved by the OGame Origin team.** Official thread: [OValue Exporter on the forum](https://forum.origin.ogame.gameforge.com/forum/thread/334-ovalue-exporter/).

---

## Installation

1. Install the **[Tampermonkey](https://www.tampermonkey.net/)** extension (Chrome, Edge, Firefox, Safari).
2. Install the script from **[Greasy Fork](https://greasyfork.org/scripts/574448)**, or from the **Install script** button at the top of OValue.
3. Confirm the installation in Tampermonkey.

When a new version is out, OValue shows **Update script**: one click and Tampermonkey offers the update.

---

## First connection

1. Log in to OGame and open the **Overview**.
2. Go back to [ovalue.net](https://ovalue.net) in the **same browser**, or reload it if it was already open.
3. OValue creates a profile named after your universe, makes it active and fills it in: account settings, planets, mines, crawlers, items, lifeforms and LF research.

From then on, every time you open the Overview the profile is updated. If OValue is already open in another tab, the data arrives on its own and you see **🔄 Data updated from the exporter**.

If you play in several universes, each one gets its own profile: see [Profiles](Profiles).

---

## What it reads, and when

The script **does nothing in the game for you**: no clicks, no navigation, no timers or notifications. It only acts when you open a page.

| Page you open | What it reads |
|---|---|
| **Overview** | On load it asks the game for your account data (accountInfo) with **one** request: class, officers, planets, mines, crawlers, items, lifeforms, LF research and bonuses. If accountInfo does not answer, it falls back to the Empire data |
| **Alliance** | The alliance class, from what is on screen |
| A planet's **Resource settings** | Crawler overload, only when it cannot be worked out from real production (the panel tells you which planets) |
| **Empire**, **LifeForm bonuses**, **LF research** | Only a fallback, when the panel reports missing data |

The account data request runs **at most once every 3 minutes**, whichever page triggers it (Overview or Empire); only the **↻ Refresh Data** button repeats it right away. The first time, the script also reads the universe name and speed from the public OGame API.

---

## The in-game panel

The left-hand menu in OGame gets an **OValue** entry that opens a panel with:

- the sections collected, marked **✓ READ** or **✗ MISSING**, with a link to the page to open when something is missing;
- **Metal / 24h**: your daily production, with a button to simulate it with the other class (Collector ⟷ General/Explorer);
- **↻ Refresh Data**: reads your account data again right away, without waiting for the 3 minutes;
- **↗ Open OValue**: opens ovalue.net in a new tab;
- **⬇ Export OValue Data**: copies the data to the clipboard, for a manual import (see below);
- **🗑 Clear Universe Cache**: deletes the data collected for this universe and starts over.

---

## Manual import

If you use OValue in a different browser or device from OGame:

1. In the in-game panel press **⬇ Export OValue Data**.
2. In OValue go to **Settings → Import from OGame**, paste and press **Import now**.

The data goes into the active profile.

---

## When something looks wrong

Open **Settings → Sync Diagnostics** in OValue:

- **Exporter Status** tells you whether the script was detected, its version and how many universes it holds.
- **Recent sync events** shows what arrived and when (or why it was discarded).
- **Copy Diagnostic Report** prepares a text to attach to a report.

Common problems:

- **Script not detected**: check that Tampermonkey is on and the script is enabled.
- **Script active but no data**: you haven't opened the Overview in OGame since installing it.
- **The profile does not update**: in Settings, **Automatic synchronization** is off for that profile.
