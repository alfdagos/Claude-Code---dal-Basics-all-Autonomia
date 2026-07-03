# Modulo 4 — MCP (Model Context Protocol)

**Corso: Claude Code, dal Basics all'Autonomia**
Durata stimata del modulo: ~2 ore · Formato: testo + esercizi scritti
Prerequisiti: Moduli 1-3 completati. Per la parte pratica di sviluppo serve Node.js 18+ e un minimo di TypeScript/JavaScript.

---

## Obiettivi del modulo

Al termine di questo modulo sarai in grado di:

1. Spiegare cos'è MCP, quali problemi risolve e la sua architettura a tre primitive.
2. Connettere a Claude Code server MCP esistenti scegliendo il transport e lo scope giusti.
3. Scrivere da zero un server MCP custom in TypeScript.
4. Testare e fare debug di un server con MCP Inspector.

Questo è il modulo che, più di ogni altro, alza il tetto di ciò che Claude Code può fare per te. Fin qui Claude ha lavorato sul tuo codice; da qui in poi può parlare con i tuoi database, il tuo GitHub, un browser, o una tua API interna.

---

## 4.1 — Cos'è MCP e perché cambia tutto

### Il problema che risolve

Prima di MCP, ogni integrazione tra un'AI e uno strumento esterno era codice su misura. OpenAI aveva il suo *function calling*, Anthropic il suo *tool use*, ogni editor il proprio formato di plugin. Se volevi che tre assistenti diversi parlassero con GitHub, scrivevi tre integrazioni diverse.

MCP (Model Context Protocol) è uno **standard aperto** che risolve esattamente questo. Definisce un modo unico e universale con cui un'AI può connettersi a strumenti e sorgenti di dati. Costruisci il server *una volta* e qualsiasi client compatibile — Claude Code, Claude Desktop, altri editor e assistenti — può usarlo.

> **La metafora giusta.** Pensa all'LSP (Language Server Protocol): prima, ogni editor aveva il suo modo di capire ogni linguaggio; con LSP scrivi *un* language server e ogni editor compatibile ottiene autocompletamento e diagnostica. MCP fa lo stesso, ma per far parlare le AI con il mondo esterno. È "un connettore universale" al posto di N integrazioni su misura.

Sul piano tecnico, MCP è un protocollo basato su **JSON-RPC 2.0**: aggiunge sopra le API esistenti uno strato standard di *scoperta* (i server dichiarano quali strumenti offrono), di *trasporto* (come viaggiano i messaggi) e di *sessione* (connessioni con stato). È nato in Anthropic a fine 2024 ed è poi passato sotto la Linux Foundation, con adozione ormai diffusa in tutto il settore.

### Le tre primitive

Un server MCP può esporre tre tipi di cose. Tenerle distinte è fondamentale:

- **Tools (strumenti)** — funzioni che il modello può *chiamare* per compiere azioni: eseguire una query, chiamare un'API, inviare una richiesta. Sono la primitiva più usata e più impattante.
- **Resources (risorse)** — dati in *sola lettura* identificati da un URI: il contenuto di un file, una riga di database, un documento. Il modello li può leggere ma non modificare.
- **Prompts** — template riutilizzabili per interazioni ricorrenti.

La regola pratica: inizia dai *tools*, che coprono la maggior parte dei casi d'uso; risorse e prompt servono in situazioni più specifiche.

### Come avviene una chiamata

Il flusso, che tornerà utile capire quando costruiremo un server, è questo. Il client MCP dentro Claude invia una richiesta JSON-RPC al server. Il server esegue l'azione (interroga un'API, legge un database) e restituisce dati strutturati. Claude incorpora quei dati nel proprio contesto e formula la risposta. Tu vedi solo il risultato; la "tubatura" resta nascosta e il giro dura in genere una frazione di secondo.

> **Perché funziona così.** Ricordi dal Modulo 1 che Claude Code *esplora* il progetto invece di ricevere tutto passivamente? MCP estende esattamente questa logica al mondo fuori dal filesystem: invece di incollare a Claude l'output di una query, gli dai lo *strumento* per farsi la query da solo quando serve. Passi dal "trasportare dati" al "dare capacità".

---

## 4.2 — Configurare server MCP esistenti

Non devi costruire nulla per iniziare: esistono migliaia di server MCP pronti. Vediamo come collegarli.

