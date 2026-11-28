# OValue Exporter

Lo script che porta i dati del tuo account OGame su OValue, così non devi inserire pianeti, livelli e bonus a mano.

🇬🇧 [English version](OValue-Exporter-EN)

> ✅ **Tool approvato dal team OGame Origin.** Thread ufficiale: [OValue Exporter sul forum](https://forum.origin.ogame.gameforge.com/forum/thread/334-ovalue-exporter/).

---

## Installazione

1. Installa l'estensione **[Tampermonkey](https://www.tampermonkey.net/)** (Chrome, Edge, Firefox, Safari).
2. Installa lo script da **[Greasy Fork](https://greasyfork.org/scripts/574448)**, oppure dal pulsante **Installa script** in alto su OValue.
3. Conferma l'installazione in Tampermonkey.

Quando esce una versione nuova, su OValue compare **Aggiorna script**: un clic e Tampermonkey propone l'aggiornamento.

---

## Il primo collegamento

1. Entra in OGame e apri la **Panoramica**.
2. Torna su [ovalue.net](https://ovalue.net) nello **stesso browser**, o ricarica la pagina se era già aperta.
3. OValue crea un profilo con il nome del tuo universo, lo rende attivo e lo compila: impostazioni account, pianeti, miniere, crawler, item, forme di vita e ricerche LF.

D'ora in poi, ogni volta che apri la Panoramica il profilo si aggiorna. Se OValue è già aperto in un'altra scheda, i dati arrivano da soli e compare l'avviso **🔄 Dati aggiornati dall'exporter**.

Se giochi su più universi, ognuno ha il suo profilo: vedi [Profili](Profili).

---

## Cosa legge, e quando

Lo script **non fa niente nel gioco al posto tuo**: niente clic, niente navigazione, niente timer o notifiche. Si attiva solo quando apri tu una pagina.

| Pagina che apri | Cosa legge |
|---|---|
| **Panoramica** | Al caricamento chiede al gioco i dati del tuo account (accountInfo) con **una sola** richiesta: classe, ufficiali, pianeti, miniere, crawler, item, forme di vita, ricerche e bonus LF. Se accountInfo non risponde ripiega sui dati della pagina Impero |
| **Alleanza** | La classe dell'alleanza, da quello che vedi a schermo |
| **Impostazioni risorse** di un pianeta | Il sovraccarico dei crawler, solo se non si ricava dalla produzione reale (il pannello ti dice per quali pianeti) |
| **Impero**, **Bonus LifeForm**, **Ricerche LF** | Servono solo come alternativa, se il pannello segnala dati mancanti |

La richiesta dei dati dell'account parte **al massimo una volta ogni 3 minuti**, da qualunque pagina venga (Panoramica o Impero); solo il pulsante **↻ Aggiorna Dati** la ripete subito. La prima volta lo script legge anche nome e velocità dell'universo dall'API pubblica di OGame.

---

## Il pannello in gioco

Nel menu a sinistra di OGame trovi la voce **OValue**: apre un pannello con:

- le sezioni raccolte, con **✓ LETTO** o **✗ MANCANTE** e il link alla pagina da aprire se manca qualcosa;
- **Metallo / 24h**: la tua produzione giornaliera, con un tasto per simularla con l'altra classe (Collezionista ⟷ Generale/Esploratore);
- **↻ Aggiorna Dati**: rilegge subito i dati dell'account, senza aspettare i 3 minuti;
- **↗ Apri OValue**: apre ovalue.net in una nuova scheda;
- **⬇ Esporta Dati OValue**: copia i dati negli appunti, per l'import manuale (vedi sotto);
- **🗑 Svuota Cache Universo**: cancella i dati raccolti per questo universo e ricomincia da zero.

---

## Import manuale

Se usi OValue su un altro browser o dispositivo rispetto a OGame:

1. Nel pannello in gioco premi **⬇ Esporta Dati OValue**.
2. Su OValue vai in **Impostazioni → Importa da OGame**, incolla e premi **Importa ora**.

I dati vanno nel profilo attivo.

---

## Se qualcosa non torna

Apri **Impostazioni → Diagnostica Sincronizzazione** su OValue:

- **Stato Exporter** dice se lo script è stato rilevato, la sua versione e quanti universi ha in memoria.
- **Ultimi eventi di sincronizzazione** mostra cosa è arrivato e quando (o perché è stato scartato).
- **Copia Report Diagnostica** prepara un testo da allegare a una segnalazione.

Problemi frequenti:

- **Script non rilevato**: controlla che Tampermonkey sia attivo e che lo script sia abilitato.
- **Script attivo ma nessun dato**: non hai ancora aperto la Panoramica in OGame dopo l'installazione.
- **Il profilo non si aggiorna**: in Impostazioni la **Sincronizzazione automatica** di quel profilo è spenta.
