# Modulo 3 — Configurazione avanzata

**Corso: Claude Code, dal Basics all'Autonomia**
Durata stimata del modulo: ~1,5 ore · Formato: testo + esercizi scritti
Prerequisito: Moduli 1 e 2 completati

---

## Obiettivi del modulo

Al termine di questo modulo sarai in grado di:

1. Scrivere un file `CLAUDE.md` efficace e sapere a quale livello (personale, progetto, team) collocare ogni regola.
2. Configurare il comportamento di Claude Code tramite i file di settings e le variabili d'ambiente.
3. Usare gli hooks per trasformare regole *consigliate* in regole *applicate*.
4. Capire dove si collocano i server MCP nella configurazione (in vista del Modulo 4).

Nel Modulo 2 hai dovuto ripetere a ogni sessione i tuoi vincoli ("usa lo stile funzionale", "i test si lanciano con `npm test`"). Questo modulo insegna a scriverli una volta sola e non pensarci più.

---

## 3.1 — Il modello mentale: quattro livelli di controllo

Prima di toccare qualsiasi file, fissa questo schema. Claude Code offre quattro modi di influenzare il suo comportamento, ordinati dal più "morbido" al più "rigido":

1. **CLAUDE.md** — istruzioni che *scrivi tu*, in linguaggio naturale. Consultive: Claude le legge e di solito le segue, ma le interpreta.
2. **Rules** — come CLAUDE.md, ma caricate *condizionalmente* (solo quando si lavora su certi file). Sempre linguaggio naturale.
3. **Memory (auto-memoria)** — note che *Claude scrive da solo* imparando dalle tue correzioni e preferenze. Conoscenza dinamica, non policy a lungo termine.
4. **Hooks** — non sono più linguaggio naturale: sono *script* che scattano su eventi. Non vengono "interpretati", vengono *eseguiti*. Sono l'unico livello con cui puoi *garantire* un comportamento.

> **Perché funziona così.** I primi tre livelli sono guida in linguaggio naturale: efficaci, ma mai affidabili al 100%, perché il modello prima interpreta e poi agisce. Quando una regola è troppo importante per essere "di solito seguita" — per esempio *"non committare mai segreti"* — devi salire di livello fino agli hooks, dove il rispetto della regola non dipende più da una decisione del modello. Tienilo a mente: **CLAUDE.md consiglia, gli hooks impongono.**

Il resto del modulo percorre questi livelli uno per uno.

---

## 3.2 — CLAUDE.md: la memoria persistente del progetto

### Cos'è e come nasce

`CLAUDE.md` è un file markdown che dà a Claude istruzioni persistenti: convenzioni di stile, come si lanciano i test, cosa non toccare, il contesto di dominio. Viene caricato all'inizio di *ogni* conversazione, così non devi ripeterti.

Non serve scriverlo a mano da zero. Il comando `/init` fa scansionare il progetto a Claude e genera un punto di partenza, che poi affini. È l'approccio consigliato: parti da una bozza generata e correggila, invece di scrivere un documento perfetto al primo colpo.

### I livelli: dove mettere cosa

La stessa domanda si ripete per ogni regola: *questa cosa resterebbe vera anche in un altro progetto?*

- **Livello utente / globale** (`~/.claude/CLAUDE.md`) — vale per *tutti* i tuoi progetti su quella macchina. Qui vanno le preferenze personali che ti seguono ovunque: il tuo fuso orario, il tuo stile di comunicazione, convenzioni che usi sempre.
- **Livello progetto** (nella radice del progetto o in `.claude/`) — vale solo per *quel* progetto. Qui vanno il contesto di dominio e i vincoli specifici. Un progetto finanziario e uno di risorse umane hanno background diversi: non devono condividere le stesse istruzioni.
- **Livello team / enterprise** — versioni condivise, gestite a livello di organizzazione, che fanno da policy.

Regola pratica: se una cosa resterebbe vera cambiando progetto, è a livello utente; se smette di essere vera appena cambi progetto, è a livello progetto.

### Come scriverlo bene

Poche regole valgono molto:

