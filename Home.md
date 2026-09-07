# zk-threat-exchange — Wiki Academic

**Zero-Knowledge Polymorphic Threat Intelligence**

**Autor & Maintainer:** Ciprian Ștefan Pleșca
**Companie:** AgentFlow Enterprise
**Licență:** MIT (nucleul open-source)

---

## 1. Rezumat executiv

`zk-threat-exchange` este un protocol de partajare a informațiilor despre amenințări cibernetice (*threat intelligence*) care rezolvă o problemă structurală a industriei de securitate: pentru a raporta un atac, o organizație trebuie de obicei să expună exact datele pe care nu și le poate permite să le expună — jurnale interne, topologia infrastructurii, amprentele propriilor breșe de apărare.

Folosind **dovezi cu cunoaștere zero** (*zero-knowledge proofs*, zk-SNARK/Schnorr), un nod din rețea poate demonstra afirmația *"am observat un indicator de compromitere consistent cu semnătura X"* **fără a dezvălui martorul** (*witness*) — jurnalele brute, gazda compromisă sau topologia internă care a produs acea observație.

Rețeaua primește un **semnal verificabil**. Organizația își păstrează **datele private**.

## 2. De ce acest proiect e relevant academic și industrial

Proiectul combină patru discipline distincte într-un singur sistem coerent și demonstrează, end-to-end, funcțional:

- **Criptografie aplicată** — protocol Schnorr de identificare, transformat non-interactiv prin euristica Fiat–Shamir, cu proprietăți demonstrabile de completitudine, soliditate și cunoaștere zero.
- **Inferență numerică/probabilistică** — scorarea vectorilor de atac ca tensori, similaritate cosinus față de arhetipuri cunoscute, actualizare bayesiană de tip saturare pentru risc posterior.
- **Metaprogramare / homoiconicitate** — reguli de detecție reprezentate ca date (S-expressions), capabile să se auto-rescrie la runtime, validate printr-un mecanism de tip sandbox/backtest înainte de propagare.
- **Inginerie de sisteme distribuite** — propagare de tip gossip peste o rețea P2P, cu un strat API enterprise (autentificare, RBAC, facturare) construit deasupra nucleului open-source.

## 3. Stiva tehnologică și rațiunea alegerii

| Strat | Limbaj | Motivație |
|---|---|---|
| Rețea P2P + generare dovezi ZKP | **Rust** | Siguranța memoriei fără garbage collector, concurență fără curse de date pentru propagarea gossip, ecosistem criptografic matur (`arkworks`/`bellman`). |
| Analiză tensorială & inferență de amenințări | **Julia** | Performanță numerică apropiată de C, sintaxă nativ matematică, ideală pentru scorarea vectorilor de atac și inferență probabilistică la viteza fluxului de date. |
| Reguli de detecție polimorfe | **Scheme** | Homoiconicitate — codul-ca-date permite regulilor de detecție să se rescrie singure la runtime via manipulare de macro/AST, ceva ce un motor static de reguli (ex. YARA) nu poate face structural. |
| API enterprise / monetizare | **Go** | Suprafață gRPC/REST simplă, rapidă și ușor de operat, cu ecosistem matur de SSO/JWT/RBAC. |

## 4. Structura acestui Wiki

| Pagină | Conținut |
|---|---|
| [Arhitectură](Architecture) | Fluxul complet de date, responsabilitățile fiecărei componente, limitele de încredere |
| [Matematica Zero-Knowledge](Zero-Knowledge-Math) | Protocolul Schnorr + Fiat–Shamir, demonstrații de proprietăți, cale spre zk-SNARK |
| [core-node (Rust)](Core-Node-Rust) | Modulele `zkp`, `p2p`, `memory_pool` — cod, API, teste |
| [heuristics-engine (Julia)](Heuristics-Engine-Julia) | `TensorModels`, `ThreatInference`, formule matematice |
| [rule-mutator (Scheme)](Rule-Mutator-Scheme) | Reprezentarea regulilor ca AST, auto-mutație, sandbox de validare |
| [enterprise-api (Go)](Enterprise-API-Go) | Rute REST, autentificare, RBAC, facturare |
| [Integrare Enterprise](Enterprise-Integration) | Model Open Core, conectori SOC, checklist de integrare |
| [Deployment & Docker](Deployment) | docker-compose, Dockerfile-uri, șabloane Make.com |
| [Fluxul de date End-to-End](Data-Flow) | Diagramă Mermaid completă a ciclului de viață al unei amenințări |
| [Securitate & Limitări](Security-Limitations) | Ce e demo, ce lipsește pentru producție |
| [Ghid de Contribuție](Contributing) | Cum se contribuie la proiect |
| [FAQ](FAQ) | Întrebări frecvente |

## 5. Diagramă de ansamblu

```mermaid
flowchart TB
    subgraph Host["Gazdă / Log SOC compromis(ă)"]
        L[Jurnale brute]
    end

    subgraph CN["core-node (Rust)"]
        W["Witness::from_incident_logs()"]
        P["prove(witness) → ThreatProof"]
        GN["GossipNode::publish()"]
        MP["memory_pool::ingest()"]
    end

    subgraph HE["heuristics-engine (Julia)"]
        SC["score_event() — similaritate cosinus"]
        PR["posterior_risk() — actualizare bayesiană"]
    end

    subgraph RM["rule-mutator (Scheme)"]
        MR["mutate-rule / mutate-threshold"]
        SB["eval_sandbox: accept-mutation?"]
    end

    subgraph EA["enterprise-api (Go)"]
        ING["/v1/commitments/ingest"]
        BILL["BillingMeter"]
        DASH["Dashboard + SOC webhook"]
    end

    L --> W --> P --> GN
    GN --> MP
    GN --> ING
    MP --> SC --> PR --> MR
    MR --> SB
    SB -->|regulă acceptată| GN
    ING --> BILL
    ING --> DASH

    style Host fill:#2d2d2d,color:#fff
    style CN fill:#dea584,color:#000
    style HE fill:#9558b2,color:#fff
    style RM fill:#1e90ff,color:#fff
    style EA fill:#00add8,color:#000
```

## 6. Stare de proiect

Acesta este un proiect de cercetare/inginerie în stadiu incipient. Circuitul ZKP, modelele tensoriale și motorul de mutație a regulilor din acest depozit sunt **schele funcționale** (*working scaffolds*) care demonstrează arhitectura end-to-end — **nu** criptografie auditată, gata de producție. A nu se folosi într-un pipeline SOC real fără un audit de securitate corespunzător și o ceremonie reală de "trusted setup" pentru parametrii SNARK.

---
---

<div align="center">

### ✦ zk-threat-exchange

**Autor & Maintainer:** Ciprian Ștefan Pleșca
**Companie:** AgentFlow Enterprise

📧 Contact: [contact@agentflow-enterprise.com](mailto:contact@agentflow-enterprise.com)
💖 Susține proiectul: [paypal.me/agentflowenterprise](https://paypal.me/agentflowenterprise)

*Dacă acest proiect ți-a fost util — pentru cercetare, învățare sau într-un produs real — o donație, oricât de mică, ajută la menținerea documentației, auditurilor și dezvoltării continue a componentelor open-source.*

[![Donate PayPal](https://img.shields.io/badge/Donate-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/agentflowenterprise)
[![Contact Email](https://img.shields.io/badge/Contact-Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:contact@agentflow-enterprise.com)
[![License MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](../LICENSE)

© 2024–2026 Ciprian Ștefan Pleșca / AgentFlow Enterprise. Nucleul protocolului rămâne open-source (MIT) pentru totdeauna.

</div>

