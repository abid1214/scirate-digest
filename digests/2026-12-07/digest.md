# SciRate Weekly Digest — 2026-12-07

The top 5 papers on [SciRate](https://scirate.com/) this week.

## 1. Topological phases and extendible states

[arXiv:2611.39255](https://arxiv.org/abs/2611.39255) · [SciRate](https://scirate.com/arxiv/2611.39255)

*Isaac H. Kim, Alexei Kitaev, Daniel Ranard*

**TL;DR** The paper proposes *local extendibility* — the existence of local quantum channels that grow a patch of a state outward while being allowed to discard a thinner shell — as a locally checkable axiom that certifies a "genuinely topological," homogeneous gapped phase. This condition is invariant under constant-depth circuits (unlike the entanglement-bootstrap axioms it replaces), yet still yields the isomorphism theorem for information convex sets, excitation mobility, existence of a unique global state from local data, efficient state-preparation circuits for commuting models, and a circuit-invariant replacement for topological entanglement entropy.

**The big picture** Physicists routinely assume that a gapped many-body system with a spectral gap is described at low energy by a topological field theory, but this is false in general: fracton models and layered stacks are gapped yet geometry-sensitive, and systems patched together from different phases are not uniformly topological either. Translation symmetry is the usual stand-in for homogeneity, but it is both too strong (it excludes disordered realizations of the same phase) and too weak (it admits fractons). This work supplies locally testable criteria — phrased on small patches of the ground state or Hamiltonian — that rule out such pathologies, and shows four natural-looking conditions (local growability, existence on immersed geometries, uniqueness of zero-energy states on balls, and mobility of excitations) are closely related or equivalent. Crucially, the new criteria survive arbitrary constant-depth circuits, so they hold for every representative of a phase rather than only fine-tuned fixed-point models.

**Key contributions**
- Definition of local purifiability and local extendibility as channel-existence conditions on consistent local density matrices over three scales; proof of several equivalent formulations and of geometric monotonicity (weaker shapes imply stronger ones).
- Weakening of bootstrap axiom A1 by permitting the growth channel to discard a region; this repairs the failure of A1 on trivial-phase states with spurious topological entanglement entropy (e.g., a product state decorated by a 1D cluster state).
- Isomorphism theorem for information convex sets of isotopic "tame" regions, proved from the weaker axiom, via sequences of parallel growth steps assembled into geometric circuits.
- Existence/uniqueness of a global state determined by extendible local data; CMI-based gluing machinery replacing the merging theorem.
- For commuting Hamiltonians: LTQO demanded on *all topological* balls (not just geometric balls) implies local extendibility, which in turn implies full mobility of excitations — excluding fractons; plus efficient sequential preparation circuits.
- A proposed constant-depth-circuit-invariant definition of topological entanglement entropy.

**How it works** Local data are pairwise consistent states on radius-$r_2$ balls; extendibility is imposed for configurations where a ball $C$ is surrounded by a shell split into hemispheres $B,D$ and equator $E$, requiring a channel $R_{BE\to BC}$ that reproduces the state on $ABC$ from $ABE$. Iterating such "dent-and-deposit" steps in parallel layers grows a region net-outward despite shrinkage at each step, giving channels between information convex sets that invert one another. Obstructions like domain walls or stacked toric-code layers are diagnosed by LTQO violations on non-convex topological balls (e.g., a revolved horseshoe whose cross-sections are annuli that detect an anyon).

**Why it matters** This gives a candidate rigorous definition of "topological phase" at the lattice level that is phase-invariant rather than fixed-point-specific, a necessary step toward classifying such phases by TQFT, and it supplies a usable axiom for the entanglement-bootstrap program. Relevant to anyone working on topological order, fractons, stability of gapped phases, or learning/preparing ground states.

**Caveats** Everything is exact, zero-error: correlations must vanish beyond $r_0$, so chiral phases and generic exponentially-correlated ground states are excluded until the approximate version appears. Mobility implying extendibility is only a heuristic argument. The structure theorem for information convex sets (direct sum over topological sectors) is stated but not proven here. Tameness/regularity conditions on regions are needed and the theorems fail for jagged or thin regions. Whether 2D translation invariance alone implies homogeneity is left open.

## 2. Noise-induced quantum advantage in nonlinear differential equations

[arXiv:2612.04638](https://arxiv.org/abs/2612.04638) · [SciRate](https://scirate.com/arxiv/2612.04638)

*Sergey Bravyi, Adam Byrne, Mykhaylo Zayats, Sergiy Zhuk, Alexander Zlokapa*

**TL;DR** For norm- and volume-preserving homogeneous quadratic ODEs specified succinctly by poly(log N)-size classical circuits, estimating a linear observable of the solution at time T is PP-hard, but adding Gaussian noise to both the dynamics and the initial condition makes the problem BQP-complete — efficiently solvable by a quantum computer and (modulo BPP≠BQP) not classically. This is a concrete instance of *noise-induced* quantum advantage: the problem becomes quantumly tractable precisely because it is noisy, and the authors show both hardness results can be made to hold for the same instance family via a direct-sum trick.

**The big picture** Noise is normally the enemy of quantum computing, but here it is noise *in the problem being modeled* — uncertainty in initial data and random forcing — rather than hardware noise. The authors identify a family of nonlinear dynamical systems, of the kind arising from truncations of incompressible fluid equations, where the deterministic observable-estimation problem is intractable even for a quantum computer, while the stochastically perturbed version is exactly as hard as quantum computation itself. Randomness smooths the dynamics enough to make it simulable, yet not so much that classical methods suffice. The result also gives a rare rigorously-guaranteed efficient quantum algorithm for a strongly nonlinear stochastic system.

**Key contributions**
- Efficient quantum algorithm for the noisy problem with runtime poly(T, log N, 1/ε, 1/p, 1/q)·exp(2‖Y‖²/p) and poly qubit count with only *polylogarithmic* dependence on 1/ε — exponentially better than prior work by the same group, and with dissipation no longer required.
- Truncation error bound decaying as exp(−Ω(√k)) in the Hermite degree cutoff k, with prefactor independent of N (previously poly(1/k)).
- BQP-hardness of the noisy problem for genuinely quadratic drifts (prior hardness only covered linear drifts, where zero-mean noise is irrelevant).
- PP = PostBQP-hardness of the noise-free problem for the same drift class.
- A proof that nonlinearity is necessary: for linear drifts and bounded-degree polynomial observables, zero-noise extrapolation over O(1) noise rates reduces the noise-free problem to the noisy one.

**How it works** The SDE is rewritten in an expanding frame with scale γ(t)=√(p+qt); the growing unit generates a damping term −λ(t)X̃ that exactly balances diffusive broadening, making the standard Gaussian a stationary density. Expanding the Fokker–Planck solution in multivariate Hermite polynomials maps the dynamics onto N bosonic modes: K(t) = −λ(t)A + γ(t)C, where C = Σ c_{ijk}(a_i†a_ja_k − a_k†a_j†a_i) is real skew-symmetric (hence unitary) precisely because of norm and volume preservation, and shifts particle number by ±1. Damping at rate nλ(t) beats drift-induced degree growth, justifying a cutoff k = poly(T,J,s,1/q,‖Y‖²/p,log 1/ε) independent of N, encodable in O(k log N) qubits. Simulation uses LCHS (Low–Somma), readout via Hadamard tests; the exp(‖Y‖²/p) factor comes from renormalizing the initial Hermite vector.

BQP-hardness: Wocjan–Zhang circuit-to-Hamiltonian encodes acceptance probability in even/odd spectral weight; Gaussian-random evolution time acts as a spectral filter giving M_U = α + βp_U with |β| = Ω(√log ℓ/ℓ); a "catalyst" variable whose integral is Gaussian converts linear Hamiltonian evolution into a quadratic norm/volume-preserving SDE. PP-hardness: an O(1)-variable quadratic amplifier (ball-on-hill) resolves the sign of an exponentially small signal in logarithmic time; the signal is the majority gap Σ(2F(x)−1) produced by a sparse linear ODE, yielding N = O(n2ⁿ), T = O(n²), constant J and s.

**Why it matters** Relevant to anyone assessing quantum algorithms for differential equations: it sharpens where the quantum/classical boundary sits for nonlinear dynamics, shows that model uncertainty can be a computational resource rather than a nuisance, and supplies a rigorous projection-error bound in a regime where Carleman-type analyses typically fail. The polylog-in-1/ε qubit scaling is relevant for early fault-tolerant resource estimates.

**Caveats** The drift class is restrictive (homogeneous quadratic, norm- *and* volume-preserving — effectively "unitary-like"); the hardness regime requires ‖Y‖=O(1), p,q ≥ Ω(1/log log N), T ≤ polylog N, ε ≥ 1/polylog N, so the efficiency claim is parameter-regime specific. The exp(2‖Y‖²/p) factor is benign only for small initial norm relative to initialization noise. Noise must be isotropic Gaussian in all N coordinates with a single Wiener rate; observables are restricted to first and second monomials. Separations are conditional on PP≠BQP and BPP≠BQP, and hardware noise is assumed fully corrected. Dense drifts require quantum oracles rather than an end-to-end circuit construction.

## 3. Efficient and Addressable Magic State Cultivation on High-Rate Codes

[arXiv:2612.05984](https://arxiv.org/abs/2612.05984) · [SciRate](https://scirate.com/arxiv/2612.05984)

*Cheng-Cheng Yu, Zi-Han Chen, Ming-Cheng Chen, Chen Zhao*

**TL;DR** The authors show that the $\ell=1$ member of the self-dual bivariate-bicycle "bicycle chain" code family, $\mathrm{BC}(1,7)$, is literally two Steane codes, which lets cultivated $|T\rangle$ states be loaded ring-by-ring into a high-rate qLDPC code by directly measuring the new stabilizers — no surface-code adapter. At circuit-level depolarizing noise $p=10^{-3}$, one switch into $[[42,6,6]]$ gives a per-$T$ error of $4.3\times10^{-7}$ at 215 qubit·rounds per magic state; a two-switch route $[[70,10,6]]\to[[130,10,10]]$ with a global transversal magic check reaches $5.9\times10^{-10}$ at $2.45\times10^{3}$ qubit·rounds, 1.7–42× cheaper in spacetime than topological cultivation.

**The big picture** High-rate quantum codes pack many logical qubits into few physical ones and already support memory and Clifford operations, but the non-Clifford resource states needed for universal computing have had to be manufactured on separate, expensive single-logical-qubit blocks and then ferried over. This work manufactures those resource states natively inside the high-rate code, exploiting the fact that a small well-known code sits inside the high-rate family as a special case, so the handoff is just a change of which parity checks you measure. The result cuts the spacetime cost per resource state by up to roughly an order of magnitude and, crucially, lets you choose which individual logical qubits receive the resource — a prerequisite for actually compiling algorithms on these codes.

**Key contributions**
- Theorem that $\mathrm{BC}(1,7)$ decomposes into two mirrored Steane codes, enabling measurement-based code switching from $2\ell$ cultivated Steane blocks into $\mathrm{BC}(\ell,7)$ with no auxiliary adapter code.
- A general "switching distance" $d_{\mathrm{switch}}=\min\{\mathrm{wt}(e): e\perp I,\ e\notin\mathcal G\}$ defined via the common stabilizer $I$ of the switching window; proven $=3$ for switch 1 (all $\ell\ge3$), and $=3$ for switch 2 unless $5\mid\ell$, where it rises to $4$ — the reason the gigaquop route fixes $\ell=5$.
- A *global* double check: $H_{X,-Y}^{\otimes n}$ on $\mathrm{BC}(\ell,7)$ factors exactly into $\bar H_{X,+Y}$ on each ring, so one transversal measurement checks all $2\ell$ logicals. Analysis of its even-parity blind spot, giving code-level $d_{\mathrm{magic}}=4$ (circuit-level 3, but that channel contributes only $9.8\times10^{-12}$).
- Addressable $T$ and $S$ resource blocks via selective Steane loading, or a batched code switch between different chain lengths requiring no extra data qubits (proved distance-preserving).

**How it works** Stage 1 cultivates $|T\rangle$ on Steane with a flagged double check ($p_{\rm init}=3.36\times10^{-7}$, keep rate 0.675 — about 3× better than Gidney–Shutty, attributed to flags and tighter idling). Stage 2 places one block per ring of $\mathrm{BC}(\ell,7)$ — the disjoint ring logical operators form a shared symplectic basis, so the noiseless switch is the identity — and hard-postselects the switching round. Stage 3 embeds $\mathrm{BC}(5,7)$ into $\mathrm{BC}(5,13)$ with Bell pairs on the six fresh positions per ring. A simple theorem fixes which rounds need hard postselection ($\lceil D/2\rceil<d_{\rm magic}$); the rest use forced-gap soft-output postselection with Relay-BP/BP-OSD, which at $\ell=3$ buys 36× in $\varepsilon_T$ for 28% more attempts.

**Why it matters** Magic-state supply has been the main unsolved piece of the qLDPC fault-tolerance stack; this closes it with native, addressable preparation and competitive overhead. Relevant to anyone designing BB-code architectures or costing out megaquop/gigaquop algorithms.

**Caveats** Only $\ell=3$ and $\ell=5$ are simulated; retention is argued to fall roughly as $\kappa_h^{\ell'/\ell}$, i.e. exponentially in chain length, so large-$\ell$ blocks must be reached by the batched switch. Noise is uniform circuit-level depolarizing with no connectivity or routing cost for weight-8 checks or cat-state ancillas. The megaquop route is 85% dominated by the Stage-1 input floor $p_{\rm init}$, so it inherits Steane-cultivation limits. The circuit-level magic distance of the gigaquop route is 3, not 4; restoring 4 would need flags judged uneconomical.

## 4. Train classically, deploy classically: spoofing quantum generative modeling?

[arXiv:2612.00529](https://arxiv.org/abs/2612.00529) · [SciRate](https://scirate.com/arxiv/2612.00529)

*Giulio Crognaletti, Joachim Favre, Mattia Robbiano, Cenk Tüysüz, Mario Herrero-Gonzalez, Manuel S. Rudolph, Ricard Puig, Zoltán Zimborás et al.*

**TL;DR** Recent "train classically, deploy quantumly" (TCDQ) generative models argue that although their training loss (a low-order-moment MMD) is classically computable, sampling from the trained circuit still requires quantum hardware. This paper refutes that in practice: a simple mixture-of-Bernoulli classical sampler fitted to the circuit's parity moments reaches estimated MMD² below 10⁻⁶ against a trained 784-qubit IQP circuit and an 805-mode Gaussian bosonic model, backed by a polynomial-time theorem for any fixed MMD accuracy — while a complementary hardness theorem shows that losses concentrated on *selected* low-order moments can be NP-hard to match.

**The big picture** A popular proposal for near-term quantum machine learning is to train a quantum generative model entirely on a classical computer — possible because the training objective only compares low-order correlations — and then use quantum hardware only to draw samples, where classical simulation is believed to be hard. This work points out a gap in that reasoning: the training objective is blind to the fine-grained structure that makes quantum sampling hard, so a classical sampler can reproduce exactly the correlations the loss measures and look indistinguishable by the model's own yardstick. The authors build such spoofers for the largest published models and, tellingly, find that the spoofed images look worse than images produced by fitting the same sampler directly to the data — suggesting the quantum models did not learn the data well in the first place. They also show that if the loss is engineered to emphasize particular correlations, classical matching becomes provably hard, outlining where a genuine advantage might still live.

**Key contributions**
- Polynomial-time classical sampler with provable MMD guarantee at bandwidth σ²=Θ(n), given low-order parity estimates to inverse-polynomial accuracy.
- Practical large-scale spoofers for four published TCDQ targets (IQP on MNIST/genomic, bosonic on USPS/genomic), plus an independent tree-based Bayesian sampler as a cross-check.
- Empirical evidence that the published trained circuits fit the data poorly, isolating the model rather than the sampler as the bottleneck.
- A hardness theorem for generalized MMD on selected moments, via reduction from approximate 4-coloring.

**How it works** The provable algorithm greedily builds a list of bit strings (a Frank–Wolfe-style update with γ=1/(m+1)), choosing each new string to maximally cancel the residual weighted parity discrepancies; the near-optimal string is found via the Arora–Karger–Karpinski PTAS for smooth degree-k integer programs, exploiting that Gaussian weights at σ²=Θ(n) make order-r coefficients O(n⁻ʳ). O(ε⁻²) strings suffice. The practical version replaces point masses with m=10,000 product-Bernoulli components, whose parity moments factor as (1/m)Σᵣ∏_{j∈S}(1−2p_{jr}) — exact and differentiable — trained by backprop on batches of 5,000 subsets drawn from a pool of 10⁶ exactly computed target parities, annealing σ downward. Hardness: two bits per vertex encode four colors; edge-checking 2- and 4-bit parities all equal −1/3 under color-label permutation of a proper coloring, so small loss implies few monochromatic edges.

**Why it matters** Directly challenges the central advantage claim of a fast-growing TCDQ literature, and sharpens the methodological point that benchmarking against the training loss is circular when that loss is classically accessible. Relevant to anyone designing quantum generative models, boson-sampling applications, or advantage benchmarks.

**Caveats** Small MMD is compatible with large total variation distance — the authors are explicit that true quantum samples could differ in ways the loss cannot see, and could in principle look better. The practical sampler has no guarantees; the provable one has an accuracy-dependent exponent that is impractical. The hardness construction is also hard for quantum samplers, so it establishes no separation, and whether restricted moment access arises naturally is open. Generalization is explicitly left unaddressed, and no hardware comparison is performed.

## 5. Quantum computing at the MegaQuOp scale: lattice surgery resource estimates for a condensed matter application

[arXiv:2611.41716](https://arxiv.org/abs/2611.41716) · [SciRate](https://scirate.com/arxiv/2611.41716)

*Christopher Erickson, Annie Ray, Aleksei V. Ivanov, Jonathan Kunjummen, Andreas Juul Bay-Smidt, Joonas Majaniemi, Marius Bothe, Christoph Sünderhauf et al.*

**TL;DR** — The authors define a concrete "useful" early-fault-tolerant benchmark: computing momentum- and energy-resolved magnetic spectral functions of a 48-site periodic Lieb–kagome Hubbard model via Trotterised quench spectroscopy, then compile it end-to-end to surface-code lattice surgery. The circuit costs ~4.5 million logical operations of $d\times d\times d$ volume, requiring $d=15$ and ~77,000 physical qubits at SI1000 $p=10^{-3}$ (0.55 s/shot, 15.3 h for 100k shots), falling to $d=11$ and ~43,000 qubits under optimistic noise/Trotter assumptions. Notably, they report a *negative* result for the partially fault-tolerant STAR architecture at this noise level, and show quasi-probability Clifford+T with magic state cultivation is the better route.

**The big picture** — Everyone agrees error-corrected quantum computers will pass through intermediate scales before they can run chemistry or factoring, but nobody has pinned down what a genuinely scientifically useful computation at the first such milestone actually looks like, once all the overheads of error correction are counted honestly. This work picks a condensed matter problem — how the magnetic excitation spectrum of a strongly correlated two-dimensional material changes as its lattice geometry is tuned between two limits with very different magnetic order — and compiles it all the way down to physical qubits and wall-clock time. The answer is tens of thousands of superconducting qubits and hours of runtime, which makes this a sharp, reusable yardstick for comparing competing error-correction architectures and hardware platforms.

**Key contributions**
- An application-defined MegaQuOp benchmark: magnon-branch-resolving spectra ($0.5\tau$ resolution, $T_{\max}\approx12.6\tau^{-1}$) for an intermediate-regime lattice not trivially solvable by exact diagonalisation.
- Full lattice-surgery compilation of tile Trotterisation (only $S_1$/$S_4$ tiles, $XX{+}YY$ and $ZZ$ rotations, $F$, CZ, fswap) on a 50×3 quasi-linear patch layout with 96 data qubits.
- Careful reconciliation of informal "QuOp" counting with space-time volume: $Q$ at $p=10^{-3}$ is $2.5\times10^5$/$1.9\times10^6$/$1.4\times10^7$ for $d=11/13/15$ ($\Lambda=8.8(4)$; 12.8(9) optimistic).
- Negative STAR result via logical state tomography using an improved quasi-probability non-Clifford simulator, even with perfect coherent-error calibration and Clifford-hierarchy angles.
- Quasi-probability fallback Clifford+T synthesis achieving zero diamond-norm error with ≤12 T gates/rotation at $\delta\approx1/N_R$ ($N_R=30{,}720$, total sampling overhead $\approx e^2\approx7.4$).

**How it works** — Spectral functions are obtained from commutator correlators with a Pauli-decomposed quench $e^{\pm i\pi P_j/4}$, Trotter evolution for $k$ steps, and a measurement; $k$ and the lattice sums are importance-sampled against the Fourier coefficients of the broadening function. Hopping is handled by two fermionic orderings linked by a 25-layer fswap network, with a hybrid first-order-hopping / second-order-interaction step. Rotations become quasi-probability mixtures of under/over-rotating fallback channels plus Pauli channels, with T states cultivated directly on patch boundaries. The authors also argue depolarising-noise error mitigation can stretch the usable volume beyond $Q$ at exponential-in-$k$ sampling cost.

**Why it matters** — This is the most concrete end-to-end costing yet of a *scientifically motivated* early-FTQC experiment, and it reframes the Clifford+T-vs-STAR debate with hard numbers under a realistic superconducting noise model. Useful to QEC architects, compiler developers, and quantum-simulation algorithm designers.

**Caveats** — State preparation cost is excluded, and the approximate (Hartree–Fock-like) initial state may be inadequate near the kagome limit. The $4\times4$/48-site lattice gives only a few independent momenta. Trotter parameters are calibrated against HF+RPA and 1D tDMRG, not the 2D target. The error-mitigation extension assumes approximately depolarising logical noise. STAR conclusions are specific to SI1000 at $p=10^{-3}$ with CZ native gates.
