# OValue Exporter

Script Greasemonkey/Tampermonkey che raccoglie automaticamente i dati del tuo account OGame (ufficiali, LifeForm, pianeti, item globali) e li rende esportabili verso OValue con un solo click.

🇬🇧 [English version](OValue-Exporter-EN)

---

## Installazione

1. Installa l'estensione **[Tampermonkey](https://www.tampermonkey.net/)** nel tuo browser (Chrome, Edge, Firefox, Safari)
2. Apri la pagina dello script su **[Greasy Fork](https://greasyfork.org/it/users/1546037-nicolagalassi)**
3. Clicca **Installa script** e conferma

---

## Interfaccia

Una volta installato, lo script aggiunge la voce **OValue** nel menu laterale sinistro di OGame. Cliccandoci si apre il pannello di controllo, posizionato a sinistra del menu, nello spazio di sfondo.

Il pannello è diviso in tre sezioni, ognuna con un badge che indica lo stato della lettura:

- ✅ **LETTO** — i dati sono stati raccolti correttamente
- ❌ **MANCANTE** — bisogna visitare la pagina corrispondente

---

## Come raccogliere i dati

Visita le tre pagine nell'ordine che preferisci — ogni pagina viene letta automaticamente al caricamento:

### 👤 Panoramica
Legge la **classe giocatore** e lo **stato degli ufficiali** (attivi e durata rimanente).

→ Vai su `?page=ingame&component=overview` (link cliccabile direttamente dal pannello)

### 🧬 LifeForm
Legge il **bonus metallo LifeForm** e il **bonus classe** (per il Collezionista Rock'tal).

→ Vai su `?page=ingame&component=lfbonuses`

### 🌍 Impero
Legge per ogni pianeta: livelli miniere, crawler, item di produzione attivi.
Legge inoltre gli **item globali** (slot flotta, slot spedizione, computer spedizioni, ecc.) con la rispettiva durata rimanente.

→ Vai su `?page=empire` e attendi il caricamento completo della pagina

---

## Esportare i dati

Quando tutte e tre le sezioni mostrano ✅ **LETTO**:

1. Clicca **⬇ Esporta Dati OValue** nel pannello
2. Il JSON viene copiato automaticamente negli appunti

---

## Importare su OValue

1. Vai su OValue → **Production Core**
2. Clicca **Importa da OGame**
3. Incolla il JSON copiato
4. Pianeti, impostazioni e item vengono caricati nel profilo attivo

---

## Note

- I dati vengono salvati localmente nel browser, separati per hostname (universo)
- Se giochi su più universi, lo script mantiene i dati separati automaticamente
- **Svuota Cache Universo** azzera i dati raccolti per l'universo corrente e permette di ricominciare
- La velocità economia viene letta automaticamente dalle API di OGame al primo avvio
