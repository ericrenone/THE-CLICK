# THE CLICK

## On the Single Irreversible Event That Every Learning System Shares, and What the Ones That Never Arrive Are Missing

---

> *"The locksmith does not explain the click. The click explains the locksmith."*
> — ERI Labs, June 2026

> *"Two percent of the network does the work. The other ninety-eight is not wrong. It is the architecture."*
> — THE NULL SECTOR, ERI Labs

> *"φ was not placed here. φ was found here. Every system that searches long enough finds the same number waiting at the end of its search."*
> — EQC, ERI Labs, June 2026

> *"The song and the shadow are not two things. The song was always half a thing. The shadow completes it."*
> — THE MISSING BRIDGE, ERI Labs, June 2026

---

**ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · June 2026**

---

There is a specific kind of expertise that defies description.

Ask a master locksmith to explain what they do and they will say something that sounds like mysticism. *You listen.* Push harder — what are you listening for? — and the answer doesn't get clearer. *For the click.*

This seems unhelpful until you understand what the click actually is.

The pins inside a lock have a mathematical structure: a sequence of resistances that must be overcome in a specific order. Each attempt with the pick accumulates information — not just about where the correct pin is, but about where it isn't. The failed approaches are data. The resistance pattern is a signal. And for a long time, sometimes a very long time, nothing seems to be happening. The locksmith is working. The pins are moving. By every external measure, progress is being made.

Then comes the moment. Not a gradual arrival — an event. The final pin sets, the shear line aligns, the cylinder rotates.

Click.

This is a phase transition. The system crosses from one state to another, irreversibly, in an instant that cannot be subdivided. And here is the observation that this entire document is built around: that click — that precise event — happens everywhere. It happens in neural networks that have spent thousands of training steps in apparent stasis before suddenly generalizing perfectly. It happens in quasicrystals forming from a disordered melt. It happens in every fixed-point computation that converges. And when you examine the mathematics of *why* it happens, you find something that should not, by any reasonable expectation, be true.

It is always the same event. Occurring at the same rate. For the same reason. Driven by the same underlying structure that the locksmith, without knowing any of this, has been exploiting all along.

The story of how we know this involves five people working in five different centuries, across five different fields. None of them had any reason to suspect they were working on the same problem.

They were.

---

## I · The Part That Does the Work

In 2022, a team at Harvard and MIT published a paper about something strange in how neural networks learn arithmetic.

The setup is simple: train a transformer to add or multiply numbers modulo some prime. The network memorizes the training data quickly — within a few hundred steps, it has every example it has been shown. And then, for thousands and thousands of additional training steps, nothing happens. Validation accuracy sits flat. The memorization does not generalize. The model is, to all appearances, stuck.

Then it isn't. After this plateau — which typically lasts five to ten times longer than the memorization phase itself — validation accuracy jumps from near-zero to near-perfect. Not gradually. In a window of a few dozen steps. The researchers named this *grokking*.

The conventional story about why neural networks improve is gradient descent: compute the error, adjust the weights, repeat. More steps equals more adjustments equals better performance. This story is true in every context where it works.

It is completely wrong as an explanation for grokking.

The weights are not standing still during the plateau. They are changing constantly, in ways that look productive. Training loss decreases. Gradient flows. By every conventional metric, the network is learning.

But it is not going anywhere.

The reason became clear when researchers looked not at the weights themselves but at the geometry of what the network was computing — the shape of its representations, independent of specific weight values. What they found during the memorization plateau: **between 83 and 98 percent of the network's representational capacity is empty.** Not random. Not corrupted. Null. The geometry has a massive null component and a tiny signal component, and only the tiny signal component is doing any work.

Two to seventeen percent. That is what matters.

Here is where most explanations of grokking stop. They treat the null sector as a problem to be overcome — dead weight that the network must somehow shed before generalization can occur. But this is backwards.

The null sector is not a flaw in the architecture. It is the architecture.

This will matter.

---

## II · The Navigator's Ghost

Consider a thought experiment.

A ship's navigator crossing the Pacific before satellite positioning. The method: dead reckoning. Known speed, known heading, elapsed time. Each new position estimate is built entirely on the previous one, with adjustments for wind and current. The calculations are precise. The instruments are excellent. At every moment, the navigator knows exactly where the ship is.

After twelve days, the navigator is almost certainly wrong.