### I transport: come Claude parla con il server

La prima decisione per ogni server è il *transport*, e vale la pena ricordarne i compromessi:

- **stdio** — Claude avvia il server come *processo figlio* sulla tua macchina e comunica via standard input/output. È il più veloce ed è l'ideale per strumenti *locali*. Rovescio della medaglia: il server gira con i *tuoi* privilegi utente — tutto ciò che quel processo può leggere, il modello lo può leggere.
- **HTTP (Streamable HTTP)** — connette a un server *remoto* via URL. È il transport raccomandato per i servizi cloud e l'unico che supporta nativamente l'autenticazione OAuth. Più setup, ma raggio d'azione più contenuto (il server sta dietro l'auth che configuri).
- **SSE** — il vecchio transport remoto, ormai *deprecato* in favore di HTTP. Se un fornitore offre ancora solo SSE, usalo come soluzione temporanea.

L'albero decisionale è corto: strumento locale → stdio; servizio remoto → HTTP; tutto ciò che è marcato SSE → usalo per ora ma aspettati di migrare a HTTP.

### Aggiungere un server: il comando `claude mcp add`

Si aggiungono i server con `claude mcp add`. Due regole sintattiche che evitano il 90% degli errori dei principianti: tutte le opzioni (`--transport`, `--env`, `--scope`, `--header`) vanno **prima** del nome del server, e il separatore `--` divide i flag di Claude dal comando che avvia un server stdio.

**Un server filesystem locale (stdio, il default):**

```bash
claude mcp add --scope project filesystem \
  -- npx -y @modelcontextprotocol/server-filesystem ~/progetti
```

Tutto ciò che segue `--` è il comando che Claude eseguirà per avviare il server. Qui stai dando a Claude accesso in lettura/scrittura alla cartella `~/progetti`.

**Un server GitHub remoto (HTTP con token):**

```bash
claude mcp add --scope project --transport http github \
  https://api.githubcopilot.com/mcp/ \
  --header "Authorization: Bearer $GH_PAT"
```

Molti server remoti usano OAuth: in quel caso, dentro la sessione, `/mcp` gestisce il login via browser.

