# Architettura — budget-familiare

> Documento di riferimento sullo **stato attuale** del sistema: com'è fatto, perché è
> fatto così, e dove mettere le mani per cambiarlo. Descrive il codice com'è oggi, non
> come dovrebbe essere. Quando il codice cambia, cambia anche questo file.

**Versione plugin:** 1.0.0 · **Ultimo allineamento:** 2026-12-27 · [SPEC-08](specs/08-niente-conferma.md)

---

## Indice

1. [Scopo e contesto](#1-scopo-e-contesto)
2. [Il principio architetturale](#2-il-principio-architetturale)
3. [Mappa dei file](#3-mappa-dei-file)
4. [I componenti, uno per uno](#4-i-componenti-uno-per-uno)
5. [Il flusso di un turno](#5-il-flusso-di-un-turno)
6. [La macchina a stati](#6-la-macchina-a-stati)
7. [Albero decisionale completo](#7-albero-decisionale-completo)
8. [Modello dei dati](#8-modello-dei-dati)
9. [Concorrenza, durabilità, idempotenza](#9-concorrenza-durabilità-idempotenza)
10. [Invarianti da non rompere](#10-invarianti-da-non-rompere)
11. [Configurazione e deploy](#11-configurazione-e-deploy)
12. [Test ed eval](#12-test-ed-eval)
13. [Playbook: come fare le modifiche comuni](#13-playbook-come-fare-le-modifiche-comuni)
14. [Debito noto e problemi aperti](#14-debito-noto-e-problemi-aperti)
15. [Glossario](#15-glossario)

---

## 1. Scopo e contesto

### Cosa fa

`budget-familiare` è un plugin per [Hermes Agent](https://hermes-agent.nousresearch.com)
che registra spese ed entrate della famiglia su un foglio Google Sheets. L'utente scrive
in linguaggio naturale («benzina 50», «cena fuori ieri 30», «8,5») e il sistema conduce un
dialogo a domande chiuse fino a raccogliere tutti i campi obbligatori. Appena ci sono tutti
scrive una riga sul foglio, senza chiedere conferma, e mostra cosa ha registrato.

### Il problema che risolve

Il motore (`budget_sheets.py`) esisteva già come CLI, ed era già una macchina a stati
completa: stato su disco con TTL, lock, marcatore anti-doppione, validazione, messaggi
all'utente composti interamente in Python.

**Il non-determinismo non stava nel motore, stava nel modo in cui ci si arrivava.** Il
modello shellava un comando da terminale, decideva lui quale flag passare, decideva lui a
quale campo apparteneva la risposta dell'utente, e il testo che l'utente leggeva era una
sua parafrasi del JSON di ritorno. Ogni turno era un'occasione di sbagliare:

- dimenticare `--nuova` → la spesa nuova si fondeva con quella precedente;
- metterlo di troppo → un dialogo a metà veniva buttato via;
- instradare male la risposta → «5» finiva nella descrizione invece che nella sottocategoria;
- riscrivere l'elenco delle categorie a memoria → numeri sbagliati, voci inventate;
- perdere il filo dopo una compressione del contesto → si ricominciava da capo.

Il plugin **non riscrive il motore**. Aggiunge intorno cinque superfici di vincolo che
tolgono al modello, una alla volta, ogni decisione che non sia comprensione del linguaggio.

### Cosa resta al modello

Una cosa sola, ed è quella che sa fare meglio del codice: **capire che «benzina 50» è una
spesa e tirarne fuori i campi**. Tutto il resto — instradamento, memoria, validazione,
composizione del testo, scrittura — è deterministico.

---

## 2. Il principio architetturale

Ogni superficie di Hermes usata dal plugin corrisponde a **una** classe di errore
eliminata. La tabella è il riassunto più denso dell'intero progetto:

| Superficie Hermes | Registrata in | Cosa toglie al modello |
|---|---|---|
| `register_tool` | [`__init__.py:104`](__init__.py#L104) | **la shell** — argomenti tipizzati, niente quoting, niente percorsi |
| middleware `tool_request` | [`__init__.py:111`](__init__.py#L111) | **l'instradamento** — `nuova` si legge dal disco, non si deduce |
| hook `pre_llm_call` | [`__init__.py:113`](__init__.py#L113) | **la memoria** — lo stato reale reiniettato a ogni turno |
| hook `pre_tool_call` | [`__init__.py:114`](__init__.py#L114) | **le scorciatoie** — una sola strada per arrivare al foglio |
| hook `transform_llm_output` | [`__init__.py:115`](__init__.py#L115) | **la parafrasi** — la risposta finale è il testo dello script |
| hook `on_session_end` | [`__init__.py:116`](__init__.py#L116) | (igiene) — un messaggio non ritirato non ricompare dopo |

Tre corollari che spiegano scelte che altrimenti sembrano arbitrarie:

**a. Il modello non deve mai vedere l'elenco delle categorie.** Se lo vede, prima o poi lo
ricompone a mano, e un elenco ricomposto ha numeri sbagliati. Per questo `opzioni` esiste
nel payload ma viene rimosso dal ritorno dell'handler ([`tools.py:50-53`](tools.py#L50-L53)),
e per questo esiste un test che verifica che **nessun nome di categoria compaia nel prompt**
([`tests/test_schemas.py:93`](tests/test_schemas.py#L93)).

**b. I messaggi sono battute complete, non frammenti.** «Riprovo?» da solo non è una frase
che si possa ripetere, e chi la riceve fa la cosa ragionevole: la riscrive. Ogni messaggio
composto da [`componi_messaggio()`](budget_sheets.py#L855) è autosufficiente — elenco
numerato e riepilogo già dentro — così chi lo riceve ha **esattamente una cosa da stampare**,
e stamparla è la strada facile.

**c. Non esiste una SKILL.md, ed è deliberato.** Una skill impacchettata in un plugin non
compare nell'index né in `skills_list`: si carica solo con uno `skill_view()` esplicito,
quindi nessuno la leggerebbe mai. Tutto ciò che il modello deve sapere sta in
[`schemas.py`](schemas.py), che il system prompt porta con sé a ogni turno. Le descrizioni
dei parametri lì dentro **non sono documentazione, sono il prompt**.

---

## 3. Mappa dei file

```
budget-familiare/                 ← la radice del repo È la radice del plugin
│
├── plugin.yaml            manifest: dichiara tool, hook e variabili per istanza a Hermes
├── __init__.py            register(ctx): le cinque superfici di vincolo
├── schemas.py             schema del tool — qui vive il trigger, qui vive il prompt
├── tools.py               handler del tool + la "cassetta" della resa verbatim
├── budget_sheets.py       il motore: macchina a stati, bozza, validazione, Google Sheets
├── setup_google.py        il consenso OAuth di un'istanza nuova, e la verifica (§11)
├── tassonomia.yaml        le categorie (dato, non codice)
│
├── Makefile               le quattro suite di test
├── README.md              installazione e vista d'insieme
├── ARCHITECTURE.md        questo file
│
├── scripts/
│   └── sync_budget_skill.sh   cron ogni 30': commit+push del checkout sul server
│
└── tests/
    ├── percorsi.py            dove stanno le cose, in un posto solo
    ├── test_budget_sheets.py  il motore (il file più grande: 56 KB)
    ├── test_plugin.py         le cinque superfici
    ├── test_schemas.py        cosa il modello NON deve sapere
    ├── test_setup_google.py   il consenso OAuth e la verifica, sotto mock
    ├── casi_eval.json         16 conversazioni complete, condivise dalle tre eval
    ├── eval_protocollo.py     rigioca le conversazioni, deterministica
    ├── eval_smemorato.py      eval avversariale: modelli che non ricordano niente
    └── eval_modello.py        opt-in, a pagamento: misura l'interpretazione reale
```

**Dipendenze:** nessuna, oltre alla stdlib di Python 3. Sul server il plugin gira con
l'interprete di Hermes, dove non si possono installare pacchetti. Questo vincolo spiega
scelte che altrove sarebbero ingiustificabili — in particolare il parser YAML scritto a
mano (§4.6). L'unica eccezione è `tests/eval_modello.py`, opt-in, che chiede l'SDK
`anthropic`.

---

## 4. I componenti, uno per uno

### 4.1 `plugin.yaml` — il manifest

Dichiara a Hermes cosa il plugin fornisce: un tool (`registra_transazione`) e quattro hook.
`api_version: "1.0"`, `manifest_version: 2`.

Dichiara anche **cosa cambia da un'istanza all'altra**, in `requires_env`:
`GOOGLE_SPREADSHEET_ID` e `ANNO_BUDGET`. `hermes plugins install` le chiede una per una e le
salva nel `.env` del profilo; `optional_env` elenca `GOOGLE_SHEET_NAME` e `CONTI`, che
l'install non chiede. Se una variabile manca, ogni turno finisce in `errore_configurazione` (§11). La guida
di Hermes dice anche che un plugin con una `requires_env` mancante viene disabilitato, ma nel
codice del loader non risulta: il plugin non ci conta, e la guardia vale in entrambi i casi.

Un'assenza intenzionale, documentata nel file stesso: **niente `capabilities`**. Non si fa
override di tool né del modello, quindi all'installazione non c'è nessun consenso da
chiedere all'utente.

> ⚠️ Il manifest e il codice devono restare allineati, in due punti: le registrazioni in
> `register()` e le variabili di `CONFIGURAZIONE` in `budget_sheets.py`. Ci sono test che
> lo verificano ([`tests/test_plugin.py`](tests/test_plugin.py)): aggiungere un hook in
> `__init__.py`, o una variabile obbligatoria al motore, senza dichiararlo qui fa fallire la
> suite.

### 4.2 `__init__.py` — le cinque superfici

Espone `register(ctx)`, che Hermes chiama al caricamento. Contiene cinque funzioni, una per
superficie, più il comando slash.

#### `forza_instradamento(**kwargs)` — middleware `tool_request`

```python
args["nuova"] = not budget_sheets.in_dialogo()
```

Deriva `nuova` dalla bozza su disco e **scarta quello che ha deciso il modello**. È la
superficie più preziosa delle cinque, per due ragioni:

1. È la sorgente di errore più cara: `nuova` sbagliato in un senso fonde due transazioni,
   sbagliato nell'altro butta via un dialogo a metà.
2. Non richiede giudizio: se c'è una bozza aperta, il turno è una continuazione. Sempre.

Il middleware `tool_request` gira **prima** di availability check, guardrail, approvazioni
ed esecuzione: è un vincolo vero, non un suggerimento. Ritorna `None` (= nessuna modifica)
per qualsiasi tool diverso da `registra_transazione`.

#### `inietta_stato(**kwargs)` — hook `pre_llm_call`

Se c'è una bozza aperta, inietta nel contesto un'istruzione:

> «C'è una transazione a metà: l'ultima domanda di registra_transazione aspetta risposta.
> Richiamalo passando in `risposta` quello che ha appena scritto l'utente, testuale. Non
> ricominciare da capo, non ricostruire l'elenco delle categorie e non riassumere: ci pensa
> il tool.»

Due dettagli non negoziabili:

- **legge dal disco, non dalla sessione** — così sopravvive alla compressione del contesto,
  che è il modo tipico in cui un dialogo a metà si perde;
- **inietta un'istruzione, non i campi raccolti** — dare i campi in pasto al modello sarebbe
  un invito a ricomporre a mano il riepilogo che lo script compone già per intero.

#### `blocca_scorciatoie(tool_name, args, **kwargs)` — hook `pre_tool_call`

Se il tool è `terminal` e il comando cita `budget_sheets`, blocca con un messaggio che
rimanda al tool giusto. Lo script **resta** una CLI funzionante per l'uso a mano da un
terminale umano; quello che non deve succedere è che ci arrivi l'agente, perché shellandolo
si salterebbero middleware e hook — cioè esattamente i vincoli che questo plugin esiste per
imporre.

#### `resa_verbatim(**kwargs)` — hook `transform_llm_output`

```python
return tools.ritira(kwargs.get("session_id"))
```

Una riga, ed è il punto in cui «stampa il messaggio parola per parola» smette di essere una
richiesta al modello e diventa un fatto. L'hook scatta una volta per turno, a ciclo dei tool
concluso, e la prima stringa non vuota **sostituisce** la risposta del modello.

Se il turno non ha chiamato il tool, la cassetta è vuota, si ritorna `None` e Hermes si
comporta come sempre — niente platform handler, nessun rischio di mangiarsi i flussi core
(approvazioni, selettore modello, prompt di chiarimento).

#### `pulisci(**kwargs)` — hook `on_session_end`

Igiene: se un turno deposita un messaggio e `transform_llm_output` non scatta (un errore a
metà strada), quel messaggio non deve ricomparire tre turni dopo.

#### `/spesa [testo]` — comando slash

L'innesco esplicito per quando il messaggio è troppo scarno perché il trigger scatti da
solo. Fa `ctx.inject_message(f"Registra questa transazione: {testo}")`. **L'estrazione dei
campi resta al modello**: è la parte che sa fare, e farla qui con una regex sarebbe un passo
indietro.

### 4.3 `schemas.py` — il prompt

L'unica cosa che il modello legge a ogni turno. Contiene:

- **`TRIGGER`** — la `description` del tool. Decide *quando* il tool si attiva. È scritta
  per essere aggressiva di proposito: elenca spesa/pagamento/acquisto/incasso/rimborso/
  versamento, cita esplicitamente le foto di scontrini, dice «anche se il messaggio è breve
  tipo "benzina 50"», e chiude con «richiamalo a ogni turno finché la transazione non è
  chiusa: è lui a condurre il dialogo e a ricordarsi i campi già raccolti».
- **`REGISTRA_TRANSAZIONE`** — lo schema JSON dei nove parametri. Nessuno è `required`.
- **`schema(conti)`** — lo schema che si registra davvero: mette i `CONTI` dell'istanza
  nell'`enum` di `conto`, o toglie il parametro se non ce ne sono.
- **`CAMPI_TOOL`** — la tupla dei parametri che l'handler gira allo script.

I parametri, e cosa insegnano al modello:

| Parametro | Regola nel prompt |
|---|---|
| `risposta` | «testuale, non interpretarlo e non tradurlo: ci pensa il tool a capire a quale campo appartiene» |
| `importo` | come l'ha scritto l'utente, niente simboli di valuta, **nessun cambio valuta mai** |
| `data` | solo se indicata; accetta espressioni relative passate così come sono |
| `categoria` | nome o numero, solo se il messaggio la rende evidente: viene registrata senza altre domande. Nel dubbio si omette; **non inventarne** |
| `sottocategoria` | «come la categoria» |
| `descrizione` | sintetica; se il messaggio non dice niente, vuota; **non chiederla mai** |
| `conto` | uno dei valori dell'`enum`, solo se il messaggio lo nomina; altrimenti si omette. **Non dedurlo e non chiederlo mai** |
| `note` | sempre stringa vuota |
| `annulla` | true solo se l'utente lascia perdere |

> **`nuova` non è un parametro, e non è una dimenticanza.** Decidere se il turno apre una
> transazione nuova non è un giudizio, è una lettura del disco. La fa il middleware.

### 4.4 `tools.py` — handler e cassetta

#### La cassetta

```python
_ULTIMO = {}                    # session_id → messaggio
_ULTIMO_LOCK = threading.Lock()
```

Deposito del messaggio dell'ultimo turno, per sessione. Lo riempie l'handler, lo svuota
`transform_llm_output` con `ritira()` (che fa `pop`: una volta sola). Sta **in memoria e non
in `ctx.state`** di proposito: vale per un turno solo, e uno stato che deve morire subito è
meglio che non sopravviva a un riavvio.

#### `registra_transazione(args, **kwargs)`

Un turno di dialogo. Rispetta le tre regole degli handler di Hermes:

1. **ritorna sempre una stringa JSON**;
2. **non solleva mai** — un'eccezione che esce di qui disabilita il tool per il resto della
   sessione;
3. accetta `**kwargs`.

Il corpo è breve: filtra `args` per `CAMPI_TOOL` scartando i `None`, forza
`nuova = bool(args.get("nuova", False))`, chiama `budget_sheets.esegui(**campi)`, deposita
`payload["messaggio"]` nella cassetta, e **ritorna al modello solo `{stato, messaggio}`**.

> Il ritorno ridotto è architetturale, non cosmetico: `opzioni` e `intervallo` esistono nel
> payload per test e diagnostica, ma se il modello li vede prima o poi ricompone l'elenco a
> mano.

### 4.5 `budget_sheets.py` — il motore

Circa 1170 righe, organizzate in strati. Dal basso verso l'alto:

| Righe | Strato | Responsabilità |
|---|---|---|
| 41-166 | **Costanti e configurazione** | percorsi dal profilo, lettura di ambiente e `.env`, id del foglio, anno del budget, posizione e TTL della bozza |
| 168-236 | **Auth** | OAuth: refresh del token, cache su file con margine di 60 s |
| 238-265 | **HTTP** | `_api_request` con auto-retry una volta sola sul 401 |
| 267-431 | **Tassonomia** | parsing di `tassonomia.yaml`, lookup per id/nome, derivazione del tipo |
| 433-599 | **Validazione** | data (assoluta e relativa), anno del budget, configurazione, importo (formati IT/EN), sì/no |
| 601-683 | **Bozza** | lock, load, save atomico, TTL |
| 685-783 | **Logica del dialogo** | `unisci`, `normalizza`, `risolvi_risposta` |
| 785-905 | **Messaggi** | `componi_messaggio` — il testo intero da mostrare |
| 907-919 | **Sheets** | `append_row` |
| 921-1170 | **Orchestrazione + CLI** | `esegui`, `_turno`, `main` |

Le funzioni che contano davvero sono quattro, e sono in §6.

#### Note sugli strati bassi

**Auth.** `get_access_token()` riusa l'access token in cache finché mancano più di 60 s alla
scadenza, altrimenti fa refresh e riscrive il file **preservando il `refresh_token`** (Google
a volte ne emette uno nuovo, a volte no). Se il refresh token è revocato, `_do_refresh`
riconosce `invalid_grant` nel corpo della risposta e solleva un `RuntimeError` con
istruzioni leggibili.

**HTTP.** `_api_request` ritenta **una volta sola** sul 401: invalida la cache locale del
token, ne prende uno nuovo e ripete con `_retry=False`. Non c'è retry su 5xx o su errori di
rete — un fallimento diventa `errore_scrittura`, che mette la bozza in `chiedi_riprova` e
lascia all'utente la decisione di riprovare.

**Validazione dell'importo.** Riconosce quattro forme: `1.200,00` (IT con migliaia),
`12,50` (IT), `1.500` (solo migliaia), `30` e `30.50` (EN). Il segno lo porta il *tipo*, non
il numero: i negativi sono rifiutati. Il ramo `1.500 → 1500` esiste perché senza cadrebbe
nel fallback inglese e varrebbe 1,5 — è la regola che in SKILL.md era una tabella che il
modello applicava a memoria.

**Date relative.** `normalizza_data_relativa()` traduce «ieri», «altro ieri», «lunedì
scorso». Due scelte deliberate: `oggi` è iniettabile (un test che dipende dall'orologio
fallisce a mezzanotte e nessuno capisce perché) e **non si guarda mai avanti** (una spesa la
si registra dopo averla fatta; «domani» è quasi sempre un errore di battitura).

**Anno del budget: due guardie, non una.** Il foglio tiene un anno solo, e il vincolo si
applica in due punti che guardano cose diverse e non vanno confusi.

`_nell_anno()` ([`:467`](budget_sheets.py#L467)) è la regola su **una data**, e vive dentro
`normalizza()` insieme agli altri campi. Sta lì e non dentro `validate_data()` di proposito:
quella è un predicato di **formato**, e il formato di `10/09/2025` è ineccepibile —
`validate_data("31/12/1999")` è e resta `True`. Tenerle separate è ciò che permette al
rifiuto di dire la verità: `componi_messaggio()` distingue i due casi e produce «Questo
budget tiene solo il 2026, e «10/09/2025» è di un altro anno» invece di «non ho capito la
data», che sarebbe falso e manderebbe l'utente a riscrivere la stessa data nello stesso
formato. I due messaggi **non si scambiano mai**, e l'ordine dei controlli lo garantisce: il
formato viene prima, perché `31/02/2025` non è una data di un altro anno, è una data che non
esiste. Non c'è via di fuga e non è un'omissione: vedi le Decisioni di
[SPEC-03](specs/03-vincolo-anno-sulle-date.md).

`anno_disallineato()` è invece la guardia sulla **configurazione**, ed è la sola che sta
*fuori* dal flusso di `normalizza()`: non riguarda un campo, quindi il suo posto è all'inizio
del turno e non in coda alla validazione. A differenza delle date relative **non** ha un
`oggi` iniettabile: lì l'orologio è l'unico ingresso, qui i lati del confronto sono due e la
costante si patcha. Un parametro che la produzione non passa mai servirebbe solo a far dire
due anni diversi alla guardia e al messaggio, che legge `now()` per conto suo; i test che
provano il confine di mezzanotte spostano l'orologio. Il come e il perché stanno in §13.4.

**Sì e no.** `interpreta_si_no()` riconosce ~15 forme di sì e ~7 di no, e serve solo a
`chiedi_riprova`. `"1"` e `"2"`
sono deliberatamente fuori da entrambi gli insiemi: sarebbero ambigui contro un numero di
categoria se lo stato andasse alla deriva.

### 4.6 `tassonomia.yaml` — il dato

18 categorie con id 1..18, ciascuna con una lista `sottocategorie` (sempre presente, `[]` se
vuota) i cui id **ripartono da 1 dentro ogni categoria**: il «5» di *Cibo fuori* non è il
«5» di *Auto / Moto*.

Ogni voce ha un `tipo` (`uscita` | `entrata` | `entrambi`, default `uscita`). Quando una
categoria è `entrambi` — il caso di *Investimento* — il tipo si prende dalla sottocategoria,
che deve averne uno esplicito.

#### ⚠️ Vincoli di formato

`leggi_tassonomia()` ([`budget_sheets.py:298`](budget_sheets.py#L298)) è un **parser a
espressioni regolari riga per riga, non PyYAML**, perché sul server non si possono
installare pacchetti. Di conseguenza l'indentazione è semanticamente carica:

| Elemento | Indentazione | Forma richiesta |
|---|---|---|
| categoria | 2 spazi | `  - nome: "Sport"` — **doppi apici obbligatori** |
| attributi della categoria | 4 spazi | `    id: 5` — intero nudo, senza apici |
| sottocategoria | 6 spazi | `      - nome: "Palestra"` |
| attributi della sottocategoria | 8 spazi | `        id: 1` |

Qualsiasi deviazione (apici singoli, indentazione a 3 spazi, id quotato) viene **ignorata
silenziosamente**: la voce non entra nella mappa e sparisce dall'elenco mostrato all'utente,
senza errori. Vedi §13.1 per la procedura di modifica sicura.

---

## 5. Il flusso di un turno

```
                MESSAGGIO UTENTE
                       │
    ┌──────────────────▼──────────────────┐
 1  │ pre_llm_call · inietta_stato()      │  legge il DISCO
    │ bozza aperta? → inietta istruzione  │  (non la sessione)
    └──────────────────┬──────────────────┘
                       │
    ┌──────────────────▼──────────────────┐
 2  │ IL MODELLO                          │  ⚠ unico punto probabilistico
    │ vede schemas.TRIGGER nel system     │
    │ prompt → estrae i campi → chiama    │
    └──────────────────┬──────────────────┘
                       │
    ┌──────────────────▼──────────────────┐
 3  │ tool_request · forza_instradamento()│  args["nuova"] = not in_dialogo()
    │ SOVRASCRIVE la scelta del modello   │  ← prima di guardrail e approvazioni
    └──────────────────┬──────────────────┘
                       │
    ┌──────────────────▼──────────────────┐
 4  │ pre_tool_call · blocca_scorciatoie()│  riguarda solo il tool `terminal`
    └──────────────────┬──────────────────┘
                       │
    ┌──────────────────▼──────────────────┐
 5  │ handler tools.registra_transazione()│  → budget_sheets.esegui()
    │ deposita il messaggio nella cassetta│  → ritorna {stato, messaggio}
    └──────────────────┬──────────────────┘
                       │
    ┌──────────────────▼──────────────────┐
 6  │ _turno()  la macchina a stati       │  vedi §6
    └──────────────────┬──────────────────┘
                       │
    ┌──────────────────▼──────────────────┐
 7  │ transform_llm_output·resa_verbatim()│  ritira dalla cassetta e
    │ la risposta finale È il testo       │  SOSTITUISCE la risposta
    └──────────────────┬──────────────────┘
                       ▼
               TESTO ALL'UTENTE
```

**Il punto più importante di tutto il diagramma:** al passo 5 il modello riceve indietro
`{stato, messaggio}`, ma **cosa ne fa è irrilevante**. Qualunque cosa scriva al passo 6,
il passo 7 la butta e mette il testo composto dallo script. Il modello non può sbagliare il
testo mostrato all'utente perché non è lui a scriverlo.

---

## 6. La macchina a stati

### Le quattro funzioni che contano

#### `risolvi_risposta(stato, testo)` — [`:811`](budget_sheets.py#L811)

**Il cuore del sistema.** Lo script sa che domanda ha fatto, quindi sa a quale campo
appartiene la risposta:

```python
{"chiedi_data": "data", "chiedi_importo": "importo",
 "chiedi_categoria": "categoria", "chiedi_sottocategoria": "sottocategoria"}[stato]
```

`"5"` durante `chiedi_sottocategoria` diventa `{"sottocategoria": "5"}`. Per qualsiasi altro
stato ritorna `{}`: anche per `chiedi_riprova`, il cui sì/no non riempie un campo e si legge in
`_turno()`.

Questo è l'instradamento che prima toccava al modello, ed è dove sbagliava.

#### `unisci(campi, nuovi)` — [`:735`](budget_sheets.py#L735)

Fonde i campi nuovi nella bozza, ignorando i `None`. Tre regole:

1. **Regola d'oro: nel dubbio si fonde, mai si scarta.** Una fusione sbagliata si vede, perché
   il messaggio finale mostra la riga intera; uno scarto automatico sarebbe silenzioso e
   distruggerebbe quello che l'utente aveva già detto. Senza conferma, però, la si vede a riga
   già scritta: si corregge sul foglio.
2. **Cambiare categoria azzera la sottocategoria**: apparteneva alla categoria di prima. Il
   confronto passa da `_stessa_categoria()`, che normalizza — `"3"`, `"supermercato"` e
   `"Supermercato"` sono la stessa cosa, e ridire la categoria in un altro modo non deve far
   decadere una sottocategoria già scelta.
3. **Un conto vuoto o sconosciuto non sovrascrive quello già detto.** Il conto non si chiede
   mai: perderlo lo riporterebbe al predefinito senza che nessuno se ne accorga.

#### `normalizza(campi)` — [`:757`](budget_sheets.py#L757)

Valida in **ordine fisso** e ritorna il **primo** problema trovato:

```
data → importo → categoria → sottocategoria → tipo
```

Ritorna `(campi, stato, rifiutato)`. `stato` è `None` quando è tutto a posto, e allora la riga si scrive nello stesso turno; `rifiutato` è
il valore grezzo che non si è capito, per poterlo citare nel messaggio («Non ho trovato la
categoria «benzin».»).

**Azzera solo il campo incriminato**, non quelli a valle: è la differenza con il vecchio
gateway, che li cancellava tutti e obbligava il chiamante a ricordarseli.

Il primo passo fa **tre cose**, in quest'ordine: risolve le forme relative
(`normalizza_data_relativa()`), verifica il formato (`validate_data()`) e verifica l'anno
(`_nell_anno()`). È l'unico punto da cui ogni data passa — relativa, parlata o in cifre — ed
è il motivo per cui il vincolo d'anno sta qui e non dentro `validate_data()` (§4.5).

Il `conto` è fuori da quest'ordine perché non può fermare il dialogo: `trova_conto()` lo
riconosce, e se non c'è vale il primo di `CONTI`, o `""` se non ne è configurato nessuno.

Due comportamenti derivati dalla tassonomia, non dal chiamante:

- se la categoria non prevede sottocategorie, `sottocategoria` viene forzata a `""` e non
  viene mai chiesta — è ciò che eliminò la domanda senza risposta che mandava il dialogo in
  loop;
- se il tipo non è ricavabile (`entrambi` senza tipo sulla sottocategoria), lo stato è
  `errore_tassonomia`: è un errore di configurazione, non una domanda.

#### `componi_messaggio(stato, campi, ...)` — [`:855`](budget_sheets.py#L855)

Un ramo per stato, e ogni ramo ritorna il **testo intero** da mostrare, con elenco numerato
o riepilogo già dentro. `_elenco()` numera con **l'id della tassonomia, non con la
posizione**, così il contratto regge anche se un giorno gli id avranno dei buchi.

`chiedi_data` è l'unico stato con due testi diversi: data non capita e data di un altro anno
pongono la stessa domanda — «di che giorno?» — e la risposta va nello stesso campo, quindi
la differenza è **solo di parole** e vive qui invece che in uno stato in più. Le date
suggerite come esempio sono sempre `datetime.now()`: un letterale sarebbe una data che
`_nell_anno()` finisce per rifiutare appena `ANNO_BUDGET` si muove, e il plugin arriverebbe a
proporre una data che poi rifiuta.

### Gli stati

| Stato | Significato | Bozza dopo | Exit CLI |
|---|---|---|---|
| `chiedi_data` | data assente, non valida, o di un altro anno | salvata | 3 |
| `chiedi_importo` | importo assente o non valido | salvata | 3 |
| `chiedi_categoria` | categoria assente o non riconosciuta | salvata | 3 |
| `chiedi_sottocategoria` | sottocategoria assente o non riconosciuta | salvata | 3 |
| `chiedi_riprova` | tutto raccolto, ma la scrittura è fallita: si riprova? | salvata | 3 |
| `scritto` | ✓ riga sul foglio | **cancellata** | 0 |
| `annullata` | l'utente ha lasciato perdere | **cancellata** | 3 |
| `bozza_assente` | è arrivata una risposta senza una domanda aperta | — | 3 |
| `bozza_scaduta` | idem, ma la bozza era scaduta per TTL | — | 3 |
| `scrittura_in_corso` | un'altra invocazione sta già scrivendo | intatta | 3 |
| `errore_auth` | credenziali Google da rigenerare | → `chiedi_riprova` | 1 |
| `errore_scrittura` | Google ha rifiutato la scrittura | → `chiedi_riprova` | 2 |
| `errore_tassonomia` | tipo non ricavabile | **non toccata** | 5 |
| `errore_bozza` | non si riesce a salvare lo stato | non salvabile | 6 |
| `errore_anno` | anno civile ≠ `ANNO_BUDGET` | **non toccata** | 7 |
| `errore_configurazione` | manca `GOOGLE_SPREADSHEET_ID` o `ANNO_BUDGET` | **non toccata** | 8 |

Gli exit code valgono per l'uso da CLI; passando dal plugin conta solo `stato`. Il default è
3 (`EXIT.get(payload["stato"], 3)`), che copre tutti gli stati di dialogo e quelli terminali
benigni. `1, 2, 5, 6, 7, 8` sono la sequenza degli errori: il 7 e l'8 la continuano invece di
infilarsi in mezzo agli stati benigni.

**Il recupero dopo un errore di Google.** `errore_auth` e `errore_scrittura` mettono la bozza in
`chiedi_riprova`: si riprende con una parola invece di ridettare tutto, ma la scrittura non
riparte da sola. La bozza ha già tutti i campi, quindi senza questo stato qualunque messaggio
successivo la farebbe scrivere. «Sì» riscrive, «no» annulla; una risposta non capita, o un
campo cambiato nello stesso turno, rimostra la riga e rifà la domanda.

---

## 7. Albero decisionale completo

```
MESSAGGIO UTENTE
│
├─ pre_llm_call · inietta_stato()
│  └─ in_dialogo()?  ├─ NO → nessuna iniezione
│                    └─ SÌ → inietta l'istruzione di continuazione
│
├─ IL MODELLO DECIDE ────────────────────────────────── ⚠ unico punto probabilistico
│  │
│  ├─ (A) NON chiama il tool
│  │      └─ resa_verbatim ritorna None → Hermes normale → risposta libera
│  │         Rimedio: /spesa <testo>
│  │
│  └─ (B) chiama registra_transazione
│         │
│         ├─ tool_request → nuova = not in_dialogo()   [scelta del modello scartata]
│         ├─ pre_tool_call → passa (riguarda solo `terminal`)
│         │
│         └─ handler
│            │
│            ├─ (B0) eccezione da esegui()
│            │       → {"errore": …}, NIENTE depositato in cassetta
│            │       → transform_llm_output ritorna None
│            │       → ⚠ l'utente legge una PARAFRASI, non testo dello script
│            │
│            └─ _turno()  ── dentro flock ──
│               │
│               ├─ annulla=True ──────────────────────► «annullata»            ✓ cancellata
│               ├─ configurazione_mancante() ─────────► «errore_configurazione» ✗ bozza intatta
│               ├─ anno_disallineato() ───────────────► «errore_anno»          ✗ bozza intatta
│               │     └─ entrambe dopo `annulla` di proposito: chiudere una bozza
│               │        aperta non scrive niente e non deve restare impossibile
│               ├─ nuova=True → cancella_bozza()
│               ├─ stato == "scrittura_in_corso" ─────► «scrittura_in_corso»   (vedi §14.1)
│               ├─ risposta≠None ma nessuna bozza ────► «bozza_assente/scaduta»
│               │
│               ├─ risolvi_risposta(stato_prec, testo)
│               ├─ chiedi_riprova e «no» ─────────────► «annullata»            ✓ cancellata
│               ├─ unisci()      fonde, mai scarta
│               │
│               └─ normalizza()  ordine FISSO, primo problema vince
                  │
                  ├─ data non valida ──────────────► «chiedi_data»            ↻
                  ├─ importo non valido ───────────► «chiedi_importo»         ↻
                  ├─ categoria non trovata ────────► «chiedi_categoria»       ↻ +elenco
                  ├─ sottocategoria non trovata ───► «chiedi_sottocategoria»  ↻ +elenco
                  ├─ tipo non ricavabile ──────────► «errore_tassonomia»      ✗ bozza intatta
                  ├─ era chiedi_riprova, e non è un «sì» da solo
                  │                       ─────────► «chiedi_riprova»         ↻ +riepilogo
                  │     └─ risposta non sì/no → ripete con "Non ho capito."
                  │
                  └─ TUTTO A POSTO
                     │
                     ├─ salva_bozza() fallisce ─────► «errore_bozza»          ✗
                     ├─ marca "scrittura_in_corso"   ← marcatore anti-doppione
                     ├─ ESCE DAL LOCK                ← Google è lento
                     │
                     ├─ get_access_token() ko ──────► «errore_auth»           ✗ → riprova
                     ├─ append_row() ko ────────────► «errore_scrittura»      ✗ → riprova
                     └─ OK ─────────────────────────► «scritto»               ✓ riga scritta

  ↓ in tutti i casi tranne (A) e (B0)
transform_llm_output → la risposta finale È il testo di componi_messaggio()
```

---

## 8. Modello dei dati

### La bozza su disco

```jsonc
{
  "versione": 2,                     // BOZZA_VERSIONE: una versione ignota = bozza cancellata
  "aggiornato": 1758240000.0,        // epoch; oltre BOZZA_TTL la bozza è "scaduta"
  "stato": "chiedi_sottocategoria",  // la domanda a cui si sta aspettando risposta
  "campi": {
    "data": "18/09/2026",            // sempre gg/mm/aaaa dopo normalizza()
    "importo": 50.0,                 // float dopo normalizza(), stringa prima
    "categoria": "Auto / Moto",      // nome canonico dalla tassonomia
    "sottocategoria": "",
    "descrizione": "Benzina Esso",
    "conto": "N26",                  // "" solo se CONTI non è configurata
    "note": ""
  }
}
```

`CAMPI` (i sette campi persistiti) è definito a [`:189`](budget_sheets.py#L189). Nota che
`tipo` **non** è un campo persistito: si ricava a ogni turno dalla tassonomia con
`tipo_di()`. È l'unica scelta che garantisce che una correzione della tassonomia si applichi
anche a una bozza aperta.

### Il payload di un turno

`_emetti()` produce sempre le stesse dodici chiavi, sempre lo stato completo: `stato`,
`messaggio`, `data`, `importo`, `categoria`, `sottocategoria`, `tipo`, `descrizione`,
`conto`, `note`, `opzioni`, `intervallo`.

Di queste, **l'handler ne gira al modello solo due**: `stato` e `messaggio`. Le altre
esistono per la CLI, i test e la diagnostica.

### La riga sul foglio

`append_row()` scrive otto colonne in `A:H` del foglio `GOOGLE_SHEET_NAME` (oggi
`Transazioni 2026`):

| A | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|
| data | tipo | categoria | sottocategoria | importo | descrizione | conto | note |
| `18/09/2026` | `Uscita` | `Auto / Moto` | `Benzina` | `50.0` (float) | `Benzina Esso` | `N26` | `` |

`valueInputOption=USER_ENTERED`, `insertDataOption=INSERT_ROWS`.

---

## 9. Concorrenza, durabilità, idempotenza

### Il lock

`_bozza_lock()` ([`:620`](budget_sheets.py#L620)) è un `flock` esclusivo su
`<BOZZA_FILE>.lock`, esposto come context manager. Serializza il ciclo
**leggi → fondi → scrivi**: senza, due invocazioni ravvicinate leggono la stessa bozza e la
seconda scrittura perde il campo della prima.

Tre proprietà da preservare:

1. **Non va mai tenuto durante la chiamata HTTP a Google** — una richiesta appesa
   bloccherebbe ogni turno successivo per tutto il TTL. Per questo `_turno` esce dal lock
   prima di `get_access_token()` e lo riprende dopo.
2. **Se non si riesce ad aprire il file di lock, si procede senza** — meglio degradati che
   fermi.
3. **Non è rientrante.** `_bozza_lock` apre un fd nuovo a ogni chiamata e usa `flock`:
   una riacquisizione annidata nello stesso processo si impianterebbe. Per questo
   `stato_corrente()` prende il lock e lo rilascia **prima** di ritornare.

### La scrittura atomica

`salva_bozza()` scrive su un temporaneo `<BOZZA_FILE>.<pid>.tmp` con
`O_CREAT|O_WRONLY|O_TRUNC|O_NOFOLLOW` e `0600`, fa `flush` + `fsync`, poi `os.replace()`.
Un lettore vede la bozza vecchia o la nuova, mai metà.

`O_NOFOLLOW` e `0600` non sono paranoia: il fallback in `/tmp` è un percorso prevedibile e
condiviso, e in quel file c'è quanto e dove spende una famiglia.

### Il marcatore anti-doppione

Prima di uscire dal lock per chiamare Google, `_turno` salva lo stato
`scrittura_in_corso`. Se arrivasse un secondo turno mentre Google risponde, troverebbe il
marcatore invece di mandare la stessa riga una seconda volta — **un doppione su un foglio di
spese non lo nota nessuno**.

> ⚠️ Questo meccanismo ha oggi un difetto che lo rende inefficace quando si passa dal
> plugin. Vedi §14.1.

### Tolleranza ai guasti

`carica_bozza()` tratta **qualunque** anomalia — file assente, JSON rotto, versione ignota —
come «nessuna bozza»: chi sta registrando una spesa non deve mai vedere un traceback.

---

## 10. Invarianti da non rompere

Ognuna di queste ha un test che la sorveglia. Se una modifica ne infrange una, la suite
fallisce — ed è voluto.

| # | Invariante | Dove è sorvegliata |
|---|---|---|
| I1 | Nessun nome di categoria compare nel prompt del modello | `tests/test_schemas.py:93` |
| I2 | Nessun messaggio dello script compare nel prompt | `tests/test_schemas.py:~81` |
| I3 | Lo schema non conosce percorsi, interprete, flag CLI, id del foglio | `tests/test_schemas.py` |
| I4 | Il manifest dichiara esattamente ciò che `register()` registra | `tests/test_plugin.py` |
| I5 | L'handler non solleva mai e ritorna sempre una stringa JSON | `tests/test_plugin.py` |
| I6 | `nuova` deriva dal disco, mai dal modello | `tests/test_plugin.py` |
| I7 | `transform_llm_output` sostituisce la risposta col testo dello script | `tests/test_plugin.py` |
| I8 | I numeri mostrati sono gli id della tassonomia, non le posizioni | `tests/test_budget_sheets.py:917` |
| I9 | Non si chiede mai una sottocategoria a una categoria che non ne ha | `tests/test_budget_sheets.py:751` |
| I10 | Niente arriva sul foglio con un campo mancante, e dopo un errore di Google la scrittura non riparte senza un «sì» | `tests/test_budget_sheets.py` (`TestCli`) |
| I11 | La suite non tocca mai la rete né il foglio vero | mock con `side_effect` che solleva |
| I12 | Con l'anno disallineato non arriva niente sul foglio | `tests/test_budget_sheets.py` (`TestGuardiaAnno`) |
| I13 | Senza id del foglio o senza anno non arriva niente sul foglio | `tests/test_budget_sheets.py` (`TestGuardiaConfigurazione`) |
| I14 | Il codice non nomina nessuna istanza: niente id del foglio, anno o profilo di default | `tests/test_budget_sheets.py` (`TestConfigurazione`) |
| I15 | `requires_env` del manifest = `CONFIGURAZIONE` del motore | `tests/test_plugin.py` |
| I16 | La suite non vede mai un profilo vero: `BUDGET_PROFILE_DIR` è sempre una directory vuota | `tests/percorsi.py` |

---

## 11. Configurazione e deploy

### Dove sta la configurazione

Il codice non nomina nessuna istanza. Tutto quello che cambia da una famiglia all'altra sta
nel **profilo Hermes in cui il plugin è installato**: Hermes mette il plugin in
`<profilo>/plugins/<nome>/`, e il profilo è la cartella due livelli sopra.

| Nel profilo | Cosa contiene | Chi lo crea |
|---|---|---|
| `.env` | `GOOGLE_SPREADSHEET_ID`, `ANNO_BUDGET`, eventualmente `GOOGLE_SHEET_NAME` e `CONTI` | `hermes plugins install`, che le chiede; o a mano |
| `google_client_secret.json` | il client OAuth «App desktop» del progetto Google Cloud | chi installa |
| `google_token.json` | token con refresh | `setup_google.py codice` |
| `bozza_transazione.json` | lo stato del dialogo in corso | lo script |

Lo stesso commit, quindi, gira su istanze diverse con fogli e account Google diversi.

**Il profilo si ricava dalla posizione del plugin, non da `HERMES_HOME`.** La variabile
dipende da come è stato avviato il processo: nel container il Dockerfile la imposta a
`/opt/data`, anche quando il plugin sta in `/opt/data/profiles/<profilo>/plugins/`, e da una
shell di solito non c'è. Con `HERMES_HOME` il plugin cercava token e credenziali nella
cartella sbagliata; la posizione del plugin invece non sbaglia. Vedi
[SPEC-07](specs/07-profilo-dalla-posizione-del-plugin.md).

### Costanti

Tutte in cima a [`budget_sheets.py:41-159`](budget_sheets.py#L41-L159):

| Costante | Da dove | Note |
|---|---|---|
| `PLUGIN_DIR` | `__file__` | la cartella del plugin; `abspath` e non `realpath`, così un plugin collegato con un symlink appartiene al profilo del link |
| `PROFILE_DIR` | `BUDGET_PROFILE_DIR`; altrimenti due livelli sopra `PLUGIN_DIR`, se il padre si chiama `plugins`; altrimenti `~/.hermes` | il profilo Hermes |
| `TOKEN_FILE` | `<PROFILE_DIR>/google_token.json` | token con refresh |
| `CRED_FILE` | `<PROFILE_DIR>/google_client_secret.json` | credenziali OAuth |
| `GOOGLE_SPREADSHEET_ID` | ambiente, poi `.env` | il foglio di destinazione; **obbligatoria**, nessun default |
| `ANNO_BUDGET` | ambiente, poi `.env` | l'anno delle transazioni; **obbligatoria**, nessun default; `None` se non sono quattro cifre. Si aggiorna una volta l'anno, e una guardia presidia lo scarto (§13.4) |
| `GOOGLE_SHEET_NAME` | ambiente, poi `.env` | per default `Transazioni {ANNO_BUDGET}` |
| `CONTI` | ambiente, poi `.env` | i conti ammessi, separati da virgola; il primo è il predefinito. **Facoltativa**: senza, la colonna «conto» resta vuota |
| `CONFIGURAZIONE` | — | i nomi delle obbligatorie: le cerca `configurazione_mancante()`, le dichiara `requires_env` |
| `TASSONOMIA_FILE` | accanto allo script | in `PLUGIN_DIR` |

`ANNO_BUDGET` e `GOOGLE_SHEET_NAME` non sono la stessa cosa e non vanno confusi: il primo
dice **quale anno il budget tiene**, il secondo **dove si scrive**. Oggi il nome del foglio
parla dell'anno e per comodità lo eredita, ma un foglio che tenesse più anni si chiamerebbe
solo `Transazioni` — e `ANNO_BUDGET` continuerebbe a valere lo stesso.

### Come si leggono

`_config(nome)` guarda **prima l'ambiente, poi `<PROFILE_DIR>/.env`**, e la stringa vuota
vale come «non impostato» in entrambi. Se il processo Hermes è avviato sul profilo del plugin,
il secondo passo non fa niente: il `.env` è già nell'ambiente. Serve quando non lo è: da una
shell, o con `HERMES_HOME` su un'altra cartella. Il parser è il minimo — `CHIAVE=valore`,
commenti, `export`, apici — e non sovrascrive mai l'ambiente.

| Variabile | Default | Uso |
|---|---|---|
| `GOOGLE_SPREADSHEET_ID` | — | l'id del foglio: la parte dell'URL fra `/d/` e `/edit` |
| `ANNO_BUDGET` | — | l'anno del budget |
| `GOOGLE_SHEET_NAME` | `Transazioni {ANNO_BUDGET}` | il nome della scheda, per svincolarlo dall'anno |
| `CONTI` | (nessun conto) | l'elenco dei conti, es. `N26,BBVA,contanti` |
| `BUDGET_PROFILE_DIR` | (la posizione del plugin) | override del profilo — **usato dai test** |
| `BUDGET_BOZZA_FILE` | (vedi sotto) | override del percorso della bozza — **usato dai test** |
| `BUDGET_BOZZA_TTL_MIN` | `15` | TTL della bozza in minuti; un valore storto non fa esplodere l'import |

**Ogni variabile si chiama come la costante che imposta.** Non c'è una seconda parola da
ricordare né un prefisso da indovinare: letto `ANNO_BUDGET` nel codice, si sa già cosa
scrivere nel `.env`. È anche ciò che permette a `configurazione_mancante()` di cercarle per
nome. Le `BUDGET_*` ne restano fuori, e le usano i test: le due `BUDGET_BOZZA_*` sono
anteriori alla convenzione, e `BUDGET_PROFILE_DIR` decide dove sta il `.env`, quindi non può
stare dentro.

**Una configurazione mancante non fa fallire l'import, e nemmeno una storta.** Un
`GOOGLE_SPREADSHEET_ID` vuoto, o un `ANNO_BUDGET` che non è un anno, danno lo stato
`errore_configurazione` all'inizio di ogni turno, con un messaggio che nomina la variabile e
il `.env`. Fino a SPEC-05 un anno storto faceva fallire l'import («meglio non partire»): aveva
senso finché la variabile serviva alle prove da terminale, non più ora che la scrive chi
installa. In un plugin un import fallito vuol dire tool sparito, e a «benzina 50»
risponderebbe il modello per conto suo — la parafrasi che tutta l'architettura serve a
impedire. Vedi [SPEC-05](specs/05-configurazione-per-istanza.md).

**Limite: un profilo per processo.** `os.environ` è globale, e le costanti di questo modulo si
fissano all'import con il profilo che c'era allora. Un processo Hermes che servisse più
profili insieme li distinguerebbe per richiesta, e questo modulo non se ne accorgerebbe. Oggi
ogni istanza è un processo suo; il giorno che non lo fosse, la configurazione andrebbe letta
a ogni turno.

**La suite si dà un profilo finto**, in [`tests/percorsi.py`](tests/percorsi.py) — l'unico
modulo che ogni file di test importa *prima* di `budget_sheets`, che legge la configurazione
all'import:

- `BUDGET_PROFILE_DIR` è una directory temporanea vuota, **assegnata** e non `setdefault`:
  sul server il repo sta dentro il profilo vero, e senza la suite ne vedrebbe token, `.env` e
  bozza;
- `ANNO_BUDGET` è l'anno civile, con `setdefault`. Senza, la guardia sul cambio d'anno
  renderebbe rossa in blocco ogni prova che esegue un turno il 1° gennaio (misurato:
  `ANNO_BUDGET=2025 make test` ne produce un centinaio); con `setdefault`,
  `ANNO_BUDGET=2025 make test` resta una prova possibile;
- `GOOGLE_SPREADSHEET_ID` è `foglio-di-prova`, con `setdefault`;
- `CONTI` è `N26,BBVA,contanti`, **assegnata**: i casi di eval nominano questi.

Il test che rileggeva l'anno di default dal sorgente, e diventava rosso a Capodanno, non c'è
più, perché non c'è più un default nel sorgente. Lo scarto fra l'anno configurato e quello
civile lo presidia `anno_disallineato()`, a runtime e per ciascuna istanza.

### Dove vive la bozza

```python
if os.path.isdir(PROFILE_DIR):  →  <PROFILE_DIR>/bozza_transazione.json
else:                           →  <tmpdir>/budget_bozza_transazione.json
```

**La bozza sta fuori dal worktree git, ed è essenziale.** Due ragioni indipendenti:

1. `sync_budget_skill.sh` fa `git add -A` dentro la directory del plugin: un percorso fuori
   dal worktree è **irraggiungibile**, non solo ignorato. È una garanzia più forte di una
   riga in `.gitignore`, che un `git add -f` o un merge sbagliato vanificherebbero — e lì
   dentro c'è lo storico di spesa della famiglia.
2. **Hermes sostituisce la directory del plugin a ogni update.** Uno stato scritto lì dentro
   sparirebbe insieme alla vecchia versione.

> Su una macchina di sviluppo il checkout non sta sotto `plugins/`, quindi `PROFILE_DIR` è
> `~/.hermes`; senza Hermes non esiste, e la bozza finisce in `/tmp`.
> È il motivo per cui i test impostano `BUDGET_BOZZA_FILE` **prima** di caricare il plugin:
> senza, userebbero la bozza vera del profilo.

### Il primo consenso: `setup_google.py`

Un'istanza nuova non ha un token. Lo crea [`setup_google.py`](setup_google.py), stdlib come il
resto, in tre passi, lanciando la copia installata nel profilo:

| Comando | Cosa fa |
|---|---|
| `url` | stampa l'indirizzo del consenso e salva il verifier PKCE in `<PROFILE_DIR>/budget_oauth_pending.json` (`0600`) |
| `codice "<indirizzo>"` | scambia il codice con un token e scrive `google_token.json` (`0600`) nel formato che legge `get_access_token()` |
| `verifica` | configurazione, client, token, foglio raggiungibile, scheda presente, anno allineato; legge solo titolo e nomi delle schede, **non scrive** |

Le scelte che contano:

- **Un solo scope, `spreadsheets`**, quello dichiarato in [`privacy.md`](privacy.md). Il
  `setup.py` della skill google-workspace di Hermes, a cui rimandava il vecchio messaggio
  d'errore, chiede anche Gmail, Drive e Calendar.
- **Funziona senza browser sul server.** Il redirect è `http://localhost:1`, dove non ascolta
  nessuno: il browser, anche su un altro computer, si ferma su una pagina che non si carica, e
  l'indirizzo con il codice si copia dalla barra. Serve un client «App desktop», l'unico che
  accetta il loopback; `url` rifiuta gli altri.
- **PKCE e `state`**: il codice passa da un copia-incolla, e senza il verifier, che non lascia
  mai il server, non si scambia.
- **`codice` non sostituisce un token esistente senza `--force`.** Il file ha lo stesso nome
  di quello della skill google-workspace, e sostituirlo in silenzio toglierebbe l'accesso a
  quell'integrazione. Il controllo viene prima della rete: il codice vale una volta sola.
- **Lo scope concesso si controlla.** Il consenso di Google ha le caselle, e si può accettare
  senza spuntare quella dei fogli: in quel caso `codice` si ferma invece di salvare un token
  che fallirebbe alla prima scrittura.

Il nome non contiene `budget_sheets`, quindi `blocca_scorciatoie` non lo ferma: l'agente può
lanciarlo dal terminale, se chi installa preferisce incollargli l'indirizzo in chat. Non può
scrivere righe sul foglio. Vedi [SPEC-06](specs/06-consenso-oauth-incluso.md).

### Installazione

```bash
hermes plugins install l33tleandrew/budget-familiare --ref <sha-40>
hermes plugins enable budget-familiare
hermes plugins list        # ✓ budget-familiare v1.0.0 (1 tools, 4 hooks)
```

I plugin generali sono disabilitati di default: senza `enable` non carica. Il `--ref` vuole
uno SHA esatto di 40 caratteri — tag e branch vengono rifiutati.

`install` chiede le variabili di `requires_env` e le salva nel `.env` del profilo attivo: per
un profilo che non è quello di default va lanciato come `hermes -p <profilo> plugins install
…`. La procedura completa per un'istanza nuova, con il foglio e le credenziali Google, sta nel
[README](README.md).

### Sincronizzazione dal server

`scripts/sync_budget_skill.sh` gira da cron ogni 30 minuti sul server. Entra in
`$BUDGET_PLUGIN_DIR` (default `/opt/data/profiles/budgetingagent/plugins/budget-familiare`)
e, se il worktree è sporco, fa `git add -A` + commit `auto-sync: <ts>` + `git push origin main`.

> ⚠️ **Il checkout sul server è il repo.** Una modifica fatta lì viene committata e
> pushata da sola, senza revisione. Non c'è nessun gate.

> ⚠️ **Solo sull'istanza di sviluppo.** Il cron va installato su un'istanza sola: su una
> seconda spingerebbe su `main` anche lei, con le sue modifiche locali e senza revisione.

---

## 12. Test ed eval

341 test, tutti con la sola stdlib, in un paio di secondi. `make test` li esegue tutti.

| Comando | Cosa gira |
|---|---|
| `make test` | tutto quello che gira offline |
| `make plugin` | solo le cinque superfici |
| `make eval` | rigioca le conversazioni di `casi_eval.json`, deterministica |
| `make eval-smemorato` | eval avversariale: un modello che non ricorda niente deve arrivare in fondo |
| `make eval-modello` | ⚠️ chiamate a pagamento, richiede `pip install anthropic` |

### Cosa copre cosa

| File | Verifica |
|---|---|
| `test_budget_sheets.py` | il motore: validazione, tassonomia, macchina a stati, CLI con exit code, strato di rete sotto mock |
| `test_plugin.py` | le cinque superfici e il manifest |
| `test_schemas.py` | cosa il modello **non** deve sapere, e che il prompt resti corto |
| `test_setup_google.py` | il consenso OAuth e la verifica: parametri PKCE, formato e permessi del token, `--force`, nessuna scrittura sul foglio |
| `eval_protocollo.py` | il protocollo: messaggi mostrati, trappole, riga finale |
| `eval_smemorato.py` | resistenza: modelli che dimenticano tutto fra un turno e l'altro |
| `eval_modello.py` | l'interpretazione reale: un modello legge lo schema e si misura cosa ne ricava |

### Perché non si tocca mai Google Sheets

`get_access_token` e `append_row` sono sostituite a ogni giro, e `urllib.request.urlopen` è
sotto mock con un `side_effect` che **solleva**: se un giorno lo script provasse a
raggiungere la rete per altre vie, l'eval fallisce invece di scrivere davvero. I test
che lanciano lo script come processo vero si fermano prima di chiedere un token.

`eval_modello.py` non esegue comandi affatto: chiede al modello *quali* campi passerebbe,
non glieli fa passare. Non ha fallback server-side sulle richieste rifiutate — in un'eval un
instradamento silenzioso verso un altro modello falserebbe la misura, che serve proprio a
dire come si comporta *quel* modello.

---

## 13. Playbook: come fare le modifiche comuni

### 13.1 Aggiungere, rinominare o rimuovere una categoria

**Sorgente unica:** `tassonomia.yaml`. Nessun file di runtime contiene nomi di categoria.

**Procedura:**

1. Modifica `tassonomia.yaml` rispettando i vincoli di formato di §4.6 (doppi apici,
   indentazione 2/4/6/8, id interi nudi, `sottocategorie: []` se vuota).
2. Se la categoria ha `tipo: entrambi`, **ogni** sottocategoria deve avere il proprio
   `tipo:`, altrimenti si ottiene `errore_tassonomia` e nulla viene scritto.
3. Verifica il parsing prima di toccare i test:
   ```bash
   python3 -c "import budget_sheets as b; \
     [print(c['id'], c['nome'], [s['id'] for s in c['sottocategorie']]) \
      for c in b.leggi_tassonomia()]"
   ```
4. Aggiorna i punti che hanno **copiato** il dato:
   - [`tests/test_budget_sheets.py:396`](tests/test_budget_sheets.py#L396) — il conteggio `18`
   - [`tests/test_budget_sheets.py:400-414`](tests/test_budget_sheets.py#L400-L414) — nomi,
     insieme delle categorie senza sottocategorie, lista ordinata delle sottocategorie di
     *Cibo fuori*
   - [`tests/test_budget_sheets.py:425-433`](tests/test_budget_sheets.py#L425-L433) — id→nome
     per 1/3/18 e gli id fuori range (`0, 19, 99`: il `19` va alzato se aggiungi categorie)
   - [`tests/test_budget_sheets.py:914-915`](tests/test_budget_sheets.py#L914-L915) —
     `"\n2. Supermercato"`, `"\n18. Rimborso"`
   - [`tests/eval_smemorato.py:204-205`](tests/eval_smemorato.py#L204-L205) —
     `"\n3. Cibo fuori / bevute"`, `"\n5. Ristorante"`
   - `tests/casi_eval.json` — solo se tocchi una delle voci usate nei 19 casi
   - [`README.md:8-17`](README.md#L8-L17) — il dialogo d'esempio
5. `make test`

**Due trappole:**

- **Gli id sono i numeri che l'utente digita.** Rinumerare cambia l'interfaccia. Riusare un
  id liberato da una rimozione è meno invasivo che rinumerare.
- **Non scegliere nomi generici.** [`tests/test_schemas.py:93`](tests/test_schemas.py#L93)
  pretende che nessun nome di categoria compaia nel prompt: un nome come «Nota», «Importo» o
  «Descrizione» farebbe fallire il test per collisione con il testo dello schema.

> ⚠️ **`_TASSONOMIA_CACHE` è globale di processo e non viene mai invalidata**
> ([`:295`](budget_sheets.py#L295)). Dopo aver modificato `tassonomia.yaml` sul server serve
> un ricaricamento del plugin (o un riavvio del processo Hermes) perché la modifica abbia
> effetto. Da CLI non si nota, perché ogni invocazione è un processo nuovo.

### 13.2 Cambiare un messaggio mostrato all'utente

Unico posto: [`componi_messaggio()`](budget_sheets.py#L855). Non esistono copie altrove — è
l'invariante I2. Controlla però le asserzioni letterali in `test_budget_sheets.py` e in
[`eval_smemorato.py:197-205`](tests/eval_smemorato.py#L197-L205), che legge il testo mostrato
per trovarci dentro il numero da digitare. `casi_eval.json` invece non contiene testo di
messaggi: i suoi `stati_attesi` sono nomi di stato.

### 13.3 Aggiungere un campo alla transazione

Tocca cinque punti, in quest'ordine:

1. `CAMPI` ([`:189`](budget_sheets.py#L189)) — se il campo va persistito nella bozza;
2. `CAMPI_TOOL` + `properties` in [`schemas.py`](schemas.py) — se il modello deve estrarlo;
3. `normalizza()` — se serve validazione e una domanda dedicata (nuovo stato `chiedi_*`);
4. `risolvi_risposta()` — la mappa stato→campo;
5. `ETICHETTE` ([`:831`](budget_sheets.py#L831)) e `append_row()` — riepilogo e colonna.

Se aggiungi uno stato `chiedi_*`, aggiungi anche il ramo in `componi_messaggio()`: il
fallback ritorna `dettaglio`, cioè stringa vuota, e l'utente vedrebbe un messaggio vuoto.

### 13.4 Cambiare il foglio a inizio anno

Si fa **istanza per istanza**: ogni famiglia ha il suo foglio, e la scheda del nuovo anno la
crea ciascuna sul proprio. Non serve una release.

**L'ordine conta: prima la scheda sul foglio, poi l'anno.** Finché l'anno civile e
`ANNO_BUDGET` non combaciano, `anno_disallineato()`
([`:486`](budget_sheets.py#L486)) blocca ogni turno con lo stato `errore_anno` e il plugin
non registra niente — lo dice nominando entrambi gli anni. È deliberato: la scheda del nuovo
anno potrebbe non esistere ancora, e scrivere comunque su quella vecchia è peggio di un
errore. L'unica cosa che resta possibile è `annulla`, perché chi ha un dialogo a metà deve
poterlo chiudere anche a configurazione rotta.

Il confronto è `!=` e non `>`: portare avanti `ANNO_BUDGET` in anticipo blocca invece di far
finire le spese di dicembre in silenzio sulla scheda dell'anno dopo. Bloccarsi è rumoroso e
si annulla riportando indietro l'anno; una riga sul foglio sbagliato no.

Poi si cambia `ANNO_BUDGET` nel `.env` del profilo dell'istanza, **un punto solo**: il nome
della scheda ne discende. Le costanti si leggono all'import, quindi serve un riavvio di
Hermes. Se ci si dimentica, se ne accorge `errore_anno` il 1° gennaio, con un messaggio che
dice cosa fare.

**Cosa succede il giorno dopo.** Appena `ANNO_BUDGET` si sposta, `_nell_anno()` (§4.5) inizia
a rifiutare tutto ciò che è datato l'anno prima — comprese «ieri» e «l'altro ieri» dei primi
giorni di gennaio, che il plugin risolve *prima* di guardarle. Le spese di fine dicembre non
si registrano più, e non c'è una via di fuga: è la conseguenza voluta di *«l'inserimento al
di fuori dell'anno in corso non deve essere possibile, mai»*
([SPEC-03](specs/03-vincolo-anno-sulle-date.md), «Decisioni»). Chi fa la migrazione deve
saperlo — e chi ha spese di fine anno da registrare fa bene a registrarle **prima** di
spostare l'anno.

Se un giorno il foglio smettesse di parlare dell'anno — una scheda `Transazioni` che li
tiene tutti — il nome si sgancia impostando `GOOGLE_SHEET_NAME` nel `.env`; e `ANNO_BUDGET`
resta a dire quali date il budget accetta.

### 13.5 Modificare il comportamento del trigger

`TRIGGER` in [`schemas.py:15`](schemas.py#L15). Tieni presente I3: lo schema non deve
conoscere percorsi, flag o messaggi. E dopo ogni modifica sostanziale vale la pena far girare
`make eval-modello` — è l'unica misura reale di quanto il trigger scatta, ed è a pagamento
proprio perché misura il modello vero.

---

## 14. Debito noto e problemi aperti

> Questa sezione è il motivo principale per cui il documento esiste. Sono problemi **noti e
> non risolti** allo stato attuale del codice, ordinati per impatto.

### 14.1 Il marcatore anti-doppione è irraggiungibile passando dal plugin

**Gravità:** media · **Probabilità:** bassa (finestra di pochi secondi)

`in_dialogo()` è definito come `stato_corrente().startswith("chiedi_")`. Lo stato
`scrittura_in_corso` non inizia per `chiedi_`, quindi `in_dialogo()` ritorna `False`,
quindi `forza_instradamento` imposta `nuova=True`, quindi `_turno` esegue `cancella_bozza()`
alla [riga 1092](budget_sheets.py#L1092) — **cancellando il marcatore prima di leggerlo** alla
[riga 1095](budget_sheets.py#L1095).

La guardia scatta solo da CLI, invocata senza `--nuova`.

**Conseguenze concrete**, se un secondo messaggio arriva mentre Google sta rispondendo:

1. il turno 2 apre una transazione nuova a campi vuoti e comincia a chiedere;
2. quando il turno 1 completa la scrittura, esegue `cancella_bozza()` alla
   [riga 1180](budget_sheets.py#L1180) e **cancella la bozza del turno 2**;
3. l'utente risponde alla domanda del turno 2 e riceve `bozza_assente`.

**Dove intervenire:** `in_dialogo()` ([`:1045`](budget_sheets.py#L1045)) — far sì che consideri
anche `scrittura_in_corso` come «dialogo in corso» — oppure spostare la guardia della riga
1050 prima del `if nuova` della riga 1046.

### 14.2 `bozza_scaduta` non raggiunge mai l'utente con quel nome

**Gravità:** nessuna oggi · **Da sapere prima di differenziare il messaggio**

`forza_instradamento` chiama `in_dialogo()` → `stato_corrente()` → `carica_bozza()`, che su
una bozza scaduta la **cancella già lì** e ritorna la stringa `"scaduta"`. Quando `_turno`
esegue, il file non c'è più: `carica_bozza()` ritorna `None` e lo stato emesso è
`bozza_assente`.

Oggi è innocuo perché [`componi_messaggio:911`](budget_sheets.py#L911) rende i due stati con
lo stesso testo. Ma se un giorno si volesse dire «la transazione di prima è scaduta» invece
di «non sto registrando niente», non basterebbe cambiare quel ramo.

### 14.3 Un'eccezione nell'handler fa tornare la parafrasi

**Gravità:** bassa · **Percorso:** ramo (B0) dell'albero

Se `budget_sheets.esegui()` solleva, l'handler cattura, ritorna `{"errore": …}` e **non
deposita nulla nella cassetta**. Di conseguenza `resa_verbatim` ritorna `None` e la risposta
finale torna a essere quella del modello — cioè una parafrasi dell'errore, esattamente ciò
che l'architettura esiste per impedire.

`esegui()` è scritta per non sollevare (tutti gli errori previsti diventano stati), quindi il
ramo si attiva solo su un bug o su un guasto imprevisto. Rimedio possibile: depositare un
messaggio di fallback prima di ritornare l'errore.

### 14.4 `_ULTIMO` con `session_id` assente

**Gravità:** bassa

`tools.deposita()` e `ritira()` usano `kwargs.get("session_id")` come chiave. Se Hermes non
lo passasse, tutte le sessioni condividerebbero la chiave `None` e due sessioni concorrenti
potrebbero scambiarsi il messaggio.

### 14.5 Stringhe e riferimenti stantii

| Dove | Cosa |
|---|---|
| [`budget_sheets.py:1194`](budget_sheets.py#L1194) | l'help di `--categoria` dice `references/tassonomia.yaml`: quella cartella non esiste più |
| [`tests/eval_modello.py:80`](tests/eval_modello.py#L80) | stessa etichetta stantia nel prompt dell'eval |
| [`tests/eval_protocollo.py:29`](tests/eval_protocollo.py#L29) | importa `TASSONOMIA` e non lo usa |
| [`tests/casi_eval.json:8`](tests/casi_eval.json#L8) | un commento cita ancora `SKILL.md`, rimossa in `5eb3258` |
| [`tassonomia.yaml:232`](tassonomia.yaml#L232) | la voce `"Altro"` di *Salute* ha due spazi in coda — l'unica riga del file in queste condizioni (c'è un test che ne verifica il trim) |

### 14.6 Interfaccia legacy a tipi misti

I wrapper `validate_categoria`, `validate_sottocategoria`, `find_categoria_by_id`,
`find_sottocategoria_by_id` ([`:401-445`](budget_sheets.py#L401-L445)) ritornano `False` in
caso di fallimento e una stringa (a volte `""`, che è falsy) in caso di successo. Sono
l'interfaccia storica, usata solo dai test; il codice di produzione usa
`trova_categoria`/`trova_sottocategoria`, che ritornano `None` o il dizionario. Non
aggiungere chiamanti ai wrapper.

### 14.7 Nessun retry sugli errori transitori di Google

`_api_request` ritenta solo sul 401. Un 503 o un timeout diventa `errore_scrittura`, che
porta a `chiedi_riprova` e delega all'utente il riprovare. È una scelta difendibile — meglio
chiedere che rischiare un doppione — ma è una scelta, non un'omissione.

### 14.8 Due chiamate al tool nello stesso turno scrivono due righe

**Gravità:** bassa · **Da quando non c'è la conferma** ([SPEC-08](specs/08-niente-conferma.md))

Se il modello chiama il tool due volte in un turno con tutti i campi, si scrivono due righe. È
giusto per «benzina 50 e caffè 2», è un doppione se la chiamata è la stessa ripetuta. In
entrambi i casi la cassetta tiene un solo messaggio, quindi l'utente legge solo l'ultimo
«Registrato».

---

## 15. Glossario

| Termine | Significato |
|---|---|
| **bozza** | lo stato del dialogo su disco: campi raccolti + stato + timestamp |
| **cassetta** | `tools._ULTIMO`: il deposito da cui `transform_llm_output` ripesca il testo del turno |
| **campo** | uno dei sei valori di una transazione (`CAMPI`) |
| **stato** | il nome del punto in cui si trova il dialogo (`chiedi_*`, `scritto`, `errore_*`…) |
| **superficie** | uno dei cinque punti di estensione di Hermes usati per vincolare il modello |
| **tassonomia** | l'albero categorie → sottocategorie, con il tipo (entrata/uscita) |
| **tipo** | `Entrata` o `Uscita`; **derivato** dalla tassonomia, mai persistito |
| **trigger** | la `description` del tool: ciò che decide se il modello si attiva |
| **resa verbatim** | la sostituzione della risposta del modello col testo dello script |

---

## Appendice — Dove guardare quando qualcosa non va

| Sintomo | Prima ipotesi | Dove guardare |
|---|---|---|
| Il tool non si attiva su un messaggio breve | trigger | `schemas.TRIGGER`; workaround `/spesa` |
| Una categoria non compare nell'elenco | formato YAML | §4.6 e §13.1; cache di processo |
| L'utente legge un testo parafrasato | la cassetta è vuota | rami (A) e (B0) di §7 |
| Un dialogo a metà «si dimentica» | TTL scaduto, o §14.1 | `BUDGET_BOZZA_TTL_MIN`, `carica_bozza()` |
| Due transazioni si fondono | `nuova` non derivato | `forza_instradamento`, `in_dialogo()` |
| «Non riesco a capire se … è entrata o uscita» | `entrambi` senza tipo sulla sotto | `tipo_di()`, `tassonomia.yaml` |
| La riga non arriva sul foglio | auth o rete | `errore_auth` / `errore_scrittura`; stderr; `setup_google.py verifica` |
| «Il budget non è configurato su questa istanza» | `.env` del profilo | §11; `setup_google.py verifica` dice quale profilo legge |
| Modifica alla tassonomia senza effetto sul server | `_TASSONOMIA_CACHE` | ricarica il plugin |
