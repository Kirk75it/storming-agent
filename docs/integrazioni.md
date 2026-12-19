# Integrazioni

Storming usa esclusivamente tre integrazioni. Nessuna è inclusa in questa repository: vanno installate dall'utente secondo le istruzioni dei rispettivi progetti. Questo documento descrive cosa serve, come si collega e come verificare che funzionino.

## 1. Web

Storming usa due tool web:

| Tool | Origine | Funzione |
|---|---|---|
| `webfetch` | built-in OpenCode | legge il contenuto di una URL |
| `websearch` | integrazione di ricerca dell'host | ricerca web su query testuali |

**Prerequisiti.** `webfetch` è disponibile di default in OpenCode v2.x. `websearch` dipende dall'integrazione di ricerca configurata sull'host OpenCode: se l'host non ne ha una, il tool non esiste e la sua regola di permesso semplicemente non trova corrispondenza (nessun errore). In tal caso Storming opera solo con `webfetch` e lo dichiara esplicitamente, invece di fingere di aver cercato.

**Verifica.** In una sessione Storming: chiedere «cerca su websearch X» e osservare se il tool viene chiamato e restituisce risultati; in alternativa controllare la lista strumenti della sessione.

## 2. Billion Context

[Billion Context](https://github.com/ranxianglei/billion-context) è un plugin di compressione/continuità del contesto per OpenCode (tra i molti host che supporta). Gestisce la continuità delle sessioni lunghe: compressione e folding della conversazione, recupero dei contenuti compressi, stato del contesto.

**Installazione** (vedi il README del progetto per la versione corrente):

```bash
npm install -g billion-context --prefix=~/.local
```

e abilitazione del plugin nella configurazione OpenCode (`opencode.jsonc` globale o di progetto):

```jsonc
{
  "plugin": ["billion-context"]
}
```

**Tool che espone** (quelli concessi a Storming):

- `compress` — comprime ranges di conversazione consumati in sintesi autoconsistenti;
- `decompress` — ripristina contenuti compressi (anche su file);
- `search_context` — cerca nelle sintesi compresse e negli originali archivati;
- `acp_status` — stato del contesto e ranges comprimibili;
- `acp_cache` — economics del prompt-cache;
- `acp_read_original_image` — recupero immagini a risoluzione originale;
- tool conditionali (`acp_retrieve`, `acp_rule`, `acp_retire`, `acp_restore`, `acp_rewrite`, `absorb`): registrati solo in alcune condizioni dell'host (es. Code Mode attivo); le regole di permesso corrispondenti restano innocue se il tool non esiste.

**Nota sul modello di permessi.** Billion Context registra tutti i suoi tool con l'action di permission `"allow"` (stringa letterale, non il nome del tool). La configurazione di Storming include per questo la regola `action: allow → allow`: senza di essa un `deny *:*` nascerebbe l'intero set. Dettagli in [architettura.md](architettura.md).

**Verifica.** In una sessione Storming: chiedere «mostra lo stato del contesto» ( Storming dovrebbe chiamare `acp_status`). In sessioni lunghe, la compressione avviene automaticamente; i tool `compress`/`decompress`/`search_context` sono invocabili dall'agente.

## 3. Brain Archive

[Brain Archive](https://github.com/Kirk75it/brain-archive) è un registro di conoscenza persistente per agenti: SQLite + FTS5 + grafo associativo ad archi etichettati, **senza embeddings**. Il retrieval è FTS5 su contenuto e alias + espansione BFS sul grafo degli archi. Il core è host-agnostic (CLI: `brain status|search|get|link|reflect|consolidate`); per OpenCode esiste un plugin che porta il brain dentro la sessione: cattura automatica delle conversazioni, iniezione iniziale del sottografo di conoscenze pertinenti, reflection/consolidamento automatico a fine sessione e tre tool di consultazione/collegamento.

**Installazione del plugin OpenCode** (vedi il README del repo brain-archive per i dettagli e le opzioni):

Voce `plugins` nella configurazione OpenCode (globale o di progetto):

```jsonc
{
  "plugins": [
    { "package": "percorso/verso/brain-archive/plugin", "options": { "autoReflect": true } }
  ]
}
```

oppure shim di auto-load in `.opencode/plugins/brain/index.ts`:

```ts
export { default } from "percorso/verso/brain-archive/src/plugin/index.ts";
```

**Tool che espone** (tutti concessi a Storming):

| Tool | Input | Funzione |
|---|---|---|
| `brain_search` | `query` (obbligatoria); opzionali `project`, `maxSeeds`, `maxHops`, `budgetTokens` | retrieval associativo: memorie pertinenti via FTS5 + espansione sul grafo (seed + hop), con archi collegati |
| `brain_get` | `id` (obbligatorio) | memoria completa: contenuto, stato epistemico, ciclo di vita, provenienza, archi in entrambe le direzioni |
| `brain_link` | `fromId`, `toId`, `relation` (obbligatori) | propone un arco associativo tra due memorie esistenti (provenienza `manual`, stato `proposed`) |

**Come partecipa al ragionamento.** Il plugin, oltre ai tool:

1. inietta all'inizio della sessione un sottografo di memorie correlate al contesto (con i loro stati epistemici);
2. cattura automaticamente la conversazione (con filtro dei segreti) per il consolidamento differito;
3. esegue reflection/consolidamento a fine sessione: le idee esplicitate in conversazione diventano memorie con stato epistemico e archi proposti.

Storming non scrive memorie direttamente: le propone in forma strutturata durante la conversazione e le propone come archi con `brain_link`; la consolidazione appartiene al ciclo del plugin. Questo mantiene distinti observation, verifica e inferenza, e preserva il lineage reversibile del registro.

**Verifica.** In una sessione Storming: chiedere «cosa sai su X?» — Storming dovrebbe chiamare `brain_search` prima di rispondere e citare le memorie con il loro stato epistemico. La scrittura è verificabile con `brain_link` su due memorie esistenti (l'arco nasce con stato `proposed`) o controllando il DB/CLI del brain (`brain search`).

## Complementarità (non sostituzione)

- **Billion** = continuità del contesto *di lavoro della sessione*: cosa è stato detto in questa conversazione, anche lunghissima, senza perdite.
- **Brain** = conoscenza *tra sessioni*: cosa si sa, con stati epistemici e relazioni, recuperabile quando il contesto della sessione non basta più.

Le due integrazioni sono indipendenti: si può installare Storming con una sola delle due (l'agente dichiara la mancanza invece di aggirare il limite), ma il valore completo emerge con entrambe.