# Storming

Un agente per [OpenCode](https://opencode.ai) specializzato nel **brainstorming**, nell'esplorazione di idee e nella costruzione progressiva di conoscenza.

Storming non è un risolvitore di problemi: è un collaboratore intellettuale. Sviluppa intuizioni incomplete, individua connessioni tra argomenti anche molto distanti, formula ipotesi esplicite, verifica con fonti esterne e costruisce nel tempo un patrimonio di conoscenze persistente — senza forzare ogni discussione verso un deliverable pratico.

## Caratteristiche

- **Perimetro rigoroso**: tre integrazioni più l'accesso in sola lettura ai file, nessun altro strumento.
  - **Web** (`websearch` / `webfetch`): ricerche mirate, verifica delle fonti, provenienza esplicita.
  - **Brain Archive** (`brain_search` / `brain_get` / `brain_link`): memoria associativa persistente tra sessioni, con **collaboratore attivo** nel ciclo di ragionamento — recupera conoscenze all'avvio, propone collegamenti spontanei, mantiene la disciplina epistemica: le congetture restano `hypothesis` (con etichetta esplicita), un fatto diventa `verified` solo con prova identificabile **e** conferma dell'utente sulla formulazione.
  - **Billion Context** (`compress`, `decompress`, `search_context`, `acp_status`, …): continuità del contesto di lavoro nelle esplorazioni lunghe, con recupero dei contenuti compressi.
- **Niente shell, niente scrittura file, niente codice, niente delega**: la configurazione nega tutto il resto (`deny *:*`) e concede solo la lista esplicita di strumenti autorizzati. I file si leggono in **sola lettura** (`read`, `glob`, `grep` — gli stessi tool di lettura dell'agente Build), per allegati e documenti di riferimento; scrivere, modificare o cancellare resta negato.
- **Autonomia pari all'agente Build** lato flusso conversazionale: lavora in autonomia, fa domande solo quando una precisazione cambierebbe davvero la direzione.
- **Un solo file Markdown**: l'agente è un file di configurazione con frontmatter (descrizione, modalità, permessi) e prompt comportamentale.

## Requisiti

| Componente | Requisito | Note |
|---|---|---|
| OpenCode | v2.x (testato con v2.6.4) | supporto agli agenti in Markdown e al campo `permissions` per agente |
| [Billion Context](https://github.com/ranxianglei/billion-context) | plugin installato | gestisce contesto esteso e continuità; registra i propri tool con action di permission `"allow"` |
| [Brain Archive](https://github.com/Kirk75it/brain-archive) | plugin installato | registro di conoscenza persistente (SQLite + FTS5 + grafo associativo, senza embeddings); espone `brain_search`, `brain_get`, `brain_link` |
| Ricerca web | `webfetch` (built-in OpenCode) + integrazione di ricerca per `websearch` | `websearch` dipende dall'integrazione di ricerca configurata sull'host; senza di essa l'agente usa solo `webfetch` |

Le tre integrazioni restano **indipendenti e complementari**: Billion gestisce la continuità del contesto della sessione, Brain conserva conoscenze e relazioni recuperabili tra sessioni. Nessuna sostituisce l'altra.

## Installazione

1. Copia `agent/storming.md` nella directory degli agenti globali di OpenCode:

   ```text
   Linux / macOS :  ~/.config/opencode/agents/storming.md
   Windows       :  %USERPROFILE%\.config\opencode\agents\storming.md
   ```

2. Verifica che Billion Context e Brain Archive siano installati come plugin di OpenCode (vedi [docs/integrazioni.md](docs/integrazioni.md) per i prerequisiti di ciascuna).

3. Riavvia OpenCode (o avvia una nuova sessione) e seleziona l'agente **storming**.

Nessuna chiave API, token o percorso locale è richiesto dalla configurazione dell'agente: usa esclusivamente ciò che l'host già espone.

## Utilizzo rapido

Seleziona l'agente e apri un'indagine, ad esempio:

```text
Ho un'intuizione confusa: e se la memoria degli agenti LLM funzionasse
come la memoria associativa umana, con attivazione per diffusione invece che retrieval?
Voglio esplorarla con te.
```

Storming:

1. recupera da Brain Archive le conoscenze pertinenti (e le relazioni collegate);
2. sviluppa i rami dell'esplorazione, distinguendo ipotesi, inferenze e fatti verificati;
3. usa il web per verificare claims che hanno bisogno di supporto esterno;
4. propone collegamenti (`brain_link`) quando le associazioni reggono;
5. sintetizza i rami aperti, le ipotesi formate e le direzioni future a chiusura del topic.

Esempi completi in [docs/esempi.md](docs/esempi.md).

## Struttura del repository

```text
storming-agent/
├── README.md                  questo file
├── LICENSE                    licenza MIT
├── agent/
│   └── storming.md            configurazione + prompt completo dell'agente
└── docs/
    ├── architettura.md        design: perimetro, modello di permessi, ciclo di esplorazione
    ├── integrazioni.md        prerequisiti e configurazione di Web, Billion Context, Brain Archive
    ├── esempi.md              esempi di utilizzo
    └── limitazioni.md         limitazioni note
```

## Documentazione

- [Architettura](docs/architettura.md) — come funziona il perimetro, il modello di permessi di OpenCode v2 e le scelte di design.
- [Integrazioni](docs/integrazioni.md) — Web, Billion Context e Brain Archive: cosa serve, come si collega, come verificare.
- [Esempi](docs/esempi.md) — sessioni di brainstorming tipiche e come si comporta Brain come collaboratore.
- [Limitazioni](docs/limitazioni.md) — cosa l'agente non può fare e perché.

## Portabilità

- La configurazione dell'agente non contiene percorsi locali personali, credenziali, token né dati personali.
- Billion Context e Brain Archive vanno installati dall'utente secondo le istruzioni dei rispettivi progetti; la loro configurazione (chiavi, provider, endpoint) resta responsabilità dell'utente.
- I nomi degli strumenti concessi (`brain_*`, tool Billion, `websearch`/`webfetch`) dipendono dalle integrazioni installate: se un'integrazione manca, la regola di permesso corrispondente semplicemente non trova lo strumento (nessun errore), e l'agente lo dichiara esplicitamente invece di aggirare il limite.

## Licenza

[MIT](LICENSE)