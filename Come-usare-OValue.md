# Come usare OValue

- [Production Core](#production-core)
- [Pack Exchange](#pack-exchange)
- [Shopping List](#shopping-list)
- [Scadenziario](#scadenziario)

🇬🇧 [English version](How-to-use-OValue)

---

## Production Core

Calcola la produzione oraria e giornaliera di metallo dell'intero impero, tenendo conto di ogni variabile di gioco.

### Impostazioni Account

Prima di inserire i pianeti, configura il pannello **Impostazioni Account**:

| Campo | Descrizione |
|-------|-------------|
| Velocità Economia | La velocità eco dell'universo (es. 8x, 4x…) |
| Classe Giocatore | Collezionista (+25% produzione miniere, crawler potenziati) o Altro |
| Potenziamento Rock'tal (%) | Bonus classe Rock'tal che amplifica i bonus del Collezionista |
| Livello Plasma | Ogni livello aggiunge +1% alla produzione di metallo |
| Bonus Forme di Vita (%) | Bonus totale LF al metallo (leggilo dalla pagina Bonus LF in OGame) |
| Geologo | Attivo → +10% produzione miniere |
| Stato Maggiore | Attivo → +2% produzione totale |
| Classe Alleanza | Mercante → +5% produzione |

### Formula di produzione

Per ogni pianeta OValue calcola:

```
Produzione_Base_Miniera = 30 × VelocitàEco × Molt.Posizione × Livello × 1.1^Livello
```

**Moltiplicatore posizione:**

| Posizione | Moltiplicatore |
|-----------|----------------|
| 8 | ×1.35 |
| 7, 9 | ×1.23 |
| 6, 10 | ×1.17 |
| Tutte le altre | ×1.00 |

Il **bonus percentuale totale** applicato alla produzione base è la somma di:

| Fonte | Bonus |
|-------|-------|
| Plasma | +1% per livello |
| Collezionista | +25% × (1 + potenziamento Rock'tal / 100) |
| Geologo | +10% |
| Stato Maggiore | +2% |
| Alleanza Mercante | +5% |
| Item Bronzo | +10% |
| Item Argento | +20% |
| Item Oro | +30% |
| Item Platino | +40% |
| Amplificatore personalizzato | Valore inserito manualmente |
| Magma Forge — Rock'tal | +2% per livello |
| High Energy Smelting — Umani | +1.5% per livello |
| Bonus LifeForm globale | Valore nelle impostazioni account |
| Crawler | Vedi sezione sotto |

### Crawler

Ogni crawler assegnato aggiunge **+2% di produzione** alla miniera di metallo del pianeta.

**Con classe Collezionista:**
- Il bonus per crawler diventa `+2% × (1 + 50% × collFactor)` dove `collFactor = 1 + potenziamento Rock'tal / 100`
- Con **Overload (150%)** attivo, il bonus crawler viene ulteriormente moltiplicato ×1.5

**Cap crawler per pianeta:**
```
Cap = (Livello Metallo + Livello Cristallo + Livello Deuterio) × 8
```
Con Geologo e Collezionista attivi il cap viene ampliato dal fattore Collezionista/Rock'tal.

> I crawler vengono automaticamente limitati al cap — non è necessario correggere il numero manualmente.

### Configurazione Pianeti

Per ogni pianeta puoi impostare:

- **Nome** e **Posizione** nel sistema solare (1–15, rilevante per il moltiplicatore)
- Livelli di **Miniera Metallo**, **Cristallo** e **Deuterio**
- **Forma di Vita**: Umani (High Energy Smelting) o Rock'tal (Magma Forge), con il rispettivo livello dell'edificio
- **Crawler assegnati** e attivazione **Overload**
- **Item attivo**: seleziona il booster metallo oppure inserisci il valore percentuale personalizzato (Amplificatore Risorse)

Usa **Clona** per duplicare rapidamente un pianeta con impostazioni simili.
Usa **Modifica Massiva** per applicare un campo (es. item, livello miniera) a tutti i pianeti in un colpo solo.

### Importazione da OGame

Il modo più rapido usa lo script [OValue Exporter](OValue-Exporter):

1. Naviga su **Panoramica** → lo script legge classe e ufficiali
2. Naviga su **Bonus LifeForm** → legge i bonus LF
3. Naviga su **Impero** → legge pianeti, livelli e item attivi
4. Clicca **⬇ Esporta Dati** nel pannello OValue: il JSON viene copiato negli appunti
5. Torna su OValue → *Production Core* → **Importa da OGame** → incolla

> Lo script importa automaticamente: velocità eco, classe giocatore, livello plasma, bonus LF, item per pianeta e item globali per lo Scadenziario.

### Totali

In cima alla pagina trovi:
- **Produzione oraria** — somma di tutti i pianeti
- **Produzione giornaliera** (×24) — usata automaticamente da Pack Exchange come valore del pacchetto

---

## Pack Exchange

Pianifica quanti pacchetti MSU (Metal Standard Unit) ti servono per raggiungere i tuoi obiettivi di costruzione, ricerca o LifeForm, e stima il costo in Materia Oscura ed Euro.

### Concetto base: MSU

Tutte le risorse vengono convertite in una valuta comune (**MSU = equivalente metallo**) usando i tassi di cambio:

```
MSU_totale = Metallo + (Cristallo × TassoM/TassoC) + (Deuterio × TassoM/TassoD)
```

Il tasso di default è **3 : 2 : 1** (standard OGame). Puoi modificarlo liberamente.

**Pacchetti necessari:**
```
Pacchetti = ⌈ (MSU_richiesto - MSU_in_stock) / Valore_Pacchetto ⌉
```

Il **valore pacchetto** corrisponde alla produzione giornaliera di metallo del tuo impero, sincronizzata automaticamente da Production Core. Puoi sovrascriverla manualmente.

### Costruttore

Usa il **Costruttore** per aggiungere elementi alla lista di costruzione:

| Categoria | Esempi |
|-----------|--------|
| Edifici Risorse | Miniera Metallo, Cristallo, Deuterio |
| Edifici | Fabbrica Robot, Cantiere Navale… |
| Ricerca | Tecnologia Plasma, Iperguida… |
| Flotta | Cargonauti Pesanti, Deathstar… |
| LifeForm Edifici | Magma Forge, High Energy Smelting… |
| LifeForm Ricerche | Potenziamenti e catalizzatori LF |

Per ogni elemento scegli il **livello di destinazione** e opzionalmente il **livello di partenza** — se vuoi costruire dal livello 10 al 30, OValue somma automaticamente il costo di tutti i livelli intermedi.

Per elementi multipli (es. 50 cargonauti) usa il campo **Quantità**.

**Riduzioni costo applicabili:**
- **Centro Ricerca Mineraria (Rock'tal)**: ogni livello riduce i costi delle miniere dello **0.5%** (max 50%)
- **Laboratorio Ricerche LF**: ogni livello riduce i costi delle ricerche LF dello **0.25%** (max 25%)

### Stock in Magazzino

Inserisci le risorse che hai già disponibili: vengono sottratte dall'MSU richiesto, riducendo il numero di pacchetti da acquistare.

### Piano di Scambio

Il tool mostra il **piano di trading ottimale**: quanta parte del metallo acquistato con i pacchetti va tenuta come metallo e quanta va scambiata in cristallo o deuterio per coprire esattamente il fabbisogno, senza sprechi.

### Stima costo in DM ed Euro

Ogni pacchetto MSU costa **60.000 Materia Oscura** al prezzo base di shop.

Fattori che influenzano il costo:

| Fattore | Effetto |
|---------|---------|
| Sconto shop | –10%, –20%, –30% sul prezzo base |
| Evento bonus MO | Aumenta la MO ricevuta all'acquisto (es. +50%) |
| Metodo di pagamento | PayPal/carta: bonus aggiuntivo dove disponibile |

Il tool calcola la **combinazione ottimale di pacchetti MO** da acquistare (da 5€ a 200€) per coprire la MO necessaria con la minima spesa in Euro.

---

## Shopping List

Catalogo di tutti gli item acquistabili con Materia Oscura in OGame.

- Aggiungi item al **carrello** e visualizza il totale in MO
- Attiva l'**evento sconto corrente** per vedere i prezzi scontati in tempo reale
- Pianifica gli acquisti in anticipo rispetto a un evento

> Gli slot flotta e spedizione mostrano il bonus associato:
> Oro +6/+3 slot · Argento +4/+2 slot · Bronzo +2/+1 slot

---

## Scadenziario

Mostra in un colpo d'occhio quando scadono ufficiali e item attivi, leggendo i dati dall'ultimo import dell'[OValue Exporter](OValue-Exporter).

**Legenda colori:**

| Colore | Stato |
|--------|-------|
| 🔴 Rosso pulsante | Scade entro 24 ore |
| 🟠 Arancio | Scade entro 10 giorni |
| 🟢 Verde | Attivo, più di 10 giorni |
| 🔵 Ciano | Permanente |
| ⬜ Grigio | Scaduto |

La **barra di avanzamento** (visibile su desktop) mostra la percentuale di durata ancora disponibile rispetto alla durata totale originale dell'item.

Per aggiornare lo Scadenziario, riesegui l'export da OGame e reimporta il profilo.
