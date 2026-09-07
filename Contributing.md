# Ghid de Contribuție

**Autor: Ciprian Ștefan Pleșca**

## 1. Principii generale

`zk-threat-exchange` combină patru limbaje și patru responsabilități strict separate (vezi [Arhitectură](Architecture)). Contribuțiile sunt binevenite, dar câteva reguli de bază țin nucleul protocolului demn de încredere — în special pentru un proiect care manipulează, chiar și sintetic, date modelate după incidente de securitate.

```mermaid
flowchart TD
    R1["1. Niciodată date reale de incident,<br/>credențiale sau informații de client<br/>— nici măcar în fixtures de test"]
    R2["2. Modificare în core-node/src/zkp/<br/>→ obligă actualizare<br/>docs/zero_knowledge_math.md"]
    R3["3. Modificare în rule-mutator/src/macros.scm<br/>→ obligă trecere prin<br/>eval_sandbox.scm (backtest)"]
    R4["4. Rulează suita completă de teste<br/>local înainte de a deschide un PR"]
    R1 --> R2 --> R3 --> R4 --> DONE["✅ PR gata de revizuire"]
    style R1 fill:#4a1c1c,color:#fff
    style R2 fill:#4a1c1c,color:#fff
    style R3 fill:#4a1c1c,color:#fff
```

## 2. Regula 1 — date sintetice, niciodată reale

Niciun commit nu trebuie să conțină date reale de incident, credențiale sau informații despre clienți — nici măcar în fixtures de test. Se folosesc date sintetice; tiparul de urmat este cel deja prezent în testele existente: `core-node/src/*/mod.rs`, `heuristics-engine/test/runtests.jl` și `rule-mutator/test/run_tests.scm`. Această regulă este o consecință directă a principiului "cel mai puțin privilegiu asupra datelor" din [Arhitectură](Architecture) — dacă nici măcar depozitul de cod nu ar trebui să atingă vreodată date brute sensibile, cu atât mai puțin repository-ul de test.

## 3. Regula 2 — modificări la modulul ZKP

Orice modificare adusă `core-node/src/zkp/` necesită o actualizare corespunzătoare în [Matematica Zero-Knowledge](Zero-Knowledge-Math) (`docs/zero_knowledge_math.md`), care explică rațiunea criptografică. PR-uri de criptografie fără o justificare scrisă nu vor fi acceptate (merged). Motivația: proprietățile de completitudine, soliditate și zero-cunoaștere ale unui protocol Schnorr/Fiat–Shamir sunt ușor de rupt printr-o schimbare aparent minoră (de exemplu, o reordonare a hash-ului provocării); documentația explicită a rațiunii forțează revizorul să verifice explicit că proprietățile încă țin.

## 4. Regula 3 — modificări la motorul de mutație

Orice modificare la logica de mutație din `rule-mutator/src/macros.scm` trebuie să treacă prin poarta de backtest din `eval_sandbox.scm` — nicio mutație de regulă nu ar trebui să ajungă vreodată la difuzare fără testare de regresie față de setul etichetat de eșantioane (vezi [rule-mutator (Scheme)](Rule-Mutator-Scheme), §5). Această regulă reflectă exact supapa de siguranță care există deja în cod (`accept-mutation?`): un contributor care schimbă logica de mutație fără să treacă prin sandbox ar putea ocoli chiar mecanismul care previne auto-propagarea unei reguli ce semnalează trafic legitim.

## 5. Rularea suitei complete de teste local

Înainte de a deschide un PR, se rulează matricea completă de teste:

```bash
# Rust
cd core-node && cargo test

# Go
cd enterprise-api && go test ./...

# Scheme
cd rule-mutator/test && guile --no-auto-compile run_tests.scm

# Julia
cd heuristics-engine && julia --project=. test/runtests.jl
```

```mermaid
graph LR
    subgraph Local["Verificare locală înainte de PR"]
        RT["cargo test<br/>(core-node)"]
        GT["go test ./...<br/>(enterprise-api)"]
        ST["guile run_tests.scm<br/>(rule-mutator)"]
        JT["julia test/runtests.jl<br/>(heuristics-engine)"]
    end
    Local --> CI["CI GitHub Actions<br/>rust-tests.yml, go-tests.yml,<br/>scheme-tests.yml, julia-math-tests.yml,<br/>docker-build.yml"]
    CI --> MERGE["Eligibil pentru merge"]
```

Aceleași patru suite rulează și în CI (workflow-urile `.github/workflows/*.yml`), plus `docker-build.yml`, care validează că toate imaginile din [Deployment & Docker](Deployment) încă se construiesc.

## 6. Stil de cod pe limbaj

| Limbaj | Cerință |
|---|---|
| Rust | `cargo fmt` + `cargo clippy -- -D warnings` trebuie să treacă curat |
| Go | `go vet ./...` trebuie să treacă curat |
| Julia / Scheme | Fără formatter impus încă — se respectă stilul existent din fișierul editat |

## 7. Raportarea unei probleme de securitate

Nu se deschide un issue public pentru o vulnerabilitate de securitate. Se contactează direct mentenantul (detalii de contact pe profilul GitHub), astfel încât o remediere să poată fi pregătită înainte de divulgarea publică. Domeniul complet de raportare și procesul de divulgare coordonată sunt descrise în [Securitate & Limitări](Security-Limitations).

Vezi și: [Arhitectură](Architecture), [Securitate & Limitări](Security-Limitations), [Deployment & Docker](Deployment).
