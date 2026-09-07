# enterprise-api (Go)

**Autor: Ciprian Ștefan Pleșca**

## 1. Rol

Singura componentă care vorbește direct cu clienții plătitori. Împachetează nucleul open-source (`core-node`, `heuristics-engine`, `rule-mutator`) într-o suprafață gRPC/REST, adaugă autentificare JWT și control al accesului bazat pe rol (RBAC), și contorizează utilizarea pentru facturare. Go a fost ales pentru o suprafață simplă, rapidă, ușor de operat, cu ecosistem matur de SSO/JWT/RBAC.

## 2. Rute expuse

| Rută | Metodă | Rol minim | Handler |
|---|---|---|---|
| `/healthz` | GET | — (public) | `HandleHealth` |
| `/v1/commitments/ingest` | POST | `analyst` | `HandleIngestCommitment` |
| `/v1/commitments` | GET | `viewer` | `HandleListCommitments` |
| `/v1/billing/summary` | GET | `admin` | `HandleBillingSummary` |

```mermaid
flowchart LR
    CLIENT[Client / core-node] -->|Bearer token| MW[AuthMiddleware]
    MW -->|Verify token + RequireRole| ROUTE{Rută}
    ROUTE -->|analyst+| ING[HandleIngestCommitment]
    ROUTE -->|viewer+| LIST[HandleListCommitments]
    ROUTE -->|admin| BILL[HandleBillingSummary]
    ING --> METER[BillingMeter.RecordVerification]
    ING --> STORE[(commitments map)]
    LIST --> STORE
    BILL --> METER
```

## 3. Autentificare — `internal/auth`

Emițător/verificator de token minimal, fără dependențe (HMAC-SHA256), inspirat de structura JWT, plus RBAC. Ales deliberat stdlib-only pentru ca separarea open/enterprise să nu aibă niciun lock-in ascuns de vendor în stratul de autentificare; se recomandă un provider OIDC/SAML complet pentru SSO corporativ real în producție.

**Structura tokenului** (3 segmente, separate prin `.`, similar JWT): `header.claims.semnătură`

```mermaid
sequenceDiagram
    participant Admin
    participant TI as TokenIssuer
    participant MW as AuthMiddleware
    participant H as Handler

    Admin->>TI: Issue(subject, org, role, ttl)
    TI-->>Admin: token = base64(header).base64(claims).base64(HMAC-SHA256)
    Admin->>MW: Request cu "Authorization: Bearer <token>"
    MW->>TI: Verify(token)
    TI->>TI: recalculează semnătura HMAC, compară constant-time
    TI->>TI: verifică expirare (claims.ExpiresAt)
    TI-->>MW: Claims{Subject, Org, Role, ...}
    MW->>MW: RequireRole(claims, minRole)
    alt rol suficient
        MW->>H: next(w, r)
    else rol insuficient
        MW-->>Admin: 403 Forbidden
    end
```

**Roluri, în ordine strictă de rang:**

| Rol | Rang | Permisiuni |
|---|---|---|
| `viewer` | 1 | Acces doar-citire la dashboard-ul de commitment-uri. |
| `analyst` | 2 | Poate ingera commitment-uri noi de la un `core-node` conectat. |
| `admin` | 3 | Suplimentar, poate vedea rezumate de facturare și gestiona organizația. |

`RequireRole(claims, minRole)` verifică `roleRank[claims.Role] >= roleRank[minRole]` — un `admin` poate accesa orice rută care necesită `viewer` sau `analyst`.

## 4. Structuri de date

```go
type ThreatCommitment struct {
    Commitment      string    `json:"commitment"`
    NodeID          string    `json:"node_id"`
    ReceivedAt      time.Time `json:"received_at"`
    Corroborations  int       `json:"corroborations"`
}

type Server struct {
    commitments map[string]*ThreatCommitment
    issuer      *auth.TokenIssuer
    billing     *BillingMeter
}
```

> Notă: `Server` este în-memorie (demo-grade). O implementare reală ar folosi Postgres + un client gRPC real către `core-node`, în loc de o hartă in-process.

## 5. Facturare — `BillingMeter`

Două dimensiuni contorizate, expuse prin `GET /v1/billing/summary` (doar `admin`):

```mermaid
graph TD
    ING["POST /v1/commitments/ingest<br/>(acceptat)"] --> V["Verificări totale<br/>(VerificationsTotal++)"]
    ING --> N["Noduri conectate<br/>(nodesSeen[node_id] = true)"]
    V --> SUM["GET /v1/billing/summary"]
    N --> SUM
```

1. **Verificări totale** — fiecare apel `POST /v1/commitments/ingest` acceptat, adică fiecare dovadă zero-knowledge pe care platforma a verificat-o în numele clientului.
2. **Noduri conectate** — `node_id`-uri distincte care au trimis vreodată un commitment, adică câte gazde/servicii ale clientului participă.

## 6. Teste

`enterprise-api/internal/auth/auth_test.go` — emitere/verificare token, expirare, RBAC pentru fiecare rol.
`enterprise-api/internal/handlers/handlers_test.go` — ingest valid/invalid, autorizare pe rută, contorizare facturare.

Rulare locală:
```bash
cd enterprise-api
go test ./...
```

CI: `.github/workflows/go-tests.yml`.

Vezi și: [Integrare Enterprise](Enterprise-Integration), [Arhitectură](Architecture).