- **Sii specifico e conciso.** Più le istruzioni sono precise e brevi, più Claude le segue con costanza. Un elenco vago di buoni propositi ("scrivi codice pulito") non serve a nulla.
- **Attento alla lunghezza.** File molto lunghi (oltre le ~200 righe) consumano più contesto e possono *ridurre* l'aderenza alle regole. Se cresce troppo, spezzalo: sposta le regole condizionali nelle *Rules* (`.claude/rules/`), che si caricano solo quando servono.
- **Fallo crescere per correzioni.** L'abitudine più efficace: la prima volta che Claude sbaglia qualcosa, scrivi *quella* correzione nel file. Col tempo `CLAUDE.md` diventa la memoria collettiva del team.
- **Committalo in git** per condividerlo con il team e farlo evolvere insieme.

Un piccolo trucco dalla sessione interattiva: il carattere `#` all'inizio di un messaggio dice a Claude di annotare la cosa in memoria senza generare una risposta; il carattere `@` serve a riferirsi a un file (sia in conversazione sia dentro `CLAUDE.md`).

### Un dettaglio che salva la vita

Il `CLAUDE.md` nella radice del progetto **sopravvive alla compattazione**: dopo un `/compact`, Claude lo rilegge da disco e lo re-inietta nella sessione. Ecco perché, nel Modulo 2, il pattern "scrivi lo stato in CLAUDE.md prima di `/clear`" funziona così bene: quel file è l'unica memoria che resiste all'azzeramento.

### Esempio di struttura

```markdown
# Progetto: API di fatturazione

## Contesto
Servizio REST in Node.js 18. Gestisce fatture per clienti B2B.
NON toccare l'API pubblica in `src/public/` senza autorizzazione.

## Stile
- Stile funzionale, niente classi.
- Nomi in inglese, commenti in italiano.

## Test
- Si lanciano con `npm test`.
- Ogni nuova funzione richiede un test unitario.
- Usare il database reale di staging, mai i mock.

## Deploy
- Il deploy passa sempre da una PR con review umana.
```

Nota quanto è concreto: file, comando, vincolo, obiettivo. Niente frasi decorative.

### Auto-memoria: cosa scrive Claude da solo

Accanto a `CLAUDE.md` (che scrivi tu) c'è l'*auto-memoria*: note che Claude scrive per sé imparando dalle tue correzioni. È conoscenza *dinamica* — cose che valgono per qualche giorno o cambiano con il progetto — non policy a lungo termine. La ispezioni e modifichi con `/memory`; è tutto markdown leggibile. Puoi disattivarla se preferisci un controllo totale.

La distinzione utile: se una regola è *deliberata e stabile*, va in `CLAUDE.md`; se è una preferenza che emerge dall'uso, lasciala all'auto-memoria.

---

## 3.3 — Settings e variabili d'ambiente

Se `CLAUDE.md` dice a Claude *come comportarsi*, i settings dicono *come lo strumento è configurato*: permessi, modello di default, hooks, status line, server MCP.

### I file di settings e la loro precedenza

Il file principale è `settings.json`, letto da più posizioni e *fuso* insieme secondo una precedenza precisa:

- `~/.claude/settings.json` — livello **utente**, vale per tutti i tuoi progetti.
- `.claude/settings.json` — livello **progetto**, versionato in git e condiviso col team.
- `.claude/settings.local.json` — livello **locale personale**, ignorato da git: qui metti i tuoi override individuali senza imporli al team.
- **Managed / enterprise** — la policy dell'organizzazione. È il "pavimento": ha la precedenza su tutto e i flag da riga di comando non possono allentarla.

> **La regola di fusione.** Per i valori scalari (es. il modello) vince il livello più specifico. Per gli array (es. la lista dei permessi) i livelli si *combinano*. Capire queste due dimensioni — chi vince e chi si somma — ti fa prevedere il comportamento senza sorprese.

### Cosa ci metti dentro

Un `settings.json` di progetto tipico contiene:

```json
{
  "model": "claude-opus-4-8",
  "permissions": {
    "allow": ["Read", "Grep", "Glob"],
    "deny": ["Bash(rm -rf:*)"]
  },
  "hooks": { }
}
```

I permessi (`allow` / `deny`) sono il cuore della sicurezza e li approfondiremo nel Modulo 7; qui ci basta sapere che vivono qui.

### Variabili d'ambiente

Alcuni comportamenti si controllano via variabili d'ambiente, utili soprattutto in ambienti automatizzati:

