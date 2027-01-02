# OrientedCells

**Exact Foundations. Verifiable Tools. Useful Today.**

OrientedCells is an independent research project exploring whether complex phenomena across physics, topology, materials, biology, and computation share simple, deterministic, energy-conserving local mechanisms — while turning every proven mathematical result into standalone, exact-integer, zero-RNG tools that deliver practical value today regardless of any grand theory.

- **Website (Pure EN `/` · Pure CZ `/cz/` · AI Agents `/llms.txt`):** `https://oriented-cells-site.oriented-cells.workers.dev/` · **[Česky (`/cz/`)](https://oriented-cells-site.oriented-cells.workers.dev/cz/)** · **[5 Live Demos](https://oriented-cells-site.oriented-cells.workers.dev/demos.html)** · **[5 Open Working Papers](https://oriented-cells-site.oriented-cells.workers.dev/research.html#papers)** · **[Progress & Findings](https://oriented-cells-site.oriented-cells.workers.dev/progress.html)** · **[AI Agent Guide (`llms.txt`)](https://oriented-cells-site.oriented-cells.workers.dev/llms.txt)**
- **Formal Lean 4 verification (transparent split, 4-Zone Gradual Release):** **`633`** **publicly verifiable open MIT Lean 4 theorems** across **`7`** standalone zero-Mathlib libraries (`5` live on GitHub + audited `ExactRankCert v0.2.0` multi-prime update `83 → 120`, 6th `GridCycleCert v0.1.0` & 7th `ThermoBalanceCert v0.1.0` ready for release; `27` modules, `< 450 MB` RAM, **`78/78`** forged certificates rejected `rc=1`) + **`3,980`** machine-verified theorems in our early-stage **internal research core** (**`4,613`** total machine-verified theorems across **`144`** modules: `50` core `1,705` + `39` math `1,773` + `28` physics `502` + `27` open MIT `633` · `0` `sorry` · `0` `native_decide` · `0` non-standard axioms · `0` RNG). Mature core parts are released gradually as public prior art for ordinary people rather than prematurely exposed to corporate capture ([Public Framework & 4-Zone Policy](https://oriented-cells-site.oriented-cells.workers.dev/research.html#public-framework)).
- **Pseudonymous, verification-first identity:** Published under **`OrientedCells Research`** (one independent private individual assisted by AI agents). Trust rests on independently reproducible proofs, SHA-256 outputs, and open repositories — never on personal titles or credentials. Calm, asynchronous, low-pressure operation (`AS-IS`, zero SLA).

---

## Choose Your Entry Path

| Who you are | Start here |
| :--- | :--- |
| **Curious Explorer** (plain-language overview & principles) | [Website Overview (EN)](https://oriented-cells-site.oriented-cells.workers.dev/) · [Český přehled (`/cz/`)](https://oriented-cells-site.oriented-cells.workers.dev/cz/) · [8 Principles of Stable Systems](https://oriented-cells-site.oriented-cells.workers.dev/principles.html) |
| **Domain Practitioner** (tools & reproducible outputs) | [5 Live Demos (`SHA-256` & Lean 4 cert)](https://oriented-cells-site.oriented-cells.workers.dev/demos.html) · [Tools Catalog (`9` Live MIT Repos + 4 Dual/On-Prem)](https://oriented-cells-site.oriented-cells.workers.dev/tools.html) · [Verified Findings](https://oriented-cells-site.oriented-cells.workers.dev/progress.html#verified-findings) |
| **Formal & Math Researcher** (Lean 4 proofs & open papers) | [5 Open Working Papers (`CC-BY-4.0`, LaTeX + Markdown + BibTeX)](https://oriented-cells-site.oriented-cells.workers.dev/research.html#papers) · [Breakthroughs & Progress](https://oriented-cells-site.oriented-cells.workers.dev/progress.html) · [Research Core & Boundaries](https://oriented-cells-site.oriented-cells.workers.dev/research.html) |
| **AI Agents & Machine Readers** (clean Markdown & JSON) | [`/llms.txt`](https://oriented-cells-site.oriented-cells.workers.dev/llms.txt) · [`/llms-full.txt`](https://oriented-cells-site.oriented-cells.workers.dev/llms-full.txt) · [`/data/metrics.json`](https://oriented-cells-site.oriented-cells.workers.dev/data/metrics.json) · [`/data/papers.json`](https://oriented-cells-site.oriented-cells.workers.dev/data/papers.json) · [`/sitemap.xml`](https://oriented-cells-site.oriented-cells.workers.dev/sitemap.xml) |

---

## Standalone Libraries & Tools (`9` Live Open MIT Repos, `AS-IS`)

### `7` Zero-Mathlib Lean 4 Libraries (`633` Open MIT Theorems, `5` Live on GitHub + Audited `ExactRankCert v0.2.0`, `GridCycleCert` & `ThermoBalanceCert` Ready for Release, `< 265 MB` RAM, `78/78` forged rejected)
| Library | Open MIT Theorems | Scope |
| :--- | :---: | :--- |
| **[ExactRankCert](https://github.com/oriented-cells/exact-rank-cert)** (`v0.1.0` live / `v0.2.0` audited) | `120` (`83` live + `37` `v0.2.0`) | Exact rational matrix rank (`rk_Q`), `KO-1` & audited `v0.2.0` choice-free multi-prime `mod p` rank-drop budget (`PrimeBudgetZ`, `11/11` forged rejected) |
| **[ExactKnotZ](https://github.com/oriented-cells/exact-knot-z)** | `112` | Exact integer Kauffman bracket / Jones polynomial & `Q_56` mutant separation |
| **[CubicalDEC `v0.2.0`](https://github.com/oriented-cells/cubical-dec)** | `135` | Discrete exterior calculus on 3D/4D cubical grids: Poincaré lemma, 3D magnetic Hodge star, Huang without `√`, and 4D Hodge star `Hodge4D.lean` (`★_2² = +I` + BPS bound) |
| **[PeriodSchurZ](https://github.com/oriented-cells/period-schur-z)** | `39` | Exact periodic identifiability, `pi(N)`, and integer Block Schur certification |
| **[ToricLoopCert `v0.1.0`](https://github.com/oriented-cells/toric-loop-cert)** | `36` | Discrete toric loop homology on `T³`, division-free Haven ratio & Nyquist unwrapping certificates (`11/11` forged rejected) |
| **GridCycleCert `v0.1.0`** *(MIT · Audited for Release)* | `83` | Choice-free discrete Kirchhoff / AC power-grid cycle & nodal balance certification (`0` Mathlib, `0` `Classical.choice`, `12/12` forged rejected) |
| **ThermoBalanceCert `v0.1.0`** *(MIT · Audited for Release)* | `108` | Exact integer floor-division, thermostat masking (`H1`), seasonal confounder (`H2`), cross-sensor guard, and Dual-Law `F_β` certification (`0` Mathlib, `0` `Classical.choice`, `0` `Quot.sound`, `12/12` forged rejected, `<= 220 MB` RAM) |

### `4` Live Zero-Dependency Python Tools (`MIT`, `0` float / `0` RNG) + Additional Validated Tools
- **Live Open Source (`MIT`, `AS-IS`, `4` live on GitHub + `1` pre-release):** [`lean-kernel-fasttrack`](https://github.com/oriented-cells/lean-kernel-fasttrack) (`K-04`, + `action.yml`), [`exactlink-z`](https://github.com/oriented-cells/exactlink-z) (`K-01`), [`slm-bitslice3d`](https://github.com/oriented-cells/slm-bitslice3d) (`K-07`), [`raf-crnt-audit v1.6.1`](https://github.com/oriented-cells/raf-crnt-audit) (`K-13`, + `action.yml`, `44` enzymatic GP on `Human-GEM v2.2.0` + `[F11]` filter + `SynLethDB 3.0`, screened across 108 BiGG models & empirically validated across 5 organisms (24/24 live NCBI PubMed citations verified)); `etg-portaudit` (`K-12`, pre-release cleanup).
- **Dual-License (`AGPL-3.0` + Self-Serve One-Time Commercial `AS-IS`):** `ionicloop-xray v1.1.1` (`K-02`, `84.8×` faster exact `Lk`), `hiddenstate-witness` (`K-03`), `fermat-regge-ndt` (`K-05`).
- **On-Premises Self-Serve `AS-IS`:** `cycleledger-cert v1.1.0` (`K-16`, `< 0.72 s` local `PURE []` Lean 4 cycle certification — downloadable proof certificate on [Live Demo Gallery](https://oriented-cells-site.oriented-cells.workers.dev/demos.html#demo-k16)).

### `5` Open Working Papers & Technical Reports (`CC-BY-4.0`, Zone 1–2, Directly on Web)
1. **[Asymptotic Separation of 4-Point ETG Tensors (`96/96` Lean 4 Theorems)](https://oriented-cells-site.oriented-cells.workers.dev/paper-etg-emcp.html)** — full LaTeX preprint (`etg-emcp-separation-2026.tex`, SHA-256 verified) + Markdown + BibTeX.
2. **[Eliminating Zero-Net-Flux Cage Distortion in Solid-State Electrolytes](https://oriented-cells-site.oriented-cells.workers.dev/paper-toric-electrolytes.html)** — discrete toric homology & `ToricLoopCert v0.1.0` on public argyrodite AIMD trajectories (`95.9%` zero-net-flux loops, `23.6×` collective conductivity).
3. **[Exact Integer Metabolic Topology Auditing (`108` BiGG & `Human-GEM v2.2.0`)](https://oriented-cells-site.oriented-cells.workers.dev/paper-metabolic-topology.html)** — `45,081` FBA-blind cofactor pools, `88.6%` non-paralog convergence (`31.82×` STRING), `4` Human-GEM curation fixes & `985`-row SynLethDB 3.0 double ETL citation audit (*computational research only — not medical advice*).
4. **[Machine-Checked Formal Libraries Below 450 MB RAM in Lean `v4.38`](https://oriented-cells-site.oriented-cells.workers.dev/paper-lean4-low-ram.html)** — `405` zero-Mathlib MIT theorems (`52/52` forged rejected across the first 5 packages; later expanded to `7` libraries / `633` theorems / `78/78` forged with audited `ExactRankCert v0.2.0`, `GridCycleCert v0.1.0` & `ThermoBalanceCert v0.1.0`) and empirical `Init`-only memory pitfalls.
5. **[Thermodynamic Engineering in Practice: Dual Regimes, Memory, Smart Senses & Transparent Tools](https://oriented-cells-site.oriented-cells.workers.dev/paper-thermodynamic-engineering.html)** — portable Zone 1–2 engineering methodology: *No Silent Black Box*, 5-layer Dual-Regime matrix (*Static* ↔ *Dynamic*), *Pause-and-Compress* memory hygiene near `ρ → 0.35`, Barrier Classification & Smart Senses (*Self vs. World*), long-term future-prediction gate against static baselines, and **Chapter 8: cited comparison with 6 global research streams (`2025–2027`)** + choice-free Landauer / Maxwell's demon proofs & honest stochastic (`16/16`) vs. `0`-RNG (`16/16`, `var = 0`) boundary.

---

## How We Sustain Independent Science (Low Cognitive Load & Passive Support First)

We apply the **exact same thermodynamic principles** that guide our research (`ρ < 0.35`, open excess export, protection against jamming) to how we operate:

- **One independent individual + AI agents:** OrientedCells is maintained by a **single private individual** (`OrientedCells Research`) assisted by a team of AI agents — not a venture-backed company or service agency.
- **Protecting low cognitive load:** We deliberately **refuse to build products, services, or contractual obligations that force reactive actions** or increase operational pressure (zero SLAs, zero forced deadlines, zero paid support, zero bespoke roadmap control).
- **Primarily passive voluntary donations & sponsorships:** At least to begin with, we sustain our work **primarily through passive voluntary donations and sponsorships** — from a one-time coffee (**from €2 / $2 / ~50 CZK**) up to recurring monthly or corporate patronage, strictly separated from scientific independence.
- **Physical-world transfer & independent partnerships:** Software and theory remain 100% independent; where real-world impact requires costly physical hardware, laboratories, or industrial fabrication, we welcome independent collaboration, grants, or non-exclusive licenses without employment ties or loss of autonomy.
- **Optional later path (zero reactive commitment):** Self-serve one-time `AS-IS` commercial licenses via Merchant of Record for selected closed-source uses of Dual-License/on-prem modules are strictly an optional later path — never a reactive service or Day-1 product obligation.

👉 **Pseudonymous identity, support channels & feedback policy:** [Support, Identity & Feedback](https://oriented-cells-site.oriented-cells.workers.dev/support.html#identity) · [FEEDBACK_POLICY.md](https://github.com/oriented-cells/.github/blob/main/FEEDBACK_POLICY.md)

---

## Constructive Feedback (3-Layer Sensory Membrane)

All repositories are maintained asynchronously in calm batches (`AS-IS`, no SLA, no bespoke contract work):
- **Bug / Soundness Report:** [Open Bug Form](https://github.com/oriented-cells/.github/issues/new?template=bug.yml)
- **Empirical Dataset / Scientific Critique:** [Open Empirical Form](https://github.com/oriented-cells/.github/issues/new?template=empirical.yml)
- **Self-Serve `AS-IS` License / Grant / Patronage Inquiry:** [Open Inquiry Form](https://github.com/oriented-cells/.github/issues/new?template=license.yml)

---

*Česky:* Nezávislý výzkumný projekt vedený pod pseudonymní identitou **OrientedCells Research** (jeden nezávislý člověk s pomocí týmu AI agentů) — zaměřený na přesné základy a strojově ověřené důkazy v Lean 4 (**`633`** veřejně ověřitelných otevřených MIT vět v `7` samostatných knihovnách [`5` živých na GitHubu + auditovaná aktualizace `ExactRankCert v0.2.0` `83 → 120`, 6. `GridCycleCert v0.1.0` a 7. `ThermoBalanceCert v0.1.0` připravené k vydání; `78/78` padělků odmítnuto] + **`3 980`** strojově ověřených vět v interním výzkumném jádru = **`4 613`** vět ve **`144`** modulech, `0` `sorry`, `0` RNG), **`9`** živých MIT repozitářů (`5` Lean 4 + `4` Python), **`5`** reálných ukázek s `SHA-256`, **`5`** veřejných vědeckých prací přímo na webu (`CC-BY-4.0`, vč. nové Kapitoly 8 srovnání se světovým výzkumem `2025–2027`), **`15`** ověřených empirických nálezů (vč. klinického `BIDMC`, dvouměstského `24,03M` auditu dopravy a průlomu symetrie senzorů v 8-blokovém emergentním bazénu `{0, 3}: 32,61 > 31,79`) a strojové rozhraní pro AI agenty (`/llms.txt`). Čistá česká verze webu žije na `https://oriented-cells-site.oriented-cells.workers.dev/cz/` a anglická na `https://oriented-cells-site.oriented-cells.workers.dev/`.
