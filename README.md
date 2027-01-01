# TRIPKIT Together 5.0 — Find your way out.

TRIPKIT è una Progressive Web App (PWA) mobile-first che unisce scoperta di voli low-cost, piani social condivisibili e micro-apprendimento.

## Funzioni della beta 5.0

- **Fly Radar:** ricerca sperimentale di voli Ryanair flessibile da più aeroporti, con intervalli di date, andata/ritorno, ricerca diretta e tentativi di ricerca di coincidenze. È previsto un fallback al Fare Finder ufficiale se la chiamata dal browser è bloccata.
- **True Cost:** calcolo del costo porta-a-porta: volo, transfer per aeroporto, bagagli, posto, trasporto locale ed extra.
- **Plan Together:** crea un piano universale (cena, gita, sport, studio, viaggio), genera un link condivisibile con opzioni di voto e permette agli invitati di inviare la propria risposta tramite il menu Condividi/WhatsApp.
- **Travel Crew:** idee di attività in stile swipe e card di viaggio condivisibili.
- **Daily XP:** mini-quiz quotidiano di frasi di viaggio in cinque lingue, con XP e streak locali.
- **Your Space:** preferiti, esportazione e importazione backup JSON.
- **PWA:** manifest, service worker e installazione dalla schermata Home.

## Come funziona Plan Together

1. Compila titolo, città, data, budget e dettagli.
2. Aggiungi eventuali opzioni su cui vuoi far votare il gruppo.
3. Crea il link: i dettagli del piano sono incorporati nell'URL.
4. Invia il link. L'invitato apre il piano, seleziona la risposta e la condivide con l'organizzatore tramite WhatsApp o il menu Condividi.

**Limite attuale:** non esiste ancora un server che raccolga e sommi i voti automaticamente. Le risposte sono condivise manualmente; non ci sono account, chat o matching pubblico. Per la sincronizzazione live occorre aggiungere un backend e una base dati.

## Avvertenze sui voli

La documentazione pubblica del server MCP Ryanair descrive un servizio read-only per rotte, tariffe, voli diretti, coincidenze e link alla prenotazione. La chiamata dal browser può però essere bloccata da CORS o da cambiamenti del servizio; la beta non è ancora stata verificata end-to-end su iPhone. In caso di errore, TRIPKIT rimanda alla ricerca ufficiale Ryanair e non inventa risultati.

Ryanair stabilisce nei propri termini che la vendita dei suoi voli avviene sul proprio sito e che i siti di comparazione possono richiedere una licenza scritta per accedere ai dati di prezzo, orario e volo. Prima di ogni uso commerciale del servizio o redistribuzione dei dati va verificato il permesso/licenza applicabile. TRIPKIT non vende biglietti, non prenota e non è affiliata a Ryanair.

## Pubblicazione su GitHub Pages

Il repository utilizza GitHub Actions tramite `.github/workflows/pages.yml`. Ogni aggiornamento su `main` avvia una nuova pubblicazione.

## Installazione su iPhone

Apri l'indirizzo HTTPS in Safari → Condividi → Aggiungi alla schermata Home.

## Limiti della versione beta

Non ci sono ancora account cloud, database sincronizzato, chat, matching pubblico, profili verificati, notifiche push, pagamenti, prenotazioni o prezzi garantiti. Preferiti, quiz, inviti e dati salvati restano nel browser locale. Le crew card sono condivise manualmente; non ci sono utenti finti mostrati come persone reali.

Non salvare password, dati di pagamento, documenti o codici QR nel wallet/backup: i dati locali non sono cifrati.

## Prossimi passi

1. Verificare chiamate live Ryanair su Safari iOS e Android, CORS e formati di risposta.
2. Chiarire la licenza per uso commerciale dei dati e dei link.
3. Misurare creazione piani, inviti condivisi, risposte ricevute e ritorno alle lezioni quotidiane.
4. Solo dopo validazione costruire backend, account, chat, votazioni aggregate live e strumenti di moderazione/segnalazione.
5. Integrare fonti autorizzate per transfer aeroportuali e costi extra.

## Product research

Vedi [PRODUCT_THESIS.md](./PRODUCT_THESIS.md) per i competitor, il gap da testare, la differenziazione e la roadmap.
