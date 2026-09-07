# Deployment & Docker

**Autor: Ciprian Ștefan Pleșca**

## 1. Filozofie de deployment

Obiectivul stivei de deployment nu este un cluster Kubernetes multi-regiune, ci un mediu **local, reproductibil, cu cost zero**, suficient pentru a rula toate cele patru componente unele lângă altele și a observa fluxul de date real descris în [Arhitectură](Architecture). Fiecare componentă are propriul `Dockerfile` cu build multi-stage, iar `docker-compose.yml` le conectează într-o rețea locală.

```mermaid
graph TB
    subgraph Build["Etapă de build (per imagine)"]
        RB["rust:1.75-slim<br/>cargo build --release"]
        GB["golang:1.22-alpine<br/>go build"]
        JB["julia:1.10-bookworm<br/>Pkg.instantiate()"]
    end
    subgraph Runtime["Etapă de runtime (imagini finale)"]
        RR["debian:bookworm-slim<br/>+ binar zk-node"]
        GR["alpine:3.19<br/>+ binar server"]
        JR["julia:1.10-bookworm<br/>+ src/ + test/"]
    end
    RB -->|COPY --from=builder| RR
    GB -->|COPY --from=builder| GR
    JB --> JR
    style Build fill:#2d2d2d,color:#fff
    style Runtime fill:#1c4a2e,color:#fff
```

Motivația build-ului multi-stage este identică pentru `core-node` și `enterprise-api`: imaginea finală conține doar binarul compilat, nu toolchain-ul Rust sau Go — imagini mai mici, suprafață de atac mai mică. `heuristics-engine` nu compilează un binar static (Julia rulează interpretat/JIT), deci imaginea sa de runtime păstrează întregul mediu Julia.

## 2. Cele trei imagini

### `core-node.Dockerfile`

| Etapă | Bază | Acțiune |
|---|---|---|
| Build | `rust:1.75-slim` | `cargo build --release` din `core-node/Cargo.toml` + `core-node/src` |
| Runtime | `debian:bookworm-slim` | Copiază `target/release/zk-node` în `/usr/local/bin/zk-node`; `ENTRYPOINT` direct pe binar |

Variabila de mediu `NODE_ID` (implicit `docker-node`) identifică nodul în stratul gossip și în contorizarea de facturare din `enterprise-api`.

### `enterprise-api.Dockerfile`

| Etapă | Bază | Acțiune |
|---|---|---|
| Build | `golang:1.22-alpine` | `go build -o server ./cmd/server` din `go.mod`, `cmd/`, `internal/` |
| Runtime | `alpine:3.19` | Copiază binarul `server`; expune portul `8080` |

### `heuristics-engine.Dockerfile`

| Etapă | Bază | Acțiune |
|---|---|---|
| Unică | `julia:1.10-bookworm` | Copiază `Project.toml`, `src/`, `test/`; `Pkg.instantiate()`; `CMD` rulează `test/runtests.jl` la pornire |

> Notă de proiectare: `CMD`-ul implicit pentru `heuristics-engine` rulează suita de teste ca demonstrație a corectitudinii componentei la fiecare pornire de container, nu un serviciu de scorare pe termen lung — pentru un flux de evenimente live, `CMD` ar trebui înlocuit cu un proces persistent care consumă din `core-node` (vezi limitarea similară a stratului gossip, discutată în [Securitate & Limitări](Security-Limitations)).

## 3. `docker-compose.yml` — orchestrarea locală

```mermaid
graph LR
    subgraph Compose["deployments/docker-compose.yml"]
        ZTN["zk-threat-node<br/>(core-node)<br/>NODE_ID=local-node-1"]
        HE["zk-heuristics-engine<br/>restart: no<br/>(rulează batch-ul de teste/inferență o dată)"]
        EA["zk-enterprise-api<br/>port 8080:8080<br/>ZKT_ENV=development"]
    end
    ZTN -.depends_on.-> HE
    ZTN -.depends_on.-> EA
    EA -->|healthz, ingest| WORLD["Client extern<br/>(dashboard, curl, SOC)"]
    style Compose fill:#0d1b2a,color:#fff
```

