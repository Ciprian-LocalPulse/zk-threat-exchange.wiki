# Fluxul de date End-to-End

**Autor: Ciprian Ștefan Pleșca**

## 1. Scop

Această pagină parcurge o singură amenințare — de la jurnalul brut de pe o gazdă compromisă până la o regulă de detecție îmbunătățită propagată în întreaga rețea — traversând toate cele patru componente descrise individual în [core-node (Rust)](Core-Node-Rust), [heuristics-engine (Julia)](Heuristics-Engine-Julia), [rule-mutator (Scheme)](Rule-Mutator-Scheme) și [enterprise-api (Go)](Enterprise-API-Go). Diagrama de ansamblu din [Arhitectură](Architecture) arată *cine* vorbește cu *cine*; aici este vizualizat *ce anume* se schimbă la fiecare pas al ciclului de viață.

## 2. Diagrama completă a ciclului de viață

```mermaid
flowchart TD
    L["Jurnale brute<br/>(gazdă/SOC compromis)"]
    W["Witness::from_incident_logs<br/>w = SHA256(raw_logs) mod (p-1)"]
    Y["public_commitment<br/>y = g^w mod p"]
    PR["prove(witness)<br/>ThreatProof (t, c, s)"]
    GP["GossipNode::publish<br/>ttl=N"]
    REL["relay() la peeri<br/>(ttl decrementat)"]
    MP["memory_pool::ingest<br/>verify() + corroboration_count++"]
    ING["enterprise-api<br/>POST /v1/commitments/ingest"]
    BILL["BillingMeter<br/>VerificationsTotal++, nodesSeen[node_id]"]
    FEAT["AttackVector local<br/>(entropie, timing, raritate, similaritate payload)"]
    SC["score_event<br/>similaritate cosinus vs arhetipuri"]
    POST["posterior_risk<br/>combină scor local + corroboration_count"]
    DRIFT{"Drift semnificativ<br/>statistic?"}
    MUT["mutate-rule / mutate-threshold<br/>rescriere AST (S-expression nouă)"]
    SAND["eval_sandbox: accept-mutation?<br/>backtest pe eșantioane etichetate"]
    GATE{"new-acc ≥ old-acc<br/>ȘI new-fp ≤ toleranță?"}
    PROP["Regulă -mut propagată<br/>către rețeaua gossip"]
    REJ["Generație aruncată<br/>(log audit)"]
    DASH["Dashboard + webhook SOC<br/>(Make.com)"]

    L -->|"local, in-process, ireversibil"| W
    W --> Y
    W --> PR
    Y --> PR
    PR --> GP
    GP --> REL
    GP --> MP
    GP --> ING
    ING --> BILL
    ING --> DASH
    L -->|"extragere trăsături statistice"| FEAT
    FEAT --> SC
    MP -->|"corroboration_count"| POST
    SC --> POST
    POST --> DRIFT
    DRIFT -->|da| MUT
    DRIFT -->|nu| END1["Ciclu încheiat —<br/>regulile existente rămân valabile"]
    MUT --> SAND
    SAND --> GATE
    GATE -->|da| PROP
    GATE -->|nu| REJ
    PROP -->|"regulă nouă"| GP

    style L fill:#4a1c1c,color:#fff
    style W fill:#4a1c1c,color:#fff
    style Y fill:#1c4a2e,color:#fff
    style PR fill:#1c4a2e,color:#fff
    style PROP fill:#1c4a2e,color:#fff
    style REJ fill:#4a1c1c,color:#fff
```

## 3. Cele trei sub-fluxuri

### 3.1 Fluxul de dovadă (secundă cu secundă)

```mermaid
sequenceDiagram
    participant H as Gazdă compromisă
    participant CN as core-node
    participant G as Gossip P2P
    participant EA as enterprise-api

    H->>CN: jurnale brute
    CN->>CN: w = SHA256(raw_logs) mod (p-1)
    CN->>CN: y = g^w mod p
    CN->>CN: prove(witness) → (t, c, s)
    Note over CN: w și r nu apar niciodată<br/>în (t, c, s)
    CN->>G: publish(commitment y, proof, ttl)
    G->>G: relay() la fiecare hop, ttl--
    G->>EA: POST /v1/commitments/ingest
    EA->>EA: verify(y, proof) implicit prin ingest
    EA->>EA: BillingMeter.RecordVerification
```

