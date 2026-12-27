# SPEC-08 — Niente conferma

**Stato:** fatto · **Dipende da:** — · **Comportamento:** cambia il dialogo, un turno in meno

---

## Problema

Dopo l'ultima domanda (la sottocategoria, o la categoria se non ne ha) il plugin mostrava un
riepilogo e chiedeva «Confermi?». Era un turno in più per ogni spesa, e non serviva.

---

## Comportamento richiesto

1. Quando tutti i campi sono validi la riga si scrive **nello stesso turno**, anche se erano
   già tutti nel primo messaggio.
2. Il messaggio finale resta «Registrato.» con il riepilogo intero.
3. Con un campo mancante o non valido non si scrive niente, come prima.
4. Se Google rifiuta la scrittura, la bozza resta e la scrittura **non riparte da sola**.
5. Una bozza rimasta ferma su «Confermi?» al momento del deploy non viene scritta.

---

## Progettazione

- `normalizza()` ritorna `stato = None` appena il tipo è ricavabile. Il campo `conferma`
  sparisce da `CAMPI` e dal payload.
- `chiedi_conferma` non esiste più. Dopo `errore_auth` ed `errore_scrittura` la bozza va in
  `chiedi_riprova`: «sì» riscrive, «no» annulla, il resto rifà la domanda.
- `BOZZA_VERSIONE` passa a 2.
- In `schemas.py` la `categoria` non è più da tentare «anche senza azzeccarla»: va indicata
  solo se è evidente.

---

## Fuori scope

- **Correggere o cancellare una riga già scritta** dal dialogo: si fa sul foglio.
- **Riconoscere i doppioni** fra due chiamate nello stesso turno (`ARCHITECTURE.md` §14.8).

---

## Criteri di accettazione

- [x] La sottocategoria, o una categoria che non ne ha, chiude il dialogo e scrive una riga
- [x] Tutti i campi nel primo messaggio: una riga, nessuna domanda
- [x] Un campo mancante: nessuna riga
- [x] Dopo un errore di Google solo un «sì» da solo riscrive
- [x] Una bozza della versione 1 non viene scritta
- [x] `make test` verde: 331 → **314**; `make eval` e `make eval-smemorato` 16/16
- [ ] `make eval-modello` (a pagamento): la nuova descrizione di `categoria` non è misurata
- [ ] Sul server: una `/spesa` vera arriva sul foglio senza «Confermi?»

---

## Test

In `TestCli`, i casi `test_la_sottocategoria_chiude_e_scrive`, `test_dopo_un_errore_*` e
`test_una_bozza_ferma_sulla_vecchia_conferma_non_viene_scritta`. `test_plugin.py` ora
sostituisce le due funzioni che parlano con Google: un turno completo arriva alla scrittura.
Dei casi di eval, quattro provavano solo la conferma e sono stati tolti; `mai-confermata` è
diventato `mai-completata`.

---

## Verifica

```bash
make test && make eval && make eval-smemorato
```

---

## Decisioni e alternative scartate

### `chiedi_riprova` invece di nessuna domanda

Dopo un errore la bozza ha già tutti i campi: senza uno stato suo, qualunque messaggio la
scriverebbe, anche «lascia stare». Non è la conferma che rientra: si vede solo se la scrittura
è fallita. Cancellare la bozza era più semplice, ma obbligava a ridettare tutto.

### «No» annulla

Alla vecchia conferma «no» voleva dire «c'è un campo sbagliato», e si ripartiva dalla
categoria. Alla domanda «riprovo?» vuol dire solo «lascia perdere».

### Alzare `BOZZA_VERSIONE`

Una bozza della versione 1 in attesa di conferma è completa: con il codice nuovo anche un «no»
la farebbe scrivere. Il costo è perdere un dialogo aperto da meno di 15 minuti.

### Il prompt sulla categoria

Finché c'era la conferma, un tentativo sbagliato si correggeva prima di scrivere. Ora una
categoria valida ma sbagliata finisce sul foglio: nel dubbio conviene una domanda in più.
