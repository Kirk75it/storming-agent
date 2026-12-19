# Limitazioni note

## Perimetro

- **Nessuno strumento di esecuzione o scrittura**: Storming non ha terminale, shell, scrittura/modifica/cancellazione di file, esecuzione di codice, browser automation generica né delega ad altri agenti. L'accesso ai file è in **sola lettura** (`read`, `glob`, `grep` — gli stessi tool di lettura dell'agente Build), al servizio della lettura di allegati e documenti di riferimento. È una scelta di design, non un limite da aggirare: quando una funzionalità richiesta non è nel perimetro, l'agente la dichiara esplicitamente.
- **`websearch` dipende dall'host**: il tool di ricerca è fornito dall'integrazione di ricerca configurata sull'host OpenCode. Senza di essa, la regola di permesso corrispondente non trova lo strumento e Storming opera solo con `webfetch`.
- **Tool Billion condizionali**: alcuni tool di Billion Context (`acp_retrieve`, `acp_rule`, `absorb`, …) sono registrati solo in alcune condizioni dell'host (es. Code Mode attivo). Le regole di permesso relative restano nella configurazione ma, se il tool non è registrato, semplicemente non compaiono nel catalogo.

## Dipendenza dal modello di permessi di OpenCode

- La regola `action: allow → allow` esiste perché Billion Context registra i propri tool con l'action letterale `"allow"`. Se il plugin cambiasse questo comportamento, la regola andrebbe aggiornata di conseguenza (e, finché non lo fa, il set Billion potrebbe non essere visibile).
- Il perimetro si basa su `deny *:*` + allowlist con semantica last-match-wins di OpenCode v2.x. Versioni v1.x di OpenCode (modello di permessi diverso) non sono supportate da questa configurazione.
- L'host può aggiungere livelli di policy propri (es. regole globali dell'app desktop per `.env`, browser, ecc.): il perimetro effettivo di una sessione è la composizione dei livelli, non solo il file dell'agente. Verificare sempre il perimetro osservando la lista strumenti della sessione.

## Brain Archive

- **Scrittura indiretta**: Storming non scrive memorie direttamente durante la conversazione. Le idee nuove diventano memorie tramite il ciclo di reflection/consolidamento del plugin (a fine sessione), e i collegamenti via `brain_link` nascono con stato `proposed`: la curatoria finale (accettare/rifiutare archi, promuovere/retirare memorie) appartiene all'utente e al ciclo del plugin.
- **Niente ricerca semantica vettoriale**: il retrieval del brain è FTS5 + grafo associativo. Query formulate con un vocabolario molto diverso da quello delle memorie archiviate possono recuperare poco; in quel caso conviene riformulare la query con i token delle memorie attese.
- **Stato epistemico ereditato**: le memorie recuperate portano lo stato con cui sono state archiviate (osservato/verificato/inferito/ipotesi/contestato). Storming non è autorizzato a promuoverle; una promozione richiede prova osservabile.

## Billion Context

- La continuità del contesto funziona a livello di sessione: la compressione e il folding sono gestiti automaticamente dal plugin; Storming li usa (`search_context`, `decompress`) quando un ramo va ripreso, ma non controlla la strategia di compressione.
- Billion e Brain sono indipendenti: nulla in Billion rende le conoscenze persistenti tra sessioni, e nulla in Brain conserva il transcript della sessione corrente.

## Generali

- **Lettura PDF dipendente dal modello**: il tool `read` gestisce i PDF solo con modelli che accettano input PDF; per gli altri risponde «this model does not support pdf input». In quel caso Storming può estrarre il testo grezzo con `grep` (comportamento osservato: marker testuale recuperato da un PDF non compresso), ma la lettura semantica del PDF non è disponibile: il limite va dichiarato, non simulato.
- **Qualità dell'esplorazione = qualità del modello**: Storming è solo configurazione; le capacità di ragionamento dipendono dal modello configurato sull'host.
- **Lingua**: il prompt chiede di rispondere nella lingua dell'utente (default italiano); non c'è traduzione automatica garantita.
- **Sessioni lunghe estreme**: la continuità dipende dal plugin Billion; oltre le sue capacità di compressione, parti di conversazione possono essere riassunte (reversibilmente) — il prompt invita l'agente a rendere esplicito lo stato dei rami aperti proprio per ridurre questo rischio.