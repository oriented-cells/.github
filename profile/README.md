# OrientedCells

**Exact Foundations. Verifiable Tools. Useful Today.**

OrientedCells is an independent research project exploring whether complex phenomena across physics, topology, materials, biology, and computation share simple, deterministic, energy-conserving local mechanisms — while turning every proven mathematical result into standalone, zero-float, zero-RNG tools that deliver practical value today regardless of any grand theory.

- **Website (EN / CZ):** `https://oriented-cells-site.oriented-cells.workers.dev` · **[Live Demo Gallery (5 Real Outputs & Lean 4 Cert)](https://oriented-cells-site.oriented-cells.workers.dev/demos.html)** · **[Research & Tool Progress](https://oriented-cells-site.oriented-cells.workers.dev/research.html#research-progress)** · **[Verified Findings & Data Curation](https://oriented-cells-site.oriented-cells.workers.dev/research.html#verified-findings)**
- **Formal Lean 4 verification (4-Zone Gradual Release):** **405** `PURE` theorems **publicly downloadable & verifiable today** across **5** standalone zero-Mathlib `M3` libraries (`17` modules, `< 2 s` build, **52/52** forged certificates rejected `rc=1`) + **2,989** theorems in our early-stage **internal research core** (**3,394** total across **106** modules: `44` core + `27` math + `18` physics + `17` `M3` · `0` `sorry` · `0` `native_decide` · `0` non-standard axioms · `0` RNG). Mature core parts are released gradually as public prior art for ordinary people rather than prematurely exposed to corporate capture ([Public Framework & 4-Zone Policy](https://oriented-cells-site.oriented-cells.workers.dev/research.html#public-framework)).
- **Operating ethos:** Calm, independent, asynchronous, exact, and low-pressure (`AS-IS`, zero SLA).

---

## Choose Your Entry Path

| Who you are | Start here |
| :--- | :--- |
| **Curious Explorer** (general principles & vision) | [Website Overview (EN/CZ)](https://oriented-cells-site.oriented-cells.workers.dev/) · [8 Principles of Stable Systems](https://oriented-cells-site.oriented-cells.workers.dev/principles.html) |
| **Domain Practitioner** (tools & reproducible outputs) | [Live Demo Gallery (`5` Real HTML5/SVG Demos)](https://oriented-cells-site.oriented-cells.workers.dev/demos.html) · [Tools Catalog (`9` Python `A3` + `5` Lean 4 `M3`)](https://oriented-cells-site.oriented-cells.workers.dev/tools.html) |
| **Formal & Math Researcher** (Lean 4 proofs & preprints) | [Research & Tool Progress](https://oriented-cells-site.oriented-cells.workers.dev/research.html#research-progress) · [Verified Findings & Data Curation](https://oriented-cells-site.oriented-cells.workers.dev/research.html#verified-findings) · [Research Core & Known Boundaries](https://oriented-cells-site.oriented-cells.workers.dev/research.html) |

---

## Standalone Libraries & Tools (`AS-IS`)

### Zero-Mathlib Lean 4 Libraries (`M3`, `< 200 MB` RAM, `< 2 s` build, `52/52` forged rejected)
| Library | Public `PURE` Theorems | Scope |
| :--- | :---: | :--- |
| **[ExactRankCert](https://github.com/oriented-cells/exact-rank-cert)** | `83` | Exact rational matrix rank certification (`rk_Q`, `KO-1`) |
| **[ExactKnotZ](https://github.com/oriented-cells/exact-knot-z)** | `112` | Exact integer Kauffman bracket / Jones polynomial & `Q_56` mutant separation |
| **[CubicalDEC `v0.2.0`](https://github.com/oriented-cells/cubical-dec)** | `135` | Discrete exterior calculus on 3D/4D cubical grids: Poincaré lemma, 3D magnetic Hodge star, Huang without `√`, and 4D Hodge star `Hodge4D.lean` (`★_2² = +I` + BPS bound) |
| **[PeriodSchurZ](https://github.com/oriented-cells/period-schur-z)** | `39` | Exact periodic identifiability, `pi(N)`, and integer Block Schur certification |
| **[ToricLoopCert `v0.1.0`](https://github.com/oriented-cells/toric-loop-cert)** | `36` | Discrete toric loop homology on `T³`, division-free Haven ratio & Nyquist unwrapping certificates (`11/11` forged rejected) |

### Zero-Dependency Python Tools (`A3`, `0` float / `0` RNG)
- **Open Source (`AS-IS`, `MIT`, `10` export-ready / `9` live on GitHub):** [`lean-kernel-fasttrack`](https://github.com/oriented-cells/lean-kernel-fasttrack) (`K-04`, + `action.yml`), [`exactlink-z`](https://github.com/oriented-cells/exactlink-z) (`K-01`), [`slm-bitslice3d`](https://github.com/oriented-cells/slm-bitslice3d) (`K-07`), [`raf-crnt-audit v1.6.1`](https://github.com/oriented-cells/raf-crnt-audit) (`K-13`, + `action.yml`, `44` enzymatic GP on `Human-GEM v2.2.0` + `[F11]` filter + `SynLethDB 3.0`, screened across 108 BiGG models & empirically validated across 5 organisms (24/24 live NCBI PubMed citations verified)); `etg-portaudit` (`K-12`, pre-release cleanup).
- **Dual-License (`AGPL-3.0` + Self-Serve One-Time Commercial `AS-IS`):** `ionicloop-xray v1.1.1` (`K-02`, `84.8×` faster exact `Lk`), `hiddenstate-witness` (`K-03`), `fermat-regge-ndt` (`K-05`).
- **On-Premises Self-Serve `AS-IS`:** `cycleledger-cert v1.1.0` (`K-16`, `< 0.72 s` local `PURE []` Lean 4 cycle certification — downloadable proof certificate on [Live Demo Gallery](https://oriented-cells-site.oriented-cells.workers.dev/demos.html#demo-k16)).

---

## How We Sustain Independent Science (Low Cognitive Load & Passive Support First)

We apply the **exact same thermodynamic principles** that guide our research (`ρ < 0.35`, open excess export, protection against jamming) to how we operate:

- **One independent individual + AI agents:** OrientedCells is maintained by a **single private individual** assisted by a team of AI agents — not a venture-backed company or service agency.
- **Protecting low cognitive load:** We deliberately **refuse to build products, services, or contractual obligations that force reactive actions** or increase operational pressure (zero SLAs, zero forced deadlines, zero paid support, zero bespoke roadmap control).
- **Primarily passive voluntary donations & sponsorships:** At least to begin with, we have chosen to sustain our work **primarily through passive voluntary donations and sponsorships** — from a one-time coffee (**from €2 / $2 / ~50 CZK**) up to recurring monthly or corporate patronage, strictly separated from scientific independence.
- **Physical-world transfer & independent partnerships:** Software and theory remain 100% independent; where real-world impact requires costly physical hardware, laboratories, or industrial fabrication, we welcome independent collaboration, grants, or non-exclusive licenses without employment ties or loss of autonomy.
- **Optional later path (zero reactive commitment):** Self-serve one-time `AS-IS` commercial licenses via Merchant of Record for selected closed-source uses of Dual-License/on-prem modules are strictly an optional later path — never a reactive service or Day-1 product obligation.

👉 **Support channels, cognitive-load ethos & feedback policy:** [Support & Feedback](https://oriented-cells-site.oriented-cells.workers.dev/support.html#cognitive-load) · [FEEDBACK_POLICY.md](https://github.com/oriented-cells/.github/blob/main/FEEDBACK_POLICY.md)

---

## Constructive Feedback (3-Layer Sensory Membrane)

All repositories are maintained asynchronously in calm batches (`AS-IS`, no SLA, no bespoke contract work):
- **Bug / Soundness Report:** [Open Bug Form](https://github.com/oriented-cells/.github/issues/new?template=bug.yml)
- **Empirical Dataset / Scientific Critique:** [Open Empirical Form](https://github.com/oriented-cells/.github/issues/new?template=empirical.yml)
- **Self-Serve `AS-IS` License / Grant / Patronage Inquiry:** [Open Inquiry Form](https://github.com/oriented-cells/.github/issues/new?template=license.yml)

---

*Česky:* Nezávislý výzkumný projekt vedený jedním nezávislým člověkem (soukromou osobou) s pomocí týmu AI agentů — zaměřený na přesné základy, strojově ověřené důkazy v Lean 4 (`3 394` `PURE` vět ve `106` modulech = `405` veřejně ověřitelných v `5` `M3` knihovnách + `2 989` interních, `0` `sorry`, `0` RNG), `5` reálných ukázek na webu, živý přehled postupu výzkumu (`research.html#research-progress`), ověřené nálezy a kuraci veřejných dat (`research.html#verified-findings`) a praktické bez-závislostní nástroje. Stejné termodynamické principy ochrany nízké kognitivní zátěže (`ρ < 0,35`) uplatňujeme i na sebe: bez reaktivních produktů či SLA, udržitelnost primárně přes pasivní dobrovolné dary a sponzorství. Kompletní dvojjazyčná (`EN/CZ`) prezentace žije na `https://oriented-cells-site.oriented-cells.workers.dev`.