- `ANTHROPIC_API_KEY` — l'autenticazione headless vista nel Modulo 1.
- Variabili per disattivare funzioni specifiche (auto-aggiornamento, auto-memoria, checkpointing dei file) quando distribuisci Claude Code in un contesto controllato.

Un accorgimento sul confine con la sicurezza: **non incorporare mai la chiave API in un'immagine Docker o in un file versionato**. La si passa a runtime. Torneremo su questo nel Modulo 6.

### Comandi personalizzati (un tipo di configurazione)

Puoi trasformare un prompt che ripeti spesso in un comando slash tuo. Crei un file markdown in `.claude/commands/<nome>.md` (o `~/.claude/commands/` per averlo su tutti i progetti): il corpo del file è il *template* del prompt, e un blocco YAML opzionale in cima imposta descrizione, strumenti permessi e modello.

```markdown
---
description: Esegue una security review del branch di staging
allowed-tools: Read, Grep, Glob, Bash
---
Analizza il diff tra `main` e `HEAD` alla ricerca di problemi di sicurezza.
```

Ora `/security-review` esegue quel prompt in un colpo solo. I comandi supportano anche argomenti dinamici (`$1`, `$2`).

---

## 3.4 — Hooks: da regola consigliata a regola imposta

Arriviamo al quarto livello, quello dell'*enforcement*.

### Cosa sono

Gli hooks sono azioni automatiche che scattano quando si verifica un evento in Claude Code. A differenza di tutto il resto, non sono linguaggio naturale interpretato dal modello: sono logica che *viene eseguita* al verificarsi dell'evento, e non può essere ignorata perché il modello "ha deciso così".

Si configurano nel `settings.json`, sotto la chiave `hooks`, associando a un evento un *matcher* (quale strumento intercettare) e i comandi da eseguire.

### Gli eventi principali

- **PreToolUse** — scatta *prima* che Claude usi uno strumento. È qui che puoi *bloccare* un'azione (per esempio vietare un comando distruttivo o l'accesso a un percorso).
- **PostToolUse** — scatta *dopo*. Tipico: far girare un formattatore o un linter subito dopo ogni modifica di file.
- **UserPromptSubmit** — scatta quando invii un prompt (es. per anteporre regole globali).
- **SessionStart / Stop** — all'avvio e alla chiusura della sessione.

### Esempi che rendono l'idea