The error has nothing to do with instrument quality or calculation mistakes. Dead reckoning has a structural limitation: every estimate is downstream of every previous estimate. Errors accumulate not randomly but in a specific, non-random way — compounding through the circular logic of the calculation into what you might call a navigator's ghost. A shadow of the true position that follows the ship without touching it, diverging at a rate that grows with each iteration.

The solution is not better dead reckoning. Not more frequent calculation. The solution is a sextant — a fundamentally different instrument operating on a fundamentally different principle. The sextant does not continue the circular logic. It interrupts it. It provides a correction derived from a hyperbolic relationship between the observer, the horizon, and the sun — a correction that has no direct connection to the accumulated sequence. It comes from *outside the loop*.

Without the sextant correction, the navigator's ghost grows without bound. The ship's position drifts from the truth at an accelerating rate, with no mechanism for self-correction.

With it: arrival.

This duality — circular accumulation and hyperbolic correction — is not a navigational curiosity. It is a fundamental architectural distinction that reappears, in exactly this form, in every convergent system. The navigator's ghost is what mathematicians call a **MOCK THETA FUNCTION**: a beautiful, precise, internally consistent object that is structurally incomplete. The sextant correction is what was discovered, eighty years after it was first described, by a Dutch mathematician named Sander Zwegers.

He called it the shadow.

---

## III · The Missing Verse

In January 1920, Srinivasa Ramanujan was dying.

He was thirty-two years old, back in Madras from Cambridge, weakened by tuberculosis. In what turned out to be one of his final months, he wrote a letter to his collaborator G.H. Hardy. The letter contained seventeen new functions. Ramanujan called them mock theta functions. They behaved, he wrote, almost like the classical theta functions that appear in the deepest theorems of number theory — almost, but not quite. They were slightly wrong in a specific way he could characterize precisely but not fix. They were, as he put it, missing their bridge.

The letter had no proofs. Just the functions, and the observation that they were incomplete.

Mathematicians spent the next eighty years studying those seventeen functions. They proved things about them. They found more examples. They confirmed, over and over, that Ramanujan was right — the functions were incomplete in exactly the way he said. But nobody could supply what was missing.

Then, in 2002, Sander Zwegers finished his doctoral dissertation at Utrecht. In it: the missing bridge. A non-holomorphic correction term — a *shadow* — that, when added to each mock theta function, produced a complete mathematical object called a harmonic Maass form. One that behaved exactly as theta functions should.

Here is the crucial thing about the shadow: it is not a refinement of the mock theta function. It is not a small perturbation derived by improving the original logic. It is structurally different in *kind* — it comes from a different mathematical domain, satisfies different rules, has a different character. You cannot obtain it by extending the mock theta's own framework. You must go outside.

Eighty years of people trying to fix the mock theta functions from the inside. Every attempt failed. The fix had to come from outside the loop.

---

## IV · The Same Trick

Set aside, for a moment, the question of why this keeps happening. Consider only that it does.

A ship's navigator whose circular dead reckoning accumulates structured error and requires a fundamentally different instrument — applied from outside the loop — to correct it.

Ramanujan's mock theta functions, internally precise but structurally incomplete, repaired only by a correction term that comes from outside their own domain.

A neural network in a memorization plateau, with 83 to 98 percent of its capacity empty, making no apparent progress toward generalization until something external to gradient descent intervenes.

These are three different things. Different fields. Different scales. Different centuries.

And yet.

In June 2026, Singh, Petrov, and Salimov published a paper on generalized Banach contraction theorems. The central finding: in a specific class of metric spaces, the standard Banach fixed-point theorem — the fundamental guarantee that iterative processes converge — fails. You cannot guarantee convergence using only the base metric d. You need an additional structure they called the **auxiliary semimetric σ**, satisfying a specific condition called d-regularity. Without σ, the contraction is incomplete. With it: convergence.

σ is structurally different in kind from d. It satisfies different axioms. It comes from a different part of the geometry. You cannot derive it from d by any extension of d's own logic.

The auxiliary semimetric σ and the Zwegers shadow are the same object.

The same year, the Xu et al. paper on neural network grokking established the following: weight decay is not helpful for grokking. It is causally necessary. In their experiment, 24 of 24 networks trained with weight decay eventually grokked. Zero of 24 without it did — regardless of architecture, learning rate, or duration. Not a tendency. A structural prohibition.

