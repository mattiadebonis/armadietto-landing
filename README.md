# Landing con la lista d'attesa

Pagina statica, senza build: `index.html`, `privacy.html`, `privacy-app.html`, le due icone
(`icon-180.png`, `icon-512.png`) e le foto dell'elenco dei medicinali (`elenco-*.webp`,
`elenco-chiaro-600.jpg`). Non tocca l'app né il backend di sincronizzazione: le email della lista
d'attesa non passano da Supabase.

Le icone le scrive `scripts/icon.sh` del repo armadietto-ios, insieme all'`AppIcon.png` dell'app:
il marchio con la sfumatura blu `#5AC8FA → #007AFF` su fondo bianco. Qui vanno copiate
`icon-180.png` e `icon-512.png`. Quando cambiano, nei link sale il `?v=` (ora `?v=4`, in
`index.html` e nelle due pagine della privacy).

## La pagina

Costruita sui momenti in cui l'app fa vedere il suo valore, nell'ordine in cui arrivano:

1. **Primo schermo**: titolo, modulo e, accanto, un telefono fermo sulla schermata di
   blocco con la notifica «Ramipril 5 mg finisce il 7 febbraio». Sotto i 900 px solo la
   notifica, senza il telefono, subito dopo il modulo. Niente animazione: i passaggi sono
   in «Come funziona».
2. **Ti riconosci?**: tre situazioni (terapia, scorta, chi assisti); ognuna ha la sua
   risposta più giù.
3. **Come funziona**: un mese in cinque scene (l'inquadratura, la risposta «Finisce il…»,
   l'avviso, il messaggio al medico, «L'ho comprata»).
4. **Per chi assisti**, con la foto dell'elenco dei medicinali dentro un telefono come quello
   in alto; poi **Le medicine di scorta**, **I tuoi dati**, **La beta** (sparisce dopo il 15
   dicembre), **Domande**, il modulo di nuovo.

### I colori

L'accento è il blu di sistema di iOS, come in `Shared/Theme.swift` (`ListaToken.action`,
`actionSolid`, `actionFill`):

- `--action-solid`: `#007AFF` in chiaro, `#0A84FF` in scuro. È il fondo dei bottoni pieni, col
  testo bianco. Il bianco sopra fa 4,0:1 in chiaro e 3,7:1 in scuro, sotto il 4,5:1 del testo
  normale: è una scelta, per tenere i bottoni pieni uguali a quelli dell'app e di iOS. Per
  alzarlo servirebbero `#0066D6` (5,4:1) e `#0A6FE0` (4,8:1), che staccano la pagina dall'app.
- `--action`: il blu del testo e dei tratti. In chiaro è `#0066D6`, più scuro del blu di
  sistema perché `#007AFF` sul bianco ha un contrasto di 4,0:1 e non basta per il testo
  (`#0066D6` fa 5,4:1 sul bianco e 4,6:1 su `--action-fill`). In scuro è `#4DA3FF`.
- `--action-fill`: `#E1EEFF` in chiaro, `#0B2A4A` in scuro, pieni come `actionFill` nell'app. È
  il fondo del bottone tenue e delle pastiglie scelte.
- `--row-mark`: il fondo della riga evidenziata (`.lrow.hot`), `#EDF4FF` in chiaro e `#0A2038`
  in scuro, come `ListaToken.rowMark`: in scuro è più scuro di `--action-fill`, così il bottone tenue
  si stacca dalla riga. In chiaro è più chiaro di `--action-fill` perché sopra ci stanno
  testi piccoli: il grigio `--muted` e l'ambra `--warn` fanno 4,6:1 (su `#E1EEFF` 4,3:1).
- Il titolo in alto usa `--title-a`, `--title-b` (`#0A84FF → #0058C4` in chiaro): l'azzurro
  chiaro dell'icona sul bianco non si legge.
- La schermata di blocco (`.hlock`, `.lock`), il mirino (`.scanline`, `cam-lock`) e il logo in
  testata hanno il blu scritto a mano: se cambia l'accento vanno cambiati lì.
- Le iniziali colorate delle persone si vedono solo nella foto: la pagina non ha più tinte per
  le persone. `--warn` (ambra) e i rossi restano quelli di prima.

### Il bottone in fondo all'elenco

