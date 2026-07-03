# Modulo 5 — Agenti e automazioni multi-step

**Corso: Claude Code, dal Basics all'Autonomia**
Durata stimata del modulo: ~2 ore · Formato: testo + esercizi scritti
Prerequisiti: Moduli 1-4 completati · Per la parte pratica servono dimestichezza con la shell e Node.js 18+

---

## Obiettivi del modulo

Al termine di questo modulo sarai in grado di:

1. Spiegare cos'è un agente e descrivere il loop percezione → azione → osservazione.
2. Usare la modalità headless per far eseguire compiti a Claude Code da script, cron e pipeline.
3. Delegare lavoro a sotto-agenti isolati, capendo quando conviene e quando no.
4. Progettare un agente iterativo che scrive codice, lo verifica con i test e si autocorregge.

Fin qui Claude Code ha lavorato con te, un passo alla volta. Questo modulo lo trasforma in qualcosa che lavora *al posto tuo*, in autonomia e a volte in parallelo. È il salto concettuale più grande del corso.

---

## 5.1 — Cos'è un agente

### La definizione operativa

Abbiamo usato la parola "agente" fin dal Modulo 1. Ora la rendiamo precisa. Un agente è un sistema che, dato un obiettivo:

- ha accesso a un insieme di **strumenti** (leggere file, eseguire comandi, chiamare tool MCP…);
- **decide da solo** quali strumenti usare, quando e in che ordine;
- **decide da solo quando ha finito**.

Claude Code *è* un agente in questo senso. Non è un autocompletamento e non è una chat che risponde e si ferma: è un sistema che porta avanti un compito prendendo decisioni intermedie.

### Il loop fondamentale

Sotto ogni comportamento agentico c'è sempre lo stesso ciclo, che avevamo già intravisto:

1. **Percezione** — l'agente osserva lo stato: legge file, guarda l'output di un test, controlla un diff.
2. **Azione** — sulla base di ciò che ha percepito, compie un'azione con uno strumento.
3. **Osservazione** — guarda il risultato dell'azione (il test è passato? il comando ha dato errore?).
4. **Iterazione** — usa quell'osservazione come nuova percezione e ricomincia, finché l'obiettivo non è raggiunto.

> **Perché funziona così.** È lo stesso ciclo con cui lavora un essere umano che debugga: guardi, provi qualcosa, osservi cosa succede, riprovi. La potenza di un agente non sta in una singola risposta brillante, ma nella capacità di *chiudere il loop* — di usare il risultato di un'azione per decidere la successiva. Tenere a mente questo ciclo ti aiuta a capire ogni pattern avanzato del modulo: sono tutti modi diversi di dare forma a questo loop.

### Tre modi in cui Claude Code è "agente"

Il termine è sovraccarico, quindi distinguiamo tre livelli che incontreremo:

- **La sessione principale** è già un agente: Claude decide autonomamente quali strumenti usare per il tuo compito.
- **La modalità headless** è lo stesso agente senza interfaccia interattiva, adatto a script e automazioni (sezione 5.2).
- **I sotto-agenti** sono agenti *figli* che la sessione principale lancia per compiti isolati o paralleli (sezione 5.3).

---

## 5.2 — Modalità headless e orchestrazione da script

### Cos'è

La modalità headless è Claude Code senza interfaccia: aggiungi il flag `-p` (o `--print`) a un comando `claude`, gli passi un prompt, e lui esegue **lo stesso loop di agente** — legge file, esegue comandi, usa strumenti — poi stampa il risultato ed esce. È esattamente ciò che rende Claude Code *scriptabile*.

```bash
claude -p "Elenca tutte le funzioni prive di docstring" > da_documentare.txt
```

È pensata per tre luoghi dove nessun umano può stare a cliccare "approva": **script di shell, job schedulati (cron), pipeline CI**.

### I formati di output

Il flag `--output-format` decide la forma del risultato:

- `text` (default) — testo semplice, per leggere o reindirizzare in un file.
- `json` — il risultato *più metadati* (identificatore di sessione, costi, ecc.). È quello che usi quando l'output deve essere elaborato da un altro programma.
- `stream-json` — i messaggi in streaming man mano che arrivano, utile per interfacce che mostrano l'avanzamento in tempo reale.

```bash
claude -p "Analizza questi errori" --output-format json --allowedTools "Bash,Read"
```

### Comporre con la shell

Come ogni buon comando Unix, headless legge da `stdin` e scrive su `stdout`, quindi si incatena con le pipe (idea già vista nel Modulo 2, qui portata a regime):