Acest sub-flux este cel care traversează granița de încredere critică: în stânga liniei `core-node`, există jurnale brute și `w`; în dreapta, doar `y`, `(t, c, s)` și un `node_id` — nimic recuperabil înapoi la datele sensibile (vezi tabelul de granițe din [Arhitectură](Architecture#4-graniţe-de-încredere-trust-boundaries)).

### 3.2 Fluxul de scorare a riscului

```mermaid
sequenceDiagram
    participant CN as core-node (memory_pool)
    participant HE as heuristics-engine

    CN->>HE: AttackVector (trăsături statistice, NU witness-ul)
    HE->>HE: score_event() → similaritate cosinus vs arhetipuri
    CN->>HE: corroboration_count(commitment)
    HE->>HE: posterior_risk(prior_similarity, corroboration_count)
    Note over HE: risc = 1 - (1-prior)·(1-k)^corroboration_count<br/>mai multă corroborare → risc mai mare
```

Rezultatul (`posterior_risk`) este semnalul care alimentează decizia de auto-mutație: dacă scorul relevă un drift statistic semnificativ față de arhetipul cunoscut (de exemplu, atacatorii au coborât ușor pragul de entropie pentru a evita o regulă existentă), `heuristics-engine` raportează un prag nou sugerat către `rule-mutator`.

### 3.3 Fluxul de auto-mutație și validare

```mermaid
sequenceDiagram
    participant HE as heuristics-engine
    participant RM as rule-mutator
    participant SB as eval_sandbox.scm
    participant G as Rețea Gossip

    HE->>RM: prag nou sugerat pentru câmpul X
    RM->>RM: mutate-threshold(pred, câmp, valoare-nouă)
    RM->>RM: mutate-rule → regulă "-mut" complet nouă
    Note over RM: regula veche NU e modificată in-place
    RM->>SB: backtest(regula-veche, eșantioane) → old-accuracy
    RM->>SB: backtest(regula-nouă, eșantioane) → new-accuracy, new-fp
    SB->>SB: accept-mutation?(old, new, samples, fp-tolerance)
    alt acceptată
        SB-->>RM: ✅ acceptă
        RM->>G: propagare regulă nouă la toată rețeaua
    else respinsă
        SB-->>RM: ❌ respinge
        RM->>RM: generația mutată aruncată (auditabil, jurnalizat)
    end
```

## 4. Ce se schimbă la fiecare hop — tabel rezumativ

| Etapă | Intrare | Ieșire | Componentă |
|---|---|---|---|
| 1 | Jurnale brute | Witness `w` (rămâne local) | `core-node::zkp` |
| 2 | `w` | Commitment public `y` + `ThreatProof (t,c,s)` | `core-node::zkp` |
| 3 | `y`, proof | `GossipMessage` propagat cu `ttl` | `core-node::p2p` |
| 4 | `GossipMessage` | Intrare `PoolEntry` + `corroboration_count` | `core-node::memory_pool` |
| 5 | Jurnale brute (local) | `AttackVector` (trăsături statistice) | `heuristics-engine::TensorModels` |
| 6 | `AttackVector` + arhetipuri | Scor de similaritate cosinus | `heuristics-engine::ThreatInference` |
| 7 | Scor local + `corroboration_count` | `posterior_risk` ∈ [0,1] | `heuristics-engine::ThreatInference` |
| 8 | Drift semnificativ | Regulă S-expression nouă (`-mut`) | `rule-mutator::macros.scm` |
| 9 | Regulă nouă + eșantioane etichetate | Acceptare/respingere auditabilă | `rule-mutator::eval_sandbox.scm` |
| 10 | Commitment + evenimente de facturare | Rezumat facturare, dashboard, webhook SOC | `enterprise-api` |

## 5. De ce fluxul este proiectat astfel

Fiecare săgeată din diagrama de la §2 respectă principiul "cel mai puțin privilegiu asupra datelor" enunțat în [Arhitectură](Architecture): nicio componentă din dreapta lui `core-node::zkp` nu primește vreodată mai multe date decât are nevoie strict pentru rolul ei — `heuristics-engine` primește trăsături statistice, nu jurnale; `enterprise-api` primește commitment-uri, nu dovezi de proveniență brută; rețeaua gossip primește doar obiecte publice verificabile. Bucla de auto-mutație (§3.3) este singurul loc unde sistemul își modifică propriul comportament fără intervenție umană directă, motiv pentru care este singura etapă protejată printr-o poartă explicită de regresie (`accept-mutation?`) înainte de propagare.

Vezi și: [Arhitectură](Architecture), [Matematica Zero-Knowledge](Zero-Knowledge-Math), [Securitate & Limitări](Security-Limitations).