Nell'app il gesto non sta più dentro la riga: in fondo all'elenco dei medicinali c'è un solo
bottone, che propone la cosa più urgente e parla solo di scatole, ricette e ritiri («Chiedi
ricetta · Ramipril», «L'ho comprata · …», «L'ho ritirata · …», «Leggi la scadenza · …»). Se più
medicinali aspettano lo stesso gesto il bottone è uno per tutti («Ho comprato 3 medicinali») e al
tocco apre l'elenco con le spunte; la pagina non lo mostra. Sotto, in una piccola capsula centrata,
c'è solo l'uscita («Ricordamelo domani», «Ne ho ancora», «Non serve»), quando c'è; il motivo non
si scrive sotto il bottone (28 dicembre 2026: «il messaggio sotto al bottone CTA non serve»), si
legge nella riga evidenziata. Le regole sono in
`cta-home/regole.js` del repo armadietto-design. È pieno solo quando una terapia resta scoperta
entro due giorni o una scatola in terapia è scaduta; altrimenti è tenue.

Bottone e capsula flottano sopra l'elenco: dietro non c'è una fascia a fondo pieno né una
sfumatura, e le righe scorrono sotto. Il bottone tenue ha il fondo pieno `--action-fill`; la
capsula ha il fondo `--card`, un filo di contorno e un'ombra leggera, con la sola uscita in blu
semigrassetto. Senza bottone nessuna riga è evidenziata.

Le scene disegnate in HTML lo copiano (`.ubar` senza fondo, `.pbtn.tint` con l'ombra, `.ubar .why`
per la capsula con la sola uscita, e `.lrow.hot` per la riga del medicinale di cui parla il bottone, col fondo
`--row-mark` arrotondato come nell'app): la scena 5 di «Come funziona» e «Le medicine di scorta».
Nelle scene l'elenco è corto e non arriva dietro il bottone: il flottante si riconosce
dall'ombra e dalla capsula. Un cambio di colore o di testo nell'app va riportato lì a mano.
Come nell'app le righe non hanno icona a sinistra, l'intestazione è «Scorte bastano per» e sopra
il bottone non c'è linea. Le righe sono semplificate: niente iniziale della persona, e negli al
bisogno la riga «Al bisogno» senza la mano e senza le «assunzioni» a destra.

### Le foto dell'elenco

«Per chi assisti» mostra una foto vera dell'app, in chiaro e in scuro: `elenco-chiaro-600.webp`,
`elenco-chiaro-900.webp`, `elenco-scuro-600.webp`, `elenco-scuro-900.webp` e il JPEG di riserva
`elenco-chiaro-600.jpg` (600 × 1304; le 900 sono 900 × 1956). Le produce
`scripts/landing-shots.sh <questa cartella>` del repo armadietto-ios, sul simulatore iPhone 17 Pro
con iOS 26 (`SIM_UDID` per sceglierne un altro), con l'app in DEBUG, lo store in memoria,
l'orologio fermo a giovedì 28 gennaio 2027 alle 9:41 e il seme della landing (`-seed landing`:
cinque medicine di Giulia, Luca e Mamma, col bottone tenue «Chiedi ricetta · Ramipril» e sotto,
nella capsula, la sola uscita «Ricordamelo domani»). Le cinque righe finiscono poco
sopra il bottone: nessuna resta tagliata dietro. I dati stanno in `tools/golden-gen/seed_landing.mjs`. I passi, se
servisse rifarli a mano, con l'UDID del simulatore al posto di `<UDID>`:

1. `xcrun simctl status_bar <UDID> override --time "9:41" --batteryState charged
   --batteryLevel 100 --cellularBars 4 --wifiBars 3` per fermare ora e batteria, e
   `xcrun simctl ui <UDID> appearance light` (poi `dark`);
2. `xcrun simctl launch --terminate-running-process <UDID> it.mattiadebonis.armadietto -seed landing`;
3. `xcrun simctl io <UDID> screenshot elenco.png` (1206 × 2622);
4. `sips --resampleWidth 600` e `900`, poi `cwebp -q 90`; il JPEG di riserva da 600 con
   `sips -s format jpeg -s formatOptions 85`;
5. `xcrun simctl status_bar <UDID> clear`.

C'è un secondo seme, `-seed landing-ritiro`: lo stesso armadietto con una confezione di Ramipril
pronta in farmacia da ieri, e il bottone tenue «L'ho ritirata · Ramipril». La pagina non lo usa;
per scattarlo: `scripts/landing-shots.sh <cartella> landing-ritiro ritiro`.

Quando cambia la foto va riletto l'`alt` dell'immagine in `index.html`: deve dire quello che si
vede.

### Lo scenario d'esempio

Tutti i numeri vengono da un solo caso, calcolato con le regole dell'app (`LeadCalendar`,
`StockForecast.coverageDays`, `NotificationCopy`, `SistemareRules.doctorMessage`), così
tornano tra una scena e l'altra:

