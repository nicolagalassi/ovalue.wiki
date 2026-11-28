# How to use OValue

🇮🇹 [Versione italiana](Come-usare-OValue)

- [Production Core](#production-core): your metal production
- [Pack Exchange](#pack-exchange): how many packages a build needs
- [Opening planner](#opening-planner): which boosters to buy before opening packages
- [Shopping List](#shopping-list): the cart for Dark Matter items
- [Production Planner](#production-planner): the cheapest upgrade order

Every tool works on the **active profile** (top right). With the [OValue Exporter](OValue-Exporter-EN) your data arrives on its own; otherwise see [Profiles → Without the exporter](Profiles#without-the-exporter).

> Screenshots show the Italian interface; the layout is the same in every language.

---

## Production Core

Shows how much metal you produce per hour and per day, planet by planet, and which bonus each part comes from.

![Production Core](https://raw.githubusercontent.com/wiki/nicolagalassi/ovalue/images/production-core.png)

### Account settings

The top panel sums up the values that apply to the whole empire: economy speed, player class, Plasma level, LifeForms bonus, Geologist, Commanding Staff and alliance class. The **from the game** tag means they came from the exporter.

Use **Edit** to change them for a test (for example: "what if I were a Collector?"). The panel shows **edited** and a **Restore from game** button brings back the real values. The LifeForms bonus and the Collector bonus from LF research are worked out on their own from the research active on your planets.

### Planets

Each card shows:

- The planet's **hourly** and **daily** production.
- The **coloured bar** and the list below it: how much each source is worth (base mine, Plasma, Geologist, Staff, Magma Forge or High Energy Smelting, LF research, crawlers, items, natural production).
- Mine levels, lifeform, crawlers (with **CAP** when you have more crawlers than count), item and resource booster.

![Editing a planet](https://raw.githubusercontent.com/wiki/nicolagalassi/ovalue/images/planet-edit.png)

Open **Edit planet** to change levels, lifeform, LF building, item, resource booster, crawlers and overload (150%), or to switch single LF researches on or off. At the top of the card you change the position (P8 ×1.35, P7/P9 ×1.23…) and find **Clone** and **Delete**.

Above the cards:

- **New Planet** adds an empty planet.
- **Edit all** applies one value to every planet at once (mine level, item, crawlers, lifeform, LF research…), after a confirmation.
- The bin removes **all** planets, after a confirmation.

The bar at the bottom shows the total **Hourly Production** and the **Package (24h)**: the metal in one Metal Package, which is 24 hours of your production. Pack Exchange and the planners use this value.

> ⚠️ With automatic synchronization on, the next update from the exporter overwrites planet changes made by hand. To make estimates without losing them, use **Settings → Duplicate for manual estimates** (see [Profiles](Profiles#test-profiles)).

---

## Pack Exchange

Build a to-do list (buildings, research, ships, LF…) and Pack Exchange tells you how many **Metal Packages** it needs, how to convert the metal at the merchant and what it costs in Dark Matter and euros.

![Pack Exchange](https://raw.githubusercontent.com/wiki/nicolagalassi/ovalue/images/pack-exchange.png)

1. **Pack value**: comes from Production Core (*Auto-synced from Production Core*). You can type a different one.
2. **LifeForms Settings**: level of the *Mineral Research Centre* (−0.5% on mine costs per level, max 50%) and of the *LF Research Lab* (−0.25% on LF research costs per level, max 25%).
3. **Builder**: pick a category and an item, then:
   - **Target Lvl**: the level you want to reach;
   - **Current Lvl**: set on its own to target − 1 (one level). Lower it to add up several levels, for example 24 to 26 to pay for levels 25 and 26;
   - **N° Planets**: multiplies the cost (for fleet it becomes *Quantity*).

   Then **Add to List**.
4. **Construction List**: the items you added, with metal, crystal and deuterium costs. Remove them one by one or all at once with **Clear**.
5. **Resource Costs / Holdings**: enter the resources you already have. They are subtracted before the packages are worked out.

The result is on the right:

- **Metal Packs Needed** and total MSU (with **Copy**).
- **Rates (Met : Cry : Deu)**: the merchant rate, 3:2:1 by default.
- **Purchase Plan**: how much metal to buy in total, how much to keep and how much to convert to crystal and deuterium.
- **DM Cost**: shop discount on packages, DM event bonus and payment method bonus (PayPal, card, Amazon: +1,000 DM per euro).
- **Optimized Cost Est.**: the mix of Dark Matter packages (from €5 to €200) that covers the DM at the lowest price. **Smart (+20€)** accepts up to €20 more to move to bigger packages, which give more DM.

> Discounts, events and holdings are **shared** between Pack Exchange, Production Planner and Shopping List: change them in one and they change in the others.

The list can also be filled from the Production Planner with **Import to Pack Exchange**.

---

## Opening planner

The second tab of Pack Exchange. Use it when you **already have** Metal Packages and some DM to spend: it decides which metal or resource boosters to buy for each planet and how many extra packages to take with the leftover DM, to get as much metal as possible when you open them.

![Opening planner](https://raw.githubusercontent.com/wiki/nicolagalassi/ovalue/images/pack-opening-planner.png)

1. In **Budget**, enter the **packages already owned** and the **available DM**.
2. In **DM Cost**, choose the discount on packages and the one on boosters. *Best possible discount* uses, for each item, the highest discount among the events.
3. In **Boosters considered**, you can leave out the ones you don't want to buy.

The **Best per planet** result shows total metal, packages opened (extra ones in brackets), the value of one package with boosters, the gain over buying no items and which boosters to buy. Below are the per-planet details and the **Strategy comparison** (same booster on every planet, no items…).

> Boosters must be **active when you open the packages**. Metal boosters are counted in their 7-day version; resource boosters only come in 30 days, so they usually pay off only for large openings.

---

## Shopping List

The catalogue of items you can buy with Dark Matter, with a cart that takes discount events into account.

![Shopping List](https://raw.githubusercontent.com/wiki/nicolagalassi/ovalue/images/shopping-list.png)

- **Active Events** (left): pick the running event. The items it covers are highlighted and show the discounted price.
- **Search items** and **Categories** to move around the catalogue.
- In each card choose tier and duration, set the quantity and press **Buy … DM +** to add it to the cart.
- **Dark Matter Packages** (top): how much DM each package gives with the event bonus and the payment method bonus.

The **cart** on the right shows the DM total and a **cost estimate in euros**, based on the package chosen in *Dark Matter Packages*; the line below says how many of those packages to buy. With the cashback event you also see the **expected cashback**. **Purchase Summary** opens the order recap, where you can fix quantities.

---

## Production Planner

Give it a goal and it works out **the cheapest upgrade order** (mines, Plasma, LF buildings and research) to reach it, counting the cost in packages.

![Production Planner: settings](https://raw.githubusercontent.com/wiki/nicolagalassi/ovalue/images/planner-setup.png)

### Goal

- **Production**: a daily metal target. The ×1.5 / ×2 / ×3 / ×5 buttons work it out from your current production.
- **Spending**: something to buy, for example Astrophysics 31 (cost in MSU, or **Use the Pack Exchange queue**). The planner raises production only while upgrades save packages on the goal, then stops and tells you whether buying it straight away is better.
- **Max steps**: a safety limit on the number of upgrades.

### What it can build

In **Upgrade categories** choose what to consider: Metal Mine, Crystal/Deuterium mines (only to raise the crawler cap), Plasma, LF buildings, LF research (with the list of researches to include). **Level cap** sets a maximum level per category (0 = no limit).

### Simulation assumptions

- **Pack value**: *Dynamic* recalculates the package value as production grows (every N packages); *Fixed* keeps the starting value, as if you opened every package before building.
- **Player class**, **crawlers** (as many as allowed, or only the ones you have), **overload**, **item**, **resource booster** and **lifeform per planet**: they change the simulation only, not your profile.
- Holdings and DM cost are the same as in Pack Exchange.

Press **Calculate strategy**. The calculation runs in the background and you can keep using the app.

### The plan

![Production Planner: roadmap](https://raw.githubusercontent.com/wiki/nicolagalassi/ovalue/images/planner-results.png)

- At the top: starting and final production, total packages, DM, euros and MSU, then **Contribution by category** and **Per-planet summary**.
- **Upgrade roadmap**: the upgrades in order, with cost, packages, production gain, ROI and running totals. Filter by type with the tags at the top.
- Tick the upgrades you have done. After a sync, the ones already built in Production Core are ticked on their own; **next** shows where to pick up. Progress also appears on the home page.
- **Import to Pack Exchange** sends the upgrades to the cost list.
- **Recompute the rest** keeps the upgrades already done and replans only the rest with current data. **New plan** starts over and clears your progress.
