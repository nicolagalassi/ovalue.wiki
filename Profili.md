# Profili e Impostazioni

Un **profilo** contiene tutto quello che OValue sa di un account: impostazioni, pianeti, lista di Pack Exchange, carrello e piano del Production Planner. Di solito ne hai uno per ogni universo in cui giochi.

🇬🇧 [English version](Profiles)

![Impostazioni](https://raw.githubusercontent.com/wiki/nicolagalassi/ovalue/images/settings.png)

---

## Profili creati dall'exporter

Con l'[OValue Exporter](OValue-Exporter) non devi creare niente: alla prima sincronizzazione di un universo nasce un profilo con il suo nome, collegato a quel server e con la **sincronizzazione automatica** accesa (etichetta **AUTO**). Se giochi su più universi, ogni universo aggiorna il proprio profilo.

Per **cambiare profilo** usa il menu con il nome del profilo in alto a destra. Il pallino verde e l'ora indicano l'ultima sincronizzazione.

---

## Impostazioni → Profili

Per ogni profilo:

- ✏️ **Rinomina**;
- ⧉ **Duplica per stime manuali**: crea una copia *senza* sincronizzazione (vedi sotto);
- 🗑 **Elimina** (compare solo se hai almeno due profili).

**Nuovo Profilo** crea un profilo vuoto.

> Se elimini un profilo collegato a un server, i dati che arrivano da quel server vengono **ignorati**, così il profilo non si ricrea da solo. In **Diagnostica Sincronizzazione → Server bloccati** puoi ricollegarlo a un profilo oppure cancellarne i dati dall'exporter.

### Profili di prova

Con la sincronizzazione accesa, ogni aggiornamento dall'exporter sovrascrive i dati di produzione. Per provare scenari (miniere più alte, un'altra classe, nuove colonie…) usa **Duplica per stime manuali**: la copia non si aggiorna più e puoi modificarla liberamente, mentre il profilo originale resta allineato al gioco.

---

## Impostazioni → Sincronizzazione

Riguarda il profilo attivo:

- **Sincronizzazione automatica**: acceso, il profilo si aggiorna a ogni importazione dall'exporter; spento, i dati restano come li hai lasciati.
- **Server OGame associato**: il server da cui il profilo riceve i dati.
- **Ultima sincronizzazione**.
- **Nickname in-game**: letto dall'exporter, puoi correggerlo.

Sotto trovi **Importa da OGame** (import manuale del testo copiato dal pannello dell'exporter) e **Diagnostica Sincronizzazione** (vedi [OValue Exporter → Se qualcosa non torna](OValue-Exporter#se-qualcosa-non-torna)).

---

## Senza exporter

Puoi usare OValue anche inserendo i dati a mano:

1. **Impostazioni → Nuovo Profilo**.
2. In **Production Core** premi **Modifica** nelle impostazioni account e inserisci velocità, classe, Plasma, bonus LF, ufficiali e classe alleanza.
3. Aggiungi i pianeti con **Nuovo Pianeta**, oppure creane uno e usa **Clona** e **Modifica tutti**.

---

## Backup e trasferimento

I profili stanno solo nel `localStorage` del browser. Cancellare i dati del sito o usare la navigazione privata li elimina.

- **Esporta Backup (Tutti i dati)** scarica un file JSON con tutti i profili.
- **Importa Backup (Tutti i dati)** lo ricarica, anche su un altro browser o dispositivo.

---

## Lingua, supporto e segnalazioni

- **Lingua**: italiano, inglese, tedesco e francese (questi ultimi due in beta). Si cambia anche dal selettore **IT** in alto.
- **Supportaci**: se vuoi offrirci un caffè.
- **Segnalazioni e Supporto**: bug, suggerimenti o domande. L'email è facoltativa e serve solo per risponderti. In alternativa apri una [issue su GitHub](https://github.com/nicolagalassi/ovalue/issues).