```bash
gh pr diff 123 | claude -p \
  --append-system-prompt "Sei un ingegnere della sicurezza" \
  --output-format json \
  --allowedTools "Read,Grep" > audit.json
```

Puoi anche **concatenare più passi** riprendendo la stessa sessione tramite il suo identificatore:

```bash
session_id=$(claude -p "Avvia la review" --output-format json | jq -r '.session_id')
claude --resume "$session_id" -p "Ora controlla la conformità"
claude --resume "$session_id" -p "Genera il riepilogo finale"
```

### I permessi in modalità non-presidiata

Qui c'è un nodo di sicurezza importante. In modalità interattiva Claude si ferma a chiederti conferma prima di certe azioni (eseguire un comando, modificare un file). In headless, quella richiesta bloccherebbe tutto all'infinito, perché non c'è nessuno a rispondere. Hai due strade:

- **Pre-autorizzare** con `--allowedTools` (elenchi esplicitamente gli strumenti concessi) e/o `--permission-mode`. È l'approccio corretto: dai il minimo indispensabile.
- **`--dangerously-skip-permissions`** salta *tutte* le richieste. Rimuove le protezioni che esistono per un buon motivo, e come dice il nome è pericoloso.

> **La regola d'oro dell'automazione.** Progetta i prompt in modo che *non abbiano bisogno* di permessi pericolosi: preferisci operazioni in sola lettura e output "in staging" (proposte da rivedere) invece di modifiche dirette. Se devi davvero usare `--dangerously-skip-permissions`, fallo **solo** in ambienti isolati (container, runner CI, repository sandbox), con prompt ben collaudati, e inizia sempre da operazioni di sola lettura finché non ti fidi del comportamento. Torneremo sui permessi in modo sistematico nel Modulo 7.

### CLI o SDK?

La modalità headless (`claude -p`) è perfetta per script e pipeline. Ma se stai costruendo un'automazione *dentro un tuo programma* — un orchestratore, un servizio — esiste il **Claude Agent SDK** (Python e TypeScript), che incapsula lo stesso motore come libreria. Regola pratica: shell/cron/CI → CLI headless; applicazione tua che deve integrare l'agente come componente → SDK.

---

## 5.3 — Sotto-agenti: isolamento e parallelismo

### Il problema che risolvono

Immagina una lunga sessione di refactoring: Claude ha letto 40 file, riassunto due documenti di architettura, e sta scrivendo uno script di migrazione. Gli chiedi "gia che ci sei, controlla se qualcuno di questi tocca la pipeline di autenticazione", e vedi il contesto gonfiarsi oltre il 70%. Due prompt dopo, parte l'auto-compattazione e hai perso il filo.

Questo è il problema che i sotto-agenti risolvono. Invece di riversare ogni deviazione nella stessa conversazione, **deleghi la digressione a un'istanza figlia** con un proprio contesto, i propri strumenti e il proprio modello. La sessione principale resta concentrata sul lavoro che conta.

### Come funzionano

Un sotto-agente è una *sessione Claude separata*, lanciata dalla sessione principale tramite lo strumento apposito (il Task/Agent tool). Ha:

- il **proprio contesto** (una finestra tutta sua);
- un **system prompt su misura**;
- una **lista di strumenti ristretta**;
- **permessi indipendenti**.

Il flusso è: il genitore delega → il figlio lavora *in isolamento* → al genitore torna **solo il riassunto finale**. Per quanto cresca l'output intermedio del figlio, il contesto del genitore non si intasa.

> **La metafora.** Pensa alla sessione principale come al capo progetto e al sotto-agente come a un consulente chiamato per un unico compito circoscritto. Un "revisore di codice" non ha bisogno di tutto il contesto del progetto: gli bastano una breve consegna, un set di strumenti in sola lettura e un formato di output chiaro. Meno rumore, comportamento più affidabile sul compito specifico.

### I due vantaggi

1. **Gestione del contesto** — l'output voluminoso resta confinato nel figlio; il genitore riceve solo l'essenziale.
2. **Parallelismo** — più sotto-agenti possono lavorare *contemporaneamente* su parti diverse (es. rivedere tre moduli in parallelo).

### Definirli

Ci sono sotto-agenti **integrati** pronti all'uso — tra cui *Explore* (agente veloce in sola lettura per cercare e analizzare la codebase), *Plan* e uno *general-purpose*. Se il tuo lavoro rientra in uno di questi, usalo.

Per i casi che non rientrano, definisci i tuoi: un file markdown in `.claude/agents/` (progetto) o `~/.claude/agents/` (utente), con un blocco YAML in cima (nome, descrizione, strumenti concessi, modello…) e il corpo che diventa il system prompt del sotto-agente.

