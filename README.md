# TRIPKIT — Travel, thoughtfully.

TRIPKIT è una Progressive Web App (PWA) mobile-first in versione beta, con dashboard di viaggio e strumenti per la vita in viaggio.

## Cosa puoi fare nella beta 3.0
- **Trip HQ:** crea la scheda del viaggio, imposta date, budget, viaggiatori e aggiungi tappe.
- **Checklist:** tieni traccia della preparazione alla partenza.
- **Trasporti:** apri comparatori e operatori per verificare tratta, prezzi e disponibilità.
- **Explore local:** cerca su Maps servizi come deposito bagagli, ristoranti, palestre, percorsi running, coworking e servizi pubblici.
- **TripMates:** salva idee di attività e crea inviti condivisibili, con esportazione calendario.
- **Budget:** registra spese, controlla il budget e calcola saldi teorici tra partecipanti.
- **Travel wallet:** salva link e date, esporta/importa backup JSON.
- **PWA:** installazione su iPhone/Android e caching offline di base.

## Pubblicazione
Il repository usa GitHub Actions per GitHub Pages tramite `.github/workflows/pages.yml`. Ogni push a `main` avvia una nuova pubblicazione.

## Installazione su iPhone
Apri il sito HTTPS in Safari → Condividi → Aggiungi alla schermata Home.

## Ricerca prodotto e differenziazione

Vedi [PRODUCT_THESIS.md](./PRODUCT_THESIS.md) per i competitor, il gap da testare, i limiti di licenza/API e la roadmap.

## Limiti reali della beta
Non include account cloud, database sincronizzato, chat, feed pubblico, matching tra utenti reali, pagamenti, prenotazioni, prezzi/orari live o accordi commerciali. Le ricerche e le prenotazioni si completano sui siti degli operatori. Itinerari, spese, preferiti, inviti e wallet restano nel browser locale.

Non salvare password, dati di pagamento, documenti o QR nominativi nel wallet: i dati locali non sono cifrati.

## Prossimi passi per il prodotto
Backend e autenticazione, database sincronizzato, API/accordi con provider, moderazione e strumenti di blocco/segnalazione per il social, policy privacy/GDPR, analytics con consenso e test su dispositivi reali.
