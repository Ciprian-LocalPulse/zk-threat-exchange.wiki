# rule-mutator (Scheme)

**Autor: Ciprian Ștefan Pleșca**

## 1. Rol și rațiunea alegerii Scheme

Regulile de detecție sunt reprezentate ca date — o S-expression (AST), nu ca un matcher compilat opac. Deoarece Scheme este **homoiconic**, "rescrierea unei reguli de detecție" este literalmente "producerea unei liste noi" — fără patch-uri de bytecode, fără reîncărcare de plugin, fără restart. Aceasta este proprietatea care permite motorului să-și mute propria logică la runtime când `heuristics-engine` (Julia) raportează o deviație semnificativă statistic într-un tipar de atac — ceva pe care un motor static de reguli (ex. YARA) nu îl poate face structural.

## 2. Reprezentarea unei reguli

```
(rule <nume> <predicat-sexpr> <severitate>)
```

unde `<predicat-sexpr>` este el însuși construit dintr-un vocabular mic de combinatori: `(gt câmp valoare)`, `(lt câmp valoare)`, `(and ...)`, `(or ...)`, `(not ...)`.

**Exemplu concret:**
```scheme
(rule "high-entropy-beacon"
  (and (gt entropy 6.0) (lt interval_variance 0.5))
  'high)
```

```mermaid
graph TD
    RULE["(rule 'high-entropy-beacon' PRED 'high)"]
    RULE --> AND["(and ...)"]
    AND --> GT["(gt entropy 6.0)"]
    AND --> LT["(lt interval_variance 0.5)"]
```

## 3. Modulul `macros.scm`

**Constructori:**

| Funcție | Descriere |
|---|---|
| `make-rule name predicate severity` | Construiește o regulă `(rule name predicate severity)`. |
| `rule-name`, `rule-predicate`, `rule-severity` | Accesori. |

**Evaluare de predicate — `eval-predicate pred event`**
`event` este o listă de asociere, ex. `'((entropy . 6.4) (dest_rarity . 0.8))`. Evaluatorul interpretează recursiv operatorii `gt`, `lt`, `and`, `or`, `not`.

**`matches? rule event`** — aplică predicatul regulii asupra evenimentului.

## 4. Auto-mutația: rescrierea AST-ului unei reguli ca răspuns la drift

Când `heuristics-engine` observă că o familie de malware și-a schimbat comportamentul (ex. atacatorii folosesc acum o entropie ușor mai mică pentru a evita un prag fix), raportează un prag nou sugerat. `mutate-rule` execută rescrierea AST-ului: parcurge arborele predicatului și înlocuiește literalul numeric pentru pragul câmpului dat, producând un obiect regulă complet nou.

```mermaid
graph LR
    OLD["Regula veche<br/>(gt entropy 6.0)"] -->|"mutate-threshold(pred, 'entropy, 5.2)"| NEW["Regula nouă<br/>(gt entropy 5.2)"]
    OLD -.->|"NU este modificată in-place"| OLD
    NEW -->|nume nou| SUFFIX["'high-entropy-beacon-mut'"]
```

> Regula veche **nu este niciodată modificată in-place** — mutația aici înseamnă "derivă o generație nouă", ceea ce menține procesul auditabil (fiecare mutație este o S-expression diffabilă, jurnalizabilă).

**API:**

| Funcție | Semnătură | Descriere |
|---|---|---|
| `mutate-threshold` | `(pred field new-value)` | Parcurge recursiv predicatul și înlocuiește pragul numeric pentru `field`. |
| `mutate-rule` | `(rule field new-value)` | Produce o regulă complet nouă, cu sufixul `-mut` adăugat numelui. |

## 5. Sandbox de validare — `eval_sandbox.scm`

Înainte ca o regulă mutată să fie difuzată în rețea, trebuie să demonstreze că nu regresează față de un set de eșantioane etichetate (cunoscut-benign / cunoscut-malițios). Niciun cod nou de regulă nu ajunge la rețeaua gossip fără să treacă mai întâi prin acest modul.

```mermaid
flowchart TD
    OLD[Regula veche] --> BT1[backtest pe eșantioane etichetate]
    NEW[Regula mutată] --> BT2[backtest pe eșantioane etichetate]
    BT1 --> ACC1[old-accuracy]
    BT2 --> ACC2["new-accuracy + new-false-positives"]
    ACC1 & ACC2 --> GATE{"accept-mutation?<br/>new-acc ≥ old-acc<br/>ȘI<br/>new-fp ≤ toleranță"}
    GATE -->|DA| PROPAGATE["✅ propagare către rețeaua gossip"]
    GATE -->|NU| REJECT["❌ generația mutată e aruncată<br/>(auditabil, jurnalizat)"]

    style PROPAGATE fill:#1c4a2e,color:#fff
    style REJECT fill:#4a1c1c,color:#fff
```

**`backtest rule labeled-samples`** — rulează regula pe fiecare eșantion `(event . expected-verdict)` și returnează `total`, `correct`, `accuracy`, `false-positives`, `false-negatives`.

**`accept-mutation? old-rule new-rule labeled-samples #:optional (fp-tolerance 0)`**
O mutație este acceptată pentru propagare la nivel de rețea **doar dacă**:
1. Acuratețea sa pe setul de backtest este ≥ acuratețea regulii pe care o înlocuiește (fără regresii silențioase), ȘI
2. Introduce zero (sau ≤ toleranță) falsuri pozitive noi.

Această abordare este deliberat conservatoare: mai bine să ratezi o generație de regulă decât să auto-propagi o regulă care începe să semnaleze trafic legitim în fiecare nod enterprise conectat.

## 6. Teste

`rule-mutator/test/run_tests.scm` validează: evaluarea corectă a predicatelor `and`/`or`/`not`, corectitudinea rescrierii AST-ului la mutație (regula veche rămâne neschimbată), și logica de acceptare/respingere din `accept-mutation?` pentru cazuri de regresie și de îmbunătățire.

Rulare locală:
```bash
cd rule-mutator
guile test/run_tests.scm
```

CI: `.github/workflows/scheme-tests.yml`.

Vezi și: [heuristics-engine (Julia)](Heuristics-Engine-Julia) — sursa semnalului de drift, [Arhitectură](Architecture).