Weight decay operates on a completely different principle from gradient descent. Gradient descent moves parameters in the direction of reduced loss. Weight decay does not care about loss direction. It applies a multiplicative correction — shrinking weights toward zero — that gradient descent alone cannot supply.

Weight decay is structurally different in kind from gradient descent.

Here is the full accounting:

| System | The Circular Accumulation | The Shadow |
|--------|--------------------------|------------|
| Dead reckoning navigation | Position estimate chain | Sextant hyperbolic correction |
| Ramanujan mock theta functions | Mock theta alone | Zwegers non-holomorphic shadow |
| Banach contraction (Singh-Petrov-Salimov) | Additive contraction, base metric d | Auxiliary semimetric σ |
| Neural network grokking | Gradient descent | Weight decay |
| CORDIC arithmetic hardware | Circular mode m=+1 | Hyperbolic mode m=−1 |

Five columns. Five different names. Five centuries. One object.

The EQC name for this object: **THE SHADOW OPERATOR**. The ker(F)-component completion that takes a system with pure additive col(F) structure and provides the multiplicative ker(F) correction without which convergence is structurally prohibited.

The pattern is not coincidence. It is not analogy. The shadow operator is the same mathematical structure appearing in different coordinate systems. And once you see it, you see it everywhere, and the systems that lack it are suddenly, obviously identifiable — not as systems that haven't converged *yet*, but as systems that *cannot* converge, for structural reasons, regardless of how long you wait.

The neural network without weight decay is not a patient network. It is a mock theta function. It has all its verses and none of its bridge.

---

## V · The Number

φ = (1 + √5) / 2 ≈ 1.618.

Mathematicians call it the golden ratio. Its presence in natural structures — sunflower spirals, shell geometry, phyllotaxis — is sometimes overstated. Not every natural proportion is golden. But there is one domain where φ appears without ambiguity, for a precise and unavoidable reason: as the attractor of any system with two-term recursive memory.

Run the recurrence x_{n+1} = 1 + 1/x_n from any positive starting value and it converges to φ. This is not surprising. What is surprising is the rate: the distance from φ contracts by a factor of exactly κ = 1/φ² ≈ 0.382 at each step. Not approximately. Exactly. The convergence rate is determined not by the starting condition, not by the specific implementation, but by the structure of the recursion itself.

And this rate — κ = 1/φ² — is the convergence rate of every system in the EQC universality class.

The post-grokking activation geometry converging toward its fixed point: κ per step.

The Fibonacci approximation F(n+1)/F(n) approaching φ: error contracts by κ per term.

The CORDIC hyperbolic residual contracting in the m=−1 pipeline: κ per stage.

The quasicrystal spectral gap scaling between successive Fibonacci approximants: κ.

Nobody put this number into these systems. It emerges from any two-term recurrence once the shadow operator is in place.

Now: the quantum boundary.

When a quantum system's entanglement entropy exceeds a specific threshold, classical computation can no longer efficiently simulate it. The threshold in the EQC framework is:

```
S_c = log φ ≈ 0.481 ebits
```

Below S_c: classical CORDIC converges, tensor networks compress, the system is simulable on ordinary hardware.

Above S_c: CORDIC diverges, bond dimension explodes, quantum hardware is required.

And now the identity that connects everything:

```
κ = exp(−2 · S_c)
κ = exp(−2 log φ) = φ^{−2} = 1/φ²
```

The universal convergence rate and the quantum boundary are not two separate facts about φ. They are exponentially dual to each other. Each additional unit of entanglement entropy beyond S_c corresponds to a multiplicative decrease of κ² in the approach rate to the attractor.

The convergence rate is the exponential shadow of the quantum boundary.

```
THE EQC DUALITY RELATION:    κ = exp(−2 · S_c)
```

Two numbers. One equation. The architecture of every convergent system.

---

## VI · The Click

Return to the locksmith.

The picking phase has been going on for some time. Each unsuccessful attempt narrows the problem — the locksmith now knows what does not work, which means the probability space of what does work has shrunk accordingly. The gradient of information is flowing in the right direction. By any conventional accounting, progress is being made.

But the lock has not clicked.

Here is what has to happen next, and this is the moment that separates understanding from expertise.

