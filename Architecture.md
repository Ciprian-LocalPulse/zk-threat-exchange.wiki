# Arhitectură

**Autor: Ciprian Ștefan Pleșca**

## 1. Filozofia arhitecturală

`zk-threat-exchange` este proiectat pe principiul **"cel mai puțin privilegiu asupra datelor"**: fiecare componentă vede strict minimul necesar pentru a-și îndeplini rolul, iar granița dintre "date sensibile" și "semnal public verificabil" este impusă *structural* de codul din `core-node`, nu doar printr-o politică documentată.

Patru componente, patru limbaje, patru responsabilități strict separate:

```mermaid
graph LR
    A[core-node<br/>Rust] -->|commitment + proof| B[heuristics-engine<br/>Julia]
    B -->|drift semnificativ| C[rule-mutator<br/>Scheme]
    C -->|regulă nouă validată| A
    A -->|commitment + proof + billing| D[enterprise-api<br/>Go]
```

## 2. Fluxul de date complet, pas cu pas

```mermaid
sequenceDiagram
    participant Host as Gazdă/SOC compromis(ă)
    participant CN as core-node (Rust)
    participant Gossip as Rețea Gossip P2P
    participant HE as heuristics-engine (Julia)
    participant RM as rule-mutator (Scheme)
    participant EA as enterprise-api (Go)

    Host->>CN: jurnale brute (log excerpt)
    CN->>CN: Witness::from_incident_logs(raw_logs)
    CN->>CN: prove(witness) → ThreatProof (t, c, s)
    CN->>Gossip: GossipNode::publish(commitment, proof, ttl)
    Gossip->>CN: relay() către peer core-nodes
    Gossip->>EA: POST /v1/commitments/ingest
    CN->>CN: memory_pool::ingest() — verify() + corroboration_count
    CN->>HE: AttackVector (features locale, NU witness-ul)
    HE->>HE: score_event() — similaritate cosinus vs arhetipuri
    HE->>HE: posterior_risk(prior, corroboration_count)
    HE->>RM: sugestie prag nou (dacă drift semnificativ)
    RM->>RM: mutate-rule / mutate-threshold (rescriere AST)
    RM->>RM: eval_sandbox: accept-mutation?(old, new, samples)
    alt regulă acceptată
        RM->>Gossip: propagare regulă nouă către toată rețeaua
    else regulă respinsă
        RM->>RM: generația mutată este aruncată (log audit)
    end
    EA->>EA: BillingMeter.RecordVerification(node_id)
    EA->>Host: Dashboard + webhook SOC (Make.com)
```

## 3. Responsabilitățile componentelor

### `core-node` (Rust)

- Este **singura** cale de cod care atinge vreodată date brute de incident (`Witness`).
- Produce un `ThreatProof` pe care un peer îl poate verifica față de un `commitment` public, fără a afla `w`.
- Rulează stratul gossip (`p2p::GossipNode`) și `memory_pool`-ul local, care stochează *doar* commitment-uri publice, dovezi și numărători de corroborare.

### `heuristics-engine` (Julia)

- Consumă trăsături locale ale evenimentului observat (entropie, timing, raritatea destinației, similaritatea payload-ului) — **nu** martorul ZK în sine — și le scorează față de o bibliotecă de arhetipuri de atac prin similaritate cosinus.
- Combină acest scor local cu numărul de corroborări din rețea (din `memory_pool`) într-o estimare posterioară a riscului (`posterior_risk`).

### `rule-mutator` (Scheme)

- Reprezintă fiecare regulă de detecție ca o S-expression (date, nu bytecode compilat), astfel încât "regula se schimbă singură" înseamnă literalmente "se produce o listă nouă" (`mutate-rule` / `mutate-threshold`).
- Fiecare mutație trebuie să treacă poarta de backtest din `eval_sandbox.scm` (`accept-mutation?`) față de un set etichetat de eșantioane înainte de a i se permite să se propage — aceasta este supapa de siguranță împotriva auto-mutației într-o regulă care începe să semnaleze trafic legitim.

### `enterprise-api` (Go)

- Singura componentă care vorbește direct cu clienții plătitori.
- Împachetează nucleul open-source în gRPC/REST, adaugă autentificare bazată pe JWT și control al accesului bazat pe rol (`viewer` / `analyst` / `admin`), și contorizează utilizarea (`BillingMeter`) pentru facturare.

## 4. Granițe de încredere (Trust Boundaries)

| Graniță | Ce trece prin ea | Ce nu trece niciodată prin ea |
|---|---|---|
| Gazdă → core-node | Jurnale brute (local, in-process) | — |
| core-node → rețea gossip | `ThreatProof` + `commitment` public | Martorul `w`, jurnalele brute |
| core-node → heuristics-engine | Vector de trăsături statistice (`AttackVector`) | Jurnale brute, martorul |
| Orice componentă → enterprise-api | Commitment-uri, numărători de corroborare, evenimente de facturare | Jurnale brute, martorul, chei private |

```mermaid
flowchart TD
    subgraph Zona_Privata["🔒 Zonă privată (in-process, gazdă)"]
        RAW[Jurnale brute]
        W[Witness w]
    end
    subgraph Zona_Publica["🌐 Zonă publică (rețea, API)"]
        Y[Commitment y = g^w mod p]
        PROOF[ThreatProof t,c,s]
        FEAT[AttackVector — trăsături statistice]
    end
    RAW -->|derivare locală, ireversibilă| W
    W -.->|NU traversează niciodată| Y
    W -->|generare dovadă| PROOF
    RAW -->|extragere trăsături| FEAT
    style Zona_Privata fill:#4a1c1c,color:#fff
    style Zona_Publica fill:#1c4a2e,color:#fff
```

## 5. Limitări cunoscute (a se citi înainte de o implementare reală)

1. Modulul ZKP livrează un protocol sigma Schnorr peste un grup prim **mic**, pentru claritate/testabilitate. Utilizarea în producție necesită un grup dimensionat criptografic (prim sigur pe 2048 de biți, sau o curbă eliptică precum Curve25519/BLS12-381) și, ideal, un circuit real zk-SNARK (Groth16/PLONK via `arkworks` sau `bellman`) dacă e nevoie să se demonstreze afirmații mai bogate decât "cunosc un logaritm discret".
2. Implementarea JWT din `enterprise-api` este o schemă minimală HMAC-SHA256 pentru demonstrație; se recomandă înlocuirea cu o bibliotecă verificată sau un IdP real (Auth0, Okta, Keycloak) înainte de gestionarea unor credențiale reale de clienți.
3. Stratul gossip aici este un canal `tokio::broadcast` in-process, care modelează logica de propagare (*fan-out*) dar nu este încă un transport de rețea real — conectarea unui `libp2p` (sau un strat brut QUIC/TCP) este următorul pas către o implementare reală multi-gazdă.

Vezi și: [Securitate & Limitări](Security-Limitations), [Matematica Zero-Knowledge](Zero-Knowledge-Math).