Un hook che, prima di ogni comando Bash, lancia uno script di validazione:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "~/.claude/hooks/validate.sh", "timeout": 60 }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          { "type": "command", "command": "prettier --write $CLAUDE_FILE" }
        ]
      }
    ]
  }
}
```

Il primo (`PreToolUse`) è un *guardiano*: può vietare `rm -rf`. Il secondo (`PostToolUse`) è un *riflesso*: riformatta ogni file appena scritto. Oltre agli hook di tipo `command` (bash), esistono tipi che invocano un webhook HTTP, un prompt LLM, uno strumento MCP o un sotto-agente.

### L'avvertenza di sicurezza

Gli hooks eseguono comandi shell arbitrari sulla tua macchina: sei tu il responsabile di ciò che fanno. Per questo alcuni hook richiedono di accettare la "fiducia" sul workspace prima di attivarsi. Usali con la stessa attenzione con cui aggiungeresti uno script a un hook di git. Puoi ispezionare quelli configurati con `/hooks`.

> **Perché funziona così.** Ripensa alla metafora dello sviluppatore junior. `CLAUDE.md` è il manuale che gli dai da leggere; gli hooks sono i controlli automatici della CI che scattano comunque, che lui li abbia letti o no. Un team maturo usa entrambi: linee guida per orientare, controlli automatici per garantire l'irrinunciabile.

---

## 3.5 — Dove si collocano i server MCP (anticipo del Modulo 4)

Solo un aggancio, perché il Modulo 4 è interamente dedicato a MCP. Per ora ti serve sapere *dove* la configurazione MCP vive, così lo schema dei file è completo:

- **A livello progetto**, i server MCP si dichiarano tipicamente in un file `.mcp.json` nella radice — versionabile e condivisibile col team.
- **A livello personale**, la configurazione MCP dell'utente vive nei settings personali.

L'idea da portare al Modulo 4: MCP è il meccanismo con cui estendi *cosa* Claude Code può fare (connettersi a un database, a GitHub, a un browser, a una tua API), e quella connessione è, a tutti gli effetti, un altro pezzo di configurazione del tuo progetto.

---

## Checklist di fine modulo

- [ ] So spiegare i quattro livelli (CLAUDE.md, Rules, Memory, Hooks) e cosa distingue l'ultimo dai primi tre.
- [ ] So decidere se una regola va a livello utente o a livello progetto.
- [ ] Ho generato un `CLAUDE.md` con `/init` e l'ho affinato.
- [ ] So dove vivono i file di settings e come si risolve la loro precedenza (scalari vs array).
- [ ] So scrivere un hook `PreToolUse` che blocca un'azione e uno `PostToolUse` che formatta.
- [ ] Capisco perché un segreto da non committare è un caso da hook, non da CLAUDE.md.
- [ ] So dove si dichiara un server MCP a livello progetto.

---

## Esercizio del Modulo 3

**Obiettivo:** scrivere un `CLAUDE.md` completo per un progetto fittizio, con regole di stile, convenzioni di test e istruzioni di deploy — e progettare almeno un hook.

**Scenario (fittizio):** sei nel team di un microservizio Node.js chiamato `orders-api`, che gestisce ordini per un e-commerce. Vincoli noti: si usa lo stile funzionale; i test girano con `npm run test:unit`; nessuna modifica va in produzione senza PR con review; la cartella `src/legacy/` è congelata e non va toccata; le chiavi non si committano mai.

**Parte 1 — CLAUDE.md.** Scrivi un `CLAUDE.md` di progetto (max ~40 righe) organizzato in sezioni chiare (Contesto, Stile, Test, Deploy, Vincoli). Ogni regola deve essere specifica e concreta.

**Parte 2 — Livelli.** Individua *due* regole che, secondo te, andrebbero invece a livello utente (`~/.claude/CLAUDE.md`) anziché progetto, e spiega perché.

**Parte 3 — Da consiglio a enforcement.** Tra i vincoli dello scenario, scegli quello che è troppo importante per lasciarlo a un semplice consiglio. Descrivi (a parole o in bozza JSON) un hook che lo *imponga*: quale evento, quale matcher, cosa fa. Spiega perché un hook è più adatto di una riga in `CLAUDE.md` per quel vincolo specifico.

**Consegna:** un documento contenente il `CLAUDE.md` completo, la giustificazione dei due spostamenti di livello, e la descrizione dell'hook con la motivazione.

---

## Glossario del modulo

- **CLAUDE.md** — File markdown di istruzioni persistenti, caricato a ogni sessione; consultivo, scritto dall'utente.
- **Rules (`.claude/rules/`)** — Istruzioni in linguaggio naturale caricate condizionalmente, solo su certi file.
- **Auto-memoria (Memory)** — Note che Claude scrive per sé imparando dalle correzioni; conoscenza dinamica, ispezionabile con `/memory`.
- **Hook** — Script che scatta automaticamente su un evento; unico livello che *impone* un comportamento invece di consigliarlo.
- **PreToolUse / PostToolUse** — Eventi degli hook rispettivamente prima e dopo l'uso di uno strumento; il primo può bloccare, il secondo reagire.
- **Matcher** — Il criterio che seleziona a quale strumento un hook si applica (es. `Bash`, `Write|Edit`, `*`).
- **settings.json** — File di configurazione dello strumento (permessi, modello, hooks, MCP); letto da più livelli e fuso per precedenza.
- **settings.local.json** — Override personali, ignorati da git.
- **Managed / enterprise settings** — Policy di organizzazione con precedenza massima, non allentabile via CLI.
- **`/init`** — Comando che genera una bozza iniziale di `CLAUDE.md` scansionando il progetto.
- **Comando personalizzato** — Prompt riutilizzabile salvato in `.claude/commands/<nome>.md`, con frontmatter YAML opzionale.
- **`.mcp.json`** — File di progetto dove si dichiarano i server MCP (approfondito nel Modulo 4).

---

*Fine del Modulo 3. Nel Modulo 4 apriamo il capitolo che cambia davvero le possibilità dello strumento: MCP, il protocollo con cui Claude Code si connette a strumenti e sorgenti esterne.*