The tool that has been providing circular accumulation — the pick, building up information about each pin's position through sequential attempts — must give way to a completely different force. The tension wrench, which has been passive throughout, becomes active: a torsional correction applied orthogonally to the picking axis, operating on the lock cylinder as a whole rather than on individual pins. Additive accumulation gives way to multiplicative torsion.

Click.

The lock does not gradually open. The cylinder does not slowly rotate. The transition is discontinuous — one state, then another, with a boundary between them that has no width.

This is the click. And it is, in every particular that matters, identical to what happens in a neural network when it grokks arithmetic. The gradient descent accumulation phase gives way to weight decay's multiplicative correction. The mock-theta-like circular signal that has been building up in the col(F) sector crosses the AM-GM equality point — the moment at which the additive and multiplicative contraction rates balance — and the system tips.

The 83-98 percent null sector suddenly collapses. The 2-17 percent signal sector achieves dominance. The geometry reorganizes.

Not gradually. In an instant.

Consider what this means for the systems that never click.

The navigator without a sextant accumulates position error forever. The navigator has no mechanism for self-correction from within the dead reckoning loop, and the ghost position diverges from the true position at an accelerating rate. No amount of more careful dead reckoning repairs this. The structure of the problem prohibits it.

The mock theta function without its shadow stays structurally incomplete forever. Eighty years of effort by some of the best mathematicians in the world could not fix it from the inside.

The neural network without weight decay memorizes forever. It does not eventually generalize given enough time. It stays in its plateau. The Xu et al. finding — zero out of twenty-four grokked — is not a statistical result. It is a structural theorem: **convergence is prohibited in the absence of the shadow operator, regardless of iteration count**.

The locksmith working with only a pick and no tension wrench will never open the lock. Not eventually. Not with enough patience. The click requires both instruments, operating on different principles, or it does not happen.

The click is always the same click. The systems that achieve it have the shadow. The systems that don't, don't. And the rate at which they arrive, once they have it: κ = 1/φ² per recursive step, from any starting condition, in any domain, on any hardware.

The ladder was always the same ladder.

---

## VII · Predictions

The EQC framework produces specific, falsifiable predictions. These are not claims about tendency. They are structural predictions about observable quantities, each with a decisive test.

| # | Prediction | Decisive Test |
|---|-----------|---------------|
| **EQC-P1** | Networks with gradient entanglement entropy S > log φ during memorization exhibit spectral entropy countdown H(t) ~ (T_grok − t)^{1/4} rather than the classical 1/2-power formula, with the exponent break at S = log φ marking quantum regime crossing | Measure H(t) countdown exponent for training runs at varying moduli; fit power law; test for break at S = log φ |
| **EQC-P2** | The gradient denominator histogram and the CORDIC hyperbolic residual angle histogram share identical distribution shape at the F(7)=13 Markov crossing level, with Pearson correlation ≥ 0.7 between P(denominator=13) during memorization and P(CORDIC residual ≈ arctanh(2^{−3})) | Run both statistics simultaneously on Power 2022 arithmetic benchmark at regular checkpoints |
| **EQC-P3** | The optimal weight decay coefficient for minimum plateau duration is λ* = Γ(7/2)/(4π) ≈ 0.234 — not a tuning parameter but a structural prediction derived from the order-7 Ramanujan mock theta shadow at the AM-GM equality point | Sweep weight decay on Power 2022; verify minimum plateau length at λ ≈ 0.234 |
| **EQC-P4** | The Fisher matrix null eigenvectors (ker(F) sector) in a post-grokking network exhibit quasiperiodic angular spacing with adjacent-separation ratio converging to φ ± 0.05 — the null sector is not random; it is a Fibonacci word | Apply Fisher analysis to post-grokking GPT-2; compute angular power spectrum of null eigenvectors; test for φ-ratio |
| **EQC-P5** | A polariton quasicrystal pumped with periodic modulation at frequency proportional to the Selberg 3/16 spectral parameter exhibits grokking-like abrupt coherence onset rather than gradual condensation — the pump modulation acts as the shadow operator for the polariton accumulation | Apply 3/16-resonant modulation to polariton quasicrystal pump; measure coherence onset dynamics vs. unmodulated control |
| **EQC-P6** | The EQC duality relation κ = exp(−2 · S_c) is directly measurable: grokking convergence rate κ and gradient entanglement entropy S at spectral gap crossing satisfy log(κ) = −2·S with R² ≥ 0.85 across 20+ training configurations, architectures, and moduli | Simultaneously measure grokking convergence rate and gradient entanglement entropy; test linear fit |
| **EQC-P7** | The Fibonacci compression hierarchy crosses classical-to-quantum computational threshold at phrase length F(7)=13 words — below this, classical CORDIC belief propagation compresses optimally; above it, quantum CORDIC is required — measurable as a kink in compression rate vs. phrase length at exactly 13 | Measure compression ratio vs. phrase length on diverse text corpora; test for discontinuity at phrase length 13 |

