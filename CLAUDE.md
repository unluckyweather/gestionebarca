# Boat Journal – regole del progetto

Boat Journal è una piccola app web in italiano per gestire una barca: scadenze di documenti
e dotazioni, lavori da fare, storico con costi, checklist prima della partenza.
È pubblicata su GitHub Pages (https://unluckyweather.github.io/gestionebarca/) e usata come
app sulla schermata Home di iPhone, Android e computer, anche da amici del proprietario.

## Come rispondere

- Rispondi sempre in italiano, con spiegazioni semplici: il proprietario è un programmatore
  hobbista.
- Non aggiungere funzioni che non sono state chieste. Se hai un suggerimento, proponilo a
  parte, senza metterlo nel codice.

## Struttura del codice

- Tutta l'app è un unico file `index.html` (HTML, CSS e JavaScript insieme). Non dividerlo
  in più file e non aggiungere librerie esterne o strumenti di build.
- Le uniche risorse esterne già presenti sono il font Google e la libreria ufficiale Firebase
  (caricata da `www.gstatic.com/firebasejs/`) per account e sincronizzazione. Non aggiungerne
  altre senza chiedere.
- Testi dell'interfaccia: stanno nell'oggetto `L` all'inizio dello script e si usano con
  `T('chiave')`. Ogni nuovo testo va aggiunto in tutte e 5 le lingue (it, en, fr, de, es).
- Su iPhone, nell'app aperta dalla Home, i download con link non funzionano: per file
  (backup, PDF) si usa il foglio di condivisione (`navigator.share` con un `File`).

## Dati: non perderli mai

- I dati stanno nel `localStorage` del browser:
  - `barca-v1`: tutti i dati della barca (documenti, dotazioni, lavori, checklist, ore motore);
  - `barca-lingua`: la lingua scelta, solo sul dispositivo (non va in `barca-v1`, nel backup
    né nella sincronizzazione);
  - `barca-sync-v1`: stato della sincronizzazione con Firebase.
- Con l'accesso, gli stessi dati sono anche online su Firestore (`users/{uid}`).
- Ogni modifica deve funzionare con i dati già salvati sui telefoni e online: niente chiavi
  rinominate o campi tolti senza una conversione che legga anche il formato vecchio.
- Quando una modifica può cambiare il modo in cui sono salvati i dati, avvisa chiaramente nella
  descrizione della pull request e ricorda di fare prima "Esporta backup" dall'app.

## Prima di consegnare

- Prova le funzioni modificate con un test simulato (per esempio il file aperto in un browser
  headless, con dati di esempio in `localStorage` e, se serve, Firebase simulato) e scrivi
  nella pull request cosa hai provato e con che risultato.

## Come si consegna

- Le modifiche arrivano come pull request su questo repository: il proprietario le guarda e
  fa lui il merge. Non fare push diretti su `main`.
- Nella descrizione della pull request spiega in italiano semplice cosa cambia per chi usa
  l'app, e ricorda che dopo il merge GitHub Pages si aggiorna in circa un minuto: poi basta
  chiudere e riaprire l'app (i dati restano).

## Altri file

- Le istruzioni per gli amici (`istruzioni-boat-journal.txt`) si aggiornano solo quando il
  proprietario lo chiede.
