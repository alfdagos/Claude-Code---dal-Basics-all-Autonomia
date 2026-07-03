# Modulo 2 — Workflow quotidiano

**Corso: Claude Code, dal Basics all'Autonomia**
Durata stimata del modulo: ~1,5 ore · Formato: testo + esercizi scritti
Prerequisito: Modulo 1 completato (Claude Code installato, autenticato, prima sessione fatta)

---

## Obiettivi del modulo

Al termine di questo modulo sarai in grado di:

1. Usare i comandi slash essenziali per governare una sessione.
2. Scrivere prompt che producono risultati precisi al primo colpo, invece di lunghe correzioni.
3. Riconoscere quando il contesto si sta "degradando" e gestirlo con gli strumenti giusti.
4. Passare dalla modalità interattiva a quella non-interattiva per scripting e automazioni leggere.

Se nel Modulo 1 hai imparato *cos'è* Claude Code, qui impari a *lavorarci ogni giorno* senza sprecare tempo, contesto e budget.

---

## 2.1 — Comandi essenziali e slash commands

Dentro una sessione ci sono tre livelli di controllo, e conviene tenerli distinti fin da subito perché agiscono in momenti diversi.

- I **flag da riga di comando** configurano la sessione *prima* che parta (es. `claude --model ...`, `claude --continue`).
- Le **scorciatoie da tastiera** gestiscono le interruzioni *in tempo reale* (es. `Esc` per fermare, `Esc` due volte per tornare indietro).
- I **comandi slash** danno controllo fine *mentre sei dentro* la sessione: si scrivono nel prompt, iniziano con `/` ed eseguono subito.

Per scoprirli tutti, dentro una sessione basta digitare `/` e scorrere l'elenco. Ecco quelli che userai davvero, raggruppati per funzione.

### Gestione del contesto

- `/context` — mostra quanto contesto stai usando in tempo reale. È il tuo cruscotto: imparerai a guardarlo spesso.
- `/compact` — riassume la conversazione fin qui e ne sostituisce la parte vecchia con il riassunto (approfondito nella sezione 2.3).
- `/clear` — azzera la conversazione e riparte da zero.

### Pianificazione e revisione

- `/plan` — attiva la *Plan Mode*: Claude analizza in sola lettura e propone una strategia prima di toccare qualcosa. Utile prima di refactoring o modifiche architetturali. (In alternativa, `Shift+Tab`.)
- `/diff` — mostra le modifiche prima di confermarle.
- `/rewind` — torna a uno stato precedente della conversazione, "annullando" un percorso sbagliato (anche con `Esc` due volte).

### Costi e prestazioni

- `/usage` — mostra consumo e costi della sessione (nelle versioni recenti `/cost` è un alias di questo).
- `/model` — cambia il modello (per esempio un modello più leggero per compiti banali, uno più potente per problemi complessi).
- `/effort` — regola la profondità del ragionamento.

### Navigazione tra sessioni

