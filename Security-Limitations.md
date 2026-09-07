# Securitate & Limitări

**Autor: Ciprian Ștefan Pleșca**

## 1. Statutul proiectului

`zk-threat-exchange` este un proiect de cercetare/inginerie în stadiu incipient. Modulul de dovezi cu cunoaștere zero, modelele tensoriale de inferență și motorul de auto-mutație a regulilor demonstrează arhitectura protocolului cap-coadă, dar **nu au fost auditate independent** și **nu sunt încă susținute de parametri criptografici de nivel producție**. Acest sistem **nu trebuie** implementat într-un pipeline SOC real, și nu trebuie folosit pentru a proteja date reale de clienți, fără a comanda mai întâi un audit de securitate și fără a revizui limitările documentate mai jos și în [Matematica Zero-Knowledge](Zero-Knowledge-Math) și [Arhitectură](Architecture).

Acest statut face ca raportarea responsabilă a vulnerabilităților să fie deosebit de importantă — acesta este exact stadiul în care o vulnerabilitate bine raportată are cea mai mare valoare și cel mai mic cost de reparare.

## 2. Cele trei limitări cunoscute majore

```mermaid
graph TD
    L1["1. Grup criptografic mic<br/>(Mersenne prime 2^31-1)"]
    L2["2. Autentificare HMAC minimală<br/>(nu un IdP real)"]
    L3["3. Gossip in-process<br/>(tokio::broadcast, nu transport real)"]

    L1 -->|"migrare"| F1["Grup dimensionat criptografic<br/>(prim sigur 2048-biți sau curbă eliptică<br/>Curve25519/BLS12-381) +<br/>circuit zk-SNARK real (Groth16/PLONK)"]
    L2 -->|"migrare"| F2["Provider OIDC/SAML real<br/>(Auth0, Okta, Keycloak)"]
    L3 -->|"migrare"| F3["Transport de rețea real<br/>(libp2p sau QUIC/TCP)"]

    style L1 fill:#4a1c1c,color:#fff
    style L2 fill:#4a1c1c,color:#fff
    style L3 fill:#4a1c1c,color:#fff
    style F1 fill:#1c4a2e,color:#fff
    style F2 fill:#1c4a2e,color:#fff
    style F3 fill:#1c4a2e,color:#fff
```

### 2.1 Dimensiunea grupului criptografic

Modulul ZKP (`core-node/src/zkp`) implementează un protocol sigma Schnorr peste un grup prim **mic** (`P = 2^31 - 1`, un prim Mersenne), ales deliberat pentru claritatea și testabilitatea unui demo, fără dependențe externe grele. Recuperarea lui `w` din `y = g^w mod p` într-un asemenea grup nu are aceeași marjă de siguranță computațională pe care ar oferi-o un grup dimensionat pentru producție. O implementare reală necesită fie un prim sigur pe 2048 de biți, fie o curbă eliptică modernă (Curve25519 sau BLS12-381), și, dacă e nevoie de afirmații mai bogate decât "cunosc un logaritm discret", un circuit zk-SNARK complet (Groth16 sau PLONK, prin `arkworks` sau `bellman`) — vezi §5 din [Matematica Zero-Knowledge](Zero-Knowledge-Math).

### 2.2 Autentificarea `enterprise-api`

Emițătorul/verificatorul de token din `internal/auth` este o schemă minimală HMAC-SHA256, fără dependențe, inspirată structural de JWT, construită deliberat *stdlib-only* pentru ca separarea open-core/enterprise să nu ascundă niciun lock-in de vendor în stratul de autentificare. Pentru SSO corporativ real, în producție, se recomandă un provider OIDC/SAML complet (Auth0, Okta, Keycloak) în locul acestei implementări. Secretul HMAC din configurația de deployment implicită (`ZKT_JWT_SECRET=change-me-in-production`, vezi [Deployment & Docker](Deployment)) este exact ceea ce numele sugerează — un placeholder de dezvoltare, nu un secret de producție.

### 2.3 Stratul gossip

Stratul `p2p::GossipNode` folosește un canal `tokio::broadcast` in-process ca simulare a fan-out-ului de rețea real. Acesta modelează corect logica de propagare (publish/relay, decrementarea `ttl`) dar nu este încă un transport de rețea multi-gazdă. Conectarea unui strat `libp2p` real (sau un transport brut QUIC/TCP) este pasul următor necesar pentru o rețea distribuită funcțională dincolo de un singur proces.

