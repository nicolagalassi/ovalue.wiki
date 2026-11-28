# Come usare OValue

🇬🇧 [English version](How-to-use-OValue)

- [Production Core](#production-core): la tua produzione di metallo
- [Pack Exchange](#pack-exchange): quanti pacchi servono per costruire
- [Planner apertura](#planner-apertura): quali amplificatori comprare prima di aprire i pacchi
- [Shopping List](#shopping-list): il carrello degli item a Materia Oscura
- [Production Planner](#production-planner): l'ordine di upgrade più economico

Tutti gli strumenti lavorano sul **profilo attivo** (in alto a destra). Se usi l'[OValue Exporter](OValue-Exporter) i dati arrivano da soli; altrimenti vedi [Profili → Senza exporter](Profili#senza-exporter).

---

## Production Core

Mostra quanto metallo produci all'ora e al giorno, pianeta per pianeta, e da quale bonus arriva ogni parte.

![Production Core](https://raw.githubusercontent.com/wiki/nicolagalassi/ovalue/images/production-core.png)

### Impostazioni account

Il riquadro in alto riassume i valori che valgono per tutto l'impero: velocità economia, classe giocatore, livello Plasma, bonus Forme di Vita, Geologo, Staff di Comando e classe alleanza. L'etichetta **dal gioco** indica che arrivano dall'exporter.

Con **Modifica** puoi cambiarli per una prova (per esempio: "e se fossi Collezionista?"). Il riquadro segna **modificato** e compare **Ripristina dal gioco** per tornare ai valori reali. Il bonus Forme di Vita e il bonus Collezionista delle ricerche LF vengono calcolati da soli dalle ricerche attive sui pianeti.

### I pianeti

Ogni card mostra:

- **Produzione oraria** e **al giorno** del pianeta.
- La **barra colorata** e l'elenco sotto: quanto vale ogni fonte (miniera base, Plasma, Geologo, Staff, Fusione Magmatica o ad Alta Energia, ricerche LF, crawler, item, produzione naturale).
- I livelli delle miniere, la forma di vita, i crawler (con **CAP** se hai più crawler di quanti ne contano), item e amplificatore di risorse.

![Modifica di un pianeta](https://raw.githubusercontent.com/wiki/nicolagalassi/ovalue/images/planet-edit.png)

Apri **Modifica pianeta** per cambiare livelli, forma di vita, edificio LF, item, amplificatore di risorse, crawler e sovraccarico (150%), oppure per attivare o disattivare le singole ricerche LF. In alto nella card cambi la posizione (P8 ×1,35, P7/P9 ×1,23…) e trovi **Clona** ed **Elimina**.

Sopra le card:

- **Nuovo Pianeta** aggiunge un pianeta vuoto.
- **Modifica tutti** applica un valore a tutti i pianeti insieme (livello miniera, item, crawler, forma di vita, ricerche LF…), dopo una conferma.
- Il cestino rimuove **tutti** i pianeti, dopo una conferma.

La barra in fondo mostra la **Produzione oraria** totale e il **Pacchetto (24h)**: il metallo di un Pacchetto Metallo, cioè 24 ore della tua produzione. Pack Exchange e i planner usano questo valore.

> ⚠️ Con la sincronizzazione automatica attiva, il prossimo aggiornamento dall'exporter sovrascrive le modifiche fatte a mano ai pianeti. Per fare stime senza perderle, usa **Impostazioni → Duplica per stime manuali** (vedi [Profili](Profili#profili-di-prova)).

---

## Pack Exchange

Costruisci una lista di cose da fare (edifici, ricerche, navi, LF…) e Pack Exchange ti dice quanti **Pacchetti Metallo** servono, come convertire il metallo dal mercante e quanto costa in Materia Oscura ed euro.

![Pack Exchange](https://raw.githubusercontent.com/wiki/nicolagalassi/ovalue/images/pack-exchange.png)

1. **Valore pacchetto**: arriva da Production Core (*Sincronizzato dal Production Core*). Puoi scriverne uno diverso.
2. **Impostazioni Forme di Vita**: livello del *Centro di Mineralogia* (−0,5% sul costo delle miniere per livello, max 50%) e del *Lab. Ricerche LF* (−0,25% sul costo delle ricerche LF per livello, max 25%).
3. **Costruttore**: scegli categoria ed elemento, poi:
   - **Liv. Obiettivo**: il livello a cui vuoi arrivare;
   - **Liv. Attuale**: si imposta da solo a obiettivo − 1 (un solo livello). Abbassalo per sommare più livelli, per esempio da 24 a 26 per pagare i livelli 25 e 26;
   - **N° Pianeti**: moltiplica il costo (per la flotta diventa *Quantità*).

   Poi **Aggiungi alla Lista**.
4. **Lista costruzioni**: le voci aggiunte con i costi in metallo, cristallo e deuterio. Si tolgono una alla volta o tutte con **Svuota**.
5. **Costi risorse / Disponibilità**: inserisci le risorse che hai già. Vengono sottratte prima di calcolare i pacchi.

A destra trovi il risultato:

- **Pacchetti Metallo Necessari** e MSU totali (con **Copia**).
- **Tasso (Met : Cri : Deu)**: il cambio del mercante, di default 3:2:1.
- **Piano di acquisto**: quanto metallo comprare in totale, quanto tenerne e quanto convertirne in cristallo e deuterio.
- **Costo MO**: sconto dello shop sui pacchetti, evento bonus MO e bonus del metodo di pagamento (PayPal, carta, Amazon: +1.000 MO per euro).
- **Stima Costo Ottimizzato**: la combinazione di tagli di Materia Oscura (da 5 € a 200 €) che copre le MO al prezzo più basso. Con **Smart (+20 €)** accetta fino a 20 € in più per passare a tagli più grandi, che danno più MO.

> Sconti, eventi e disponibilità sono **condivisi** tra Pack Exchange, Production Planner e Shopping List: se li cambi in uno, cambiano anche negli altri.

La lista si può riempire anche dal Production Planner con **Importa nella Pack Exchange**.

---

## Planner apertura

È la seconda scheda di Pack Exchange. Serve quando **hai già** dei Pacchetti Metallo e delle MO da spendere: decide quali amplificatori di metallo o di risorse comprare per ogni pianeta e quanti pacchi extra prendere con le MO che avanzano, per ottenere più metallo possibile all'apertura.

![Planner apertura](https://raw.githubusercontent.com/wiki/nicolagalassi/ovalue/images/pack-opening-planner.png)

1. In **Budget** inserisci i **pacchi già posseduti** e le **MO disponibili**.
2. In **Costo MO** scegli lo sconto sui pacchetti e quello sugli amplificatori. *Miglior sconto possibile* usa, per ogni item, lo sconto più alto tra gli eventi.
3. In **Amplificatori considerati** puoi escludere quelli che non vuoi comprare.

Il risultato **Ottimale per pianeta** indica il metallo totale, i pacchi aperti (tra parentesi quelli extra), il valore di un pacco con gli amplificatori, il guadagno rispetto a non comprare item e quali amplificatori comprare. Sotto trovi il dettaglio per pianeta e il **Confronto strategie** (stesso amplificatore su tutti i pianeti, nessun item…).

> Gli amplificatori devono essere **attivi quando apri i pacchi**. Quelli di metallo sono considerati nella versione da 7 giorni; gli amplificatori di risorse esistono solo da 30 giorni, quindi di solito convengono solo per aperture grandi.

---

## Shopping List

Il catalogo degli item acquistabili con Materia Oscura, con un carrello che tiene conto degli eventi di sconto.

![Shopping List](https://raw.githubusercontent.com/wiki/nicolagalassi/ovalue/images/shopping-list.png)

- **Eventi attivi** (a sinistra): scegli l'evento in corso. Gli item interessati vengono evidenziati e mostrano il prezzo scontato.
- **Cerca item** e **Categorie** per muoverti nel catalogo.
- In ogni card scegli tier e durata, imposta la quantità e premi **Acquista … MO +** per aggiungere al carrello.
- **Tagli di Materia Oscura** (in alto): quante MO dà ogni taglio con il bonus evento e quello del metodo di pagamento.

Il **carrello** a destra mostra il totale MO e una **stima in euro**, calcolata sul taglio scelto in *Tagli di Materia Oscura*; la riga sotto indica quanti tagli comprare. Con l'evento cashback compare anche il **cashback previsto**. **Dettaglio Acquisto** apre il riepilogo dell'ordine, dove puoi correggere le quantità.

---

## Production Planner

Gli dai un obiettivo e calcola **l'ordine di upgrade più economico** (miniere, Plasma, edifici e ricerche LF) per raggiungerlo, contando il costo in pacchi.

![Production Planner: impostazioni](https://raw.githubusercontent.com/wiki/nicolagalassi/ovalue/images/planner-setup.png)

### Obiettivo

- **Produzione**: un target di metallo al giorno. I tasti ×1,5 / ×2 / ×3 / ×5 lo calcolano dalla produzione attuale.
- **Spesa**: una cosa da comprare, per esempio Astrofisica 31 (costo in MSU, oppure **Usa la coda di Pack Exchange**). Il planner alza la produzione solo finché gli upgrade fanno risparmiare pacchi sull'obiettivo, poi si ferma e ti dice se conviene comprarlo subito.
- **Step massimi**: limite di sicurezza sul numero di upgrade.

### Cosa può costruire

In **Categorie upgrade** scegli cosa considerare: Miniera di Metallo, Miniere di Cristallo/Deuterio (solo per alzare il cap dei crawler), Plasma, edifici LF, ricerche LF (con l'elenco delle ricerche da includere). In **Cap livello** fissi un livello massimo per categoria (0 = nessun limite).

### Ipotesi di simulazione

- **Valore pacchetto**: *Dinamico* ricalcola il valore del pacco man mano che la produzione sale (ogni N pacchi); *Fisso* tiene quello iniziale, come se aprissi tutti i pacchi prima di costruire.
- **Classe giocatore**, **crawler** (al massimo consentito oppure solo quelli che hai), **sovraccarico**, **item**, **amplificatore di risorse** e **forma di vita per pianeta**: cambiano solo la simulazione, non il profilo.
- Disponibilità e costo MO sono gli stessi di Pack Exchange.

Premi **Calcola strategia**. Il calcolo gira in background e puoi continuare a usare l'app.

### Il piano

![Production Planner: roadmap](https://raw.githubusercontent.com/wiki/nicolagalassi/ovalue/images/planner-results.png)

- In alto: produzione iniziale e finale, pacchetti, MO, euro e MSU totali, poi **Contributo per categoria** e **Riepilogo per pianeta**.
- **Roadmap upgrade**: gli upgrade in ordine, con costo, pacchetti, aumento di produzione, ROI e totali progressivi. Filtra per tipo con le etichette in alto.
- Spunta gli upgrade fatti. Dopo una sincronizzazione, quelli che risultano già costruiti in Production Core si segnano da soli; **prossimo** indica da dove ripartire. L'avanzamento compare anche nella Home.
- **Importa nella Pack Exchange** porta gli upgrade nella lista dei costi.
- **Ricalcola il resto** tiene gli upgrade fatti e ripianifica solo il resto con i dati attuali. **Nuovo piano** riparte da zero e cancella l'avanzamento.
