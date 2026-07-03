# Modulo 1 — Fondamenta

**Corso: Claude Code, dal Basics all'Autonomia**
Durata stimata del modulo: ~1,5 ore · Formato: testo + esercizi scritti

---

## Obiettivi del modulo

Al termine di questo modulo sarai in grado di:

1. Spiegare cos'è Claude Code e in che cosa differisce da altri strumenti AI per il codice.
2. Installarlo correttamente sul tuo sistema operativo e autenticarti.
3. Avviare la tua prima sessione e capire cosa succede "sotto il cofano".
4. Descrivere come Claude Code costruisce il proprio contesto a partire dal tuo progetto.

Non serve alcuna esperienza pregressa con strumenti AI da terminale. Serve però un minimo di dimestichezza con la riga di comando (aprire un terminale, spostarsi tra cartelle, lanciare un comando). Se ti manca, tienilo a portata di mano: torneremo su questo punto.

---

## 1.1 — Cos'è Claude Code e dove si colloca

### La definizione in una frase

Claude Code è uno strumento di coding *agentico* che vive nel tuo terminale: capisce il tuo progetto, esegue compiti al posto tuo (scrivere codice, lanciare comandi, gestire Git) e lo fa dialogando con te in linguaggio naturale.

La parola chiave è **agentico**. Vale la pena fermarsi qui, perché è il concetto che regge tutto il corso.

### Perché funziona così: assistente vs. agente

Immagina due modi diversi di chiedere aiuto per il codice.

Il primo è quello di un *assistente conversazionale* classico (una chat): tu incolli il codice, lui ti risponde con del testo, tu copi la risposta, la incolli nel tuo editor, la provi, torni a chiedere. Il ciclo di lavoro passa continuamente dalle tue mani: sei tu il "motore" che sposta le informazioni avanti e indietro.

Il secondo è quello di un *agente*: tu descrivi un obiettivo ("aggiungi la validazione dell'email al form di registrazione") e lo strumento fa da solo i passaggi intermedi. Legge i file rilevanti, capisce come è strutturato il progetto, propone una modifica, la applica se glielo permetti, magari lancia i test per verificare che funzioni. Tu resti nel ruolo di chi decide e supervisiona, non di chi fa il lavoro di trasporto.

Claude Code appartiene alla seconda categoria. Questo cambia radicalmente il modo di lavorarci: non stai "chattando su del codice", stai **delegando compiti** e rivedendo il risultato.

Il modello mentale corretto è questo: pensa a Claude Code come a uno sviluppatore junior molto veloce, che ha letto il tuo progetto, a cui puoi assegnare task e di cui devi rivedere il lavoro prima di accettarlo. Vedremo che questa metafora regge sorprendentemente bene, inclusi i suoi limiti.

### Dove si colloca nell'ecosistema Anthropic

È facile confondere prodotti che portano tutti il nome "Claude". Teniamoli distinti fin da subito, perché nel corso useremo termini che appartengono a mondi diversi:

- **Claude.ai** (app web/mobile/desktop): l'interfaccia di chat. Ci si conversa, si caricano file, si generano documenti. Non tocca il tuo filesystem locale né esegue comandi sul tuo computer.
- **Claude Code**: lo strumento da terminale (e app desktop) oggetto di questo corso. Opera sul tuo progetto reale, sui tuoi file, con i tuoi strumenti.
- **Claude API / Claude Platform**: l'accesso programmatico ai modelli, per chi costruisce le proprie applicazioni. Claude Code *usa* questa API sotto il cofano, ma sono cose diverse.

Un punto che genera molta confusione: Claude Code può essere alimentato in due modi economicamente distinti. O tramite un **abbonamento** (Claude Pro o Max), oppure tramite **crediti API pay-per-use**. Tornerà utile ricordarlo quando, nel Modulo 6, parleremo di costi in produzione.

### Cosa Claude Code sa fare (e cosa no)

Sa leggere e cercare tra i tuoi file, scrivere e modificare codice, eseguire comandi di shell, usare Git, e — come vedremo dal Modulo 4 — connettersi a strumenti esterni via MCP. Lavora su progetti reali di dimensioni non banali perché è progettato per esplorare il codice invece di richiedere che tu gli incolli tutto.

