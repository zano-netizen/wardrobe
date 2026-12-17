# Abito — istruzioni per Claude Code

Abito è un'app web per l'armadio. Si fotografano i capi, l'app crea un armadio virtuale e propone look dai capi che l'utente ha già, tenendo conto di occasione, meteo e stile.
Il founder è Zano. Rispondi in italiano, in modo diretto e senza giri di parole. Sii onesto quando una scelta è sbagliata.

## Come è fatta
- **Nessun server e nessun build.** È un'app statica pubblicata su GitHub Pages: `https://zano-netizen.github.io/wardrobe/`.
  - `index.html` contiene markup e CSS.
  - `app.js` contiene tutta la logica.
  - `manifest.webmanifest` e le icone servono per installarla come PWA su iPhone.
- **Un push su `main` è un rilascio**: GitHub Pages aggiorna il sito in 1-2 minuti e Zano la usa ogni giorno. Non pubblicare niente che non sia stato provato in locale.
- **Dati salvati solo sul telefono**, in IndexedDB `armadio`:
  - store `items`: i capi, con `id`, `nome`, `marca`, `categoria`, `colore`, `stagione`, `modalita[]`, `img` (dataURL) e `wears[]` (date ISO);
  - store `kv`: `settings` (oggetto `S`) e `history` (`HIST`).
- **Backup** in JSON da Tu → Backup e dati. Ogni campo importato passa da una whitelist: mantienila.
- **AI**: API Gemini chiamate direttamente dal browser.
  - La chiave sta in `S.key` e va mandata nell'header `x-goog-api-key`, mai nell'URL.
  - Ci sono una chiave normale e una chiave separata con fatturazione, usata per le foto catalogo e la ricerca web.
- **Meteo**: Open-Meteo.
- **Content Security Policy rigida**, dichiarata in `index.html`:
  - niente script inline, niente `eval`, niente script esterni;
  - un nuovo dominio va aggiunto a `connect-src` solo se serve davvero.

## Regole di prodotto (non negoziabili)
- **L'app lavora solo quando l'utente preme.** Niente notifiche e niente outfit generati da soli. La Selezione del venerdì è l'unica eccezione prevista dal piano.
- **Il nome del fornitore AI non compare mai nell'interfaccia**: né Gemini, né Google, né "AI di…".
- **Qualità degli abbinamenti prima di tutto.**
  - Niente outfit "a caso".
  - Il validatore delle regole (`validate`) scarta i look sbagliati: non indebolirlo.
  - L'AI legge prima la scheda profilo dell'utente (questionario), poi il manuale di stile.
- **Look completi**: tutti i capi necessari (strati col freddo, cintura, cappello quando serve), non un numero fisso di pezzi.
- **Look**: si chiede "Dove vai?", non "Cosa ti metti?".
- **Affiliazioni**:
  - "Lo compro?" valuta capi di qualsiasi negozio;
  - tutto ciò che Abito propone di sua iniziativa (cosa comprare, Selezione del venerdì, alternative, sostituti) viene solo da negozi con link di affiliazione;
  - ogni link "Compra" passa dall'unico punto del codice che gestisce i link affiliati (Awin diretto, poi Skimlinks, poi link normale);
  - l'avviso di trasparenza sui link affiliati deve restare.
- **"Cosa vendere"**: il calcolo dell'uso lo fa il codice (frequenza delle occasioni, stagione, almeno 60 giorni di stagione), non l'AI. Ogni capo da vendere ha sempre un sostituto proposto.
- **Il questionario iniziale non usa token**:
  - logica preimpostata e scelte multiple senza limiti e senza "Consigliato";
  - percorsi di stile distinti per uomo e per donna, tutti gli stili per chi non specifica;
  - nessun badge "Consigliato" sugli stili;
  - username con @.
- **Foto dei capi**: solo ricostruzione generativa in stile catalogo, su sfondo bianco e col capo raddrizzato. Nessun ripiego sul ritaglio semplice.
- **App inclusiva**: testi e stili non danno per scontato il genere.

