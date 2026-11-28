# Profiles and Settings

A **profile** holds everything OValue knows about one account: settings, planets, the Pack Exchange list, the cart and the Production Planner plan. You usually have one per universe you play in.

🇮🇹 [Versione italiana](Profili)

![Settings](https://raw.githubusercontent.com/wiki/nicolagalassi/ovalue/images/settings.png)

---

## Profiles created by the exporter

With the [OValue Exporter](OValue-Exporter-EN) you don't need to create anything: the first sync from a universe creates a profile named after it, linked to that server, with **automatic synchronization** on (the **AUTO** tag). If you play in several universes, each one updates its own profile.

To **switch profile**, use the menu with the profile name at the top right. The green dot and the time show the last sync.

---

## Settings → Profiles

For each profile:

- ✏️ **Rename**;
- ⧉ **Duplicate for manual estimates**: makes a copy *without* synchronization (see below);
- 🗑 **Delete** (only shown when you have at least two profiles).

**New Profile** creates an empty profile.

> If you delete a profile linked to a server, data coming from that server is **ignored**, so the profile is not recreated on its own. In **Sync Diagnostics → Blocked servers** you can link it to a profile again or delete its data from the exporter.

### Test profiles

With sync on, every update from the exporter overwrites the production data. To try scenarios (higher mines, another class, new colonies…) use **Duplicate for manual estimates**: the copy no longer updates and you can edit it freely, while the original profile stays in line with the game.

---

## Settings → Synchronization

This applies to the active profile:

- **Automatic synchronization**: on, the profile updates on every import from the exporter; off, the data stays as you left it.
- **Linked OGame server**: the server the profile receives data from.
- **Last synchronization**.
- **In-game Nickname**: read by the exporter, you can correct it.

Below you find **Import from OGame** (manual import of the text copied from the exporter panel) and **Sync Diagnostics** (see [OValue Exporter → When something looks wrong](OValue-Exporter-EN#when-something-looks-wrong)).

---

## Without the exporter

You can use OValue by entering your data by hand:

1. **Settings → New Profile**.
2. In **Production Core**, press **Edit** in the account settings and enter speed, class, Plasma, LF bonus, officers and alliance class.
3. Add planets with **New Planet**, or create one and use **Clone** and **Edit all**.

---

## Backup and moving devices

Profiles live only in the browser's `localStorage`. Clearing site data or using private browsing deletes them.

- **Export Backup (All Data)** downloads a JSON file with every profile.
- **Import Backup (All Data)** loads it back, in another browser or device too.

---

## Language, support and reports

- **Language**: Italian, English, German and French (the last two in beta). You can also switch it from the **IT** selector at the top.
- **Support Us**: if you want to buy us a coffee.
- **Reports & Support**: bugs, suggestions or questions. The email is optional and only used to reply. You can also open an [issue on GitHub](https://github.com/nicolagalassi/ovalue/issues).