Non è però un oracolo infallibile. Può fraintendere richieste ambigue, fare assunzioni sbagliate sulla struttura di un progetto che non ha ancora esplorato, o proporre modifiche che sembrano corrette ma non lo sono. Ecco perché il *controllo umano* — la revisione dei diff, il modello dei permessi — non è un dettaglio, ma parte integrante del flusso di lavoro. Lo vedremo bene nel Modulo 7.

---

## 1.2 — Installazione e setup dell'ambiente

Qui l'obiettivo è concreto: avere `claude` funzionante sul tuo sistema. Ci sono due grandi famiglie di installazione, e la scelta ha conseguenze pratiche.

### Le due strade: installer nativo vs. npm

**Installer nativo (metodo raccomandato).** È il metodo che Anthropic consiglia e testa come primario. È un eseguibile autonomo: **non richiede Node.js**, si occupa da solo di scaricare il binario giusto per il tuo sistema, di sistemare il PATH e di tenersi aggiornato in background.

**npm (metodo pienamente supportato ma "legacy").** Se preferisci l'ecosistema Node — per esempio per fissare una versione specifica o perché npm è già lo standard del tuo team — puoi installarlo come pacchetto globale npm. Questo metodo **richiede Node.js versione 18 o superiore**.

> **Perché funziona così.** Storicamente Claude Code si installava solo via npm, il che obbligava tutti ad avere Node.js e causava frequenti problemi di PATH e di permessi. L'installer nativo è nato per eliminare quella frizione: pacchettizza il proprio runtime e "semplicemente funziona" anche su macchine senza Node. Per un corso rivolto a un pubblico misto, è la strada da consigliare di default.

### Comandi di installazione

**macOS / Linux / WSL (installer nativo):**

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**macOS / Linux (Homebrew):**

```bash
brew install --cask claude-code
```

**Windows (PowerShell):**

```powershell
irm https://claude.ai/install.ps1 | iex
```

**Metodo npm (qualsiasi piattaforma, richiede Node.js 18+):**

```bash
npm install -g @anthropic-ai/claude-code
```

Un paio di note che fanno risparmiare ore di frustrazione:

- **Non usare `sudo`** con l'installazione npm. Se ottieni errori di permessi, la soluzione corretta non è elevarti a root, ma usare l'installer nativo oppure configurare una cartella npm globale nella tua home (con `nvm` o impostando un prefix personalizzato). `sudo` crea problemi di proprietà dei file difficili da risolvere in seguito.
- Per aggiornare un'installazione npm usa `npm install -g @anthropic-ai/claude-code@latest`, **non** `npm update -g` (quest'ultimo rispetta il range semver originale e potrebbe non portarti all'ultima release).

### Preferisci un'interfaccia grafica?

Esiste anche un'**app Desktop** (macOS, Windows, Linux) che permette di usare Claude Code senza terminale. Per questo corso lavoreremo prevalentemente da riga di comando, perché è lì che si vedono meglio i meccanismi, ma è utile sapere che l'alternativa GUI esiste.

### Autenticazione

Alla prima esecuzione Claude Code ti chiederà di autenticarti. Ci sono due percorsi:

1. **OAuth via browser** — si apre una pagina dove accedi con il tuo account Anthropic. È il percorso pensato per l'uso personale con un abbonamento Pro o Max.
2. **Chiave API** — imposti la variabile d'ambiente `ANTHROPIC_API_KEY` (una chiave che inizia con `sk-ant-...`, generata dal Console/Platform). È il percorso adatto agli ambienti headless, ai server e alle pipeline CI/CD.

> Se lavori dietro un proxy o un firewall aziendale, il redirect OAuth potrebbe essere bloccato: in quel caso usa l'autenticazione via chiave API.

### Verifica dell'installazione

Due comandi da conoscere a memoria:

```bash
claude --version   # deve mostrare un numero di versione
claude doctor      # esegue una diagnostica completa dell'installazione
```

Se `claude` non viene riconosciuto ("command not found"), nel 90% dei casi la causa è una di queste: il terminale non è stato riavviato dopo l'installazione, oppure la cartella dei binari globali non è nel PATH. `claude doctor` ti aiuta a diagnosticare esattamente questi problemi.

---

## 1.3 — La prima sessione: anatomia di una conversazione

Ora che `claude` funziona, vediamo cosa succede quando lo avvii.

### Avvio

Ci si sposta nella cartella del proprio progetto e si lancia il comando:

```bash
cd il-mio-progetto
claude
```

