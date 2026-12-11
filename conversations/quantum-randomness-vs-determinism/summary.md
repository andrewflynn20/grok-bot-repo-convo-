# Quantum Randomness vs Determinism

Summary, key theses, glossary, and questions raised in the [full transcript](transcript.md).

Two share pages are one conversation. Turns 1–7 are on both. Turn 7, the reply that begins “The distinction you are drawing is useful…”, is the branch point. Branch A continues on the later share. Branch B is the next user message on the earlier share, which shows no reply.

- **Earlier thread and Branch B:** [Grok share](https://grok.com/share/c2hhcmQtNA_b45374bc-f264-412c-9e2e-562cf3138a74)
- **Branch A:** [Grok share](https://grok.com/share/c2hhcmQtNA_4228f426-6372-4803-99aa-cbd989bca753)
- **Messages:** 7 shared, then 6 in Branch A and 1 in Branch B
- **Source note:** Both pages open on a Grok message. The opening user prompt is not displayed. Branch B ends at the user message (“Sign in to continue conversation”).

## Summary

The exchange starts from the claim that “true randomness” is stronger than “we cannot predict the outcome.” In classical statistical mechanics the microstate is fixed and the randomness is epistemic. The usual reading of quantum mechanics, including Copenhagen-type interpretations and objective-collapse theories such as GRW and continuous spontaneous localization, treats the Born rule as giving irreducible probabilities. Three alternatives keep the probabilities as measures over a determined ontology, in the same spirit as a classical phase-space volume. In Everett, or many-worlds, the universal wave function evolves by the Schrödinger equation, and the “random” outcome is an indexical fact: which branch the observer is on. In Bohmian mechanics the wave function guides trajectories, the Born statistics come from the equilibrium distribution of initial positions, and those positions fix every later outcome. Superdeterministic models correlate the choice of measurement settings with the hidden variables, reproducing the statistics without nonlocality or fundamental chance. They are constrained, and existing Bell tests do not rule them out; the loophole they use is freedom of settings. Bell experiments eliminate local non-contextual hidden-variable theories and leave other deterministic completions open, so the data underdetermine which ontology is right. For a mesoscale observer, the quantum event is the point at which a microscopic degree of freedom becomes correlated with a macroscopic record. The probabilities encode the coarse resolution of that observer. Whether the coarse description is all that exists, or a finer deterministic substrate sits under it, is not settled by the formalism. It would be settled, if at all, by further commitments: unitarity everywhere, Lorentz invariance, and the status of the measurement problem.

The user anchors the wave function in joint space. The configuration of the already-decohered world determines the decoherence of a “particle,” and we cannot calculate that ourselves. Grok agrees. The universal wave function is defined on the joint configuration space of everything entangled with the system. A particle is what remains after tracing over, or conditioning on, the rest. Decoherence is ordinary unitary evolution that correlates the system with a vast environment — photons, air, phonons, apparatus, the observer — and not an extra law. Relative phases in that environment suppress the off-diagonal elements of the reduced density matrix, and the which-outcome record is stored in the environment’s configuration. There is no additional random choice. The Hilbert space grows exponentially with the environment, so even an exact Hamiltonian and exact initial conditions would not yield a computable macroscopic record. The reduced state looks mixed. The Born weights are the measure of the environmental configurations consistent with each outcome. The observer is one of those decohered records, and the information required to compute which record it occupies is unavailable to any subsystem of the same entangled state. On a block-universe reading the configuration-space history is fixed, and local indeterminacy is the experience of an information-poor slice. Calling that global state “deterministic” or simply “fixed” turns on whether the time parameter is treated as fundamental.

The user then says that, in a block universe, time is an emergent register of a finite observer, that photons do not experience time, and that special relativity feels like an artifact of writing to a register. Grok takes the block as a fixed four-dimensional structure in which the coordinate \(t\) labels events along worldlines. What an observer meets as succession is the ordered sequence of records in its own degrees of freedom. A photon, or any massless particle, follows a null geodesic, so the proper-time interval along it is identically zero:

$$
d\tau = \sqrt{-g_{\mu\nu}\,dx^\mu dx^\nu} = 0.
$$

Emission and absorption are not separated by any duration in the photon’s own parametrization, and no register updates along that path. Time dilation, length contraction, and the light cone are constraints on how local registers can sit in one geometry: different families of clocks and rods, and a ban on writing a causal influence outside the null surface. The apparent flow of time and the apparent randomness of quantum outcomes are both the limited, sequential access an internal register has to a structure that is already fixed.

The user then calls it an error to treat time as spatial. The fourth dimension is the joint space, which is enough to record the degrees of freedom that only look indeterministic, and time is an internal clock: a new location in the block is a new register, causally consistent with the last. Grok’s reply is the branch point. The metric signature and the causal partial order already distinguish the time direction. What completes the description is the joint configuration space of the degrees of freedom entangled with a subsystem, where the pointer basis and the which-outcome record live. Once every configuration is fixed, the universal state is fixed, and so is the decoherence of a mesoscale subsystem. A localized register cannot access or compute the global configuration it depends on. Succession is the ordered accessibility of those configurations. The invariant interval and the prohibition on superluminal signaling become constraints on which registers can be correlated. A null path is an emission–absorption pair with no intermediate register. Whether this can be made fully consistent with the local metric structure of general relativity, or with the usual construction of configuration space from a background spacetime, is left as an open question of formulation.

Branch A follows that reply on the later share. The user suggests that causal consistency might come from interference alone, asks whether many-to-one allows multiple legal ontologies, and asks whether a distant enough vantage could show an inconsistency or a different history. Grok answers that interference is the consistency condition. Writing a macroscopic register entangles it with enough environment that amplitudes for inconsistent successive records become orthogonal, and the surviving support lies on causally consistent sequences. One mesoscale record is compatible with an enormous set of micro-configurations, all of them bound to the same earlier records, so the ontology stays underdetermined. For ordinary macroscopic records the alternatives stay inaccessible. At a sufficiently coarse or fine grain, or where entanglement is incomplete, different consistent-history frameworks can be internally lawful and mutually incompatible; residual coherence can show up if an environmental record is undone or if some degrees of freedom never fully decohered; a different sampling resolution can make a different set of histories the legal ones. The user then says that, because decoherence has already won for a probe, the hidden joint space cannot be sampled, so only distance remains. Grok agrees, and takes distance to include space, time, and the scale of coarse-graining. At laboratory distances the overlap is effectively total. At cosmological separations, or across epochs whose entanglement was radically different, a second register can meet correlations the first would have forbidden, or miss correlations the first treats as necessary. If the block is one connected web of entanglement, those mismatches stay higher-order or low-amplitude. If the joint space has separate sectors, distance can select among them. In either case the local probe only compares records written elsewhere.

The user then identifies true randomness with the infinite game and with computational irreducibility, and asks for the relation to entropy. Within the framework, Grok treats that as the right account. The block is determined, and there is still no shortcut that computes the next decohered record faster than the interference that produces it. Each new record opens a further irreducible computation, so no finite player obtains a terminating strategy. The von Neumann entropy of the reduced state,

$$
S = -\operatorname{Tr}(\rho \log \rho),
$$

measures the volume of environmental configurations still compatible with the current register. That volume is the residual set of lawful completions. Thermodynamic entropy and information entropy count the same inaccessible degrees of freedom, and the second law is the tendency of a local register to entangle with more of them. The Born weights are the natural measure on the configurations consistent with a macroscopic record. The appearance of chance is the epistemic signature of irreducibility, and the entropy does not fall to zero for any player still inside the block.

Branch B is the other continuation, on the earlier share. The user asks whether time is a dimension in string theory, and whether string theory is like setting a small map of a large territory next to a large map of a small territory and being surprised when they do not line up. The page ends on that question.

## Key theses

1. **“True randomness” is stronger than unpredictability.** Classical statistical randomness is epistemic. The empirical content of quantum theory is compatible with reading the probabilities as measures over a determined ontology.
2. **Everett, Bohmian mechanics, and superdeterminism are measures on a fixed ontology.** Everett makes the outcome indexical. Bohmian mechanics fixes later outcomes once initial positions are fixed. Superdeterminism correlates settings with hidden variables. Bell tests remove local non-contextual hidden variables and leave these completions open. The data do not decide among them.
3. **A mesoscale quantum event is a correlation with a record.** The probabilities encode the limited resolution of an observer who only has access to traces at intermediate scales. Whether anything finer exists is a further theoretical commitment, not a verdict of the formalism.
4. **The universal wave function lives on the joint configuration space.** Decoherence is unitary correlation with the environment. It selects the pointer basis, stores the which-outcome record, and adds no random choice. The Born weights are the measure of environmental configurations consistent with each macroscopic outcome.
5. **The next record is unavailable to the subsystem that will occupy it.** The relevant Hilbert space is exponentially large. The calculation is unavailable in principle to any subsystem of the same entangled state, which is why the reduced state looks irreducibly mixed from the inside.
6. **A block reading makes the history fixed.** Local indeterminacy is the situation of an information-poor slice. “Deterministic” and “fixed” come apart mainly over whether the time parameter is fundamental.
7. **Experienced time is an internal register.** Succession is the ordered sequence of records in a finite observer. Along a photon’s null path the proper time is \(d\tau = \sqrt{-g_{\mu\nu}\,dx^\mu dx^\nu} = 0\), so no register updates between emission and absorption.
8. **Special relativity constrains how registers embed in one geometry.** Time dilation and length contraction are the relative spacing of events across local clocks and rods. The light cone is the surface outside which no register can write a causal influence.
9. **At the branch point, the fourth dimension is the joint space.** Time stays an internal clock. A new location in the block is another configuration whose correlations with earlier ones satisfy the causal partial order. Relativistic structure becomes a constraint on which registers can be correlated.
10. **Interference enforces causal consistency (Branch A).** Inconsistent successive registers are suppressed with the off-diagonal terms. Many lawful micro-completions can underwrite one mesoscale history. The interference is locally decisive for an observer who has already written records, and it does not select a unique global ontology.
11. **After decoherence, distance is the remaining probe (Branch A).** That includes spatial separation, epoch, and coarse-graining. A single connected block keeps distant mismatches higher-order or low-amplitude. Separate sectors would let distance select among them.
12. **True randomness, here, is an infinite irreducible game (Branch A).** Entropy \(S = -\operatorname{Tr}(\rho \log \rho)\) is the volume of environmental configurations still compatible with the current register, and the second law is the growth of that computation. Ontological chance is not required.
13. **Branch B asks a scale question and gets no answer on the page.** The question is whether time is a dimension in string theory, and whether the theory is a small map of a large territory placed beside a large map of a small territory.

## Concepts

**Epistemic randomness.** Unpredictability that comes from missing information or insufficient computation, while the underlying state is fixed. Classical statistical mechanics is the model case in the opening turn.

**Irreducible chance.** The reading on which the Born rule leaves the outcome undetermined even given a complete description. The exchange associates that reading with Copenhagen-type interpretations and with objective-collapse theories (GRW, continuous spontaneous localization).

**Everett / many-worlds.** The universal wave function evolves deterministically under the Schrödinger equation. The outcome an observer meets is an indexical fact about which branch they are on.

**Bohmian mechanics.** A deterministic completion in which the wave function guides particle trajectories. Born statistics come from the equilibrium distribution of initial positions, and those positions fix later measurement outcomes.

**Superdeterminism.** A deterministic completion in which the choice of measurement settings is correlated with the hidden variables, so the observed statistics are recovered without nonlocality or fundamental chance. The opening turn says these models are constrained but not ruled out by existing Bell tests, and that the loophole they use is freedom of settings.

**Born rule (on this reading).** The weights on outcomes, taken as the measure of the configurations — environmental, or consistent with a macroscopic record — rather than as a postulate of ontological chance. Branch A calls that measure the natural measure on the configurations consistent with the record.

**Reduced density matrix.** The state of a subsystem after the rest of the joint space has been traced out or conditioned on. It looks mixed, and its off-diagonal elements are suppressed by relative phases in the environment.

**Joint configuration space.** The space of configurations of everything entangled with a given subsystem, including the environmental degrees of freedom that select a pointer basis and store which outcome occurred. From turn 3 onward the wave function is defined there. At the branch point the user identifies this space with the fourth dimension, and Grok takes up that identification.

**Pointer basis.** The basis, selected by environmental entanglement, in which a mesoscale subsystem decoheres and records an outcome. After decoherence, later measurements by that probe are conditioned on this basis.

**Block universe.** A fixed history. Early in the exchange it is a four-dimensional structure in which \(t\) labels events along worldlines, and the whole configuration-space history is fixed. From the branch point, what completes the description is the joint configuration space, and temporal succession is the internal ordering of registers inside that block.

**Register.** A decohered configuration of a subsystem, such as a pointer reading or a memory state, and also the internal record-keeping by which a finite observer meets succession. These are the records a finite observer actually holds.

**Internal clock.** The sequence of register-writes as it appears from inside one register. In the joint space the corresponding fact is the ordered accessibility of configurations.

**Proper time.** The interval along a worldline,

$$
d\tau = \sqrt{-g_{\mu\nu}\,dx^\mu dx^\nu}.
$$

For a photon it is identically zero. Coordinate time can still separate emission and absorption for a massive observer. No internal register advances along the null path.

**Null path.** A photon-like pair of configurations, emission and absorption, with no intermediate register written between them.

**Causal partial order.** The constraint, given by light-cone structure or its quantum analogue, on which registers may be correlated. Configurations that violate it are the ones interference suppresses in Branch A.

**Decoherence.** Suppression of the cross terms between different contents of a record, once the system is entangled with a vast environment. In the shared thread it is unitary evolution, not an extra law. In Branch A the same suppression is what leaves only causally consistent histories in the support of the state.

**Many-to-one mapping.** One mesoscale record compatible with many microscopic configurations. The micro-configurations share the same earlier registers, and more than one such completion remains lawful.

**Consistent-history framework.** A partitioning of the joint state into histories that are each internally lawful. Distinct frameworks on the same state can be mutually incompatible.

**Coarse-graining.** The spatial, temporal, or scale resolution at which the block is sampled. A different resolution can change which histories count as legal relative to the new register. It is one of the three senses of “distance” in Branch A.

**Computational irreducibility.** Used in Wolfram’s sense in Branch A: no compressed description lets the observer compute the next decohered configuration faster than the interference unfolds. From inside the system, that situation is indistinguishable from randomness. The shared thread already says the calculation is unavailable in principle to a subsystem of the entangled state.

**Infinite game.** Branch A’s name for the predictive predicament of any finite register against the joint space. Each new record opens a further irreducible computation. No finite observer gets a terminating strategy that exhausts the space. The moves are the writings of records; the payoff is local consistency.

**Von Neumann entropy.** For a subsystem with reduced density matrix \(\rho\),

$$
S = -\operatorname{Tr}(\rho \log \rho).
$$

In Branch A it measures the volume of environmental configurations still compatible with the observer’s present register. High entropy means a large residual set of lawful completions and a larger irreducible computation. Thermodynamic entropy and information entropy count those same inaccessible degrees of freedom.

**Epistemic indeterminism.** The appearance of chance that remains when a localized register cannot access the global configuration that fixes its state, while the block itself is fully determined.

## Questions raised

### Left open

- **Coarse description, or a finer substrate.** Whether the coarser-grained description is all that exists, or whether a more fine-grained deterministic substrate underlies it, is not settled by the formalism. The opening turn says it would be settled, if at all, by further commitments: unitarity everywhere, Lorentz invariance, and the status of the measurement problem.
- **Which determined ontology.** Everett, Bohmian mechanics, superdeterminism, and any others still in play are left undecided. Bell-type experiments eliminate local non-contextual hidden-variable theories and do not eliminate every deterministic completion.
- **General relativity.** Whether the branch-point proposal can be made fully consistent with the local metric structure of general relativity is named as an open question of formulation.
- **Background spacetime.** Whether it can be made consistent with the usual construction of configuration space from a background spacetime is left open in the same place.
- **One block, or separate sectors.** If every region shares a common set of entangled degrees of freedom, distant probes stay constrained by one interference pattern, and apparent inconsistencies are higher-order or lower-amplitude. If the joint space contains genuinely separate sectors, distance can select among them. Branch A states both conditionals and does not decide which structure holds.
- **String theory (Branch B, unanswered).** Is time a dimension in string theory? Is the theory like a small map of a large territory set beside a large map of a small territory, with the mismatch mistaken for a disagreement in the territory? The share page ends on the question.

### Raised and answered in the exchange

- **Is the wave function anchored in joint space, with the decohered configuration fixing a particle’s decoherence, and with that calculation unavailable to us?** Yes. The universal state is defined on that joint space, decoherence is unitary correlation with the environment, and the computation is unavailable in principle to a subsystem of the same entangled state.
- **Do photons experience time, and is special relativity an artifact of writing to a register?** A photon’s proper time is identically zero, and no register updates along its path. Special-relativistic effects are the constraints on how finite registers embed in one fixed geometry.
- **Is it an error to treat time as just another spatial dimension, with the joint space as what completes the description?** Grok treats the distinction as the right one. Time remains marked by the metric signature and the causal partial order. The completing dimension in the proposal is the joint configuration space, and time is the internal order of registers. The formulation questions about general relativity and background spacetime stay open.
- **Can a lawful configuration arise by interference alone?** Yes, in Branch A. Decoherence suppresses the cross terms of an inconsistent pair of successive registers, and the interference projects onto the lawful histories.
- **Does many-to-one mean multiple legal ontologies can arise?** Yes. Different fine-grained completions can underwrite the same sequence of mesoscale records. A unique global ontology is not selected.
- **If one relocates far enough, can an inconsistency, or an entirely different history, become visible?** In principle, for a sufficiently distant or sufficiently resolved probe, either as residual coherence or as an alternative consistent framework. At ordinary laboratory or terrestrial distances the overlap is effectively total. Cosmological separations, and epochs in which entanglement was radically different, are where a second register can disagree with the first. A decohered probe still cannot sample the hidden configurations directly.
- **How complete is the interference?** Complete enough to enforce local causal consistency for any mesoscale observer that has already written its records. Incomplete for a sufficiently coarse or fine grain, or for a subsystem whose entanglement with the rest of the joint space is itself incomplete.
- **Is true randomness the infinite game together with computational irreducibility, and what does entropy add?** Within the stated premises, yes. Entropy is the size of the set of environmental configurations still compatible with the current register, and that size is the irreducible computation the register still faces.
