# Modulo 6 — CI/CD e ambienti remoti

**Corso: Claude Code, dal Basics all'Autonomia**
Durata stimata del modulo: ~1,5 ore · Formato: testo + esercizi scritti
Prerequisiti: Moduli 1-5 completati · Utile avere un repository su GitHub su cui sperimentare

---

## Obiettivi del modulo

Al termine di questo modulo sarai in grado di:

1. Installare e configurare la GitHub Action ufficiale di Claude Code, autenticandoti in modo sicuro.
2. Eseguire Claude Code in container e ambienti sandboxed, capendo i rischi da contenere.
3. Innestare Claude Code in pipeline esistenti per review, test e documentazione.
4. Monitorare costi e consumo in produzione e mettere freni al budget.

Nel Modulo 5 hai imparato a far girare Claude Code senza un umano davanti. Qui lo porti dove quel modo di lavorare serve davvero a un team: nella CI/CD, attivato da una push o da un commento su una PR, dentro ambienti controllati.

---

## 6.1 — Claude Code in GitHub Actions

### La GitHub Action ufficiale

Anthropic pubblica una Action di prima parte, `anthropics/claude-code-action@v1`, che fa girare **l'intero runtime di Claude Code dentro un runner GitHub**. Non è un wrapper attorno a una chiamata API né un semplice commentatore: Claude ha una shell viva, può leggere file, eseguire comandi git, modificare codice, installare dipendenze e persino pushare commit. È un agente che *agisce* sul repository, non uno che si limita a parlarne.

La Action rileva da sola quando attivarsi in base al contesto: risponde alle menzioni `@claude` in commenti di PR e issue, agli assegnamenti di issue, oppure esegue automazioni con un prompt esplicito. Un dettaglio importante di architettura: **il codice resta sull'infrastruttura GitHub**; solo le chiamate al modello vanno al provider di inferenza che scegli.

### Installazione

La via più rapida è dal terminale: dentro una sessione Claude Code, il comando `/install-github-app` ti guida passo passo, installa l'app GitHub, imposta i permessi necessari (Contents, Issues, Pull Requests in lettura/scrittura) e aggiunge il segreto con la chiave. Serve essere amministratori del repository.

In alternativa, la via manuale: installi l'app da `github.com/apps/claude`, concedi i permessi, aggiungi il segreto tra i *Secrets* del repository, e copi un file di workflow YAML in `.github/workflows/`.

### Un workflow minimale (menzione @claude)

```yaml
name: Claude Code
on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
jobs:
  claude:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
      issues: write
    steps:
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

Con questo, chi scrive `@claude ...` in un commento riceve una risposta nel giro di poche decine di secondi. Nota il blocco `permissions`: concedi solo ciò che serve.

### Autenticazione sicura: quattro strade

Questo è il punto su cui si gioca la sicurezza dell'intera integrazione. La Action supporta più backend:

- **Chiave API Anthropic** — un segreto `ANTHROPIC_API_KEY` nei Secrets. Semplice, adatto alla maggior parte dei team.
- **Token OAuth** — un `CLAUDE_CODE_OAUTH_TOKEN` (gli utenti Pro/Max lo generano con `claude setup-token`).
- **Workload Identity Federation (WIF)** — la più elegante: scambia il token OIDC di GitHub Actions con un token Anthropic *a vita breve*. **Non c'è alcuna chiave statica** da creare, conservare o ruotare. Richiede il permesso `id-token: write` nel workflow.
- **Backend cloud (AWS Bedrock / Google Vertex / Microsoft Foundry)** — instradano l'inferenza attraverso i contratti cloud esistenti, con autenticazione OIDC (niente chiavi statiche) e i budget/rate limit già in essere.

> **Perché funziona così.** Una chiave API statica in un segreto è un rischio permanente: se trapela, resta valida finché non te ne accorgi e la ruoti. Un token a vita breve ottenuto via OIDC (WIF o backend cloud) esiste solo per la durata del job e non lascia nulla da rubare. Per ambienti sensibili è la scelta preferita. Regola invariabile: **mai committare chiavi nel repository**, sempre attraverso i Secrets, e preferisci token a vita breve quando puoi.

### Controllare i parametri

Le opzioni CLI si passano tramite `claude_args`, e un `prompt` esplicito guida le automazioni non interattive:

```yaml
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          prompt: "Genera un riassunto dei commit di ieri e delle issue aperte"
          claude_args: "--model opus --max-turns 5"