**Comandă de pornire** (din rădăcina depozitului):

```bash
docker-compose -f deployments/docker-compose.yml up -d
```

| Serviciu | Container | Context de build | Note |
|---|---|---|---|
| `zk-threat-node` | `zk-threat-node` | rădăcina repo, `deployments/core-node.Dockerfile` | `restart: unless-stopped` |
| `heuristics-engine` | `zk-heuristics-engine` | rădăcina repo, `deployments/heuristics-engine.Dockerfile` | depinde de `zk-threat-node`; `restart: "no"` |
| `enterprise-api` | `zk-enterprise-api` | rădăcina repo, `deployments/enterprise-api.Dockerfile` | portul `8080` publicat; depinde de `zk-threat-node` |

Toate cele trei servicii folosesc contextul de build al rădăcinii depozitului (`context: ..`), astfel încât fiecare `Dockerfile` poate referi căi precum `core-node/Cargo.toml` sau `enterprise-api/go.mod` relativ la rădăcină, nu relativ la directorul `deployments/`.

**Variabile de mediu relevante pentru producție** (implicit nesigure, doar pentru dezvoltare locală):

- `ZKT_ENV=development` — comută comportamente non-producție (ex. logging verbos).
- `ZKT_JWT_SECRET=change-me-in-production` — secretul HMAC folosit de `internal/auth`; **trebuie** înlocuit înainte de orice deployment expus.

## 4. Conectorul SOC — șablonul Make.com

`deployments/make_templates/soc_phishing_alert_webhook.json` este un blueprint importabil direct în Make.com (vezi și [Integrare Enterprise](Enterprise-Integration), secțiunea 2). Structura sa:

```mermaid
flowchart LR
    WH["webhook:CustomWebhook<br/>primește ThreatCommitment JSON"] --> FC["tools:FilterCondition<br/>corroborations >= 3"]
    FC -->|trece| MAIL["email:SendEmail<br/>notifică on-call SOC"]
    FC -->|trece| SLACK["slack:CreateMessage<br/>#soc-alerts"]
    FC -->|nu trece| DROP["ignorat — sub pragul de încredere"]
```

Payload-ul webhook-ului urmează exact forma `ThreatCommitment` din `internal/handlers/handlers.go` ([enterprise-api (Go)](Enterprise-API-Go)) — `commitment`, `received_at`, `corroborations`. Pragul de filtrare (`corroborations >= 3`) este configurabil în scenariul Make.com fără nicio schimbare de cod în `enterprise-api`. Importul se face din Make.com prin **Scenarios → Import Blueprint**; rulează pe tier-ul gratuit pentru volume mici de alerte.

## 5. Checklist minimal pentru pornirea locală

```mermaid
graph TD
    S1["1. Clonează depozitul"]
    S2["2. docker-compose -f deployments/docker-compose.yml up -d"]
    S3["3. Verifică GET /healthz pe enterprise-api (port 8080)"]
    S4["4. Emite un token analyst<br/>(internal/auth.TokenIssuer.Issue)"]
    S5["5. Trimite un commitment de test către<br/>POST /v1/commitments/ingest"]
    S6["6. Importă blueprint-ul Make.com<br/>dacă e nevoie de alertare SOC"]
    S1-->S2-->S3-->S4-->S5-->S6
```

## 6. CI — construirea imaginilor

Workflow-ul `.github/workflows/docker-build.yml` construiește cele trei imagini la fiecare push/PR, pe lângă suitele de teste specifice fiecărui limbaj (`rust-tests.yml`, `go-tests.yml`, `julia-math-tests.yml`, `scheme-tests.yml`), garantând că un `Dockerfile` care nu se mai construiește este detectat înainte de a ajunge pe `main`.

Vezi și: [Integrare Enterprise](Enterprise-Integration), [Arhitectură](Architecture), [Securitate & Limitări](Security-Limitations).