```markdown
---
name: code-reviewer
description: Revisore esperto. Da usare subito dopo aver scritto o modificato codice.
tools: Read, Grep, Glob, Bash
model: inherit
---
Sei un revisore senior che garantisce alti standard di qualità e sicurezza.
Quando vieni invocato:
1. Esegui `git diff` per vedere le modifiche recenti.
2. Concentrati sui file modificati.
3. Segnala problemi di qualità, sicurezza e manutenibilità, con priorità.
```

Li gestisci con il comando `/agents` (che apre un'interfaccia con l'elenco e i sotto-agenti in esecuzione) o `claude agents` da shell. Puoi assegnare a ciascuno un modello diverso: un compito banale a un modello leggero, uno complesso a uno potente.

### Il compromesso da conoscere

Ogni invocazione di un sotto-agente crea un'**istanza fresca senza memoria** delle esecuzioni precedenti, a meno che tu non abiliti esplicitamente una memoria persistente. Per una ricerca "usa e getta" è proprio il vantaggio (nessun residuo). Per un contesto continuativo, devi progettare di conseguenza.

Un'ultima nota di scala: le orchestrazioni più spinte possono coinvolgere moltissimi sotto-agenti in parallelo (fino a un tetto dell'ordine del migliaio nelle configurazioni di workflow più recenti). Non è il punto di partenza, ma dà il senso di quanto in là si possa arrivare.

---

## 5.4 — Pattern avanzato: l'agente che si autocorregge

Mettiamo insieme headless, loop e verifica automatica nel pattern più utile in assoluto: un agente che scrive codice, lo mette alla prova con i test, e itera finché non funziona.

### L'intuizione

Una singola passata raramente produce codice pronto per la produzione su una feature non banale. La soluzione non è un prompt più intelligente, ma **chiudere il loop con una verifica oggettiva**: l'agente agisce, qualcosa di *deterministico* (i test, il linter) valuta il risultato, e i fallimenti tornano come input per il tentativo successivo. È il ciclo percezione → azione → osservazione della sezione 5.1, reso automatico.

### Lo scheletro dell'orchestratore

Un orchestratore (per esempio in Node.js) lancia Claude Code in headless e ripete il ciclo:

```
1. Costruisci il prompt: includi l'albero dei file, i diff recenti, l'output dei test.
2. Esegui:  claude --print --output-format json --allowedTools "..."  con quel prompt.
3. Valida:  lancia la suite di test / il linter.
4. Se fallisce: prendi gli errori, mettili nel prompt successivo, torna al passo 2.
5. Se passa (o superi il limite di iterazioni): esci.
```

Tre elementi rendono questo pattern robusto, e vale la pena progettarli fin dall'inizio:

- **Limite di iterazioni.** Senza un tetto, un agente che non converge cicla all'infinito (bruciando tempo e budget). Fissa un massimo (es. 5 tentativi) e fermati.
- **Checkpoint e rollback.** Prima di ogni iterazione, salva lo stato (per esempio con `git stash`/commit temporanei) così da poter tornare indietro se un tentativo rompe qualcosa. Verifica che la logica di rollback funzioni *prima* di affidartici.
- **Permessi minimi.** Passa in `--allowedTools` solo gli strumenti necessari, verificando i nomi esatti; non dare accesso a ciò che l'agente non deve toccare.

### Il legame con il TDD

Questo pattern è il Test-Driven Development potenziato: i test diventano il *giudice automatico* dell'agente. Un flusso tipico: prima si scrivono (o si fanno scrivere) i test a partire dai requisiti, poi l'agente implementa finché tutti i test passano. Il vantaggio è che la definizione di "fatto" non è un'opinione del modello, ma un criterio verificabile.

### Dove funziona bene (e dove no)

Gli agenti autonomi rendono al meglio su compiti *ben specificati con criteri di accettazione chiari*: feature con requisiti precisi, bug con passi di riproduzione noti, generazione di boilerplate, migrazioni con regole di trasformazione definite. Rendono male su compiti ambigui, dove manca un criterio oggettivo di successo — perché lì il loop non ha modo di "sapere" se sta migliorando.

> **Perché funziona così.** Un agente autonomo è affidabile quanto è affidabile il suo *segnale di verifica*. Se hai un test che dice inequivocabilmente "giusto/sbagliato", puoi lasciarlo iterare da solo. Se il criterio è vago ("rendi l'interfaccia più bella"), l'autonomia non aiuta: serve un umano nel loop. Progettare buone verifiche è più importante che progettare buoni prompt.

---

## Checklist di fine modulo