```

---

## 6.2 — Container e ambienti sandboxed

### Perché isolare

Nel Modulo 5 abbiamo detto che `--dangerously-skip-permissions` va usato solo in ambienti isolati. Qui capiamo *perché* e *come*. Un agente che può eseguire comandi arbitrari è potente ma pericoloso: in un ambiente non presidiato, l'isolamento è ciò che trasforma "potrebbe fare danni irreparabili" in "al massimo rovina un contenitore usa e getta".

### Le forme di isolamento

- **Runner CI effimeri.** Un job GitHub Actions gira su una macchina che nasce e muore col job: è già una sandbox naturale. Anche se Claude fa qualcosa di sbagliato, l'ambiente viene distrutto.
- **Dev container.** Un container di sviluppo con solo gli strumenti necessari e nessun accesso a credenziali di produzione. È l'ambiente raccomandato per far girare agenti autonomi in locale con permessi allargati.
- **Bash sandboxed e allowlist di rete.** Si può limitare cosa la shell può fare e verso quali domini può connettersi. L'ambiente web di Claude Code, per esempio, gira dietro un proxy di sicurezza con allowlist dei domini: le connessioni in uscita non consentite vengono bloccate.

### La regola pratica per gli ambienti non presidiati

Mettendo insieme quanto visto: in CI o in un container, **non passare mai segreti di produzione nell'ambiente dell'agente se non strettamente necessari**, dai il minimo insieme di strumenti, e passa le credenziali a runtime (mai incorporate in un'immagine o in un file versionato). Se l'agente non ha accesso a qualcosa, non può romperlo né esfiltrarlo — ed è la difesa più solida che esista.

---

## 6.3 — Innestare Claude Code in pipeline esistenti

La Action non serve solo a rispondere a `@claude`: brilla quando automatizza compiti ripetitivi del ciclo di vita di una PR. Vediamo i pattern più utili.

### Code review automatica

Il caso d'uso più prezioso. La review è fondamentale ma faticosa: i revisori umani si stancano, scorrono diff lunghi in fretta, mancano casi limite in codice che non conoscono. Un revisore automatico non li sostituisce, ma cattura i problemi ovvi e li segnala subito, così gli umani si concentrano sulle questioni di più alto livello.

```yaml
name: Security Review
on:
  pull_request:
    types: [opened, synchronize]
permissions:
  contents: read
  pull-requests: write
jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          prompt: |
            Revisione focalizzata sulla sicurezza. Controlla:
            - iniezioni SQL, XSS, CSRF
            - bypass di autenticazione/autorizzazione
            - segreti o credenziali nel codice
            Posta i risultati come commenti sulla PR, con severità.
          claude_args: "--max-turns 5"
