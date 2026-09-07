# heuristics-engine (Julia)

**Autor: Ciprian Ștefan Pleșca**

## 1. Rol

Componenta Julia primește trăsături locale ale unui eveniment observat (entropie, timing, raritatea destinației, similaritatea payload-ului) — **niciodată** martorul ZK în sine — și le scorează probabilistic față de o bibliotecă de arhetipuri de atac cunoscute. Julia a fost aleasă pentru performanța numerică apropiată de C combinată cu o sintaxă nativ matematică, ideală pentru scorarea vectorilor de atac ca tensori și pentru inferență probabilistică la viteza fluxului de date (line rate).

## 2. Module

```mermaid
graph TD
    subgraph TM["TensorModels"]
        AV[AttackVector]
        FT[feature_tensor]
        CS[cosine_similarity]
        EB[entropy_of_bytes]
        NV[normalize_vector]
    end
    subgraph TI["ThreatInference"]
        AL[ArchetypeLibrary]
        DA[default_archetypes]
        SE[score_event]
        POST[posterior_risk]
    end
    TI -->|include + using| TM
    AV --> FT
    FT --> CS
    SE --> CS
    SE --> AL
    POST -->|combină scor local + corroborare rețea| MP["memory_pool (Rust)"]
```

## 3. `TensorModels` — reprezentarea unui eveniment ca tensor

**Struct `AttackVector`** — reprezentare cu dimensiune fixă, construită din trăsături statistice ieftin de calculat, astfel încât să poată fi produsă la viteza unui flux live de trafic/jurnale:

| Câmp | Interval | Semnificație |
|---|---|---|
| `byte_entropy` | 0–8 | Entropia Shannon a bytes-ilor payload/header |
| `packet_size_z` | ℝ | Dimensiunea pachetului/mesajului, scorată-z relativ la o baseline glisantă |
| `interval_variance` | ℝ⁺ | Varianța timpului între evenimente (detector de beaconing) |
| `destination_rarity` | 0–1 | Cât de rar a fost văzută istoric această destinație |
| `payload_similarity` | 0–1 | Similaritate cosinus maximă față de orice șablon de payload cunoscut ca rău-intenționat |

**Funcții:**

```julia
feature_tensor(v::AttackVector)::Vector{Float64}
normalize_vector(x::AbstractVector{<:Real})::Vector{Float64}
cosine_similarity(a, b)::Float64
entropy_of_bytes(data::Vector{UInt8})::Float64
```

Formula entropiei Shannon (bază 2), implementată direct în `entropy_of_bytes`:

```
H(X) = - Σ p(x) · log₂ p(x)
```

Similaritatea cosinus standard, folosită pentru a compara un vector de atac observat față de vectorii de arhetip:

```
cos(a, b) = (a · b) / (‖a‖ · ‖b‖)
```

## 4. `ThreatInference` — scorare și risc posterior

**Biblioteca de arhetipuri implicite** (`default_archetypes()`), un set inițial ilustrativ:

| Arhetip | byte_entropy | packet_size_z | interval_variance | destination_rarity | payload_similarity |
|---|---|---|---|---|---|
| `c2_beaconing` | 3.2 | 0.1 | 0.02 | 0.8 | 0.3 |
| `credential_phishing` | 6.5 | 1.8 | 4.5 | 0.6 | 0.9 |
| `data_exfiltration` | 7.8 | 3.2 | 2.1 | 0.9 | 0.5 |
| `port_scan` | 1.1 | -0.4 | 0.1 | 0.95 | 0.1 |

> În producție, această bibliotecă ar fi antrenată/curatată din date de incident etichetate și reîmprospătată periodic de rețea.

**`score_event(event, archetypes) -> Dict{String, Float64}`**
Calculează similaritatea cosinus a evenimentului față de fiecare arhetip din bibliotecă.

**`posterior_risk(prior_similarity, corroboration_count; k=0.5) -> Float64`**
Combină scorul local de similaritate tensorială cu numărul de peeri independenți din rețea care au corroborat același commitment zero-knowledge — puntea dintre `heuristics-engine` (matematică locală) și `core-node::memory_pool` (consens de rețea).

Actualizare saturantă:

```
risk = 1 - (1 - prior) · (1 - k)^corroboration_count
```

```mermaid
graph LR
    subgraph Input
        E[AttackVector observat]
        LIB[ArchetypeLibrary]
        CORR["corroboration_count<br/>(din memory_pool Rust)"]
    end
    E --> ST[score_event]
    LIB --> ST
    ST -->|"prior_similarity ∈ [-1,1] → clamp [0,1]"| PR[posterior_risk]
    CORR --> PR
    PR --> RISK["risc posterior ∈ [0,1]<br/>→ mai multă corroborare = risc mai mare"]
```

### Graficul intuitiv al actualizării de risc

Cu `k = 0.5`, fiecare corroborare suplimentară reduce la jumătate "distanța până la certitudine" (1 - risc):

| corroboration_count | risc (prior=0.5) |
|---|---|
| 0 | 0.50 |
| 1 | 0.75 |
| 2 | 0.875 |
| 3 | 0.9375 |
| 5 | ≈0.984 |

## 5. Teste

`heuristics-engine/test/runtests.jl` validează entropia pentru cazuri limită (date goale, uniforme, degenerate), corectitudinea similarității cosinus și monotonia lui `posterior_risk` în raport cu `corroboration_count`.

Rulare locală:
```bash
cd heuristics-engine
julia --project=. -e 'using Pkg; Pkg.test()'
```

CI: `.github/workflows/julia-math-tests.yml`.

Vezi și: [Arhitectură](Architecture), [rule-mutator (Scheme)](Rule-Mutator-Scheme) — consumatorul din aval al scorurilor de drift.