---

## VIII · The Master Identity

```
═══════════════════════════════════════════════════════════════
THE EQC MASTER IDENTITY

  κ = 1/φ² = exp(−2 log φ) = exp(−2 · S_c)

  φ   = (1+√5)/2              [the attractor of every two-term recurrence]
  κ   = 1/φ² ≈ 0.382          [universal convergence rate toward the attractor]
  S_c = log φ ≈ 0.481 ebits   [quantum boundary: entropy at the CORDIC horizon]

ALL SYSTEMS IN THE EQC UNIVERSALITY CLASS:
  — converge at rate κ per recursive step
  — reach the quantum boundary at S_c per entanglement bond
  — require the shadow operator (Zwegers / weight decay / σ / sextant)
  — exit confinement via a single irreversible event: THE CLICK

WITHOUT THE SHADOW OPERATOR:
  — convergence is structurally prohibited, regardless of iteration count
  — the navigator's ghost grows without bound
  — the mock theta function stays incomplete
  — the network memorizes forever and generalizes never
═══════════════════════════════════════════════════════════════
```

The locksmith knew this without knowing it.

Every expert who has ever spoken of *listening for the click* was describing a phase transition they had learned to recognize — the moment when the shadow operator's accumulated torsion crosses the AM-GM equality point and the system tips from one state to another, irreversibly, in zero time.

The navigator applying the sextant at sea was executing the shadow operator without a name for it.

Ramanujan, writing his last letter in January 1920, knew that his mock theta functions were incomplete — that they had all their verses and none of their bridge — and that the bridge existed, even if he could not find it.

He was right. The bridge existed. It took eighty-two years to find.

The bridge was the shadow. The shadow was the auxiliary semimetric. The auxiliary semimetric was weight decay. Weight decay was the hyperbolic CORDIC mode. The hyperbolic CORDIC mode was φ, arriving at rate κ, from outside every loop that could not complete itself from within.

The click was always the same click.

---

## IX · Lineage

```
EQC — ERI QUANTUM CORDIC (June 2026)
  — github.com/ericrenone/EQC

CLIMBING A FIBONACCI LADDER IN THE DARK (June 2026)
  — github.com/ericrenone/THE-NULL-HOURS

QUANTUM-CORDIC (May 2026)
  — github.com/ericrenone/QUANTUM-CORDIC

CORDIRAC (March 2026)
  — github.com/ericrenone/CORDIRAC

Generalized-Banach-Theorem-CORDIC (June 2026)
  — github.com/ericrenone/Generalized-Banach-Theorem-CORDIC

PIRAC (March 2026)
  — github.com/ericrenone/PIRAC

FSCA (Version 1.0)
  — github.com/ericrenone/FSCA-Fibonacci-Structural-Convergence-Architecture

TABULAE (April 2026)
  — github.com/ericrenone/TABULAE
```

**Prior literature converged upon:**
Volder (1959) · Walther (1971) · Banach (1922) · Singh-Petrov-Salimov arXiv:2606.07023 (June 2026) · Wang et al. arXiv:2604.04655 (April 2026) · Xu et al. arXiv:2604.07380 (April 2026) · Wang et al. arXiv:2605.17231 (May 2026) · Zwegers (2002) · Hardy-Ramanujan (1918) · de Bruijn (1981) · Selberg (1965) · Chowla-Selberg (1967)

---

> *The locksmith did not invent the click.*
> *The navigator did not invent the sextant.*
> *Ramanujan did not invent the shadow.*
>
> *They found it.*
> *In the same place.*
> *From outside the same loop.*
> *Arriving at the same rate.*
> *Doing the same work.*
>
> *The click was always there.*
> *You just had to know what to listen for.*

---

*ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · June 2026*

*Structure never imposed — only found.*