## 3. Ce este deja acoperit — proprietăți verificate prin teste

Deși parametrii nu sunt de nivel producție, proprietățile *structurale* ale protocolului sunt verificate prin teste automate în fiecare componentă:

| Componentă | Test | Proprietate verificată |
|---|---|---|
| `core-node::zkp` | `proof_verifies_for_honest_prover` | Completitudine |
| `core-node::zkp` | `proof_fails_for_wrong_commitment` | Soliditate |
| `core-node::zkp` | `witness_never_appears_in_proof_bytes` | Zero-cunoaștere (verificare practică la nivel de bytes) |
| `core-node::p2p` | `gossip_delivers_proof_to_subscriber` | Propagare corectă |
| `core-node::memory_pool` | `ingest_accepts_valid_proof_once`, `ingest_rejects_invalid_proof` | Deduplicare + respingere |
| `enterprise-api::auth` | suite `auth_test.go` | Emitere/verificare token, expirare, RBAC pe fiecare rol |
| `rule-mutator` | suite `run_tests.scm` | Rescriere AST corectă (regula veche neschimbată), `accept-mutation?` pentru regresie/îmbunătățire |
| `heuristics-engine` | suite `runtests.jl` | Entropie la cazuri limită, corectitudine similaritate cosinus, monotonia `posterior_risk` |

## 4. Domeniul de aplicare pentru raportarea vulnerabilităților

```mermaid
graph LR
    subgraph InScope["În domeniu"]
        A["Încălcări de soliditate/completitudine/<br/>zero-cunoaștere în core-node/src/zkp"]
        B["Falsificare, replay sau suprimare<br/>de commitment-uri în memory_pool/gossip"]
        C["Vulnerabilități de autentificare/RBAC<br/>în enterprise-api"]
        D["Ocolirea porții accept-mutation?<br/>din eval_sandbox.scm"]
        E["Vulnerabilități de dependințe<br/>(Cargo.lock, Project.toml, go.mod)<br/>cu cale demonstrabilă de exploatare"]
    end
    subgraph OutScope["Explicit în afara domeniului<br/>(deja documentate, cunoscute)"]
        F["Dimensiunea grupului P = 2^31-1"]
        G["Absența unui transport P2P real"]
        H["HMAC nepotrivit pentru<br/>identitate de producție"]
    end
    style InScope fill:#1c4a2e,color:#fff
    style OutScope fill:#2d2d2d,color:#fff
```

Dacă există incertitudine dacă ceva se încadrează în domeniu, raportarea este oricum încurajată — este preferabil să se trieze un fals pozitiv decât să se rateze o problemă reală.

## 5. Raportarea unei vulnerabilități

Nu se deschide un issue public pe GitHub pentru o vulnerabilitate de securitate. În schimb:

1. Se folosește funcția de raportare privată a vulnerabilităților din GitHub (**Security → Report a vulnerability**) pe acest depozit, sau se contactează direct mentenanul, prin detaliile de contact din profilul GitHub, dacă raportarea privată nu este disponibilă.
2. Se include, unde e posibil: o descriere a vulnerabilității și a impactului potențial; pași de reproducere sau o dovadă de concept; componenta afectată (`core-node`, `heuristics-engine`, `rule-mutator` sau `enterprise-api`); și dacă problema afectează construcția criptografică în sine, implementarea, sau infrastructura înconjurătoare (autentificare, transport gossip, API).

Se poate aștepta un răspuns inițial în **5 zile lucrătoare**. Se urmează un proces de divulgare coordonată: odată disponibilă o remediere, raportorii sunt creditați (dacă nu se solicită anonimat) în notele de lansare și, unde e relevant, în secțiunea de mulțumiri din `CITATION.cff`.

## 6. Versiuni suportate

| Versiune | Suportată |
|---|---|
| ramura `main` | ✅ |
| Lansări pre-1.0 etichetate (tags) | Best effort |

Nu există încă o ramură de suport pe termen lung. Remedierile de securitate ajung pe `main` și sunt portate retroactiv (backport) către o lansare etichetată doar dacă un mentenant apreciază că acea lansare este încă în uz activ.

Vezi și: [Matematica Zero-Knowledge](Zero-Knowledge-Math), [Arhitectură](Architecture), [Ghid de Contribuție](Contributing).
