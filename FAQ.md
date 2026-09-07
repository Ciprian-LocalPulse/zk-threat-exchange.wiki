# FAQ

**Autor: Ciprian Ștefan Pleșca**

## 1. Întrebări conceptuale

**Ce demonstrează, de fapt, `zk-threat-exchange` care nu poate fi demonstrat printr-un feed clasic de threat intelligence?**

Un feed clasic cere organizației raportoare să expună chiar datele pe care nu și le poate permite să le expună — jurnale interne, topologia infrastructurii, amprentele propriilor breșe (vezi [Home](Home), §1). Acest protocol înlocuiește "expune jurnalele" cu "demonstrează, criptografic, că știi ceva consistent cu semnătura X, fără a arăta acel ceva". Rețeaua primește un semnal verificabil; organizația își păstrează datele private.

**De ce Schnorr + Fiat–Shamir, și nu direct un zk-SNARK?**

Pentru claritate pedagogică și testabilitate rapidă, fără dependențe grele de circuite aritmetice. Protocolul Schnorr demonstrează onest o afirmație zero-cunoaștere, dar una îngustă — "cunosc un logaritm discret". Migrarea către un SNARK complet (Groth16/PLONK) este calea descrisă explicit pentru afirmații mai bogate, precum "acest eveniment se potrivește cu semnătura X ȘI a fost observat în ultimele 24 de ore ȘI nodul raportor are grad ≥ 3 în graful de încredere" — vezi [Matematica Zero-Knowledge](Zero-Knowledge-Math), §5.

**De ce patru limbaje diferite în loc de un singur stack?**

Fiecare limbaj a fost ales pentru proprietățile sale la rolul specific al componentei, nu din preferință arbitrară: Rust pentru siguranța memoriei și concurența fără curse de date în stratul de rețea/criptografie; Julia pentru performanță numerică apropiată de C cu sintaxă matematică nativă în scorarea tensorială; Scheme pentru homoiconicitate — reguli-ca-date care se pot rescrie singure la runtime; Go pentru o suprafață gRPC/REST simplă și un ecosistem matur de SSO/JWT/RBAC în stratul enterprise. Detalii complete în [Home](Home), §3.

**Ce înseamnă, concret, că o regulă de detecție "se auto-mutează"?**

Fiecare regulă este o S-expression (date, nu bytecode compilat). Când `heuristics-engine` detectează un drift statistic semnificativ (de exemplu, atacatorii au coborât pragul de entropie pentru a evita o regulă existentă), `rule-mutator` produce o *nouă* regulă — regula veche nu este niciodată modificată in-place — prin rescrierea pragului numeric în AST. Această nouă generație trebuie să treacă un backtest față de eșantioane etichetate înainte de a fi difuzată în rețea. Detalii în [rule-mutator (Scheme)](Rule-Mutator-Scheme).

## 2. Întrebări despre modelul open core

**"Open core" înseamnă că funcționalitatea de bază va deveni la un moment dat plătită?**

Nu. Nucleul protocolului (`core-node`, `heuristics-engine`, `rule-mutator`) este MIT și rămâne open-source pentru totdeauna — aceleași binare rulează atât în varianta locală, cât și în cea enterprise. Ceea ce se plătește este stratul din jurul nucleului: dashboard găzduit cu SSO/RBAC, conectori SOC preconstruiți, suport cu SLA și facturare bazată pe utilizare. Rațiunea este de rețea, nu de restricție: o rețea de threat-intelligence cu puțini membri nu valorează mult, deci adopția largă a nucleului gratuit este mecanismul prin care rețeaua devine utilă. Vezi [Integrare Enterprise](Enterprise-Integration), §1.

**Ce dimensiuni sunt facturate în varianta enterprise?**

Două: numărul total de verificări (fiecare apel acceptat către `POST /v1/commitments/ingest`) și numărul de noduri conectate (`node_id`-uri distincte văzute vreodată). Ambele sunt expuse prin `GET /v1/billing/summary`, accesibil doar rolului `admin`. Vezi [enterprise-api (Go)](Enterprise-API-Go), §5.

**Cum se conectează sistemul la un SOC existent (Splunk, CrowdStrike, Sentinel)?**

