# How to use OValue

- [Production Core](#production-core)
- [Pack Exchange](#pack-exchange)
- [Shopping List](#shopping-list)
- [Expirations Tracker](#expirations-tracker)

🇮🇹 [Versione italiana](Come-usare-OValue)

---

## Production Core

Calculates the hourly and daily metal production of your entire OGame empire, accounting for every in-game variable.

### Account Settings

Before adding planets, configure the **Account Settings** panel:

| Field | Description |
|-------|-------------|
| Economy Speed | Universe economy speed (e.g. 8x, 4x…) |
| Player Class | Collector (+25% mine production, boosted crawlers) or Other |
| Rock'tal Enhancement (%) | Rock'tal class bonus that amplifies Collector bonuses |
| Plasma Level | Each level adds +1% metal production |
| LifeForm Bonus (%) | Total LF metal bonus (read from the Bonus LF page in OGame) |
| Geologist | Active → +10% mine production |
| Command Staff | Active → +2% total production |
| Alliance Class | Trader → +5% production |

### Production Formula

For each planet OValue calculates:

```
Base_Mine_Production = 30 × EcoSpeed × PositionMult × Level × 1.1^Level
```

**Position Multiplier:**

| Position | Multiplier |
|----------|-----------|
| 8 | ×1.35 |
| 7, 9 | ×1.23 |
| 6, 10 | ×1.17 |
| All others | ×1.00 |

The **total percentage bonus** applied to base production is the sum of:

| Source | Bonus |
|--------|-------|
| Plasma | +1% per level |
| Collector | +25% × (1 + Rock'tal enhancement / 100) |
| Geologist | +10% |
| Command Staff | +2% |
| Trader Alliance | +5% |
| Bronze Item | +10% |
| Silver Item | +20% |
| Gold Item | +30% |
| Platinum Item | +40% |
| Custom Amplifier | Manually entered value |
| Magma Forge — Rock'tal | +2% per level |
| High Energy Smelting — Humans | +1.5% per level |
| Global LF Bonus | Value in Account Settings |
| Crawlers | See section below |

### Crawlers

Each crawler assigned provides **+2% metal mine production**.

**With Collector class:**
- Crawler bonus becomes `+2% × (1 + 50% × collFactor)` where `collFactor = 1 + Rock'tal enhancement / 100`
- With **Overload (150%)** active, the crawler bonus is further multiplied ×1.5

**Crawler cap per planet:**
```
Cap = (Metal Level + Crystal Level + Deuterium Level) × 8
```
With Geologist + Collector active, the cap is extended by the Collector/Rock'tal factor.

> Crawlers are automatically capped — no need to manually correct the assigned number.

### Planet Configuration

For each planet you can set:

- **Name** and **Position** in the solar system (1–15, affects the multiplier)
- **Metal Mine**, **Crystal Mine** and **Deuterium Synthesizer** levels
- **Lifeform**: Humans (High Energy Smelting) or Rock'tal (Magma Forge), with the respective building level
- **Crawlers assigned** and **Overload** toggle
- **Active Item**: select a metal booster or enter a custom percentage (Resource Amplifier)

Use **Clone** to quickly duplicate a planet with similar settings.  
Use **Bulk Edit** to apply a field (e.g. item, mine level) to all planets at once.

### Importing from OGame

The fastest workflow uses the [OValue Exporter](OValue-Exporter-EN) script:

1. Visit **Overview** → script reads player class and officers
2. Visit **LifeForm Bonuses** → reads LF bonuses
3. Visit **Empire** → reads planets, mine levels and active items
4. Click **⬇ Export Data** in the OValue panel: JSON is copied to clipboard
5. Go to OValue → *Production Core* → **Import from OGame** → paste

> The script automatically imports: eco speed, player class, plasma level, LF bonuses, per-planet items and global items for the Expirations Tracker.

### Totals

At the top of the page you'll find:
- **Hourly production** — sum of all planets
- **Daily production** (×24) — automatically used by Pack Exchange as the pack value

---

## Pack Exchange

Plan how many MSU packs (Metal Standard Units) you need to reach your building, research or LifeForm goals, and estimate the cost in Dark Matter and Euro.

### Core concept: MSU

All resources are converted into a common currency (**MSU = metal equivalent**) using exchange rates:

```
Total_MSU = Metal + (Crystal × RateM/RateC) + (Deuterium × RateM/RateD)
```

Default rate: **3 : 2 : 1** (OGame standard). You can adjust it freely.

**Packs needed:**
```
Packs = ⌈ (Required_MSU - Stock_MSU) / Pack_Value ⌉
```

The **pack value** equals your empire's daily metal production, auto-synced from Production Core. You can override it manually.

### Builder

Use the **Builder** to add items to the construction list:

| Category | Examples |
|----------|---------|
| Resource Buildings | Metal Mine, Crystal Mine, Deuterium Synth |
| Buildings | Robotics Factory, Shipyard… |
| Research | Plasma Technology, Hyperspace Drive… |
| Fleet | Large Cargo, Deathstar… |
| LF Buildings | Magma Forge, High Energy Smelting… |
| LF Research | LF catalysts and enhancements |

For each item set the **target level** and optionally the **starting level** — if you want to build from level 10 to 30, OValue automatically sums the cost of all intermediate levels.

For multiple units (e.g. 50 Large Cargos) use the **Quantity** field.

**Applicable cost reductions:**
- **Mineral Research Centre (Rock'tal)**: each level reduces mine costs by **0.5%** (max 50%)
- **LF Research Lab**: each level reduces LF research costs by **0.25%** (max 25%)

### Holdings (Stock)

Enter resources you already have: they are subtracted from the required MSU, reducing the number of packs needed.

### Trade Plan

The tool shows the **optimal trading plan**: how much of the metal purchased via packs should be kept as metal vs traded to crystal or deuterium to cover your exact resource shortfall, with no waste.

### DM and Euro Cost Estimate

Each MSU pack costs **60,000 Dark Matter** at base shop price.

Factors that affect the cost:

| Factor | Effect |
|--------|--------|
| Shop discount | –10%, –20%, –30% off base price |
| DM event bonus | Increases DM received on purchase (e.g. +50%) |
| Payment method bonus | PayPal/card: additional bonus where available |

The tool calculates the **optimal combination of DM packs** to buy (€5 to €200) to cover the required DM at minimum Euro cost.

---

## Shopping List

Catalogue of all items purchasable with Dark Matter in OGame.

- Add items to the **cart** and view the total in DM
- Enable the **active discount event** to see discounted prices in real time
- Plan purchases ahead of an upcoming event

> Fleet and expedition slot items show the associated bonus:
> Gold +6/+3 slots · Silver +4/+2 slots · Bronze +2/+1 slots

---

## Expirations Tracker

Shows at a glance when your officers and active items expire, reading data from the last [OValue Exporter](OValue-Exporter-EN) import.

**Color legend:**

| Color | Status |
|-------|--------|
| 🔴 Pulsing red | Expires within 24 hours |
| 🟠 Orange | Expires within 10 days |
| 🟢 Green | Active, more than 10 days left |
| 🔵 Cyan | Permanent |
| ⬜ Dimmed grey | Expired |

The **progress bar** (visible on desktop) shows the percentage of duration remaining relative to the item's original total duration.

To refresh the Expirations Tracker, re-run the OGame export and re-import.
