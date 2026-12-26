# Nova Frame — Mission Control

**Piattaforma web per la gestione e la presentazione delle sessioni di gioco di ruolo da tavolo.**

Nova Frame Mission Control riunisce in un'unica interfaccia la visualizzazione di battlemap animate, l'organizzazione degli obiettivi di gioco e gli strumenti di annotazione sulla mappa. È pensato per supportare il Game Master durante sessioni in presenza o online, mantenendo la gestione delle scene semplice e immediata.

## Funzionalità

- **Battlemap animate:** riproduzione di video YouTube con i normali controlli del lettore.
- **Registro missioni:** titolo, descrizione, stato, monitoraggio dell'avanzamento e riordino delle schede tramite trascinamento su desktop o touchscreen (anche con le frecce della tastiera).
- **Annotazioni tattiche:** disegno libero, cinque segnalini grafici, spostamento, cancellazione e cronologia Annulla/Ripeti sovrapposti alla mappa.
- **Personalizzazione dell'interfaccia:** due varianti coordinate della stessa interfaccia minimale: Modern/Sci-Fi con accenti blu e Fantasy con accenti oro e titoli classici.
- **Gestione dell'interfaccia:** battlemap protagonista, pannello strumenti richiudibile, schermo intero dedicato al video, preferiti, registro missioni ridimensionabile e riordinabile.
- **Layout responsivo:** adattamento alle diverse dimensioni dello schermo.

## Architettura

Applicazione web statica sviluppata con HTML, CSS e JavaScript, senza necessità di un backend per l'utilizzo di base.

I dati relativi a missioni, preferiti, annotazioni e impostazioni vengono conservati localmente nel browser. **Non è prevista la sincronizzazione automatica tra dispositivi**; la cancellazione dei dati del sito può rimuovere i salvataggi.

## Distribuzione

Il progetto è predisposto per la pubblicazione su **GitHub Pages**.

Per attivare il sito: `Settings → Pages → Build and deployment → Deploy from a branch`, selezionare `main` e `/(root)`.

## Stato del progetto

**Versione 1.6 — restyling minimalista e Cinematic VTT, in verifica funzionale.** La riproduzione dei video YouTube incorporati deve essere verificata sull'hosting HTTPS definitivo, anche per escludere eventuali restrizioni del player (ad esempio l'errore 153).