- Ramipril 5 mg, 28 compresse, 1 alle 8:00, inquadrato lunedì 11 gennaio 2027:
  l'ultimo giorno coperto è domenica 7 febbraio («Finisce il 7 febbraio»).
- «Quanti giorni prima» a 7, lavorativi: il promemoria è giovedì 28 gennaio.
- Quel giorno alle 9:00 la notifica dice «Ramipril 5 mg finisce il 7 febbraio» ·
  «Scorte · ne restano 10», e il messaggio al medico «Ne restano per 10 giorni».
- Venerdì 29 gennaio la riga dice «≈ 9 compresse» e «9 giorni» in ambra. La ricetta è stata
  chiesta il giorno prima, quindi il bottone in fondo dice «L'ho comprata · Ramipril», tenue
  perché mancano più di due giorni, con sotto la sola uscita «Ricordamelo domani».
  Dopo il tocco (28 in più) «37 compresse» e «37 giorni», senza «≈» perché la scorta è appena
  contata.
- Chiesta la ricetta, il passo dopo è sempre «L'ho comprata»: non c'è da segnare che la ricetta
  è arrivata, il bottone non dice mai «Chiedi di nuovo» e non c'è più la riga di attesa del
  medico. L'attesa senza bottone resta solo per una confezione prenotata e non ancora pronta
  in farmacia.
- In «Le medicine di scorta» il bottone è «L'ho comprata · Ibuprofene», con sotto la
  sola uscita «Non serve»: tra i medicinali al bisogno quello in scadenza passa davanti a
  quello senza scadenza, che avrà poi «Leggi la scadenza · Paracetamolo».

I mockup copiano l'app (Fase 82) misurata sul simulatore: il mirino della fotocamera con la
scatola e la scatola riconosciuta (si anima una volta quando arriva sullo schermo, come
«L'ho comprata», con «Rivedi»), il passo «Come lo prendi» del primo avvio con la risposta «Finisce il… · Promemoria il…», la notifica sulla schermata di
blocco, le righe dell'elenco, il bottone in fondo e il foglio di `WriteToDoctorSheet`. Le misure stanno
in `--u` (punti dell'app per pixel della pagina: 0,85 nelle schede).

Nei componenti solo principi attivi, mai nomi di marca.

### Cosa non c'è

La domanda «Per quante persone tieni le medicine?» dopo l'iscrizione: un secondo invio allo
stesso modulo di Brevo col doppio opt-in rischia una seconda mail di conferma. Se serve, va
nella mail di benvenuto di Brevo (un modulo di aggiornamento del profilo) e nell'informativa.

## Raccolta delle iscrizioni

Il modulo manda i campi a un servizio di email con doppio opt-in, indicato in
`<meta name="waitlist-endpoint" content="">` in `index.html`. Vuoto, la pagina resta in
anteprima e non spedisce niente.

Servizio consigliato: Brevo (UE, piano gratuito, doppio opt-in, liste e invii).

1. Brevo › Contatti › Attributi: aggiungere `BETA` (booleano).
2. Brevo › Moduli › nuovo modulo d'iscrizione con doppio opt-in verso la lista
   «Lista d'attesa», con i campi `EMAIL`, `BETA` e la casella `OPT_IN`.
3. Dal codice d'incorporamento del modulo copiare l'URL dell'attributo `action`
   (`https://….sibforms.com/serve/…`) in `waitlist-endpoint`. La pagina aggiunge `isAjax=1` e legge la risposta JSON di Brevo, così un rifiuto non passa per un’iscrizione riuscita.
4. Compilare i segnaposto evidenziati in `privacy.html` (titolare, indirizzo, email,
   fornitore).

Campi spediti: `EMAIL`, `BETA`
(`1`), `OPT_IN` (`1`), `email_address_check` (trappola per i bot, sempre vuota), `locale`.
Nessun dato sanitario.

## Pubblicazione

GitHub Pages dal ramo `main`, cartella radice (`.nojekyll` evita Jekyll). Il sito è
https://armadietto.app: il file `CNAME` nella radice contiene `armadietto.app`. Quello che
arriva su `main` va in linea da solo; i rami di lavoro non si vedono finché non sono uniti.

Per il dominio, nel DNS: quattro record A verso 185.199.108.153, 185.199.109.153,
185.199.110.153, 185.199.111.153 e `www` CNAME verso `mattiadebonis.github.io`; in
Settings › Pages spuntare «Enforce HTTPS». Lo stesso dominio serve per il «Sito web di
supporto» e l'«URL della privacy policy» in App Store Connect.

Per guardarla in locale: `python3 -m http.server 8766` nella cartella, poi
http://localhost:8766.

Prima nel repo dell'app (`landing/`), spostata qui il 21/11/2026.
