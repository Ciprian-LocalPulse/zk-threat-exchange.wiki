# Matematica Zero-Knowledge

**Autor: Ciprian Ștefan Pleșca**

## 1. Problema, formulată precis

Un nod a observat o dovadă `w` (extrase de jurnal, comportamentul unui proces compromis, o înregistrare de conexiune suspectă) că o anumită semnătură de amenințare a fost prezentă în infrastructura sa. Vrea să publice acest fapt către o rețea partajată, astfel încât alte organizații să se poată apăra împotriva aceluiași atacator, **fără a dezvălui `w`** — pentru că `w` însuși conține adesea exact detaliul sensibil (nume de gazdă interne, intervale IP, date despre angajați) care a făcut ca breșa să merite ținută secretă.

Formal: dată fiind o relație publică unidirecțională `y = g^w mod p`, nodul vrea să convingă orice verificator că știe `w`, fără a dezvălui `w`, și fără nicio interacțiune dincolo de un singur mesaj (non-interactiv).

## 2. Protocolul implementat în `core-node/src/zkp/mod.rs`

Acesta este clasicul **protocol de identificare Schnorr**, transformat non-interactiv via **euristica Fiat–Shamir** (înlocuind provocarea aleatorie a verificatorului cu un hash al transcriptului de până acum).

```mermaid
flowchart TD
    subgraph Setup["Setup public"]
        G["g = 7 (generator)"]
        P["p = 2^31 - 1 (Mersenne prime)"]
    end

    subgraph Prover["Prover — deține w"]
        W["w = SHA256(raw_logs) mod (p-1)"]
        Y["y = g^w mod p — commitment public"]
        R["alege nonce aleator r"]
        T["t = g^r mod p"]
        C["c = H(g, y, t) — Fiat-Shamir"]
        S["s = r + c·w mod (p-1)"]
    end

    subgraph Verifier["Verificator — cunoaște doar y"]
        C2["recalculează c' = H(g, y, t)"]
        CHK1["c' == c ?"]
        CHK2["g^s ≡ t · y^c (mod p) ?"]
        OK["✅ acceptă: prover-ul cunoaște w"]
        FAIL["❌ respinge"]
    end

    W --> Y
    R --> T
    G & Y & T --> C
    R & C & W --> S
    S -->|"(t, c, s) publicat"| C2
    C2 --> CHK1
    CHK1 -->|da| CHK2
    CHK1 -->|nu| FAIL
    CHK2 -->|da| OK
    CHK2 -->|nu| FAIL

    style Prover fill:#dea584,color:#000
    style Verifier fill:#1e90ff,color:#fff
```

## 3. Cele trei proprietăți fundamentale

| Proprietate | Ce garantează |
|---|---|
| **Completitudine** | Un prover onest care chiar cunoaște `w` convinge întotdeauna verificatorul. |
| **Soliditate** | Un prover care **nu** cunoaște `w` poate produce o dovadă validă doar cu probabilitate neglijabilă (mărginită de dificultatea problemei logaritmului discret în grupul ales). |
| **Zero-cunoaștere** | Transcriptul dovezii `(t, c, s)` nu dezvăluie nimic despre `w` dincolo de faptul că prover-ul îl cunoaște. Aceasta rezultă din simulabilitatea transcripturilor Schnorr: un simulator care **nu** cunoaște `w` poate produce transcripturi indistinguibile de cele reale alegând mai întâi `s` și `c`, apoi calculând `t = g^s · y^(-c) mod p`. |

## 4. Pas cu pas — implementarea exactă

**Setup (public):** un generator de grup `g` și un modul `p` (în repo: `G = 7`, `P = 2^31 - 1`, un prim Mersenne — ales pentru un demo rapid, fără dependențe; a se vedea nota de limitări).

**Derivarea martorului:** `w = SHA256(raw_logs) mod (p-1)`. Jurnalele brute nu părăsesc niciodată nodul; doar `w` (încă secret) este derivat din ele, și doar în memorie.

**Commitment public:** `y = g^w mod p`. Acesta este ceea ce se publică în rețea drept "indicator de amenințare". Recuperarea lui `w` din `y` necesită rezolvarea unui logaritm discret — considerată computațional infezabilă pentru un grup dimensionat corect.