## Costi AI: meno token possibile
- Se una cosa si può calcolare nel codice, non va chiesta all'AI.
- L'AI si usa per leggere o creare foto (schedatura, più capi in una foto, fit check, foto catalogo, lettura del capo in "Lo compro?") e per comporre i look di "Dove vai?" (`stylist`).
- `stylist`: una domanda per richiesta (ripetuta a un altro modello solo se il primo tarda), solo schede scritte dei capi (mai foto), risposta breve, limite `AIMS` sotto il minuto. Usa `gara`: se un modello tarda o sbaglia parte il successivo e vince la prima risposta buona. Ogni look ripassa da `validate`; se l'AI non risponde, sbaglia o l'utente preme "Mostrameli subito" restano i look di `compose`.
- Pianifica, valigia, Selezione del venerdì, sostituti e voto di "Lo compro?" li calcola il codice.
- Nel prompt mandare solo le sezioni del manuale di stile utili per quel compito, con i capi in JSON compatto e già filtrati per meteo e stagione.
- Mettere in cache, con `cGet`/`cSet`, le risposte già ottenute: non rifare analisi già fatte.
- Usare il modello leggero per i compiti semplici e il principale per outfit e catalogazione.

## Design (Abito 4 "Pietra")
- **Posizionamento**: premium, sartoriale, essenziale, stile Apple. Preciso e minimal, con una gerarchia delle sezioni chiara. Non deve sembrare un'app generata da un'AI.
- **Font**:
  - Bodoni Moda solo per i titoli editoriali (h1 delle schermate, nomi dei look, domande grandi);
  - per tutto il resto il font di sistema Apple (`-apple-system` / SF Pro).
- **Colori**: usa sempre le variabili CSS di `:root`, mai colori scritti a mano.
  - Chiaro: `--bg #F3F3F1`, `--card #FFFFFF`, `--fill #ECECE9`, `--ink #1D1D1F`, `--mut #6E6E73`.
  - Il tema chiaro è quello predefinito. Il tema scuro esiste e va sempre controllato.
- **I capi stanno su fondo bianco** come in un catalogo: immagini con `mix-blend-mode:multiply`, senza riquadri né ombre sulla singola foto. In tema scuro il fondo dei capi resta bianco.
- **Da evitare**:
  - etichette in maiuscolo distanziato;
  - metadati separati da puntini ovunque;
  - ombre uguali su tutto;
  - animazioni d'ingresso a cascata ovunque;
  - icone dentro quadrati neri.
- **Ispirazione Muse (Meta)**, solo per il funzionamento e non per l'estetica:
  - mai una pagina vuota: idee pronte da toccare (sezione "Per te" in Oggi);
  - stato a passi mentre l'AI lavora (`busySteps`).
- **Struttura**: cinque tab (Oggi, Armadio, Look, Acquisti, Tu) e un tasto + per aggiungere capi.
- **Testi**: italiano naturale, frasi brevi, niente gergo tecnico per l'utente.
- **Proposte grafiche**: quando proponi cambi visivi, mostra a Zano screenshot prima/dopo invece di descriverli solo a parole.

## Sicurezza
- Il repository è **pubblico**. Mai mettere nel codice o nei commit:
  - chiavi API o token;
  - dati personali;
  - strategie di business riservate (prezzi interni, margini, nomi di contatti).
- Ogni dato mostrato nell'HTML passa da `h()` (escape). Gli id e le immagini dei backup importati vanno ripuliti.
- I link esterni sono solo `https`. Resta la protezione da iframe (il controllo `window.top` in cima ad `app.js`).
- Prima del lancio pubblico serve un piccolo server per la chiave API, gli account e i limiti per utente: una chiave dentro un'app web si può sempre estrarre.

## Come provare in locale
1. Avvia un server dalla cartella con `python3 -m http.server 8765`, poi apri `http://localhost:8765/`.
2. Al primo avvio parte il questionario. Per provare con dati veri, importa un backup da Tu → Backup e dati.
3. `window.__T` espone alcune funzioni per i test (per esempio `validate`). Puoi aggiungerne altre lì, mai altrove.
4. Prima di ogni push:
   - `node --check app.js`;
   - prova le schermate toccate su un viewport iPhone (390×844), in tema chiaro e scuro;
   - controlla che la console non mostri errori.

## Git
- **Messaggi di commit** in italiano, che dicano cosa cambia per l'utente.
- **Commit piccoli**, uno per funzione.
- **Push su `main`** solo dopo la prova in locale e, per i cambi visivi, dopo l'ok di Zano.

## Roadmap
- Test personale fino al 22 dicembre 2026.
- Test con due persone dal 23 al 30 dicembre.
- Gruppo di 20-30 amici entro il 10 gennaio 2027.
- Landing page di prenotazione entro il 18 gennaio.
- Lancio pubblico a 500 prenotazioni, obiettivo entro il 30 aprile 2027.
