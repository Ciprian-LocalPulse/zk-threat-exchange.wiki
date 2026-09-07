# core-node (Rust)

**Autor: Ciprian Ștefan Pleșca**

## 1. Rol

`core-node` este singura componentă din sistem care atinge vreodată date brute de incident. Este scrisă în Rust pentru siguranța memoriei fără garbage collector și concurență fără curse de date — proprietăți esențiale pentru un nod care rulează atât generare de dovezi criptografice, cât și propagare gossip concurentă.

## 2. Structura modulului

```mermaid
classDiagram
    class Witness {
        +u128 w
        +from_incident_logs(raw_logs) Witness
        +public_commitment() u128
    }
    class ThreatProof {
        +u128 commitment
        +u128 challenge
        +u128 response
    }
    class GossipMessage {
        +String node_id
        +u128 commitment
        +ThreatProof proof
        +u8 ttl
    }
    class GossipNode {
        +String node_id
        +new(node_id, capacity) GossipNode
        +subscribe() Receiver
        +publish(commitment, proof, ttl)
        +relay(msg)
    }
    class MemoryPool {
        -HashMap~u128,PoolEntry~ entries
        +new() MemoryPool
        +ingest(commitment, proof) bool
        +len() usize
        +corroboration_count(commitment) u32
    }
    class PoolEntry {
        +ThreatProof proof
        +u64 first_seen_unix
        +u32 seen_count
    }

    Witness ..> ThreatProof : prove()
    GossipMessage --> ThreatProof
    GossipNode --> GossipMessage : publish/relay
    MemoryPool --> PoolEntry
    MemoryPool ..> ThreatProof : verify()
```

## 3. Modulul `zkp`

Implementează protocolul Schnorr + Fiat–Shamir descris integral în [Matematica Zero-Knowledge](Zero-Knowledge-Math).

**Constante de grup (demo):**
```rust
pub const P: u128 = 2_147_483_647; // Mersenne prime 2^31 - 1
pub const G: u128 = 7;             // generator
```

**API public:**

| Funcție | Semnătură | Descriere |
|---|---|---|
| `Witness::from_incident_logs` | `(raw_logs: &[u8]) -> Witness` | Derivă `w = SHA256(raw_logs) mod (p-1)`, deterministic, fără a expune jurnalele. |
| `Witness::public_commitment` | `(&self) -> u128` | Calculează `y = g^w mod p`. |
| `prove` | `(witness: &Witness) -> ThreatProof` | Generează dovada non-interactivă `(t, c, s)`. |
| `verify` | `(y: u128, proof: &ThreatProof) -> bool` | Verifică dovada față de commitment-ul public `y`. |

## 4. Modulul `p2p`

Strat de gossip pentru propagarea dovezilor de amenințare verificate, folosind un canal `tokio::broadcast` in-process ca simulare a fan-out-ului de rețea real.

```mermaid
sequenceDiagram
    participant NodeA as GossipNode A
    participant Chan as tokio::broadcast channel
    participant NodeB as Subscriber (peer/pool)

    NodeA->>NodeA: publish(commitment, proof, ttl=4)
    NodeA->>Chan: tx.send(GossipMessage)
    Chan-->>NodeB: rx.recv() → GossipMessage
    NodeB->>NodeB: verify proof / relay(msg) dacă ttl > 0
    Note over NodeB: relay() decrementează ttl și retransmite,<br/>prevenind bucle infinite de rebroadcast
```

**API public:**

| Funcție | Descriere |
|---|---|
| `GossipNode::new(node_id, capacity)` | Creează un nod și returnează `(GossipNode, Receiver)`. |
| `subscribe()` | Obține un nou `Receiver` pentru un abonat suplimentar. |
| `publish(commitment, proof, ttl)` | Difuzează un `GossipMessage` către toți abonații conectați. |
| `relay(msg)` | Retransmite un mesaj primit de la un peer, decrementând TTL; ignoră dacă `ttl == 0`. |

> Notă de proiectare: câmpul `ttl` (time-to-live) limitează numărul de hop-uri de retransmitere într-o rețea multi-hop reală, prevenind propagarea infinită.

## 5. Modulul `memory_pool`

Un pool în memorie, deduplicat, de commitment-uri de amenințări verificate. Fiecare intrare acceptată a trecut deja prin `zkp::verify` — pool-ul nu stochează niciodată martori bruți, doar commitment-uri publice și dovezile lor.

```mermaid
stateDiagram-v2
    [*] --> Primit: ingest(commitment, proof)
    Primit --> Verificare: zkp::verify(commitment, proof)
    Verificare --> Respins: invalid
    Verificare --> NouInSistem: valid + necunoscut
    Verificare --> Corroborat: valid + deja cunoscut
    NouInSistem --> [*]: returnează true, seen_count=1
    Corroborat --> [*]: returnează false, seen_count+=1
    Respins --> [*]: returnează false
```

**API public:**

| Funcție | Descriere |
|---|---|
| `MemoryPool::new()` | Creează un pool gol. |
| `ingest(commitment, proof) -> bool` | Verifică dovada; dacă e validă și nouă, o inserează (returnează `true`); dacă e validă dar deja cunoscută, incrementează `seen_count` (returnează `false`); dacă e invalidă, respinge (returnează `false`). |
| `len()` / `is_empty()` | Numărul de commitment-uri distincte stocate. |
| `corroboration_count(commitment)` | Câți peeri au raportat independent același commitment. |

## 6. Teste incluse

- **zkp**: `proof_verifies_for_honest_prover`, `proof_fails_for_wrong_commitment`, `witness_never_appears_in_proof_bytes`.
- **p2p**: `gossip_delivers_proof_to_subscriber`.
- **memory_pool**: `ingest_accepts_valid_proof_once`, `ingest_rejects_invalid_proof`.

Rulare locală:
```bash
cd core-node
cargo test
```

CI: `.github/workflows/rust-tests.yml`.

Vezi și: [Matematica Zero-Knowledge](Zero-Knowledge-Math), [Fluxul de date End-to-End](Data-Flow).