**Un database PostgreSQL (stdio con variabile d'ambiente):**

```bash
claude mcp add postgres -e DATABASE_URL=postgresql://localhost/mydb \
  -- npx -y @modelcontextprotocol/server-postgres
```

**Un browser (Playwright):** utile per automazione e test end-to-end, si aggiunge con lo stesso schema di un server stdio.

### Gli scope: chi vede il server e dove vive la config

Questo è il punto che genera più confusione (e più segnalazioni "il mio server non compare"):

- **local** (default) — vive in `~/.claude.json`, associato al percorso del progetto corrente. Solo tu lo vedi; non si sincronizza tra macchine.
- **project** (`--scope project`) — scrive in un file `.mcp.json` nella radice del progetto. Lo committi in git e *ogni* macchina del team ottiene la stessa configurazione.
- **user** — globale per il tuo utente, vale su tutti i tuoi progetti.

La precedenza, quando lo stesso server è definito in più scope: local batte project batte user. Se vuoi condividere col team, usa `--scope project`.

### Il file `.mcp.json` e i segreti

La configurazione a livello progetto vive sotto la chiave `mcpServers`, con una forma stabile: `command` (o `url` per HTTP), più `args`, `env` e `headers` opzionali. Punto cruciale: Claude Code espande le variabili con la sintassi `${VAR}` (e `${VAR:-default}` per un valore di ripiego) in *tutti* i campi stringa. Questo ti permette di committare `.mcp.json` **senza mai scriverci dentro un segreto**:

```json
{
  "mcpServers": {
    "fs": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "${HOME}/code"]
    },
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": { "Authorization": "Bearer ${GH_PAT}" }
    }
  }
}
```

### Verificare e ispezionare

- `claude mcp list` — elenca i server configurati e il loro stato (connesso / disconnesso).
- `claude mcp get <nome>` — mostra la configurazione completa di un server.
- `/mcp` (dentro la sessione) — stato dei server e login OAuth.

Se un server risulta *disconnected*, il consiglio d'oro: **lancia a mano, nel terminale, il comando che avvia il server**. L'output di errore (stderr) ti dice la causa reale molto più in fretta dei log. Le cause più comuni sono banali: errore di sintassi JSON nella config (niente virgole finali!), percorso relativo invece che assoluto, `npx` non nel PATH, token mancante o scaduto.

> **Nota Windows.** Su Windows nativo (non WSL), i server stdio avviati con `npx` richiedono il wrapper `cmd /c`: `... -- cmd /c npx -y @pacchetto`. Senza, Windows non riesce a eseguire `npx` e la connessione si chiude.

### Quanti server? Meno di quanti pensi

Una regola pratica controintuitiva: **installa 3-5 server al massimo per iniziare.** Ogni server aggiunge le definizioni dei suoi strumenti al contesto di Claude, e una lista di strumenti gonfia *peggiora* visibilmente la capacità del modello di scegliere quello giusto. Ricordi il *context rot* del Modulo 2? Vale anche qui: più non è meglio.

### La sicurezza non è opzionale

Un server stdio esegue codice arbitrario con i tuoi privilegi e può accedere alle tue risorse locali. La guida di sicurezza è esplicita: **installa solo server di cui ti fidi.** In produzione, fissa le versioni (`@pacchetto@1.2.3`, non `@latest`) per evitare che un aggiornamento inatteso introduca comportamenti indesiderati. Torneremo su questi rischi nel Modulo 7.

---

## 4.3 — Scrivere un server MCP custom (TypeScript)

Qui costruiamo il nostro. La buona notizia, che ti toglie l'ansia: **l'SDK è sottile.** Scrivi una funzione handler, le attacchi uno schema, restituisci un array di contenuti. La parte difficile non è il protocollo, è *progettare i tools giusti*.

### Setup del progetto

```bash
mkdir mio-server-mcp && cd mio-server-mcp
npm init -y
npm install @modelcontextprotocol/sdk zod
npm install -D typescript @types/node
```

Due dipendenze soltanto: l'SDK ufficiale (`@modelcontextprotocol/sdk`) e **Zod** per validare gli schemi degli input. Configura `package.json` per i moduli ES (`"type": "module"`) e un `tsconfig.json` con target `ES2022`, `module`/`moduleResolution` `Node16`, `outDir: "./build"`, `strict: true`.

> Nota sulle versioni: la linea 1.x dell'SDK è quella supportata per la produzione. È in arrivo la v2 (allineata alla nuova versione della specifica), attualmente in beta; quando sarà stabile alcuni percorsi di import cambieranno. Verifica sempre la versione corrente prima di partire — l'ecosistema MCP si muove in fretta.

### Un server minimo con un tool

Il cuore di tutto è la classe `McpServer`. Ecco un server completo che espone un solo strumento:

```typescript
// src/index.ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

const server = new McpServer({
  name: "mio-server-mcp",
  version: "1.0.0",
});

server.tool(
  "converti_valuta",
  "Converte un importo da EUR a un'altra valuta usando un tasso fisso di esempio.",
  {
    importo: z.number().describe("Importo in euro"),
    valuta: z.enum(["USD", "GBP", "JPY"]).describe("Valuta di destinazione"),
  },
  async ({ importo, valuta }) => {
    const tassi = { USD: 1.08, GBP: 0.85, JPY: 170 };
    const risultato = importo * tassi[valuta];
    return {
      content: [
        { type: "text", text: `${importo} EUR = ${risultato.toFixed(2)} ${valuta}` },
      ],
    };
  }
);

const transport = new StdioServerTransport();
await server.connect(transport);
```

Cosa sta succedendo, pezzo per pezzo:

- `server.tool(...)` registra uno strumento con **nome**, **descrizione**, **schema degli input** (in Zod) e una **funzione handler**.
- La funzione riceve gli argomenti già validati e tipizzati e restituisce un oggetto con un array `content`: qui un blocco `text`.
- `StdioServerTransport` fa girare il server via stdin/stdout, pronto per essere avviato come processo figlio da Claude Code.

### La cosa più importante: le descrizioni sono prompt

Rileggi la descrizione del tool e lo `.describe()` sui parametri. **Non sono documentazione per gli umani: sono ciò che il modello legge per decidere se e come usare lo strumento.** Scriverle è, a tutti gli effetti, prompt engineering. Descrizioni chiare portano a scelte di strumento migliori; descrizioni vaghe fanno sì che Claude usi lo strumento a sproposito o lo ignori.

Corollario di design: **uno strumento che fa una cosa sola con uno schema chiaro batte quasi sempre uno strumento generico con sei campi opzionali.** Progetta tools stretti abbastanza da essere affidabili, larghi abbastanza da essere utili.

### Chiamare un'API reale

Nella pratica un tool spesso chiama un servizio esterno. Il pattern è identico, cambia solo il corpo dell'handler, che fa una `fetch`:

```typescript
server.tool(
  "cerca_libri",
  "Cerca libri per titolo o autore su un catalogo pubblico.",
  { query: z.string().describe("Termine di ricerca") },
  async ({ query }) => {
    const resp = await fetch(
      `https://openlibrary.org/search.json?q=${encodeURIComponent(query)}&limit=5`
    );
    const dati = await resp.json();
    return { content: [{ type: "text", text: JSON.stringify(dati) }] };
  }
);
```

> **I messaggi di errore sono prompt anche loro.** Se una chiamata fallisce, non lanciare un errore criptico: restituisci un messaggio *azionabile* ("token API mancante: imposta la variabile X"). Così il modello può auto-correggersi o spiegarti cosa fare, invece di arenarsi.

### Collegarlo a Claude Code

Una volta compilato (`npm run build`), lo registri come un normale server stdio, usando il percorso **assoluto** del file compilato:

```bash
claude mcp add mio-server -- node /percorso/assoluto/build/index.js
```

Da qui in poi, dentro la sessione, potrai chiedere a Claude cose come *"converti 50 euro in yen"* e vedrai comparire la richiesta di permesso prima della chiamata al tuo tool — il consueto *human-in-the-loop* del Modulo 1.

---

## 4.4 — Debug e ispezione con MCP Inspector

Collegare un server direttamente a Claude Code per testarlo è lento: devi riavviare, formulare la domanda giusta, sperare che il modello chiami il tool. C'è di meglio.

### Cos'è l'Inspector

MCP Inspector è lo strumento ufficiale di test: ti dà una UI web dove *scopri* i tool, *compili* i parametri a mano e li *chiami* direttamente, vedendo il traffico JSON-RPC grezzo. È il "Postman" dei server MCP.

```bash
npx @modelcontextprotocol/inspector node build/index.js
```

Questo avvia l'interfaccia (tipicamente sulla porta **6274**, con un proxy sulla **6277**). Apri l'URL nel browser, premi *Connect*, vai nella scheda *Tools*, fai *List Tools*, seleziona il tuo strumento, inserisci i parametri e premi *Run*. Vedi subito input e output.

### Tre trappole da conoscere in anticipo

1. **Non avviare tu il server prima.** L'Inspector lo lancia come processo figlio: se lo avvii a mano e poi lanci l'Inspector, otterrai errori di connessione perché l'Inspector non trova i pipe stdin/stdout.
2. **Usa percorsi completi.** `node ./build/index.js` funziona; percorsi relativi senza `./` a volte no.
3. **Guarda il pannello dei log.** Ogni messaggio JSON-RPC tra Inspector e server è registrato lì: quando una chiamata fallisce, la richiesta e la risposta grezze sono la prima cosa da leggere.

Se il tuo server usa variabili d'ambiente (chiavi API), impostale nella UI dell'Inspector *prima* di lanciare i tool, altrimenti falliranno.

> **Perché funziona così.** L'Inspector spezza il ciclo di debug in due: prima verifichi che il *server* funzioni in isolamento (input → output corretti), poi lo colleghi a Claude e verifichi che il *modello* lo usi bene. Separare i due problemi — "il tool è rotto" vs "il modello non capisce quando usarlo" — è ciò che rende il debug gestibile. Un tool che nell'Inspector risponde giusto ma che Claude non chiama mai è un problema di *descrizione*, non di codice.

### Il ciclo di sviluppo consigliato

Scrivi il tool → testalo nell'Inspector finché input/output sono corretti → collegalo a Claude Code → verifica che venga scelto al momento giusto → se non lo è, migliora la descrizione, non il codice. Itera.

---

## Checklist di fine modulo

- [ ] So spiegare, con la metafora dell'LSP, cosa standardizza MCP e perché.
- [ ] So distinguere tools, resources e prompts, e so quale usare per primo.
- [ ] So scegliere il transport (stdio vs HTTP) in base a locale/remoto.
- [ ] So aggiungere un server con `claude mcp add` rispettando la sintassi (opzioni prima del nome, `--` prima del comando).
- [ ] So scegliere lo scope giusto e committare `.mcp.json` senza esporre segreti.
- [ ] Ho scritto un server con almeno un tool usando `McpServer` e Zod.
- [ ] So testare un tool con MCP Inspector e leggere il traffico JSON-RPC.
- [ ] Capisco perché la descrizione di un tool è un esercizio di prompt engineering.

---

## Esercizio del Modulo 4

**Obiettivo:** costruire un server MCP che espone una API REST come strumento interrogabile da Claude Code, testarlo con l'Inspector e collegarlo.

**Parte 1 — Progettazione (prima di scrivere codice).** Scegli una API REST pubblica e gratuita (meteo, cambio valute, catalogo film, codici postali… quello che preferisci). Prima di programmare, scrivi su carta: quale singolo tool esporrai, quale nome gli dai, quali parametri accetta (con tipi Zod) e — soprattutto — la *descrizione* che il modello leggerà. Scrivi la descrizione come se stessi facendo prompt engineering.

**Parte 2 — Implementazione.** Realizza il server in TypeScript con `McpServer`, un tool che fa `fetch` verso l'API scelta e restituisce i dati in un blocco `content`. Gestisci almeno un caso di errore con un messaggio *azionabile* (es. parametro mancante o risposta non valida).

**Parte 3 — Test con l'Inspector.** Avvia il server nell'Inspector, elenca i tool, chiama il tuo tool con almeno due input diversi (uno valido, uno che scatena l'errore) e incolla nel documento l'output osservato e una riga del log JSON-RPC.

**Parte 4 — Collegamento e prova reale.** Registra il server in Claude Code con `claude mcp add` (percorso assoluto), poi in una sessione poni una domanda che dovrebbe far scattare il tool. Annota: Claude ha scelto il tool al primo tentativo? Se no, cosa hai cambiato nella descrizione per farlo funzionare?

**Consegna:** un documento contenente la progettazione della Parte 1, il codice del server, gli screenshot o le trascrizioni dell'Inspector, e la riflessione finale della Parte 4 (in particolare: *cosa hai imparato sul rapporto tra descrizione del tool e comportamento del modello?*).

---

## Glossario del modulo

- **MCP (Model Context Protocol)** — Standard aperto basato su JSON-RPC 2.0 per connettere AI a strumenti e dati esterni; "un connettore universale" al posto di integrazioni su misura.
- **Tool** — Funzione che il modello può chiamare per compiere un'azione; la primitiva più usata.
- **Resource** — Dato in sola lettura identificato da un URI, che il modello può leggere.
- **Prompt (primitiva MCP)** — Template riutilizzabile esposto da un server.
- **Transport** — Il canale di comunicazione client-server: stdio (locale), HTTP/Streamable HTTP (remoto, raccomandato), SSE (deprecato).
- **stdio** — Transport in cui Claude avvia il server come processo figlio e comunica via standard input/output.
- **`claude mcp add`** — Comando per registrare un server; opzioni prima del nome, `--` prima del comando stdio.
- **Scope (local / project / user)** — Dove vive la configurazione del server e chi la vede; `project` scrive in `.mcp.json` condivisibile.
- **`.mcp.json`** — File di progetto con i server sotto `mcpServers`; supporta l'espansione `${VAR}` per non committare segreti.
- **`McpServer`** — Classe ad alto livello dell'SDK TypeScript per definire un server e i suoi tool.
- **Zod** — Libreria di validazione degli schemi usata per definire e tipizzare gli input dei tool.
- **MCP Inspector** — Strumento ufficiale con UI web (porta 6274) per scoprire, chiamare e debuggare i tool di un server.
- **Human-in-the-loop** — La richiesta di conferma prima che il modello chiami un tool, come meccanismo di controllo.

---

*Fine del Modulo 4. Nel Modulo 5 facciamo il salto agli agenti: come Claude Code orchestra compiti multi-step, lancia sotto-agenti e itera in autonomia — sfruttando anche gli strumenti MCP che ora sai costruire.*
