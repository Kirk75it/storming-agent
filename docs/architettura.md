# Architettura

## Panoramica

Storming è un agente OpenCode definito in un singolo file Markdown (`agent/storming.md`), composto da:

1. **Frontmatter YAML** — metadati dell'agente: `description`, `mode: primary` e una `permissions` ruleset che delimita il perimetro operativo.
2. **Prompt comportamentale** — identità, regole d'uso delle tre integrazioni, disciplina epistemica, stile di interazione e ciclo di esplorazione.

Non c'è codice da compilare: l'agente è configurazione. Tutta la functionality viene dalle integrazioni che l'host espone (plugin Billion Context, plugin Brain Archive, tool web built-in).

## Il modello di permessi di OpenCode v2

La configurazione dei permessi sfrutta il modello di OpenCode v2.x:

- Ogni tool è registrato con una **action** di permission (di default il nome del tool) e una **resource**.
- Le regole sono `{action, resource, effect}` con `effect ∈ {allow, deny, ask}`; il matching usa wildcard (`*`) e vale **l'ultima regola che coincide** (last-match-wins).
- Un'azione la cui valutazione è universalmente `deny` viene **nascosta dal catalogo** dell'agente: il modello non la vede nemmeno, quindi non può tentarla.

### La struttura del perimetro di Storming

```yaml
permissions:
  - action: "*"        # nega tutto
    resource: "*"
    effect: deny
  - action: allow      # vedi sotto: il quirk di Billion Context
    resource: "*"
    effect: allow
  - action: webfetch   # poi le concessioni esplicite
    ...
```

L'ordine è determinante: la regola `deny *:*` viene **prima** delle concessioni, così le ultime regole che coincidono (le `allow` specifiche) vincono su tutto il resto. Ogni action non concessa esplicitamente resta universalmente negata e scompare dal catalogo.

### Il quirk di Billion Context: action `"allow"`

Billion Context registra **tutti** i propri tool con l'opzione `permission: "allow"` — cioè l'action di permission è la stringa letterale `"allow"`, non il nome del tool. Conseguenze:

- Una regola `deny *:*` "universale" cattura anche l'action `"allow"` e nasconde l'intero set di tool Billion.
- Le concessioni per nome tool (`compress`, `search_context`, …) **non** matchano, perché l'action valutata è `"allow"`.
- Per questo il file include la regola `action: allow → allow`, che ri-ammette esattamente quell'insieme. Nessun altro tool di OpenCode (né i tool core, né quelli di altri plugin tipici) registra l'action `"allow"`, quindi la regola non allarga il perimetro ad altri strumenti.

Questa regola è specifica per l'attuale comportamento di Billion Context: se il plugin cambiasse registrazione, la regola andrebbe aggiornata (vedi [limitazioni.md](limitazioni.md)).

## Le tre integrazioni

| Integrazione | Strumenti | Ruolo |
|---|---|---|
| Web | `websearch`, `webfetch` | ricerca esterna mirata, verifica, provenienza |
| Brain Archive | `brain_search`, `brain_get`, `brain_link` | memoria associativa persistente tra sessioni; collaboratore attivo del ragionamento |
| Billion Context | `compress`, `decompress`, `search_context`, `acp_status`, `acp_cache`, `acp_read_original_image` (+ tool conditionali `acp_retrieve`, `acp_rule`, `acp_retire`, `acp_restore`, `acp_rewrite`, `absorb` quando registrati) | continuità del contesto di lavoro nella sessione |

Billion e Brain restano indipendenti e complementari: Billion gestisce la continuità del contesto della sessione di lavoro (compressione, folding, recupero), Brain conserva conoscenze e relazioni recuperabili **tra** sessioni. Nessuno dei due sostituisce l'altro e il prompt lo dice esplicitamente all'agente.

Brain Archive, in particolare, è progettato per essere **collaboratore attivo**, non archivio passivo: il prompt richiede il retrieval iniziale, la proposta spontanea di collegamenti (`brain_link`), il confronto continuo tra informazioni nuove e archiviate, e il rispetto degli stati epistemici (osservato / verificato / inferito / ipotesi / contestato). Le nuove memorie non sono scritte direttamente dall'agente durante la conversazione: nascono dal ciclo di riflessione/consolidamento automatico del plugin a fine sessione, e il prompt chiede a Storming di rendere esplicite e strutturate le idee perché la riflessione possa consolidarle.

### File — sola lettura

Oltre alle tre integrazioni, Storming dispone degli stessi tool di **lettura** dell'agente Build, per leggere allegati e documenti di riferimento: `read` (file o directory), `glob` (ricerca di percorsi), `grep` (ricerca di contenuti). Le regole corrispondenti:

