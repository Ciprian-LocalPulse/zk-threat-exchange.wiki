# Integrare Enterprise

**Autor: Ciprian Ștefan Pleșca**

## 1. Modelul Open Core

| Componentă | Open source (MIT) | Enterprise |
|---|---|---|
| `core-node` (Rust P2P + ZKP) | ✅ | ✅ (același binar) |
| `heuristics-engine` (Julia) | ✅ | ✅ (același binar) |
| `rule-mutator` (Scheme) | ✅ | ✅ (același binar) |
| Dashboard `enterprise-api` | Local, fără autentificare pentru dev local | Găzduit, SSO, RBAC, contorizare |
| Conectori SOC (Splunk, CrowdStrike, Sentinel) | — | ✅ |
| Suport cu SLA | — | ✅ 24/7 |
| Facturare | — | Bazată pe utilizare (vezi mai jos) |

Nucleul protocolului este open-source pentru totdeauna. Nu este un "rug-pull open core" — este mecanismul prin care rețeaua se adoptă suficient de larg încât să fie utilă (o rețea de threat-intelligence cu 12 membri nu valorează mult).

```mermaid
graph TB
    subgraph OSS["Nucleu Open Source (MIT, pentru totdeauna)"]
        CN[core-node]
        HE[heuristics-engine]
        RM[rule-mutator]
    end
    subgraph ENT["Enterprise Edition (hosted)"]
        DASH[Dashboard SSO/RBAC]
        SOC[Conectori SOC]
        SLA[Suport 24/7]
        BILL[Facturare bazată pe utilizare]
    end
    OSS -->|același binar, wrapped| ENT
```

## 2. Conectori SOC — pattern webhook + Make.com

În loc să se construiască integrări dedicate Splunk/CrowdStrike/Sentinel de la zero, calea cea mai rapidă către "integrat cu SOC-ul tău" este un webhook + un blueprint Make.com (vezi `deployments/make_templates/`): `enterprise-api` declanșează un webhook la fiecare commitment cu corroborare ridicată, iar scenariul Make.com îl distribuie către Slack, email, sau un sistem de ticketing SOC — totul pe tier-ul gratuit Make.com pentru volume mici de alerte.

```mermaid
sequenceDiagram
    participant EA as enterprise-api
    participant MK as Make.com Scenario
    participant SOC as Slack / Email / Ticketing

    EA->>EA: commitment nou, corroborare ridicată
    EA->>MK: webhook POST (payload JSON)
    MK->>MK: rutare condiționată (severitate, echipă)
    MK->>SOC: notificare / ticket creat
```

## 3. Checklist minimal de integrare pentru un client enterprise nou

```mermaid
graph TD
    S1["1. Deployează core-node<br/>pe fiecare gazdă/serviciu participant<br/>(deployments/core-node.Dockerfile)"]
    S2["2. Configurează webhook-ul outbound<br/>al fiecărei instanțe core-node către<br/>enterprise-api /v1/commitments/ingest<br/>cu un token de rol 'analyst'"]
    S3["3. Importă blueprint-urile Make.com<br/>din deployments/make_templates/<br/>pentru alertare"]
    S4["4. Revizuiește secțiunea 'limitări cunoscute'<br/>din docs/zero_knowledge_math.md<br/>cu echipa de securitate"]
    S1 --> S2 --> S3 --> S4
    S4 --> DONE["✅ Client integrat"]
```

1. Deployează `core-node` pe fiecare gazdă/serviciu care ar trebui să participe (imagine Docker în `deployments/core-node.Dockerfile`).
2. Configurează webhook-ul outbound al fiecărei instanțe `core-node` către endpoint-ul `enterprise-api` `/v1/commitments/ingest`, cu un token de rol `analyst`.
3. Importă blueprint-ul/blueprint-urile Make.com din `deployments/make_templates/` pentru alertare.
4. Revizuiește secțiunea "limitări cunoscute" din [Matematica Zero-Knowledge](Zero-Knowledge-Math) cu echipa de securitate, înainte de a trata acest sistem drept un control de producție — parametrii criptografici din demo nu sunt dimensionați pentru producție.

## 4. Autentificare (rezumat)

`enterprise-api` emite token-uri semnate HMAC cu durată scurtă de viață (vezi `internal/auth/auth.go`), cu trei roluri: `viewer`, `analyst`, `admin`. Detalii complete: [enterprise-api (Go)](Enterprise-API-Go).

## 5. Dimensiuni de facturare

1. **Verificări totale** — fiecare apel `POST /v1/commitments/ingest` acceptat.
2. **Noduri conectate** — `node_id`-uri distincte văzute vreodată.

`GET /v1/billing/summary` (doar `admin`) expune ambele contoare pentru facturare.

Vezi și: [Enterprise-API-Go](Enterprise-API-Go), [Deployment & Docker](Deployment).