- [ ] So definire un agente in termini di strumenti + decisione autonoma + criterio di completamento.
- [ ] So descrivere il loop percezione → azione → osservazione e riconoscerlo nei pattern avanzati.
- [ ] So lanciare un compito in headless con `-p`, scegliere `--output-format` e concatenare sessioni.
- [ ] So perché e come pre-autorizzare gli strumenti invece di usare `--dangerously-skip-permissions`.
- [ ] So spiegare cosa isola un sotto-agente e i suoi due vantaggi (contesto, parallelismo).
- [ ] So definire un sotto-agente con un file in `.claude/agents/`.
- [ ] So progettare un loop iterativo con verifica automatica, limite di iterazioni e rollback.
- [ ] So dire quando un compito è adatto all'autonomia e quando serve un umano nel loop.

---

## Esercizio del Modulo 5

**Obiettivo:** costruire una pipeline agente che, dato un file di requisiti in markdown, genera il codice, scrive i test e produce un report di copertura.

**Preparazione:** scrivi un file `requisiti.md` che descrive una piccola funzionalità con criteri di accettazione chiari e verificabili (esempio: "una funzione `slugify(testo)` che trasforma una stringa in uno slug URL-safe; deve gestire accenti, spazi multipli e stringa vuota"). I criteri chiari sono metà del lavoro: senza di essi, l'agente non ha un segnale di verifica.

**Parte 1 — Progettazione del loop.** Prima di scrivere codice, disegna a parole il tuo loop: quali passi, quale verifica oggettiva a ogni giro, quale limite di iterazioni, quale strategia di rollback. Indica quali strumenti concederai in `--allowedTools` e perché.

**Parte 2 — Implementazione.** Costruisci un orchestratore (shell script o Node.js) che:
1. legge `requisiti.md`;
2. lancia Claude Code in headless (`--print --output-format json`) per generare l'implementazione;
3. lancia un secondo passo per generare i test a partire dai requisiti;
4. esegue i test e la copertura;
5. se i test falliscono, ricicla gli errori nel prompt successivo (con un limite di iterazioni);
6. produce un report di copertura finale.

**Parte 3 — Sotto-agente (facoltativo ma consigliato).** Aggiungi un sotto-agente "revisore" (`.claude/agents/`) che, a test verdi, esamina il codice generato e produce un breve report di qualità in sola lettura. Motiva perché ha senso isolarlo dal loop principale.

**Consegna:** il file `requisiti.md`, il codice dell'orchestratore, il report di copertura finale, e una relazione che risponda a:
- quante iterazioni sono servite? cosa ha fatto convergere (o divergere) il loop?
- il criterio di verifica scelto era abbastanza oggettivo? Se no, come lo miglioreresti?
- in quale punto ti sei sentito a disagio a lasciar decidere l'agente da solo, e perché?

---

## Glossario del modulo

- **Agente** — Sistema che, dato un obiettivo, sceglie autonomamente strumenti e azioni e decide quando ha finito.
- **Loop percezione → azione → osservazione** — Il ciclo fondamentale di ogni comportamento agentico: osservare lo stato, agire, valutare il risultato, iterare.
- **Modalità headless (`-p` / `--print`)** — Esecuzione non-interattiva dello stesso loop di agente; stampa il risultato ed esce. Base per script, cron e CI.
- **`--output-format`** — `text` (default), `json` (risultato + metadati), `stream-json` (messaggi in streaming).
- **`--allowedTools` / `--permission-mode`** — Pre-autorizzazione degli strumenti per le esecuzioni non presidiate.
- **`--dangerously-skip-permissions`** — Salta tutte le richieste di conferma; da usare solo in ambienti isolati e con prompt collaudati.
- **Claude Agent SDK** — Libreria (Python/TypeScript) che incapsula lo stesso motore, per integrare l'agente in un tuo programma.
- **Sotto-agente** — Sessione Claude figlia con contesto, strumenti e permessi propri, lanciata dal genitore per compiti isolati o paralleli; restituisce solo un riassunto.
- **`.claude/agents/`** — Cartella dove si definiscono i sotto-agenti (file markdown con frontmatter YAML + system prompt).
- **Explore / Plan / general-purpose** — Sotto-agenti integrati pronti all'uso (Explore è in sola lettura, ottimizzato per esplorare la codebase).
- **Loop iterativo con verifica** — Pattern in cui l'agente agisce e un controllo deterministico (test, linter) valuta il risultato, che rientra come input; richiede limite di iterazioni e rollback.

---

*Fine del Modulo 5. Nel Modulo 6 portiamo l'agente headless dove serve davvero in un team: dentro le pipeline CI/CD e gli ambienti remoti, con autenticazione sicura e controllo dei costi.*