**Generarea dovezii (`prove`):**
1. Se alege un nonce aleator `r`.
2. Se calculează `t = g^r mod p` (commitment-ul).
3. Se calculează provocarea `c = H(g, y, t)` (Fiat-Shamir: hash-ul ține locul provocării aleatoare a unui verificator interactiv).
4. Se calculează răspunsul `s = r + c·w mod (p-1)`.
5. Se produce `(t, c, s)`. De notat: `w` și `r` nu apar niciodată în output.

**Verificare (`verify`):**
1. Se recalculează `c' = H(g, y, t)` și se verifică `c' == c` (leagă dovada de acest `y` specific, prevenind reutilizarea față de un alt commitment).
2. Se verifică `g^s ≡ t · y^c (mod p)`.

Dacă ambele verificări trec, verificatorul e convins că prover-ul cunoaște `w`, și nu a aflat nimic altceva.

### Cod sursă relevant (Rust)

```rust
pub fn prove(witness: &Witness) -> ThreatProof {
    let mut rng = rand::thread_rng();
    let r: u128 = rng.gen_range(1..P - 1);
    let t = mod_pow(G, r, P);
    let y = witness.public_commitment();

    let c = fiat_shamir_challenge(G, y, t);
    let s = (r + (c % (P - 1)) * (witness.w % (P - 1))) % (P - 1);

    ThreatProof { commitment: t, challenge: c, response: s }
}

pub fn verify(y: u128, proof: &ThreatProof) -> bool {
    let lhs = mod_pow(G, proof.response, P);
    let rhs = (proof.commitment * mod_pow(y, proof.challenge, P)) % P;
    let recomputed_c = fiat_shamir_challenge(G, y, proof.commitment);
    recomputed_c == proof.challenge && lhs == rhs
}
```

## 5. Ce ar fi necesar pentru un zk-SNARK complet

README-ul descrie acest sistem drept "Zero-Knowledge Threat Intelligence", iar dovezile Schnorr sunt onest zero-cunoaștere — dar pot demonstra doar cunoașterea unui logaritm discret, o afirmație îngustă. Un sistem de producție care vrea să demonstreze afirmații mai bogate (ex. "acest eveniment se potrivește cu tiparul semnăturii de atac X ȘI a fost observat în ultimele 24 de ore ȘI nodul raportor are grad ≥ 3 în graful de încredere") are nevoie de un sistem de dovezi general, peste circuite aritmetice:

```mermaid
graph TD
    A[Schnorr + Fiat-Shamir<br/>implementare curentă] -->|migrare| B{Alege sistemul de dovezi}
    B --> C[Groth16<br/>cele mai mici dovezi<br/>necesită trusted setup per-circuit]
    B --> D[PLONK / Halo2<br/>setup universal/updatable<br/>dovezi mai mari decât Groth16]
    B --> E[Bulletproofs<br/>fără trusted setup<br/>bun pentru range proofs<br/>verificare mai lentă]
```

Migrarea de la schela Schnorr de aici la un SNARK înseamnă: (1) exprimarea predicatului de detecție ca un circuit aritmetic, (2) rularea unei ceremonii de setup (trusted sau transparentă, în funcție de schemă), și (3) înlocuirea `prove`/`verify` cu apelurile corespunzătoare de prover/verificator de circuit. Interfața publică (`ThreatProof`, `memory_pool::ingest`) este proiectată să fie interschimbabilă fără a atinge straturile gossip sau API Go.

## 6. Teste unitare (proprietăți verificate automat)

| Test | Ce demonstrează |
|---|---|
| `proof_verifies_for_honest_prover` | Completitudine: un prover onest produce mereu o dovadă validă. |
| `proof_fails_for_wrong_commitment` | Soliditate: o dovadă generată pentru un commitment nu validează un commitment diferit. |
| `witness_never_appears_in_proof_bytes` | Zero-cunoaștere (verificare practică): `w` nu apare niciodată, sub nicio formă serializată, în bytes-ii dovezii. |

Vezi și: [core-node (Rust)](Core-Node-Rust), [Securitate & Limitări](Security-Limitations).