```yaml
  - action: read
    resource: "*"
    effect: allow
  - action: glob
    resource: "*"
    effect: allow
  - action: grep
    resource: "*"
    effect: allow
  # Ripristina la protezione .env di Build dopo l'allow ampio (last-match-wins):
  # il layer globale le pone prima delle regole di questo agente e verrebbe
  # altrimenti sopraffatto.
  - action: read
    resource: "*.env"
    effect: ask
  - action: read
    resource: "*.env.*"
    effect: ask
  - action: read
    resource: "*.env.example"
    effect: allow
```

Le ultime tre regole ripristinano per l'agente la protezione `.env` definita dal layer globale dell'host (`ask` sui file `.env`, `allow` su `.env.example`): con la semantica last-match-wins l'allow ampio `read:*` la sopraffarebbe, e senza di esse Storming perderebbe silenziosamente una protezione che Build ha. Scrittura, modifica, cancellazione e terminale restano negati da `deny *:*`: la lettura è al servizio dell'esplorazione (allegati, note, codice come materiale da leggere e citare), non dell'editing.

## Ciclo di esplorazione

Il prompt definisce un ciclo in cinque fasi:

1. **Apertura** — topic nuovo o ripreso? Retrieval da Brain prima di costruire la risposta.
2. **Sviluppo** — esplorazione, ramificazione, collegamento; stato dei rami aperti esplicito nelle sessioni lunghe.
3. **Verifica** — web per i claims che hanno bisogno di supporto esterno; crossa le fonti; riporta le contraddizioni con Brain.
4. **Legame** — `brain_link` per le associazioni che reggono; segnalazione di cosa vale la pena archiviare.
5. **Chiusura** — sintesi di rami aperti, ipotesi formate, collegamenti proposti, direzioni future.

## Disciplina epistemica

Il prompt impone all'agente regole esplicite sullo stato epistemico, allineate al vocabolario del Brain Archive (`observed` / `inferred` / `hypothesis` / `verified` / `disputed` / `refuted`):

- **Mappatura delle categorie esplorative**: osservazione → `observed`; inferenza → `inferred`; congettura, ipotesi, intuizione o possibilità non verificata → `hypothesis` (il contenuto esplicita quale: «congettura: …», «ipotesi: …»); interpretazione controversa o minoritaria → `disputed`, conservando gli argomenti contrari; ipotesi confutata → `refuted`, conservando il motivo della smentita (la smentita è un'esperienza utile: si conserva, non si cancella e non si trasforma in fatto).
- **`verified` solo con doppia condizione**: (1) il fatto è presentato con formulazione precisa e fonte o prova identificabile (fonte attendibile o verifica riproducibile); (2) l'utente ha confermato esplicitamente quella formulazione. La conferma autorizza la registrazione ma **non è da sola una prova oggettiva**: senza di essa il fatto non viene promosso a `verified` e resta `hypothesis`/`inferred` (conservato).
- **Niente promozione per ripetizione**: né la ripetizione di un'idea in più messaggi o sessioni, né la popolarità, aumentano il grado di certezza — conta solo l'evidenza. Le idee dell'utente hanno lo stesso rigore epistemico di quelle dell'agente (non sono fattuali solo perché l'utente le afferma).
- **Domande aperte conservate**: le verifiche ancora da effettuare restano esplicite (nel contenuto o come memoria a parte), così il ciclo di riflessione le ritrova e può chiuderle.

Comportamento atteso e verificato su modello reale: una congettura formulata senza prove viene archiviata come `hypothesis` con l'etichetta esplicita nel contenuto; un fatto senza prova identificabile non viene promosso a `verified` nemmeno con conferma dell'utente; un fatto con prova osservabile e conferma esplicita della formulazione viene archiviato come `verified`. Le idee nuove non hanno un id nel Brain finché il ciclo di riflessione non le acquisisce: gli archi verso contenuti nuovi non sono proponibili in-sessione, e l'agente lo dichiara invece di forzare id inesistenti.

## Scelte di design

- **Negazione esplicita, non omissione**: il perimetro è un `deny *:*` + allowlist, non una semplice allowlist. Qualsiasi nuovo tool che l'host aggiungesse in futuro sarebbe negato di default, invece di doverlo ricordare.
- **Nessun duplicato**: Storming non reimplementa nulla. Usa i tool esistenti di Billion e Brain Archive così come sono; la configurazione è separata da Build e dagli altri agenti.
- **Autonomia senza delega**: l'agente non ha subagent né strumenti di esecuzione; quando una funzionalità serve e non è disponibile, il prompt gli impone di dichiararlo invece di aggirare il limite.
- **Disciplina epistemica intransigente**: lo stato epistemico delle memorie (osservato/verificato/inferito/ipotesi/contestato) va riportato con le conoscenze recuperate; un'ipotesi non diventa mai un fatto, un arco proposto onestamente vale più di dieci inventati.