A questo punto entri in una **sessione interattiva** (una REPL, cioè un ciclo leggi-valuta-mostra). Claude Code legge la struttura del progetto e ti presenta un prompt dove puoi scrivere le tue istruzioni in linguaggio naturale.

### Il ciclo fondamentale

Ogni interazione segue lo stesso schema, ed è lo stesso schema che governa gli agenti che costruiremo più avanti:

1. **Tu descrivi un obiettivo** in parole ("spiega cosa fa il file `auth.js`", oppure "aggiungi un test per la funzione di login").
2. **Claude decide come procedere**: quali file leggere, quali comandi eseguire, quali modifiche proporre.
3. **Claude agisce**, ma per le azioni che modificano qualcosa (scrivere file, eseguire comandi) **ti chiede conferma** mostrandoti cosa sta per fare.
4. **Tu approvi o rifiuti**, di solito rivedendo un *diff* — una vista che evidenzia esattamente cosa cambia rispetto al codice attuale.
5. **Claude osserva il risultato** (per esempio l'output di un test) e, se serve, itera.

> **Perché funziona così.** Il punto 3 — la richiesta di conferma prima di agire — non è un fastidio, è il cuore della sicurezza dello strumento. Claude Code adotta di default un atteggiamento prudente: preferisce chiederti il permesso piuttosto che modificare il tuo progetto a tua insaputa. Nel Modulo 7 vedremo come regolare finemente questo comportamento con il modello dei permessi, ma il principio di base è: **niente modifiche senza supervisione, salvo tua esplicita decisione contraria.**

### Interattivo vs. non-interattivo (un assaggio)

Oltre alla sessione interattiva, Claude Code può girare in modo *non-interattivo* per un singolo compito, usando il flag `-p` (print):

```bash
claude -p "Leggi test.js e spiega cosa fa"
```

Questo esegue il compito, stampa il risultato ed esce — utile per scripting, automazioni e domande rapide. È il seme di tutto il Modulo 5 (agenti) e del Modulo 6 (CI/CD). Per ora ci basta sapere che esiste.

### Un primo test pratico

Un modo classico per verificare che tutto funzioni end-to-end:

```bash
mkdir test-project && cd test-project
echo "console.log('Hello!');" > test.js
claude
```

E, dentro la sessione, scrivi: *"Leggi test.js e spiegami cosa fa"*. Se Claude legge il file e ti restituisce una spiegazione sensata, l'installazione, l'autenticazione e il flusso di base funzionano tutti.

---

## 1.4 — Come Claude "vede" il tuo progetto

Questa è la sezione concettualmente più importante del modulo, perché tutto ciò che farai con Claude Code dipende da *cosa* lo strumento riesce a sapere del tuo codice.

### Il problema del contesto

Un modello linguistico non "conosce" il tuo progetto: può ragionare solo su ciò che ha nel proprio contesto (la finestra di informazioni che ha davanti in un dato momento). Il contesto è ampio ma non infinito. Non è possibile — né sarebbe efficiente — caricarci dentro l'intero contenuto di un progetto di migliaia di file.

La domanda cruciale diventa quindi: **come fa Claude Code a sapere cosa gli serve, senza vedere tutto?**

### La risposta: esplorazione mirata

Invece di ricevere passivamente tutto il codice, Claude Code lo *esplora attivamente*, come farebbe uno sviluppatore che apre un progetto nuovo. Parte dalla struttura delle cartelle, cerca i file rilevanti per il compito richiesto, li legge selettivamente, segue i riferimenti da un file all'altro. Costruisce così, su richiesta, il contesto minimo necessario per il task specifico.

> **Perché funziona così.** È la differenza tra chi ti chiede di fotocopiargli l'intero manuale e chi invece sa consultare l'indice e andare a leggere solo i tre capitoli che gli servono. Il secondo approccio scala a progetti reali; il primo no. Questo spiega anche perché prompt più precisi ("modifica la funzione `X` nel file `Y`") producono risultati migliori e più rapidi: restringono lo spazio di ricerca.

### La working directory conta

Quando lanci `claude`, la cartella da cui lo avvii — la *working directory* — definisce il perimetro del progetto. Claude Code ragiona relativamente a quella radice. Avviarlo dalla cartella sbagliata (troppo in alto, troppo in basso, o in un progetto diverso) è una delle cause più comuni di risultati deludenti per i principianti.

> Nota per chi usa WSL su Windows: lavora dentro il filesystem Linux (per esempio `~/progetti/...`) e non su unità Windows montate (`/mnt/c/...`). Le operazioni su unità montate sono più lente e soggette a problemi di fine-riga.

### Un anticipo su CLAUDE.md

C'è un modo per dare a Claude Code un contesto *persistente* sul tuo progetto — convenzioni di stile, come si lanciano i test, cosa evitare — senza doverglielo ripetere ogni volta. Si chiama file `CLAUDE.md`, ed è talmente centrale che gli dedicheremo buona parte del Modulo 3. Per ora ti basti sapere che questo file è probabilmente la singola leva più efficace per trasformare Claude Code da "utile" a "sembra che conosca il progetto meglio di me".

---

## Checklist di fine modulo

Prima di passare al Modulo 2, assicurati di poter rispondere di sì a tutte queste voci:

- [ ] So spiegare, con parole mie, la differenza tra un assistente conversazionale e un agente.
- [ ] So distinguere Claude.ai, Claude Code e la Claude API.
- [ ] Ho installato Claude Code e `claude --version` mi restituisce un numero.
- [ ] `claude doctor` non segnala problemi bloccanti.
- [ ] Mi sono autenticato (via OAuth o via chiave API) e ho completato almeno una sessione.
- [ ] So descrivere i cinque passi del ciclo obiettivo → decisione → azione → conferma → osservazione.
- [ ] Ho capito perché la working directory da cui avvio `claude` è importante.

---

## Esercizio del Modulo 1

**Obiettivo:** installare Claude Code su un progetto reale (o di esempio) e completare il tuo primo refactor guidato.

**Passi richiesti:**

1. Installa Claude Code con il metodo più adatto al tuo sistema. Annota quale metodo hai scelto e perché.
2. Verifica con `claude --version` e `claude doctor`. Riporta l'output (o descrivi eventuali problemi incontrati e come li hai risolti).
3. Scegli un progetto: uno tuo esistente, oppure crea un piccolo progetto di esempio con almeno 2-3 file di codice.
4. Avvia una sessione dalla cartella corretta e chiedi a Claude di **spiegarti la struttura del progetto**. Trascrivi la sua risposta.
5. Chiedi un piccolo refactor concreto (ad esempio: rinominare una variabile poco chiara in tutti i punti in cui compare, o estrarre una funzione duplicata). **Prima di accettare**, leggi il diff proposto.
6. Nella tua risposta scritta, rispondi a queste tre domande:
   - Il diff proposto era corretto? Avresti fatto qualcosa di diverso?
   - In quale punto Claude ti ha chiesto conferma, e perché secondo te lo ha fatto proprio lì?
   - Cosa faresti per rendere il tuo prossimo prompt più preciso?

**Consegna:** un documento di 1-2 pagine che ripercorre i passi, include l'output dei comandi di verifica e le risposte alle tre domande finali.

---

## Glossario del modulo

- **Agentico / agente** — Un sistema che, dato un obiettivo, decide ed esegue autonomamente i passaggi intermedi (leggere, agire, osservare, iterare), anziché limitarsi a rispondere.
- **Contesto** — L'insieme di informazioni che il modello ha "davanti" in un dato momento e su cui può ragionare. È ampio ma limitato.
- **REPL / sessione interattiva** — Il ciclo leggi-valuta-mostra in cui scrivi istruzioni e ricevi risposte in tempo reale.
- **Modalità non-interattiva (`-p`)** — Esecuzione di un singolo compito senza entrare nella sessione: esegue, stampa ed esce. Base per scripting e automazioni.
- **Working directory** — La cartella da cui avvii `claude`; definisce il perimetro del progetto su cui lo strumento ragiona.
- **Diff** — Una vista che evidenzia le differenze tra il codice attuale e quello proposto; il punto in cui riveleghi e approvi le modifiche.
- **Installer nativo** — Metodo di installazione raccomandato, autonomo, senza Node.js.
- **CLAUDE.md** — File di istruzioni persistenti che dà a Claude Code contesto stabile sul progetto (approfondito nel Modulo 3).
- **OAuth / chiave API** — I due percorsi di autenticazione: browser+abbonamento per l'uso personale, `ANTHROPIC_API_KEY` per ambienti headless.

---

*Fine del Modulo 1. Nel Modulo 2 entreremo nel workflow quotidiano: comandi essenziali, come scrivere prompt efficaci e come gestire conversazioni lunghe senza perdere il contesto.*