Nu prin integrări dedicate construite de la zero, ci printr-un pattern webhook + un blueprint Make.com importabil (`deployments/make_templates/`): `enterprise-api` declanșează un webhook la fiecare commitment cu corroborare ridicată, iar scenariul Make.com îl rutează condiționat către Slack, email sau un sistem de ticketing. Rulează pe tier-ul gratuit Make.com pentru volume mici de alerte. Vezi [Integrare Enterprise](Enterprise-Integration), §2, și [Deployment & Docker](Deployment), §4.

## 3. Întrebări despre securitate și limitări

**Este acest sistem sigur de folosit într-un pipeline SOC real, azi?**

Nu. Proiectul este, explicit, o schelă funcțională (*working scaffold*) care demonstrează arhitectura end-to-end, nu criptografie auditată, gata de producție. Trei limitări majore trebuie adresate întâi: grupul criptografic mic din modulul ZKP (`P = 2^31 - 1`, un prim Mersenne, ales pentru demo), autentificarea HMAC minimală din `enterprise-api` (fără dependențe, în locul unui IdP real), și stratul gossip in-process (`tokio::broadcast`, fără transport de rețea real). Detalii complete în [Securitate & Limitări](Security-Limitations).

**Dacă găsesc o vulnerabilitate, unde o raportez?**

Nu printr-un issue public pe GitHub. Se folosește funcția de raportare privată a vulnerabilităților din GitHub (**Security → Report a vulnerability**) sau contactul direct al mentenantului. Se poate aștepta un răspuns inițial în 5 zile lucrătoare, urmat de un proces de divulgare coordonată. Domeniul exact (ce e în scop, ce e deja cunoscut și documentat) este listat în [Securitate & Limitări](Security-Limitations), §4.

**De ce nu este dimensiunea mică a grupului criptografic tratată ca o vulnerabilitate raportabilă?**

Pentru că este deja documentată explicit ca un placeholder de demo, nu o descoperire — la fel ca absența unui transport P2P real și schema HMAC de autentificare. Acestea sunt explicit în afara domeniului de raportare tocmai pentru că sunt deja cunoscute și urmăresc o cale de migrare descrisă (vezi [Securitate & Limitări](Security-Limitations), §2 și §4).

## 4. Întrebări de dezvoltare și contribuție

**Cum pornesc întregul sistem local, fără cont cloud?**

`docker-compose -f deployments/docker-compose.yml up -d` din rădăcina depozitului construiește și pornește toate cele trei imagini (`core-node`, `heuristics-engine`, `enterprise-api`) conectate într-o rețea locală, cu portul `8080` al `enterprise-api` publicat. Pas cu pas, în [Deployment & Docker](Deployment).

**Ce trebuie să conțină un PR care modifică logica de mutație a regulilor?**

Trebuie să treacă prin poarta de backtest din `eval_sandbox.scm` — nicio schimbare la `rule-mutator/src/macros.scm` nu este acceptată fără testare de regresie față de setul etichetat de eșantioane. La fel, orice modificare la modulul ZKP (`core-node/src/zkp/`) cere o actualizare corespunzătoare a documentației matematice care explică rațiunea criptografică. Detalii complete în [Ghid de Contribuție](Contributing).

**Pot contribui date reale de incident ca fixtures de test, dacă le anonimizez?**

Nu. Regula de bază este strictă: niciodată date reale de incident, credențiale sau informații de client, nici măcar în fixtures de test — se folosesc exclusiv date sintetice, după tiparul deja prezent în testele existente ale fiecărei componente. Vezi [Ghid de Contribuție](Contributing), §2.

## 5. Întrebări despre stiva tehnologică

**De ce Julia și nu Python pentru scorarea tensorială?**

Alegerea a urmărit performanța numerică apropiată de C combinată cu o sintaxă nativ matematică, potrivită pentru a scora vectori de atac ca tensori și pentru inferență probabilistică la viteza fluxului de date (line rate) — vezi [heuristics-engine (Julia)](Heuristics-Engine-Julia), §1.

**De ce Scheme și nu un motor de reguli static gen YARA?**

Pentru că Scheme este homoiconic — codul este date. "Rescrierea unei reguli de detecție" este literalmente "producerea unei liste noi", fără patch-uri de bytecode, fără reîncărcare de plugin, fără restart. Aceasta este exact proprietatea structurală care permite auto-mutația la runtime, ceva ce un motor static de reguli nu poate face din construcție. Vezi [rule-mutator (Scheme)](Rule-Mutator-Scheme), §1.

Vezi și: [Home](Home), [Arhitectură](Architecture), [Securitate & Limitări](Security-Limitations), [Ghid de Contribuție](Contributing).
