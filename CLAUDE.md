# Regole di lavoro (A.FA.N.T. Arezzo, rifacimento del sito)

Le regole del cliente valgono per questo sito e per qualsiasi altro sito sviluppato con lui.

## Come lavorare con il cliente
- Rispondere in italiano.
- Fare **una domanda alla volta**, suggerendo le risposte (la consigliata per prima).
- Il cliente guarda le pagine nel browser e annota: mostrare sempre il risultato con schermate o con una copia sfogliabile prima di dare un lavoro per concluso.

## Contenuti del sito vecchio (regola fissa)
- Prima di progettare o riordinare qualsiasi pagina, **leggere con attenzione tutti i contenuti del sito vecchio**: pagine, articoli, eventi, download, moduli, testi del piè di pagina e delle pagine di servizio.
- **Nessun contenuto del sito vecchio va perso**: va riportato nel sito nuovo, anche migliorandone disposizione e gestione. Le voci che non trovano posto vanno elencate al cliente, non scartate in silenzio.
- Poi si affronta **pagina per pagina** con il cliente. L'inventario e lo stato di ogni voce (riportato / da decidere / bloccato) sta in `docs/inventario-contenuti-sito-vecchio.md`.
- Non aggirare mai i blocchi anti-bot del sito vecchio: niente intestazioni false, niente scansioni aggressive. Le pagine bloccate si chiedono al cliente.

## Contenuti e dati
- Non inventare testi, numeri o certificazioni. Testi legali (privacy, cookie): collegare i documenti ufficiali del cliente, non scriverli.
- Foto: solo quelle del cliente.
- I dati personali (per esempio i curricula) non vanno copiati in questo repository pubblico.
- Velocità e accessibilità: `main.css` sotto i 30 KB, CLS 0, nessuna richiesta esterna, `prefers-reduced-motion` rispettato.
- Font web ammessi per scelta del cliente (direzione grafica C), ma **incorporati nel sito** (nessuna richiesta a Google o ad altri), solo sottoinsieme latino, massimo 2 famiglie e 150 KB in tutto.

## Scelte tecniche concordate
- Direzione grafica scelta: **C "Blu del logo"**, variante **C2 "Intensa"** (palette della locandina: blu, ciano, viola; titoli Outfit, testi Inter; HERO centrato con riquadro della notizia sovrapposto e tre cifre chiave). Prototipi in `prototipi/`.
- Astro statico con contenuti in Markdown, aggiornati dal cliente chiedendo a Claude.
- Funzioni: iscrizione online, archivio news completo, documenti e CCNL filtrabili. Area Lavoro: tenuta, curricula compresi, ma solo con consenso scritto non scaduto e file fuori dal repository pubblico (vedi `src/data/README.md`).
- HERO della home: pulsante Iscriviti, presentazione, e in evidenza il prossimo evento (da `src/data/eventi.json`) oppure l'ultima comunicazione.
- Logo ufficiale SVG e favicon JPG forniti dal cliente il 1 novembre 2026, conservati in `public/brand/afant.svg` e `public/favicon.jpg`. Il logo originale resta integro: il layout ne inquadra solo l'area visibile. Intestazione bianca e menù blu con effetto vetro, richiesti dal cliente nella stessa data.
- Hero fotografica in `src/data/hero.json` con le quattro foto di `public/hero/`, fornite dal cliente e già pubblicate sul sito (confermato dal cliente il 4 novembre 2026). Le foto cambiano solo sullo sfondo; struttura, titolo, pulsanti e riquadro della newsletter restano invariati come richiesto dal cliente. Nessuna foto di stock da inserire senza sua richiesta.

## Sito in produzione (dal 23 dicembre 2026)
- Il sito è in produzione: ogni modifica e ogni ZIP vanno verificati prima di consegnarli.
- Build di produzione con `PUBLIC_FORMS_ENABLED=1` e `PUBLIC_TURNSTILE_SITEKEY=0x4AAAAAAFxvf9xc30R8n2pH` (`npm run build:produzione` non le imposta da solo).
- Controllare sempre i moduli sulla build: iscrizione (`/iscrizione/`), contatti (`/contatti/`), privacy, documenti, ricerca. Nessuna dicitura "in preparazione" o "non ancora attivo" deve comparire con i moduli attivi.
- Non cambiare la logica di invio (`servizio-moduli/`, `/api/invia.php`): l'iscrizione scrive la persona su file e la invia.
