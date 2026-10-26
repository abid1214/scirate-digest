# SciRate Weekly Digest — 2026-10-26

The top 5 papers on [SciRate](https://scirate.com/) this week.

## 1. Quantum error correction well below the color code threshold

[arXiv:2610.24077](https://arxiv.org/abs/2610.24077) · [SciRate](https://scirate.com/arxiv/2610.24077)

*Ali Lavasani, Adam P. Reed, Joan M. Dreiling, Annie J. Park, Michael Mills, Matteo Puviani, Gabriel Matos, M. S. Allman et al.*

**TL;DR** Quantinuum demonstrates below-threshold scaling of triangular color codes at distances 3, 5, and 7 on the Helios-1 trapped-ion processor, with memory logical error rates of 5.5×10⁻⁴, 3.8×10⁻⁵, and 5×10⁻⁶ per syndrome-extraction round (Λ = 12₋₂⁺³ per distance step). Encoded two-qubit Clifford randomized benchmarking at d=3,5 gives 7×10⁻⁴ and 7×10⁻⁵ per logical Clifford (Λ ≈ 9), versus 9.5×10⁻⁴ unencoded. A new hardware-level optical leakage repump plus a SWAP-based leakage-reduction syndrome circuit is central to the result, and four decoders (two algorithmic, two neural) are compared.

**The big picture** Error correction only pays off if adding redundancy suppresses errors faster than it introduces them; showing that crossover experimentally — and showing it not just for storing a qubit but for performing gates — is the key milestone on the road to useful quantum computers. This work does both on an ion-trap machine using a code family in which the entire Clifford gate set can be applied in a single transversal step, which is especially natural on hardware with all-to-all connectivity. A major contributor was population leaking out of the qubit's two working levels into neighboring atomic states; the team added an optical pumping sequence that returns leaked population to the computational levels at no circuit-time cost, substantially improving logical fidelity.

**Key contributions**
- Below-threshold d=3→5→7 color-code memory on hardware; lowest LER 5₋₂⁺⁴×10⁻⁶.
- Below-threshold *logical gate* scaling via encoded two-qubit Clifford RB, with encoded d=5 beating unencoded by ~14×.
- Mid-circuit leakage repump in ¹³⁷Ba⁺: eight shaped 1762 nm pulses per cycle, 1.89(1)× suppression/cycle, 6.5(1)× at the three-cycle operating point, parallelized with ground-state cooling and transport; adds ≤2(2)×10⁻⁵ gate error and *net improves* 2Q infidelity (9.1→8.4×10⁻⁴). Gives 4×/8× LER improvement at d=3/5 beyond circuit-level LRU.
- "SWAP-superdense" syndrome extraction (superdense circuit with the SWAP done by software relabeling), one layer shallower, cycling three schedules so all data qubits rotate through fresh ancillas.
- Zero-shot transfer of a 3D CNN and a round-token transformer trained purely on emulator data (noise scaled 4×, round curriculum) to hardware; per-round latency 0.22–0.52 ms on an H100, plus a streaming Frontier decoder in Rust/WASM.

**How it works** 20-round memory experiments in all six logical Pauli bases, Bell-flag state prep, 6/2/1 parallel code blocks at d=3/5/7 to equalize qubit usage (13/37/73 qubits each). LER extracted from a single r=20 point as (n_F/n)/(r+½). Error budget from emulator: 43% two-qubit gates, 36% memory/transport, 13% MCMR crosstalk; leakage accounts for ~41% across channels. Detector correlations are confined to adjacent rounds, indicating no significant time-correlated noise; syndrome "spectroscopy" exposed a transport phase-tracking bug.

**Why it matters** These logical rates approach megaquop-regime requirements at code blocks far smaller than superconducting demonstrations, and the color code's fully transversal Clifford group makes the resource overhead favorable. Relevant to anyone planning fault-tolerant architectures, decoder engineering, or leakage mitigation.

**Caveats** d=7 rests on 3 failures in 29,000 shots (and Λ on a three-point fit); all decoding was offline, with WASM timings measured on a laptop outside the control stack; neural decoders underperform Tesseract at d=5 (8×10⁻⁵ vs 3.8×10⁻⁵) and give smaller Λ (7–8); d=7 logical RB was infeasible for lack of qubits; magic-state preparation and non-Clifford logic remain undemonstrated; emulator training uses stabilizer simulation and may miss coherent errors; datasets mix shots taken before and after the phase-tracking fix.

## 2. Automating quantum circuit optimization with AI agents

[arXiv:2610.31352](https://arxiv.org/abs/2610.31352) · [SciRate](https://scirate.com/arxiv/2610.31352)

*Marcos Crichigno, Steve Flammia*

**TL;DR** The authors wrap an "autoresearch" agent loop (iterated program improvement against a fixed evaluator) in two extra layers: a frozen, exact verifier that certifies every submission, and an agent-built challenge-construction stage that validates the verifier against solved cases, deliberately broken solutions, and published numbers *before* any solution exists. Applied to three quantum-simulation compilation tasks, the agents beat published or standard constructions by 15–73%, including total Pauli weight 10,749 vs. 17,025 (Jordan–Wigner) and 13,942 (published QAP optimizer) on a 15×15 lattice, and 552 vs. 2016 SWAPs on an 8×8 grid.

**The big picture** Turning a quantum algorithm into gates for real hardware requires solving hard combinatorial optimization problems whose answers determine whether an algorithm is feasible at scale. Coding agents can search such spaces, but their claims are only as good as the scoring harness, which is itself easy to get subtly wrong. Here the scoring harness is built and stress-tested first, then frozen, so every reported improvement is an exactly checkable certificate rather than a model assertion — and the agents' written notes, including negative results, become the human-readable record of why each improvement works.

**Key contributions**
- A certified autoresearch protocol: agent-constructed challenge + verifier, validated by reproducing published results, solving small instances exhaustively, and rejecting planted-broken solutions, then frozen.
- Three concrete new records: fermion-to-qubit encodings, Hamiltonian layout/routing, and CNOT-phase synthesis.
- Documented *lineages* — later agents read prior code and notes; each record is the end of a chain of single-idea increments.
- Verifier validation caught real bugs (missing imaginary parts in hopping terms; a synthesis checker that compared only phases, not the linear map) and found a published Jordan–Wigner total weight to be wrong (201, not 237, at 3×3).

**How it works** Fermionic encoding: start from a ternary tree whose leaves follow lattice geometry, then move via Clifford transvections *O* → *O* + ⟨*O*,*P*⟩*P*, which preserve all anticommutation relations by construction, so validity never needs testing; axes are derived from the support of existing term products (~4.7×10⁴ candidates at L=13). Layout: reformulate as a covering walk over qubit placements; annealed placement, greedy routing under a fitted distance potential (steep to distance 3, flat beyond), rollout-ranked beam search, and time-reversal of the walk so the same local-search operator can revise the initial placement. Synthesis: a circuit is a walk through GL(*n*,𝔽₂) touching all needed parities and ending at *A*; plus a complete characterization of phase-polynomial equivalences mod 2π/π/π/2, giving 2⁶²⁹ equivalent targets at n=8 to search over.

**Why it matters** Compiler/quantum-architecture people get immediately usable constructions and a reusable template for certified agentic search in any domain with cheap exact verification. The verifier-first discipline is the transferable methodological point.

**Caveats** The synthesis results are per-instance precomputed circuits — the search program was not submitted, so there is no general algorithm. Layout depth was not optimized (mean 377 vs. 129 for the swap network), and the counting lower bound is loose (factor 3.7 at 8×8, tightness unknown). Record encodings have no closed form. No ancilla improvement at max weight 3. Comparisons to Chiew et al. are complicated by evaluator discrepancies. Results are wall-clock-budget-limited with ~2% run-to-run variance.

## 3. Correlated decoding loses the surface code's effective distance below threshold

[arXiv:2610.26785](https://arxiv.org/abs/2610.26785) · [SciRate](https://scirate.com/arxiv/2610.26785)

*César Hernando de la Fuente, Joonas Majaniemi, Evert van Nieuwenburg, Felix Frohnert*

**TL;DR** Standard correlated (two-pass) decoding of the surface code, in which the first-pass correction reweights the opposite-basis subgraph, loses one unit of effective distance under circuit-level noise: logical error rates scale as p^((d−1)/2) instead of p^((d+1)/2), making correlated matching and correlated Union-Find *worse* than their uncorrelated counterparts below p ≈ 5×10⁻⁴ (4.4× worse at d=3, p=10⁻⁵). The cause is that one first-pass edge can discount several partner edges at once, hiding the cost of the extra independent faults needed to realize them jointly. A single multiplicative regularizer α*(p) on the posterior edge probability restores nominal distance scaling and a persistent ~0.35–0.55× accuracy advantage.

**The big picture** Decoders for the surface code usually split the error-correction problem into two independent halves, which throws away information about faults that affect both halves at once; correlated decoding recovers some of that information by letting the first half's answer inform the second. This work shows that the standard way of doing this is subtly over-aggressive: at the very low error rates that fault-tolerant computing actually targets, it can be fooled into accepting corrections that are physically far less likely than they appear, so the code behaves as if it were one distance smaller. Since error suppression per unit distance translates directly into qubit overhead, a silent loss of a distance unit is expensive. The fix is a cheap, precomputable damping of the reweighting, and the underlying principle — conditional updates must still charge for extra independent faults — applies to belief-matching, soft-information, leakage-aware, and learned decoders too.

**Key contributions**
- Identification and mechanistic explanation of a distance-reducing failure mode in standard correlated reweighting under circuit-level noise (absent in phenomenological noise and in Fowler's original unrotated-code setting).
- Quantitative demonstration across two independent decoders (Sparse Blossom MWPM and Riverlane's Local Clustering Decoder), SI1000 and uniform depolarizing noise, X and Z memory, d = 3–9.
- A regularized update p′ = α·P(e_ν|e_μ) with an empirical α*(p) = α₀/(1+(p₀/p)^k) that restores γ ≈ (d+1)/2 at zero runtime cost.
- Exact/sampled decomposition of P_L into contributions from exactly m faults as a direct effective-distance diagnostic.

**How it works** Under circuit noise, a first-pass edge e_μ belongs to several hyperedge mechanisms, each with a different partner e_ν. The posterior rule gives every partner an O(1) weight while priors are O(log 1/p). Combining two such partners, the decoder implicitly assigns joint probability q_ν q_σ = O(1), whereas the truth is q_ν r_σ + q_σ r_ν = O(p) — an underpricing of Δw ≈ log(1/p), exactly one fault. When Δn = 0 the wrong path wins whenever q_ν q_σ > q_k, independent of p. Regularization adds log(1/α) per discounted edge, blocking failures when α < q_k/(q_ν q_σ). Fitted exponents: CM at d=3 gives γ = 1.28±0.03 (ideal 2), d=5 gives 2.25±0.04 (ideal 3); with α* these become 1.97 and 2.95. Grid searches show broad, decoder-independent optimal-α valleys, with α* ≈ 0.03 at p ~ 10⁻⁵.

**Why it matters** Anyone benchmarking or deploying correlated graph decoders — especially in hierarchical or concatenated architectures where an outer code sees very low effective error rates — risks reporting or relying on an effective distance one lower than nominal. Near-threshold benchmarks (p ~ 10⁻³) cannot detect this.

**Caveats** α*(p) is purely empirical, requires per-distance per-noise-model fitting (d=9 CM fit has R²=0.60), and assumes p is known; the landscape is asymmetric, with too-large α notably harmful. Only rotated surface-code memory with r=d is studied; no lattice surgery, logic, or qLDPC/BP results. d=7 fixed-size contributions are sampled, not enumerated, and d=7,9 crossovers above unity were not resolved. The LCD implementation is proprietary and not reproducible.

## 4. The Compendium of Super-Quadratic Computational Quantum Advantages

[arXiv:2610.32595](https://arxiv.org/abs/2610.32595) · [SciRate](https://scirate.com/arxiv/2610.32595)

*Philipp Kammerlander, Thomas E. O'Brien, Robbie King, Rolando D. Somma, Mária Kieferová, Brad Lackey, Alexander Schmidhuber, Siddhartha Jain et al.*

**TL;DR** — This is a curated reference work, not a new result: a structured catalog of computational problems for which there is credible evidence of *more than quadratic* quantum speedups in offline, non-relativized time complexity. Each entry is written problem-first (not algorithm-first) with a standardized template — problem statement, candidate application spaces, classical and quantum complexity, and crucially the "regimes of advantage," i.e. the structural constraints an instance must satisfy for the speedup to survive. Entries are sorted into "Stage II" (concrete efficiently generable hard instance families) and "Stage I" (primitives still lacking such families).

**The big picture** — The gap between people who design quantum algorithms and people who understand real computational workloads is a major bottleneck for finding useful quantum applications. Rather than starting from an important real-world problem and hoping a quantum algorithm exists, this compendium inverts the search: it enumerates the small set of abstract tasks where large speedups are genuinely believed to exist, and spells out precisely what a problem instance must look like to qualify. The target readership is domain experts with strong computational backgrounds who want to check whether their problems can be mapped onto one of these templates. The explicit framing is that only large, super-quadratic separations are likely to survive the overheads of error-corrected hardware.

**Key contributions**
- A deliberately narrow scope: excludes space and communication advantages, oracle separations with no efficient instantiation (welded trees, Forrelation, Simon, Bernstein–Vazirani), and quadratic speedups.
- Two standardized per-entry labels — *Maximum Quantum Speedup* and *Evidence Basis* — with the explicit caveat that they are not comparable across entries.
- Adoption of the Stage I/II/III maturity framework, with Stage II requiring average-case speedup on efficiently generable, demonstrably hard instance families rather than worst-case asymptotics.
- Insistence on efficient verifiability (classical, quantum, or against experiment) as a necessary condition for real-world utility.
- Honest demotion of borderline cases: e.g. exponential congruences are labeled only "Polynomial" because the best classical bound q^{3/4+o(1)} versus quantum q^{3/8+o(1)} is merely quadratic; super-quadratic separation appears only when the multiplicative orders satisfy st ≳ q^{3/2}, where quantum cost falls to ~q^{1/8}.

**How it works** — Part A collects Stage II problems, opening with the hidden subgroup family (factoring, discrete log, Pell's equation/regulators, zeta functions of high-genus curves, exponential congruences, Gauss sums, isogenies), presented through the unified coset-state/Fourier-sampling mechanism and its breakdown in the non-Abelian case (symmetric group no-go results; only subexponential Kuperberg sieves for dihedral). Entries are quantitative: GNFS at exp((64/9)^{1/3}(log N)^{1/3}(log log N)^{2/3}) versus polynomial Shor, with RSA-250 (829 bits, ~2700 core-years) as the empirical classical benchmark; point counting is flagged as advantageous only when genus grows with input size, since fixed-genus Pila/SEA is already polynomial. Part B covers Stage I primitives awaiting hard instance families.

**Why it matters** — It gives a defensible, conservative baseline against which inflated application claims can be checked, and converts vague "quantum advantage" talk into a checklist of instance-level preconditions. Useful for domain scientists, resource-estimation teams, and funders triaging application proposals.

**Caveats** — Classical baselines are explicitly moving targets and almost no entry asserts a classical lower bound; several complexities are heuristic or GRH-conditional. Curation is selective rather than exhaustive, and the stated speedups ignore input loading, state preparation, and readout unless noted. The super-quadratic cutoff is a working assumption, not a theorem, and excludes potentially useful quadratic speedups. Most entries lack end-to-end costed instances, and Stage III mapping to real applications remains open.

## 5. High-Accuracy Propagation-Assisted Local Decoding for Fast Transversal Clifford Circuits

[arXiv:2610.26784](https://arxiv.org/abs/2610.26784) · [SciRate](https://scirate.com/arxiv/2610.26784)

*Mark Webber, Simanraj Sadana, Matthew A. Lane, Lucy Jade Robson, Anthony O'Rourke*

**TL;DR** The paper formalises a class of "propagation-assisted local" (PAL) decoders for transversal Clifford circuits — where each logical block is decoded against its ordinary *memory-equivalent* detector error model and cross-block correlations are exchanged as messages rather than folded into a global hypergraph — and develops a concrete instance, the Iterative Redecode Scheme (IRS). On a deep random Clifford surface-code benchmark IRS gives ~4× lower logical error per gate layer than the ghost protocol at d=11 and ~15× lower than logical observable matching; on 3-block GHZ preparation it beats reliable logical Pauli-product decoding by 2× at matched initialisation and 25× (3.6×10⁻⁶ vs ~9×10⁻⁵ at d=19) with ⌈d/2⌉ full initialisation rounds.

**The big picture** Transversal logical gates let entangling operations run in constant depth, but they spread physical faults between code blocks, creating correlations that standard local decoders cannot see. Most proposals handle this by building and decoding one big joint error model, which is expensive, or by restricting attention to specially chosen reliable observables, which throws information away. This work instead keeps every decoding call identical in size and structure to an ordinary quantum memory problem, and passes inferred fault information between blocks, re-decoding until the local explanations agree with the full measurement record. The result is the best accuracy reported among scalable transversal decoders on the standard benchmarks, while reusing existing matching machinery.

**Key contributions**
- Identification and naming of the PAL class, situating prior iterative, ordered, and ghost-fragment decoders within it.
- IRS: per-layer stored detector-toggle vectors δ_ℓ that are *replaced* rather than accumulated, letting earlier matchings be revised by later propagation inferences.
- A *prior-informed DEM*: extra local graph-like mechanisms that encode the expected contamination from not-yet-processed tCNOT layers, removed layer-by-layer during the first iteration; reverts to the bare memory DEM afterwards.
- Zero-weight probability-½ gauge mechanisms (Stim's `allow_gauge_detectors`) so indeterminate initial stabilizer outcomes — the "preparation gauge" — can be inferred and propagated, fixing a failure mode that previously made patch-wise transfer decoders non-scaling on GHZ circuits.
- Convergence analysis: each iteration is a deterministic map on a finite state space, so the uncapped scheme reaches a fixed point or a detectable cycle.

**How it works** Detectors are defined as in a memory experiment, ignoring stabilizer transport. MWPM on each block yields a space-time matching, from which the Pauli configuration immediately before a tCNOT layer is read off and pushed through the gate; the predicted detector signature is XORed out of the working record, and the affected blocks re-decoded. One iteration sweeps all L layers (L passes); the Pauli frame is rebuilt each iteration while δ_ℓ persist. The final answer combines the last local matching with the accumulated propagated frame.

**Why it matters** For trapped-ion and neutral-atom machines with long-range connectivity, Clifford-dominated workloads (notably distillation) benefit directly from constant-depth entangling logic, provided decoding keeps up. IRS shows high accuracy is achievable without ever constructing a cross-block hypergraph, and the construction is decoder- and code-agnostic (any CSS code, any local decoder with a gate-boundary Pauli estimate). Practically useful findings: ⌊d/4⌋ syndrome-extraction buffer rounds suffice, ≳90% of shots converge in 1–2 iterations, cycling occurs in ~0.1% of shots, and capping at 3–6 iterations costs essentially nothing.

**Caveats** IRS has no global objective function, so convergence certifies only a coordinate-wise stationary point, not the maximum-likelihood solution. Cost grows as one decode call per tCNOT layer per iteration. The real-time windowed variant is sketched but not implemented or benchmarked. The random-Clifford comparison reaches only d=11, ghost-protocol data was author-supplied, and BP-assisted LOM is compared against published numbers rather than rerun. The alternating-tCNOT stress test is explicitly adversarial, and no runtime/latency measurements against Tesseract or BP-LOM are given.