```

### Revisori paralleli specializzati

Un'idea potente: invece di un unico revisore generico, definisci più job in parallelo — uno per la sicurezza, uno per le prestazioni, uno per i contratti API — ciascuno con un prompt mirato. L'autore della PR riceve feedback da tre "revisori" focalizzati contemporaneamente. Riconosci il pattern del Modulo 5: sono sotto-agenti, qui orchestrati dalla CI.

### CLAUDE.md vale anche in CI

Ricordi il Modulo 3? Il file `CLAUDE.md` viene letto all'inizio di *ogni* sessione, **incluse quelle headless della CI**. È così che imponi standard coerenti a tutte le review automatiche: le regole di sicurezza P0, le convenzioni di stile, i pattern preferiti scritti nel `CLAUDE.md` guidano il revisore automatico esattamente come guiderebbero uno sviluppatore. Un unico posto, applicato ovunque.

### Altri compiti da automatizzare

Lo stesso schema (evento → prompt → azione sulla PR) si applica a: generazione di test per codice nuovo, aggiornamento della documentazione quando cambia un'API, stesura delle release notes, triage delle issue. Ogni compito è importante, ripetitivo e segue schemi che un agente può apprendere.

> **Perché funziona così.** La CI è il posto naturale per l'automazione agentica perché fornisce due cose che il Modulo 5 ha indicato come cruciali: un *ambiente isolato* (il runner effimero) e un *segnale di verifica oggettivo* (i test che passano o falliscono). Sono esattamente le condizioni in cui delegare all'agente è sicuro ed efficace.

---

## 6.4 — Monitorare costi e budget in produzione

Un agente che gira in autonomia per ore o giorni, senza nessuno che guardi, può produrre una bolletta a sorpresa. In produzione, l'osservabilità non è un lusso: è parte del sistema.

### Le due voci di costo

Quando usi la Action, paghi due cose distinte:

1. **Minuti di GitHub Actions** — consumati dal runner.
2. **Token API Anthropic** — l'inferenza vera e propria. Come ordine di grandezza: una review di PR semplice consuma dai 5.000 ai 15.000 token; l'implementazione di una feature può arrivare a 50.000-200.000. Il costo reale dipende dalla dimensione del diff e da quanto contesto del repository viene incluso.

### I freni pratici sui costi

- **Filtra cosa scatena l'agente.** Non far partire una review su ogni PR o ogni file: usa i filtri per percorso (`paths:`) e per tipo di evento. È il singolo freno più efficace.
- **Limita le iterazioni** con `--max-turns`: impedisce a un agente che non converge di bruciare token all'infinito (lo stesso principio del "limite di iterazioni" del Modulo 5).
- **Scegli il modello giusto per il compito.** Un modello leggero per compiti banali, uno potente solo dove serve davvero.
- **Imposta avvisi di budget** sul dashboard del provider e valuta un tetto mensile che metta in pausa il workflow al superamento.

### Osservabilità con OpenTelemetry

Claude Code espone telemetria via **OpenTelemetry** in modo nativo, senza wrapper: puoi tracciare a livello granulare token consumati, costi stimati, attività degli strumenti e salute delle sessioni, ed esportarli verso qualsiasi backend compatibile (Grafana, Datadog, un collector self-hosted).

La telemetria è **opt-in**: non esce nulla finché non la attivi. Si accende con una variabile e almeno un esportatore:

```bash
export CLAUDE_CODE_ENABLE_TELEMETRY=1
export OTEL_METRICS_EXPORTER=otlp
export OTEL_LOGS_EXPORTER=otlp
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
claude
```

Un paio di punti importanti:

- **Governance a livello di team.** Gli amministratori possono configurare le impostazioni OpenTelemetry per tutti gli utenti tramite i *managed settings* (i settings gestiti visti nel Modulo 3), così l'osservabilità non dipende dalla buona volontà del singolo.
- **Attenzione alla privacy.** I log possono contenere dati sensibili: il testo dei prompt può includere codice non ancora pubblicato o, per errore, credenziali. Il logging del contenuto dei prompt è disattivato di default e va abilitato con cautela (`OTEL_LOG_USER_PROMPTS`), instradando gli eventi sensibili verso storage a retention breve.

> **Perché funziona così.** L'osservabilità trasforma l'agente da "scatola nera" a sistema che sai spiegare: cosa ha chiesto di fare, quale policy ha deciso l'azione, quali strumenti sono stati eseguiti, dove ha fallito. È la base non solo per controllare i costi, ma anche per la sicurezza e la conformità — il ponte diretto verso il Modulo 7.

---

## Checklist di fine modulo

- [ ] So installare la Action con `/install-github-app` o manualmente, e so cosa fa il blocco `permissions`.
- [ ] So elencare i quattro backend di autenticazione e spiegare perché un token a vita breve batte una chiave statica.
- [ ] Capisco perché gli ambienti effimeri/sandboxed rendono sicuro l'uso non presidiato.
- [ ] So scrivere un workflow di code review che parte su una PR e posta commenti.
- [ ] So che `CLAUDE.md` guida anche le sessioni CI e perché è utile.
- [ ] Conosco le due voci di costo e almeno tre freni pratici sul budget.
- [ ] So attivare la telemetria OpenTelemetry e conosco le implicazioni di privacy.

---

## Esercizio del Modulo 6

**Obiettivo:** configurare una GitHub Action che usa Claude Code per fare code review automatica su ogni PR.

**Preparazione:** usa un repository di prova su GitHub (uno tuo, o un fork di un progetto di esempio) su cui hai diritti di amministratore.

**Parte 1 — Setup e autenticazione.** Installa la Action (via `/install-github-app` o manualmente). Nella tua consegna, spiega quale metodo di autenticazione hai scelto tra i quattro e *perché*; se hai usato una chiave API, descrivi come la miglioreresti verso un token a vita breve.

**Parte 2 — Workflow di review.** Scrivi un workflow che, all'apertura o all'aggiornamento di una PR, esegua una code review e posti i risultati come commenti. Definisci il blocco `permissions` con il *minimo* necessario e giustifica ogni permesso concesso.

**Parte 3 — Standard di progetto.** Aggiungi (o adatta) un `CLAUDE.md` con almeno tre regole di review a diverse priorità (es. P0 sicurezza, P1 prestazioni, P2 stile). Apri una PR che viola *volutamente* almeno una regola P0 e verifica che il revisore automatico la segnali.

**Parte 4 — Freni sui costi.** Applica almeno due freni sui costi (filtro per percorso o evento, `--max-turns`, scelta del modello) e spiega quale effetto ti aspetti da ciascuno.

**Consegna:** il file di workflow YAML, il `CLAUDE.md`, uno screenshot o trascrizione del commento di review sulla PR "difettosa", e una relazione che risponda a: la review ha colto la violazione P0? I freni sui costi che hai scelto erano adeguati al tuo repository? Cosa cambieresti prima di usarlo su un progetto reale?

---

## Glossario del modulo

- **`anthropics/claude-code-action@v1`** — La GitHub Action ufficiale che esegue l'intero runtime di Claude Code su un runner; il codice resta su GitHub, l'inferenza va al provider scelto.
- **`/install-github-app`** — Comando che automatizza installazione app, permessi e segreti per la Action.
- **`permissions` (workflow)** — Blocco che concede alla Action gli accessi (contents, pull-requests, issues, id-token); da tenere al minimo.
- **`ANTHROPIC_API_KEY` / `CLAUDE_CODE_OAUTH_TOKEN`** — Segreti per l'autenticazione via chiave API o token OAuth.
- **Workload Identity Federation (WIF)** — Scambia il token OIDC di GitHub con un token Anthropic a vita breve; nessuna chiave statica. Richiede `id-token: write`.
- **Backend cloud (Bedrock / Vertex / Foundry)** — Instradano l'inferenza sui contratti cloud esistenti, con OIDC e budget già in essere.
- **`claude_args` / `prompt`** — Opzioni CLI (es. `--model`, `--max-turns`) e prompt esplicito per le automazioni.
- **Dev container / runner effimero** — Ambienti isolati che rendono sicuro l'uso non presidiato dell'agente.
- **`--max-turns`** — Limite di iterazioni per contenere costi e loop non convergenti.
- **OpenTelemetry (OTel)** — Telemetria nativa e opt-in di Claude Code per tracciare token, costi, attività e salute delle sessioni; esportabile a backend esterni.
- **`CLAUDE_CODE_ENABLE_TELEMETRY`** — Variabile che attiva la telemetria (disattivata di default).
- **Managed settings** — Configurazione gestita a livello di organizzazione, anche per la telemetria (vedi Modulo 3).

---

*Fine del Modulo 6. Nel Modulo 7, l'ultimo, tiriamo le fila di tutto il corso attorno al tema che è riaffiorato in ogni modulo: sicurezza, permessi e best practice per usare Claude Code in modo responsabile, da soli e in team.*
