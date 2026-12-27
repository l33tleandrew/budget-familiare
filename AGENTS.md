# AGENTS.md

Plugin [Hermes Agent](https://hermes-agent.nousresearch.com) che registra spese ed entrate
su Google Sheets, conducendo il dialogo un campo alla volta. La radice del repo è la radice
del plugin.

**Il principio che decide quasi tutto:** al modello resta solo la comprensione del linguaggio
(«benzina 50» è una spesa, questi sono i campi). Stato, instradamento, validazione e testo
mostrato all'utente stanno in Python. Una modifica che ridà al modello una di queste cose va
nella direzione sbagliata, anche se semplifica il codice.

## Comandi

```bash
make test             # tutto, offline: va eseguito prima di dichiarare finito un lavoro
make plugin           # solo manifest, registrazioni, middleware e hook
make eval             # rigioca le conversazioni di tests/casi_eval.json
make eval-smemorato   # un modello che non ricorda niente deve arrivare in fondo
python3 -m unittest tests.test_budget_sheets.TestGuardiaAnno -v   # una classe sola
```

`make eval-modello` fa chiamate API a pagamento: solo se l'utente lo chiede.

## Dove stanno le cose

| File | Ruolo |
|---|---|
| `budget_sheets.py` | il motore: macchina a stati, bozza su disco, validazione, messaggi, Google Sheets, CLI |
| `__init__.py` | `register(ctx)`: middleware e hook che vincolano il modello |
| `schemas.py` | schema del tool. Le descrizioni **sono il prompt**, non documentazione |
| `tools.py` | handler e «cassetta» che fa arrivare all'utente il testo dello script, parola per parola |
| `tassonomia.yaml` | le categorie: unica sorgente |
| `setup_google.py` | consenso OAuth di un'istanza nuova, e verifica |
| `specs/` | un cambiamento atomico per file, con le decisioni e le alternative scartate |

`ARCHITECTURE.md` è lungo: leggi la sezione che serve. §6 macchina a stati, §10 invarianti,
§11 configurazione, §13 procedure per le modifiche comuni, §14 problemi noti. Prima di
cambiare il comportamento di anno, date o configurazione, leggi lo spec relativo.

## Vincoli

- **Solo stdlib.** Sul server non si installano pacchetti. Unica eccezione:
  `tests/eval_modello.py`.
- **Nessuna istanza nel codice.** Id del foglio, anno e profilo non hanno default: si leggono
  dal profilo Hermes, ricavato dalla posizione del plugin e non da `HERMES_HOME`.
  `requires_env` in `plugin.yaml` deve coincidere con `CONFIGURAZIONE` in `budget_sheets.py`.
- **Il prompt non sa troppo.** In `schemas.py` niente nomi di categoria, messaggi dello
  script, percorsi o flag della CLI.
- **I messaggi all'utente** si compongono solo in `componi_messaggio()`, e ognuno è completo.
  Un nuovo stato `chiedi_*` vuole il suo ramo lì, altrimenti il messaggio esce vuoto.
- **Niente arriva sul foglio** senza conferma esplicita, con la configurazione incompleta, o
  con `ANNO_BUDGET` diverso dall'anno civile.
- **L'handler del tool non solleva mai** e ritorna sempre una stringa JSON.
- **Niente SKILL.md:** in un plugin nessuno la leggerebbe. Quello che il modello deve sapere
  va in `schemas.py`.

## Trappole

- **`tassonomia.yaml` è letto da un parser a regex, non da PyYAML.** Indentazione 2/4/6/8,
  nomi fra doppi apici, id interi nudi, `sottocategorie: []` se vuota. Una riga fuori formato
  viene ignorata **senza errori**.
- **Gli id della tassonomia sono i numeri che l'utente digita:** non rinumerarli.
- **Cambiare le categorie fa fallire test** che ne copiano conteggio, nomi e id. I punti da
  aggiornare sono in `ARCHITECTURE.md` §13.1.
- **Mai un anno letterale in `tests/casi_eval.json`:** usa `{ANNO}`, `{ALTRO_ANNO}` e `OGGI`
  (vedi `tests/README.md`).
- **I test non toccano mai la rete, il foglio o un profilo vero.** Quelli nuovi passano da
  `tests/percorsi.py` e tengono sotto mock le chiamate a Google.
- **Non provare la CLI contro un profilo configurato:** `append` può scrivere una riga vera.
- **Non eseguire `scripts/sync_budget_skill.sh`:** fa `git add -A`, commit e push su `main`.
- **Token, client secret, `.env` e bozza** non entrano nel repo: contengono credenziali e
  spese della famiglia.

## Convenzioni

- Codice, commenti, test e documentazione in italiano; messaggi di commit in inglese.
- Nei commenti e nelle docstring Python prevale l'apostrofo al posto dell'accento (`e'`,
  `perche'`); nei testi per l'utente e nei Markdown si usano gli accenti.
- I commenti spiegano il perché di una scelta, non cosa fa la riga.
- Se cambia il comportamento, aggiorna nella stessa modifica test, `ARCHITECTURE.md` (che cita
  numeri di riga) e, se serve, `README.md` e lo stato in `specs/README.md`. Se cambiano i dati
  letti, scritti o conservati, anche `privacy.md`.
