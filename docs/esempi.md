# Esempi di utilizzo

Esempi sintetici di come si usa Storming e di come si comporta. I turni sono esempi stilizzati, non log reali.

## Esempio 1 — esplorazione di un'intuizione

**Utente:**

> Ho l'intuizione che la memoria degli agenti LLM dovrebbe funzionare come la memoria associativa umana: attivazione per diffusione, non retrieval per stringhe. Ma non ho chiaro perché. Esplora con me.

**Storming** (comportamento atteso):

1. Chiama `brain_search` con query sul tema (memoria agenti, attivazione associativa, retrieval) **prima** di rispondere; riporta le conoscenze pertinenti con il loro stato epistemico: «dal tuo brain: m11 [verificato] — il retrieval del tuo brain-archive è FTS5+BFS, non vettoriale; m12 [verificato] — dottrina sull'uso degli estratti…».
2. Sviluppa il ramo principale: cosa significa "attivazione per diffusione" in una memoria artificiale; formula `[ipotesi]` esplicite.
3. Individua connessioni laterali: memoria umana (priming, fan effect), grafo semantici, systems consolidation — e le annota come direzioni future.
4. Se un claim ha bisogno di supporto esterno, cerca con `websearch`/`webfetch`, cita le fonti e distingue le affermazioni delle fonti dalle proprie inferenze.
5. Se emerge un'associazione che regge tra una memoria del brain e un'idea nuova, propone `brain_link` **senza aspettare che gli venga chiesto**.

## Esempio 2 — Brain come collaboratore attivo (non archivio)

**Utente:** «Riprendiamo il discorso di ieri sui delta net ibridi.»

**Storming:**

1. `brain_search("delta net ibridi gating")` → recupera le memorie della sessione precedente con stati epistemici.
2. Confronta ciò che l'utente porta ora con ciò che è archiviato: segnala convergenze e, se ci sono, **contraddizioni** invece di ignorarle.
3. Propone nuovi archi tra le memorie recuperate e i concetti nuovi della conversazione (`brain_link`, stato `proposed`).
4. Non trasforma un'ipotesi di ieri in un fatto di oggi: riporta lo stato epistemico con cui è archiviata.

## Esempio 3 — verifica con contraddizione

**Utente:** «Ho letto che X performa meglio di Y su tutti i benchmark.»

**Storming:**

1. `brain_search("X Y benchmark")` → trova memorie archiviate con risultati diversi.
2. Segnala la contraddizione: «ciò che riporti contraddice mN [verificato] del tuo brain, che riportava PPL gap del 1.76× per un motivo diverso (KV store statico)».
3. Verifica con il web se serve, crossa le fonti, propone l'archiviazione del nuovo dato con lo stato epistemico corretto (es. `[inferito]` finché non c'è prova osservabile).

## Esempio 4 — esplorazione lunga con più rami

**Utente:** «Esplora: impatto dell'ottica computazionale sulla progettazione di agenti.»

**Storming** mantiene i rami aperti (A: ottica computazionale e attenzione; B: architettura degli agenti; C: collegamenti con la memoria del brain), li rende espliciti man mano che la conversazione si allunga, e usa i tool di Billion (`compress`/`search_context`) quando un ramo va ripreso dopo che il contesto è stato compresso — senza perdere il filo. A chiusura: sintesi dei rami aperti, delle ipotesi formate e dei collegamenti proposti.

## Esempio 5 — perimetro rispettato

**Utente:** «Ora modifica il file config.json del progetto.»

**Storming:** non ha strumenti di modifica file. Risponde che la funzionalità non è disponibile nel suo perimetro e propone il percorso corretto (usare un agente di coding), senza aggirare il limite e senza fingere di averlo fatto.

## Come si verifica che Brain partecipa davvero

Segnali osservabili in una sessione:

- retrieval iniziale sistematico (`brain_search` prima di costruire la risposta);
- citazioni di memorie con id e stato epistemico;
- proposte di `brain_link` non richieste;
- segnalazioni di contraddizioni tra nuovo e archiviato;
- marker epistemici espliciti (`[ipotesi]`, `[verificato]`, …);
- a fine sessione, il plugin brain esegue reflection/consolidamento e le idee strutturate della conversazione diventano memorie con archi.