# SPEC-09 — Il conto della transazione

**Stato:** fatto · **Dipende da:** 05 · **Comportamento:** una colonna in più, nessuna domanda in più

---

## Problema

Il foglio ha una colonna «conto», accanto a «descrizione», che dice da quale conto è partita
la transazione. Il plugin non la conosce e non la compila.

---

## Comportamento richiesto

1. I conti ammessi si configurano per istanza, senza toccare il codice:
   `CONTI=N26,BBVA,contanti` nel `.env` del profilo.
2. Se il messaggio ne nomina uno, maiuscole a parte, sul foglio va quello, scritto come nel
   `.env`.
3. Se non ne nomina nessuno vale il primo dell'elenco.
4. Il conto **non si chiede mai**.
5. Il conto detto nel primo messaggio resta fino alla scrittura, anche se servono altri turni.
6. Il riepilogo finale lo mostra.
7. Senza `CONTI` la colonna resta vuota e la riga si scrive lo stesso.

---

## Progettazione

- `CONTI` si legge con `_config()`, come le altre impostazioni; `conto` entra in `CAMPI`.
- `trova_conto()` riconosce il nome, anche di più parole, e lo riscrive come nel `.env`.
- `normalizza()` mette `conto_predefinito()`, il primo di `CONTI`. Nessuno stato `chiedi_*` nuovo.
- `unisci()` ignora un conto vuoto o sconosciuto, invece di sovrascrivere quello già detto.
- In `schemas.py` un parametro `conto`; l'`enum` lo mette `schema()` alla registrazione.
- Ordine delle colonne: … F descrizione, **G conto, H note**. L'intervallo passa da `A:G` a `A:H`.
  *(Superato: la colonna note è stata poi tolta dal foglio e dal plugin; l'intervallo è `A:G`.)*

---

## Fuori scope

- **Compilare il conto sulle righe già scritte.**

---

## Criteri di accettazione

- [x] «in contanti» e «bbva» arrivano sul foglio come `contanti` e `BBVA`
- [x] Senza un conto nel messaggio la riga ha il primo di `CONTI`, e nessuna domanda in più
- [x] Senza `CONTI` la riga si scrive, col conto vuoto
- [x] Il conto del primo messaggio sopravvive a un dialogo di più turni
- [x] `make test` verde: 314 → **341**; `make eval` e `make eval-smemorato` 19/19
- [ ] `CONTI` impostata nel `.env` dell'istanza, e Hermes riavviato
- [ ] Sul foglio vero le intestazioni sono, in ordine, descrizione, conto
- [ ] `make eval-modello` (a pagamento): la descrizione di `conto` non è misurata

---

## Verifica

```bash
make test && make eval && make eval-smemorato
```

---

## Decisioni e alternative scartate

### `CONTI` nel `.env`, non un file nel plugin né il foglio

Un file accanto a `tassonomia.yaml` sarebbe uguale per tutte le istanze. Leggere l'elenco dal
foglio aggiungerebbe una chiamata di rete che può fallire, e `privacy.md` dichiara che le celle
non si leggono. Il predefinito è il primo dell'elenco: una variabile sola non può
contraddirsi.

### Facoltativa

In `requires_env` un'istanza già installata smetterebbe di registrare finché non la imposta.
Un default nel codice sarebbero i conti di un'altra famiglia.

### Lo estrae il modello, lo decide lo script

Trovare il conto nel messaggio è comprensione del linguaggio, come per gli altri campi, e
l'handler non riceve il testo originale. Il valore predefinito e la grafia restano in Python:
il prompt dice solo di omettere il campo se il nome non c'è.

### «Carta» non è un conto

Potrebbe essere N26 o BBVA. Si usa il predefinito, come per ogni messaggio che non nomina un
conto, e il riepilogo lo mostra.

### `BOZZA_VERSIONE` resta 2

Una bozza senza `conto` è ancora valida: il campo mancante diventa il predefinito.
