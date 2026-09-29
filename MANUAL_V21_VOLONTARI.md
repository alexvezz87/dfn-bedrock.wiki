# 📙 Manuale Utente v2.1: Gestione Volontari FAI, Anagrafiche & Area Riservata

> **Stato del documento**: Versione provvisoria allineata agli sviluppi attuali della release 2.1 (*Anagrafica, Candidature, Validazione SiVol FAI, Area Personale e Notifiche Base*). I nuovi moduli (*Squadre di Lavoro/Team e Convocazione Riunioni*) verranno integrati nei prossimi rilasci.  
> **A chi è rivolto**: Segreteria di Delegazione, Delegato al Coordinamento Volontari, Capo Delegazione e Volontari.  
> **Obiettivo**: Spiegare in modo semplice e pratico come accogliere nuovi candidati, validare l'iscrizione con i dati FAI e SiVol, gestire l'anagrafica e far utilizzare l'area riservata ai volontari.

---

## 📑 Indice dei Contenuti
1. [Il Ciclo di Vita del Volontario (Panoramica)](#1-il-ciclo-di-vita-del-volontario)
2. [Candidatura Online dal Sito](#2-candidatura-online-dal-sito)
3. [Il Pannello Gestione Volontari nel Backend](#3-il-pannello-gestione-volontari-nel-backend)
4. [Come Verificare e Approvare un Volontario](#4-come-verificare-e-approvare-un-volontario)
5. [Modifica, Disattivazione e Inserimento Manuale](#5-modifica-disattivazione-e-inserimento-manuale)
6. [L'Area Riservata del Volontario (My Account)](#6-larea-riservata-del-volontario-my-account)
7. [Personalizzazione Email e Impostazioni Modulo](#7-personalizzazione-email-e-impostazioni-modulo)

---

## 1. Il Ciclo di Vita del Volontario

Il sistema gestisce l'intero percorso del volontario all'interno della Delegazione in 4 fasi principali:

```
┌────────────────────┐     ┌────────────────────┐     ┌────────────────────┐     ┌────────────────────┐
│ 1. Candidatura     │ ──> │ 2. Verifica Staff  │ ──> │ 3. Approvazione    │ ──> │ 4. Area Riservata  │
│ Compilazione form  │     │ Controllo Tessera  │     │ Assegnazione ruoli │     │ Accesso al portale │
│ online sul sito    │     │ & Portale SiVol    │     │ & invio credenziali│     │ turni e preferenze │
└────────────────────┘     └────────────────────┘     └────────────────────┘     └────────────────────┘
```

---

## 2. Candidatura Online dal Sito

Chi desidera diventare volontario della Delegazione compila il modulo di registrazione online presente sul sito web:

1. **Inserimento Dati**: Il candidato inserisce Nome, Cognome, Email, Telefono ed eventuale Numero Tessera FAI.
2. **Email Istantanea di Presa in Carico**: Appena inviato il modulo, il candidato riceve un'email automatica che lo rassicura sulla ricezione della richiesta da parte della Delegazione.
3. **Notifica alla Segreteria**: Contemporaneamente, la Segreteria e il Coordinatore Volontari ricevono una notifica email con i riferimenti del nuovo aspirante volontario.

---

## 3. Il Pannello Gestione Volontari nel Backend

Accedendo al menu **Volontari FAI > Elenco Volontari** nel pannello di controllo WordPress, si apre la bacheca di coordinamento.

### Indicatori in Primo Piano:
- **Totale Iscritti**: Numero complessivo di volontari presenti nel database.
- **Volontari Attivi**: Volontari approvati, operativi e abilitati all'accesso.
- **In Attesa di Approvazione**: Nuove candidature da esaminare (evidenziate in giallo).
- **Inattivi**: Volontari temporaneamente sospesi o che hanno interrotto l'attività.

### Strumenti di Filtro e Ricerca:
- **Barra di Ricerca**: Permette di trovare al volo un volontario digitando anche solo parte del nome, cognome, email o numero di tessera.
- **Filtri di Stato**: Schede cliccabili per visualizzare solo chi è *In Attesa*, *Attivo* o *Inattivo*.

---

## 4. Come Verificare e Approvare un Volontario

Quando un candidato si registra online, compare nell'elenco con il badge giallo **In Attesa**:

```
┌────────────────────────────────────────────────────────────────────────┐
│               SCHEDA DI APPROVAZIONE & ATTIVAZIONE                     │
├────────────────────────────────────────────────────────────────────────┤
│ 💳 Tessera FAI: [ Numero ]  -  Scadenza: [ Data ]                      │
│ ☑️ Registrato su SiVol FAI (Conferma iscrizione nazionale)              │
├────────────────────────────────────────────────────────────────────────┤
│ 🎓 Competenze & Abilitazioni:                                          │
│    ☐ Volontario Guida (visite e percorsi narrati)                      │
│    ☐ Corso Sicurezza Attivo (obbligatorio per eventi e Ciceroni)       │
├────────────────────────────────────────────────────────────────────────┤
│ 🛡️ Incarichi di Delegazione:                                           │
│    ☐ Segreteria  ☐ Accoglienza  ☐ Validatore QR  ☐ Coord. Volontari    │
├────────────────────────────────────────────────────────────────────────┤
│ 📝 Note Interne Delegazione: [ Annotazioni visibili solo allo Staff ]  │
└────────────────────────────────────────────────────────────────────────┘
```

### Passaggi per l'Approvazione:
1. Clicca sul pulsante verde **Approva** accanto al nominativo.
2. Nella finestra che compare:
   - Inserisci o verifica il **Numero di Tessera FAI** e la relativa data di scadenza.
   - Spunta la casella **"Registrato su SiVol FAI"** per attestare che la posizione è regolare sul gestionale nazionale del FAI.
   - Seleziona le eventuali **Competenze** già maturate (es. *Volontario Guida* o *Corso Sicurezza*).
   - Assegna gli **Incarichi di Delegazione** previsti (es. *Banchetto & Accoglienza*, *Validatore QR*, ecc.).
   - Inserisci eventuali note a uso esclusivo della Segreteria (non visibili al volontario).
3. Clicca su **Conferma Approvazione & Attiva Volontario**.
4. **Cosa succede in automatico**:
   - Lo stato passa a **Attivo** (badge verde).
   - Il sistema invia al volontario l'**email di benvenuto ufficiale** contenente il link per impostare la password e accedere alla propria Area Riservata.

---

## 5. Modifica, Disattivazione e Inserimento Manuale

- **Modificare un Volontario**: Cliccando su **Modifica** è sempre possibile aggiornare il numero di tessera, la scadenza, aggiungere nuove abilitazioni o ruoli di delegazione.
- **Disattivare un Volontario**: Cliccando su **Disattiva**, il volontario non potrà più effettuare il login nell'area riservata né ricevere comunicazioni operative, ma la sua scheda storica rimarrà conservata nell'archivio. È possibile riattivarlo in qualsiasi momento con un solo click.
- **Inserimento Manuale**: Se un volontario viene tesserato direttamente di persona, la Segreteria può crearlo manualmente dal menu **Volontari FAI > Aggiungi Volontario**, compilando i campi richiesti.

---

## 6. L'Area Riservata del Volontario (My Account)

I volontari accedono alla propria area personale su `/mio-account/volontari-fai/` (oppure tramite la pagina `/mio-account/`).

L'interfaccia è organizzata in sezioni intuitive:

1. **Informazioni Personali**:
   - Visualizzazione dei propri dati (Nome, Cognome, Email, Telefono) e stato della tessera FAI.
2. **Sicurezza & Cambio Password**:
   - Modulo protetto per aggiornare la propria password in autonomia.
   - Funzionalità di recupero password con link sicuro inviato via email in caso di smarrimento.
3. **Preferenze di Notifica**:
   - Il volontario può indicare le proprie preferenze di ricezione per le comunicazioni operative e i promemoria automatici inviati dalla Delegazione.

---

## 7. Personalizzazione Email e Impostazioni Modulo

Accedendo al menu **Volontari FAI > Impostazioni**, la Delegazione può personalizzare i testi e i modelli di comunicazione:

1. **Email Notifica Nuovo Candidato (allo Staff)**: Inviata agli amministratori quando arriva una nuova iscrizione online.
2. **Email Presa in Carico (al Candidato)**: Inviata al cittadino non appena invia il modulo di candidatura.
3. **Email di Approvazione & Attivazione**: Messaggio di benvenuto con le istruzioni di accesso inviato all'attivazione della scheda.

> ℹ️ **Nota sui prossimi aggiornamenti (v2.1)**:  
> Nelle prossime fasi di sviluppo verranno aggiunti i capitoli relativi a:
> - Gestione delle **Squadre di Lavoro (Team)**: Ambiente, Eventi, Scuola, Comunicazione, Guide.
> - Convocazione delle **Riunioni di Team** da parte dei Delegati Supervisori.
> - Invio automatico dei **Promemoria Schedulati** per le riunioni.
