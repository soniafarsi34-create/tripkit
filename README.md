# TRIPKIT — Travel life, together

TRIPKIT è una Progressive Web App (PWA) mobile-first in versione beta, progettata per i viaggiatori che vogliono organizzare tappe, confrontare trasporti, risparmiare e trovare servizi locali.

## Funzioni incluse

- **Trip HQ:** scheda del viaggio, budget, date, tappe e checklist.
- **Trasporti:** accesso rapido a comparatori e operatori (senza tariffe inventate).
- **Smart saving:** calcolo pass vs corse singole e collegamenti a offerte.
- **TripMates:** idee di attività salvabili e inviti condivisibili.
- **Nearby Radar:** ricerche su Maps e geolocalizzazione solo su richiesta.
- **Travel Wallet:** link e promemoria locali, con backup JSON importabile/esportabile.
- **Group expenses:** ripartizione teorica delle spese.
- **PWA:** manifest, icona e service worker per installazione e caching offline di base.

## Pubblicazione su GitHub Pages

1. Apri **Settings → Pages** nel repository.
2. In **Build and deployment**, seleziona **Source: GitHub Actions**.
3. Il workflow `.github/workflows/pages.yml` pubblica automaticamente il sito a ogni push su `main`.
4. Controlla **Actions** e attendi che il workflow risulti completato. L'indirizzo Pages comparirà anche in **Settings → Pages**.

## Installazione su iPhone

Apri l'indirizzo HTTPS del sito in Safari → **Condividi** → **Aggiungi alla schermata Home**.

## Limiti della versione beta

Questa build non include account server, database condiviso, chat o matching live, feed pubblico, pagamenti, prenotazioni, prezzi/orari in tempo reale o partnership commerciali. I dati del viaggio rimangono nel browser del dispositivo. Gli inviti vengono condivisi manualmente. Le ricerche e le prenotazioni si completano sui siti degli operatori.

Non inserire nel wallet password, numeri di pagamento, documenti d'identità, codici QR o biglietti nominativi: questa versione non cifra né sincronizza i dati.

## Roadmap tecnica

Per un lancio pubblico servono backend e autenticazione, database, moderazione e strumenti di segnalazione/blocco per le funzioni social, revisione GDPR/privacy e termini, contratti/API con operatori, analytics con consenso e test su iOS/Android.