- `/resume` — riprende una sessione precedente da un elenco (anche `claude --resume` da terminale, o `claude --continue` per l'ultima).
- `/export` — salva la sessione, utile prima di iniziarne una nuova o per passare il lavoro a qualcun altro.

> **Perché funziona così.** Non devi memorizzare tutto. La cosa importante è capire che questi comandi risolvono problemi *specifici* che compaiono man mano che le sessioni si allungano. Conoscere il loro nome significa saper "raggiungere l'attrezzo giusto" nel momento in cui serve, invece di combattere con lo strumento.

---

## 2.2 — Come scrivere prompt efficaci per il codice

Questa è la competenza che separa chi si lamenta che "l'AI non capisce" da chi ottiene ottimi risultati. La buona notizia è che si impara con poche regole solide.

### Principio 1 — Sii specifico su *cosa* e *dove*

Ricordi dal Modulo 1 che Claude Code esplora il progetto invece di vederlo tutto? Un prompt vago lo costringe a indovinare *dove* guardare; un prompt preciso restringe lo spazio di ricerca.

- Vago: *"Sistema il bug del login."*
- Preciso: *"Nel file `auth/login.js`, la funzione `validateSession` restituisce `true` anche quando il token è scaduto. Correggi il controllo della scadenza."*

Il secondo prompt indica il file, la funzione, il sintomo e l'obiettivo. Non stai facendo il lavoro di Claude: stai eliminando l'ambiguità.

### Principio 2 — Fornisci il contesto che Claude non può dedurre

Claude vede il codice, ma non ha in testa i tuoi vincoli impliciti: "questo modulo deve restare compatibile con Node 18", "non toccare l'API pubblica", "seguiamo lo stile funzionale, niente classi". Se un vincolo conta, dillo. (Nel Modulo 3 vedremo come rendere permanenti questi vincoli con `CLAUDE.md`, così da non ripeterli ogni volta.)

### Principio 3 — Un obiettivo per volta

Un prompt che chiede cinque cose diverse produce spesso un risultato mediocre su tutte e cinque. Meglio una catena di richieste focalizzate: prima il refactor, poi i test, poi la documentazione. Ogni passo costruisce sul precedente e resta rivedibile.

### Principio 4 — Chiedi il piano prima dell'azione, quando la posta è alta

Per modifiche rischiose o ampie, chiedi prima una strategia (o attiva la Plan Mode). Rivedere un piano in linguaggio naturale costa pochi secondi; disfare venti modifiche sbagliate costa molto di più.

### Principio 5 — Dai feedback correttivo, non solo "non va"

Se un tentativo fallisce, la reazione peggiore è *"non funziona, riprova"*: Claude non sa *perché* e rischia di ripetere l'errore. La reazione efficace spiega la causa: *"L'approccio A non va perché la libreria X non è disponibile in produzione. Procedi con l'approccio B."* Il feedback che include il *perché* impedisce a Claude di ricadere nello stesso errore.

> **Perché funziona così.** Vale ancora la metafora dello sviluppatore junior veloce del Modulo 1. A un collega non diresti mai "fai una cosa" e basta: gli daresti il file, il vincolo, l'obiettivo e — se sbaglia — il motivo. Con Claude Code è identico. La qualità del prompt è la qualità dell'input a un collaboratore, non l'incantesimo giusto da azzeccare.

---

## 2.3 — Gestire conversazioni lunghe: contesto e compattazione

Qui affrontiamo il problema più sottovalutato dai principianti, e quello che più spesso spiega un calo di qualità apparentemente inspiegabile.

### Il fenomeno: il contesto si "degrada"

Il contesto di una sessione è la sua memoria di lavoro: contiene il prompt di sistema, l'eventuale `CLAUDE.md`, la cronologia della conversazione e i risultati degli strumenti (file letti, output di comandi). Questa memoria è ampia — dell'ordine delle centinaia di migliaia di token — ma **non infinita**.

Il punto controintuitivo: la qualità delle risposte peggiora *prima* di raggiungere il limite, non solo quando lo si tocca. Man mano che il contesto si riempie, Claude fatica a tenere insieme le informazioni iniziali (la struttura che gli avevi descritto, i vincoli che avevi posto). Questo fenomeno viene spesso chiamato *context rot*: più a lungo la conversazione va avanti accumulando materiale irrilevante, più le risposte si annacquano.

### I quattro attrezzi (e quando usarli)

Al termine di ogni task hai fondamentalmente cinque strade. Continuare è la più naturale; le altre quattro *sono* la gestione del contesto:

1. **Continua** — semplicemente manda l'istruzione successiva. Ideale quando i task sono strettamente collegati (es. scrivere i test subito dopo aver implementato una funzione): file e decisioni restano già in contesto, niente da ricaricare. Il rischio è continuare *anche quando il task è cambiato*, gonfiando inutilmente il contesto.

2. **`/compact`** — Claude riassume la conversazione e sostituisce lo storico con la sintesi, restando nella stessa sessione. Puoi passargli istruzioni su cosa preservare (es. *"mantieni i pattern di gestione degli errori"*). Regola pratica: compatta quando l'uso del contesto supera il 60-70%; farlo troppo presto (30-40%) è inutile e perde sfumature ancora rilevanti.

3. **`/clear`** — cancella tutto e riparte. La differenza chiave rispetto a `/compact` è che *decidi tu* cosa portare avanti: scrivi a mano un riassunto ("sto rifattorizzando il middleware di autenticazione, i vincoli sono X, i file rilevanti A e B, l'approccio Y è già stato scartato") e lo passi alla nuova sessione. È più laborioso, ma dà il contesto di qualità più alta. Perfetto quando cambi task o quando un debug si è trascinato accumulando rumore.

4. **`/rewind`** — torna indietro a uno stato precedente. È l'attrezzo migliore quando un tentativo è *fallito*: invece di aggiungere "non ha funzionato, prova B" (che lascia i resti del fallimento in contesto), torni al punto giusto e re-imposti la richiesta pulita, includendo il *perché* del fallimento.

5. **Delegare a un sotto-agente** — Claude può lanciare un agente interno con un proprio contesto dedicato: per quanto cresca l'output intermedio, al contesto principale torna solo il risultato finale. È un anticipo del Modulo 5; per ora ti basti sapere che è un modo elegante per non intasare la conversazione principale.

### La compattazione automatica

Non devi fare tutto a mano: quando il contesto si avvicina al limite, Claude Code attiva da solo la compattazione (vedrai un messaggio che indica che sta riassumendo). Funziona, ma è più lenta e può interrompere un task a metà. La compattazione *manuale*, fatta al momento giusto, produce riassunti più accurati perché puoi dire tu cosa preservare.

> **Il pattern "aggiorna CLAUDE.md prima di clear".** Dato che `/clear` cancella la memoria, un'ottima abitudine è scrivere lo stato di avanzamento o la logica complessa nel file `CLAUDE.md` *prima* di azzerare. Così la nuova sessione eredita la "memoria di lavoro" dal file. Lo riprenderemo nel Modulo 3.

---

## 2.4 — Modalità interattiva vs. non-interattiva

Fin qui abbiamo lavorato dentro la sessione interattiva. Ma Claude Code può anche eseguire un singolo compito e uscire — ed è questa la porta d'ingresso verso automazioni e agenti.

### La modalità `-p` (print)

Con il flag `-p` (o `--print`) dai un compito, ottieni il risultato, e il comando termina:

```bash
claude -p "Leggi test.js e spiega cosa fa"
```

Nessuna sessione interattiva: esegue, stampa, esce. È la base per scripting e domande rapide da terminale.

### Comporre con la shell (pipe)

Trattando Claude Code come un normale comando Unix, puoi collegarlo ad altri con le pipe. Per esempio, passargli l'output di un altro comando come input da analizzare:

```bash
git diff | claude -p "Riassumi queste modifiche in 3 punti"
```

Questo apre un mondo: log da spiegare, output di test da interpretare, file da trasformare al volo. È lo stesso principio che nel Modulo 6 useremo dentro le pipeline CI/CD.

### Riprendere una sessione

Due flag utili al confine tra interattivo e automazione:

- `claude --continue` — riprende l'ultima sessione.
- `claude --resume` — apre un selettore per scegliere quale sessione precedente riprendere (puoi anche puntare a un ID/nome specifico).

> **Perché funziona così.** La stessa capacità — "dammi un obiettivo, io lo eseguo" — assume due vestiti: interattivo quando vuoi supervisionare passo passo, non-interattivo quando vuoi incorporare Claude Code in uno script o in una pipeline. Riconoscere che è lo *stesso* motore in due modalità ti evita di imparare due strumenti diversi.

---

## Checklist di fine modulo

- [ ] So elencare almeno un comando slash per ciascuna categoria: contesto, pianificazione, costi, navigazione.
- [ ] So riscrivere un prompt vago rendendolo specifico su file, sintomo, vincoli e obiettivo.
- [ ] So spiegare cos'è il *context rot* e perché la qualità cala prima del limite.
- [ ] So scegliere tra `/compact`, `/clear` e `/rewind` in base alla situazione.
- [ ] So dare un feedback correttivo che include il *perché* di un fallimento.
- [ ] Ho eseguito almeno un comando in modalità `-p` e uno con una pipe.

---

## Esercizio del Modulo 2

**Obiettivo:** risolvere 3 bug reali usando solo Claude Code, con vincoli di prompt progressivamente più stretti — per allenare la precisione.

**Preparazione:** parti da un progetto con almeno tre bug noti. Puoi usare un tuo progetto, oppure introdurre di proposito tre difetti in un progetto di esempio (es. un controllo invertito, una variabile non inizializzata, una gestione di errore mancante).

**Svolgimento — tre round con vincoli crescenti:**

1. **Bug 1 — prompt libero.** Descrivi il problema come ti viene naturale. Annota il prompt, quanti scambi sono serviti e la qualità del risultato.
2. **Bug 2 — prompt strutturato.** Questa volta il prompt *deve* contenere: file, sintomo osservato, comportamento atteso, ed eventuali vincoli. Confronta il numero di scambi con il round 1.
3. **Bug 3 — prompt con piano.** Prima chiedi solo un piano (Plan Mode o richiesta esplicita del piano), rivedilo, poi autorizza l'esecuzione. Annota se il piano ti ha fatto notare qualcosa che avresti sbagliato.

**In più — gestione del contesto:** a un certo punto della sessione, guarda `/context`. Se supera il 60%, esegui un `/compact` con un'istruzione su cosa preservare, e descrivi cosa è cambiato nel comportamento successivo.

**Consegna:** un documento di 2 pagine con i tre prompt (nelle versioni finali usate), il confronto sul numero di scambi tra i round, e una breve riflessione: *come è cambiata la precisione del risultato passando da prompt liberi a prompt strutturati?*

---

## Glossario del modulo

- **Comando slash** — Comando digitato dentro la sessione, inizia con `/`, esegue subito (es. `/compact`, `/context`).
- **Flag CLI** — Opzione passata all'avvio da terminale (es. `--print`, `--continue`); configura la sessione prima che parta.
- **Plan Mode** — Modalità di sola lettura in cui Claude propone una strategia prima di modificare il codice (`/plan` o `Shift+Tab`).
- **Context rot** — Degrado progressivo della qualità delle risposte man mano che il contesto si riempie di materiale, anche prima del limite.
- **Compattazione (`/compact`)** — Riassunto della conversazione che sostituisce lo storico, riducendo l'occupazione del contesto nella stessa sessione.
- **`/clear` vs `/compact`** — `/clear` azzera e riparte (tu decidi cosa riportare); `/compact` riassume automaticamente e prosegue.
- **`/rewind`** — Ritorno a uno stato precedente della conversazione; ideale dopo un tentativo fallito.
- **Modalità `-p` / `--print`** — Esecuzione non-interattiva di un singolo compito: esegue, stampa, esce.
- **Pipe** — Meccanismo della shell per passare l'output di un comando come input a `claude`.
- **`--continue` / `--resume`** — Flag per riprendere rispettivamente l'ultima sessione o una scelta da elenco.

---

*Fine del Modulo 2. Nel Modulo 3 renderemo permanente tutto ciò che finora abbiamo dovuto ripetere: convenzioni, vincoli e istruzioni di progetto, tramite il file `CLAUDE.md`, i settings e i hooks.*
