# TRIPKIT Decide 6.0 — Make plans happen

TRIPKIT è una Progressive Web App (PWA) mobile-first. Il prodotto ruota intorno a un problema quotidiano: i gruppi fanno fatica a trasformare un'idea in una decisione concreta.

## La nuova funzione principale: TRIPKIT Decide

Crea un piano per viaggi, cene, weekend, sport, studio, eventi e attività. Gli invitati non devono installare l'app.

1. L'organizzatore inserisce titolo, città, data, budget, dettagli e almeno due opzioni.
2. Condivide un link d'invito.
3. Ogni partecipante indica se può esserci, il budget massimo, la città di partenza e l'opzione preferita.
4. TRIPKIT genera un link risposta che la persona rimanda all'organizzatore tramite WhatsApp, SMS o email.
5. Quando l'organizzatore apre il link risposta, la risposta viene importata nel piano e aggiorna la classifica.

### Come viene calcolato il consenso

- "Ci sono" vale 3 punti sull'opzione scelta.
- "Forse" vale 1 punto sull'opzione scelta.
- "Non posso" non aggiunge punti.
- Se il prezzo dell'opzione supera il budget massimo dichiarato, quel voto non contribuisce al punteggio di quell'opzione.
- Le risposte con lo stesso nickname aggiornano la risposta precedente, invece di duplicarla.

**Importante:** questo è un flusso di link bidirezionali, non una votazione cloud live. L'organizzatore importa le risposte aprendo i link ricevuti. Non ci sono ancora account, database sincronizzato, chat o matching pubblico.

## Altre funzioni

- **Fly Radar:** ricerca sperimentale di voli Ryanair flessibile da più aeroporti, con intervalli di date, andata/ritorno, ricerca diretta e tentativi di ricerca di coincidenze. Se la chiamata dal browser è bloccata, la beta rimanda al Fare Finder ufficiale.
- **True Cost:** calcolo del costo porta-a-porta: volo, transfer per aeroporto, bagagli, posto, trasporto locale ed extra.
- **Travel Crew:** idee di attività in stile swipe e card di viaggio condivisibili.
- **Daily XP:** mini-quiz quotidiano di frasi di viaggio in cinque lingue, con XP e streak locali.
- **Your Space:** preferiti, esportazione e importazione backup JSON.
- **PWA:** manifest, service worker e installazione dalla schermata Home.

## Avvertenze sui voli

La documentazione pubblica del server MCP Ryanair descrive un servizio read-only per rotte, tariffe, voli diretti, coincidenze e link alla prenotazione. La chiamata dal browser può però essere bloccata da CORS o da cambiamenti del servizio; la beta non è ancora stata verificata end-to-end su iPhone. In caso di errore, TRIPKIT rimanda alla ricerca ufficiale Ryanair e non inventa risultati.

Ryanair stabilisce nei propri termini che i siti di comparazione possono richiedere una licenza scritta per accedere ai dati di prezzo, orario e volo; l'estrazione automatizzata commerciale senza autorizzazione è vietata. Prima di ogni uso commerciale del servizio o redistribuzione dei dati va verificato il permesso/licenza applicabile. TRIPKIT non vende biglietti, non prenota e non è affiliata a Ryanair.

Fonti:
- Ryanair public MCP documentation: https://services-api.ryanair.com/mcp-server/docs
- Ryanair Terms of Use: https://www.ryanair.com/it/it/lp/informazioni-legali/termini-d-uso
- Google Flights coverage: https://support.google.com/faqs/answer/2760166?hl=en

## Pubblicazione e installazione

Il repository usa GitHub Actions per GitHub Pages. Su iPhone: apri l'indirizzo HTTPS in Safari → Condividi → Aggiungi alla schermata Home → attiva "Apri come app web".

## Limiti e privacy

- I link d'invito e risposta contengono i dati inseriti nell'URL (fragment hash). Non inserire dati sanitari, documenti, password, numeri di pagamento, indirizzi di casa o altre informazioni sensibili.
- I dati salvati localmente non sono cifrati né sincronizzati.
- Non esistono ancora account cloud, database condiviso, chat, profili verificati, matching pubblico, notifiche push, pagamenti, prenotazioni o prezzi garantiti.
- I voti non si aggiornano in tempo reale: l'organizzatore deve aprire i link risposta ricevuti.
- La ricerca Ryanair live non è stata verificata end-to-end su Safari iOS e richiede verifica della compatibilità browser e dei termini/licenze prima di uso commerciale.

## Roadmap

1. Testare il flusso d'invito e risposta su almeno tre dispositivi diversi.
2. Misurare il tasso di risposta, il tempo necessario a scegliere un'opzione e quante decisioni vengono effettivamente concluse.
3. Solo dopo validazione, aggiungere backend con sincronizzazione, account, ruoli organizzatore/partecipante e voti aggregati live.
4. Prima di qualsiasi community pubblica, aggiungere verifica adeguata, report, blocco, moderazione, privacy e processi di sicurezza.
5. Verificare licenze dei dati e integrare fonti autorizzate per voli e trasporti.

## Product research

Vedi [PRODUCT_THESIS.md](./PRODUCT_THESIS.md) per i competitor, il gap da testare, la differenziazione e il piano di validazione.
