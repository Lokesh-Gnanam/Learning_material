# 23AD602 – QUANTUM ARTIFICIAL INTELLIGENCE
## Comprehensive Answer Bank – Exam Ready
**Sri Krishna College of Technology | III Year / VI Sem | Dr. P. Rajasekar**

---

# CO1: COMPUTATION WITH QUBITS

## 2-Mark Questions & Answers

**1. Define qubit.**
A qubit (quantum bit) is the fundamental unit of quantum information, represented as |ψ⟩ = α|0⟩ + β|1⟩, where α and β are complex amplitudes satisfying |α|² + |β|² = 1.

**2. What is superposition?**
Superposition is the quantum property that allows a qubit to exist in a combination of both |0⟩ and |1⟩ states simultaneously, until a measurement is made and it collapses to one state.

**3. Define Hilbert space.**
A Hilbert space is a complete complex vector space with an inner product, used in quantum mechanics to represent quantum states as vectors and quantum operations as unitary matrices.

**4. What is unitary evolution?**
Unitary evolution is the deterministic, reversible time evolution of a quantum state governed by the Schrödinger equation, represented by a unitary matrix U where U†U = I.

**5. State Heisenberg's uncertainty principle.**
Heisenberg's uncertainty principle states that the position and momentum of a particle cannot be simultaneously measured with perfect precision: Δx · Δp ≥ ℏ/2, where ℏ is the reduced Planck constant.

---

## 8-Mark Questions & Answers

### Q1. Explain computation with Qubits and m-Qubits

> **Tanglish Quick Recap:** Oru classical bit 0 ya 1 ah mattum store panna mudiyum. Aana oru qubit, superposition la 0 lum 1 lum same time la irukkum — ithu quantum computing la oru periya advantage. m-qubits use pannum pothu 2^m states ah simultaneously represent panna mudiyum.

**Qubit Representation:**
A qubit is written as:
|ψ⟩ = α|0⟩ + β|1⟩

where |α|² + |β|² = 1.

Matrix form:
- |0⟩ = [1, 0]ᵀ
- |1⟩ = [0, 1]ᵀ
- |ψ⟩ = [α, β]ᵀ

**Computation with m Qubits:**
For m qubits, the state space has 2^m basis states. The tensor product combines individual qubits:

|ψ₁⟩ ⊗ |ψ₂⟩ = multi-qubit state

For 2 qubits: basis = {|00⟩, |01⟩, |10⟩, |11⟩}
General 2-qubit state: α₀₀|00⟩ + α₀₁|01⟩ + α₁₀|10⟩ + α₁₁|11⟩

**Key Properties:**
- Superposition: Qubit can be in multiple states simultaneously
- Entanglement: Qubits can be correlated non-classically
- Measurement: Collapses state with probability |αᵢ|²
- Quantum parallelism: m qubits process 2^m states at once

**Diagram – Bloch Sphere:**
```
        |0⟩ (North Pole)
         │
    ─────┼─────  (equator = superposition)
         │
        |1⟩ (South Pole)
Any point on the sphere = a valid qubit state
```

---

### Q2. Describe Reversible Circuits

> **Tanglish Quick Recap:** Classical circuits la information lose aagum — energy waste aagum. Quantum computing la, every gate must be reversible, meaning input from output recreate panna mudiyum. Toffoli gate ithu ku best example.

**Reversible Logic:**
A reversible circuit has:
- Equal number of inputs and outputs
- One-to-one (bijective) mapping
- No information loss

**Key Reversible Gates:**

*NOT Gate (Classical — Reversible):*
Input → Output: 0→1, 1→0

*CNOT Gate (2-qubit):*
- Control qubit: unchanged
- Target qubit: flipped if control = 1
- T(x₁, x₂) = (x₁, x₁ ⊕ x₂)

*Toffoli Gate (3-qubit, CCNOT):*
T(x₁, x₂, x₃) = (x₁, x₂, (x₁ ∧ x₂) ⊕ x₃)

| x₁ | x₂ | x₃ | y₁ | y₂ | y₃ |
|----|----|----|----|----|-----|
| 0  | 0  | 0  | 0  | 0  | 0  |
| 0  | 0  | 1  | 0  | 0  | 1  |
| 0  | 1  | 0  | 0  | 1  | 0  |
| 0  | 1  | 1  | 0  | 1  | 1  |
| 1  | 0  | 0  | 1  | 0  | 0  |
| 1  | 0  | 1  | 1  | 0  | 1  |
| 1  | 1  | 0  | 1  | 1  | 1  |
| 1  | 1  | 1  | 1  | 1  | 0  |

**Logical Operations with Toffoli:**
- AND: T(x₁, x₂, 0) → third output = x₁ ∧ x₂
- NOT: T(1, 1, x₃) → third output = ¬x₃
- NAND: T(x₁, x₂, 1) → third output = ¬(x₁ ∧ x₂)
- FANOUT: T(1, x₂, 0) → copies x₂ into third output

---

### Q3. Explain Quantum Boolean Circuits

> **Tanglish Quick Recap:** Classical Boolean gates maari, quantum Boolean circuits unitary matrices use pannum. Ithu superposition la operate aagum, so oru circuit multiple inputs ah oru time la process panna mudiyum.

**Quantum Gates as Matrices:**

*Pauli-X (Quantum NOT):*
```
X = [0 1]
    [1 0]
```
X|0⟩ = |1⟩, X|1⟩ = |0⟩

*Hadamard Gate:*
```
H = (1/√2) [1  1]
            [1 -1]
```
H|0⟩ = (|0⟩ + |1⟩)/√2  ← creates superposition

*Pauli-Z Gate:*
```
Z = [1  0]
    [0 -1]
```
Z|1⟩ = -|1⟩ (phase flip)

*CNOT Gate (4×4 matrix):*
```
CNOT = [1 0 0 0]
       [0 1 0 0]
       [0 0 0 1]
       [0 0 1 0]
```

**Bell State Construction (Quantum Boolean Circuit):**
```
Step 1: |00⟩
Step 2: H on qubit 1 → (|00⟩ + |10⟩)/√2
Step 3: CNOT → (|00⟩ + |11⟩)/√2  ← Bell State
```

**Serial vs Parallel Operations:**
- Serial: BA|ψ⟩ — matrix multiplication (order matters!)
- Parallel: A ⊗ B — tensor product (simultaneous operation)

---

## 16-Mark Questions & Answers

### Q1. Explain Computation with Qubits, Hilbert Space, and Quantum Mechanics Concepts in Computation

> **Tanglish Quick Recap:** Quantum computing la, information qubits la store aagum. Classical bit maari 0 or 1 mattum illama, qubit same time la both states la irukkum — ithu superposition. Hilbert space oru mathematical world, where quantum states as vectors represent aagum. Measurement panna pothu, qubit oru definite state la collapse aagum — ithu quantum computing la core concept.

**1. Classical vs Quantum Bit:**
| Classical Bit | Qubit |
|---------------|-------|
| 0 or 1 only | α|0⟩ + β|1⟩ |
| Deterministic | Probabilistic until measured |
| No superposition | Superposition possible |
| Irreversible gates | Reversible (unitary) gates |

**2. Qubit Representation:**
|ψ⟩ = α|0⟩ + β|1⟩ where |α|² + |β|² = 1

Matrix form: |ψ⟩ = [α, β]ᵀ

**3. Hilbert Space:**
- A complete complex vector space with inner product
- Quantum states are vectors in Hilbert space
- Inner product: ⟨ψ|ϕ⟩ = a*c + b*d
- Orthogonality: ⟨0|1⟩ = 0
- Norm: ||ψ⟩|| = √⟨ψ|ψ⟩ = 1 (normalization)

**Basis vectors for 1 qubit:** {|0⟩, |1⟩}
**Basis vectors for 2 qubits:** {|00⟩, |01⟩, |10⟩, |11⟩}

**4. Quantum Mechanics Concepts:**

*Superposition:*
A qubit can simultaneously exist in state |0⟩ and |1⟩:
|ψ⟩ = (1/√2)(|0⟩ + |1⟩)
→ Probability of |0⟩ = 1/2, Probability of |1⟩ = 1/2

*Measurement:*
- Observation collapses quantum state
- Probability of outcome |xₖ⟩ = |αₖ|²
- After measurement, state = 1·|xₖ⟩
- Measurement is irreversible

*Entanglement:*
Two qubits are entangled if their state cannot be written as product of individual states:
|Φ⁺⟩ = (|00⟩ + |11⟩)/√2 ← entangled (cannot be factored)

*Unitary Evolution:*
Schrödinger equation: i·ℏ·d/dt|ψ(t)⟩ = H|ψ(t)⟩
Solution: |ψ(t)⟩ = e^(-itH)|ψ(0)⟩ = Uₜ|ψ(0)⟩
Unitary property: U†U = I

**5. Computation with m Qubits:**
- m qubits → 2^m dimensional Hilbert space
- General state: Σ αᵢ|xᵢ⟩ where Σ|αᵢ|² = 1
- Quantum parallelism: all 2^m inputs evaluated simultaneously

**6. Heisenberg's Uncertainty Principle:**
For observables G and K:
ΔG · ΔK ≥ |⟨x|[G,K]x⟩| / 2
where [G,K] = GK - KG is the commutator.

If [G,K] = 0 → observables can be measured simultaneously.

**Diagram – Quantum Computation Flow:**
```
Input State |ψ⟩ → [Quantum Gates U] → Output State U|ψ⟩ → Measurement → Classical Bit
     ↑                                                              ↓
  Preparation                                              Collapse to |0⟩ or |1⟩
```

**Summary Table:**
| Concept | Symbol | Meaning |
|---------|--------|---------|
| Qubit state | |ψ⟩ = α|0⟩ + β|1⟩ | Superposition |
| Normalization | |α|²+|β|²=1 | Total probability = 1 |
| Measurement prob. | |αₖ|² | Probability of outcome k |
| Unitary op | U†U = I | Preserves norm |
| Entanglement | Non-factorable state | Quantum correlation |

---

### Q2. Describe Reversible Circuits with Toffoli and Fredkin Gates and Explain Quantum Boolean Circuits

> **Tanglish Quick Recap:** Reversible circuits la input-output oru-ku-oru map aagum — information loss illai. Quantum computing reversible gates mattum use pannanum. Toffoli gate AND, NOT, NAND ellam implement panna mudiyum. Fredkin gate SWAP operation perform panna mudiyum. Ithu energy-efficient computation ku important.

**Part 1: Reversible Logic**

*Properties:*
- Bijective mapping (one-to-one)
- Same number of inputs and outputs
- No information destruction
- Minimum energy dissipation (Landauer's principle)

**Toffoli Gate (CCNOT):**
Function: T(x₁, x₂, x₃) = (x₁, x₂, (x₁∧x₂)⊕x₃)

Operations:
- T(x₁,x₂,0) = (x₁,x₂,x₁∧x₂) → AND
- T(1,1,x₃) = (1,1,¬x₃) → NOT
- T(x₁,x₂,1) = (x₁,x₂,¬(x₁∧x₂)) → NAND
- T(1,x₂,0) = (1,x₂,x₂) → FANOUT (copy)

**Fredkin Gate (CSWAP):**
Function: F(x₁,x₂,x₃) = (x₁, x₁x₃⊕(1⊕x₁)x₂, x₁x₂⊕(1⊕x₁)x₃)
- If x₁=0: outputs unchanged (x₁,x₂,x₃)
- If x₁=1: swaps x₂ and x₃

| x₁ | x₂ | x₃ | y₁ | y₂ | y₃ |
|----|----|----|----|----|-----|
| 0  | 0  | 0  | 0  | 0  | 0  |
| 0  | 0  | 1  | 0  | 0  | 1  |
| 0  | 1  | 0  | 0  | 1  | 0  |
| 0  | 1  | 1  | 0  | 1  | 1  |
| 1  | 0  | 0  | 1  | 0  | 0  |
| 1  | 0  | 1  | 1  | 1  | 0  |
| 1  | 1  | 0  | 1  | 0  | 1  |
| 1  | 1  | 1  | 1  | 1  | 1  |

**Part 2: Quantum Boolean Circuits**

All quantum gates are unitary matrices (U†U = I).

*Key Gates with Matrix Representation:*

Pauli-X: X = [[0,1],[1,0]] — Flips qubit
Hadamard: H = (1/√2)[[1,1],[1,-1]] — Creates superposition
Pauli-Z: Z = [[1,0],[0,-1]] — Phase flip
Pauli-Y: Y = [[0,-i],[i,0]] — Combination flip+phase

*CNOT (2-qubit):*
```
|00⟩→|00⟩, |01⟩→|01⟩, |10⟩→|11⟩, |11⟩→|10⟩
```

**Bell State Circuit:**
```
|0⟩ ──[H]── ●── → First qubit
             │
|0⟩ ──────[⊕]── → Second qubit

Result: |Φ⁺⟩ = (|00⟩ + |11⟩)/√2
```

**Serial Operations:** BA|ψ⟩ (order matters — not commutative)
Example: W₁·M¬ ≠ M¬·W₁

**Parallel Operations:** (A⊗B)|ψ₁ψ₂⟩ = A|ψ₁⟩⊗B|ψ₂⟩ (tensor product)
Example: M¬⊗I⊗W₁·|000⟩ = (|100⟩+|101⟩)/√2

**Diagram – Quantum Circuit Symbol Reference:**
```
─[H]─     Hadamard gate
─[X]─     Pauli-X (NOT)
─[Z]─     Pauli-Z
── ●──    Control qubit (filled circle)
──[⊕]─   Target qubit (CNOT)
─[M]─     Measurement
```

**Summary:**
| Gate | Type | Operation | Matrix Size |
|------|------|-----------|-------------|
| Hadamard | 1-qubit | Superposition | 2×2 |
| Pauli-X | 1-qubit | NOT (bit flip) | 2×2 |
| CNOT | 2-qubit | Controlled NOT | 4×4 |
| Toffoli | 3-qubit | CCNOT (AND+NOT) | 8×8 |
| Fredkin | 3-qubit | CSWAP | 8×8 |

---

# CO2: QUANTUM ALGORITHMS

## 2-Mark Questions & Answers

**1. Define Quantum Fourier Transform (QFT).**
QFT is the quantum analogue of the Discrete Fourier Transform, operating on quantum states. It maps |j⟩ → (1/√N)Σₖ e^(2πijk/N)|k⟩ and is used in Shor's algorithm and phase estimation.

**2. What is Grover's algorithm?**
Grover's algorithm is a quantum search algorithm that finds a target item in an unsorted database of N elements in O(√N) steps, giving a quadratic speedup over classical O(N) search.

**3. Define quantum oracle.**
A quantum oracle is a black-box quantum gate that marks the target state by flipping its phase: Oₓ|x⟩ = -|x⟩ if x is the solution, and |x⟩ otherwise.

---

## 8-Mark Questions & Answers

### Q1. Explain QFT and its Applications

> **Tanglish Quick Recap:** Classical Fourier Transform time domain signal ah frequency domain ku convert panna use aagum. Quantum Fourier Transform ithu quantum states la perform panna mudiyum. Classical FFT O(N log N) la work panna, QFT O(n²) la — n = log N qubits use pannum, which is exponentially faster.

**Definition:**
For N = 2^n, QFT maps:
|j⟩ → (1/√N) Σₖ₌₀^(N-1) e^(2πijk/N)|k⟩

**Matrix Representation for N=2 (1-qubit QFT = Hadamard):**
F₂ = (1/√2) [[1, 1], [1, -1]]

**For 2-qubit QFT (N=4):**
F₄ = (1/2) [[1, 1, 1, 1],
             [1, i, -1, -i],
             [1, -1, 1, -1],
             [1, -i, -1, i]]

**Decomposition:**
QFT can be decomposed into Hadamard gates and controlled phase rotation gates R_k:
R_k = [[1, 0], [0, e^(2πi/2^k)]]

**QFT Circuit for n qubits:**
```
q₁: ─[H]─[R₂]─[R₃]─...─[Rₙ]─────── SWAP ─
q₂: ──────●───────────── [H]─[R₂]── SWAP ─
q₃: ──────────●───────── ...─────── SWAP ─
```

**Applications:**
- Phase estimation algorithms
- Shor's factoring algorithm (period finding)
- Quantum signal processing
- Solving linear systems

---

### Q2. Describe Grover's Algorithm and Compare Classical vs Quantum Search

> **Tanglish Quick Recap:** Classical search la N items la oru item kandupidika worst case N steps. Grover's algorithm superposition la ellam states ah same time la check panna mudiyum. Oracle marked state la phase flip panna, amplitude amplification ithu ah stand out panna seiyum — O(√N) steps la answer kittum!

**Problem:** Find target x* in unsorted database of N = 2^n items.
- Classical: O(N) comparisons
- Grover's: O(√N) iterations

**Algorithm Steps:**

**Step 1: Initialize**
Apply Hadamard to all n qubits:
|s⟩ = H^⊗n|0⟩^⊗n = (1/√N) Σₓ|x⟩

**Step 2: Oracle (Phase Inversion)**
O|x⟩ = -|x⟩ if x = x* (target)
O|x⟩ = |x⟩ otherwise

**Step 3: Diffusion (Grover Operator / Inversion about Mean)**
G = 2|s⟩⟨s| - I

The combined operator: Q = G·O

**Step 4: Repeat ~π√N/4 times, then measure**

**Geometric Interpretation:**
```
     |x*⟩ (target)
      │  /
      │ / amplitude grows each iteration
      │/
──────┼──────  |s⟩ (uniform superposition)
      │
(initial state close to |s⟩, rotated toward |x*⟩ by angle θ)
```

**Optimal Number of Iterations:**
θ = arcsin(1/√N)
Iterations = ⌊π/(4θ)⌋ ≈ π√N/4

**Example: N=4 (2 qubits)**
- 1 iteration needed
- Initial amplitude of each state: 1/2
- After oracle: target gets -1/2, others +1/2
- Mean = 0
- After diffusion: target = +1, others = 0 → found!

**Householder Reflection:**
Grover diffusion = 2|s⟩⟨s| - I
This reflects the state about |s⟩ (inversion about mean)

**Comparison Table:**
| Feature | Classical Search | Grover's Algorithm |
|---------|-----------------|-------------------|
| Time complexity | O(N) | O(√N) |
| Space | O(1) | O(n) qubits |
| Type | Sequential | Quantum parallel |
| Speedup | — | Quadratic |
| Best case | O(1) | O(√N) |

---

## 16-Mark Questions & Answers

### Q1. Explain QFT, its Decomposition, and Grover's Algorithm with Optimal Iterations

> **Tanglish Quick Recap:** QFT classical FFT ku quantum version. Ithu periodic signals la hidden pattern kandupidika use aagum. Grover's algorithm database search la quantum speedup kudukku. Rendu algorithms lum superposition use pannum — QFT frequency domain ku map panna, Grover's target state ah amplify panna. Exam la formula + circuit diagram + iteration formula important.

**PART A: Quantum Fourier Transform**

**Definition:**
QFT is a linear transformation on quantum states defined as:
|j⟩ → (1/√N) Σₖ₌₀^(N-1) ωᴺʲᵏ|k⟩
where ω_N = e^(2πi/N)

For N = 2^n, the QFT matrix Fₙ has elements:
(Fₙ)ⱼₖ = (1/√N) e^(2πijk/N)

**QFT for N=2 (Hadamard):**
F₂ = H = (1/√2)[[1,1],[1,-1]]

**QFT for N=4:**
F₄ = (1/2)[[1,1,1,1],[1,i,-1,-i],[1,-1,1,-1],[1,-i,-1,i]]

**Decomposition into Gates:**

The n-qubit QFT can be decomposed as:
```
QFT|j₁j₂...jₙ⟩ = (1/√N) (|0⟩+e^(2πi·0.jₙ)|1⟩)
                          ⊗(|0⟩+e^(2πi·0.jₙ₋₁jₙ)|1⟩)
                          ⊗...
                          ⊗(|0⟩+e^(2πi·0.j₁j₂...jₙ)|1⟩)
```

Phase rotation gate:
Rₖ = [[1, 0], [0, e^(2πi/2^k)]]

**QFT Circuit Diagram:**
```
j₁ ──[H]──[R₂]──[R₃]──...──[Rₙ]──────────────── (SWAP)
j₂ ─────── ●──────────────── [H]──[R₂]──...────  (SWAP)
j₃ ───────────── ●─────────────── ●────── [H]──  (SWAP)
(Followed by bit-reversal SWAP gates)
```

**Gate Count:** O(n²) gates vs O(N log N) for classical FFT — exponential speedup

**PART B: Grover's Algorithm**

**Problem Setup:**
- Database: N = 2^n unsorted items
- Goal: Find x* (marked/target item)
- Oracle: phase flip on target state

**Step-by-Step Algorithm:**

**Step 1: Initialize uniform superposition**
Apply H to all n qubits:
|s⟩ = (1/√N) Σₓ₌₀^(N-1) |x⟩
Amplitude of each state = 1/√N

**Step 2: Apply Oracle**
Oₓ|x⟩ = (-1)^f(x)|x⟩
where f(x*) = 1, f(x) = 0 for x ≠ x*
Effect: amplitude of |x*⟩ becomes -1/√N, others unchanged

**Step 3: Apply Grover Diffusion Operator**
G = 2|s⟩⟨s| - I = H^⊗n(2|0⟩⟨0|-I)H^⊗n

This performs "inversion about mean":
New amplitude αₓ' = 2⟨α⟩ - αₓ where ⟨α⟩ = average amplitude

**Step 4: Derivation of Optimal Iterations**

Let θ = arcsin(1/√N). The state after t iterations:
|ψₜ⟩ = sin((2t+1)θ)|x*⟩ + cos((2t+1)θ)|x⊥⟩

For maximum probability of finding x*, we need:
sin((2t+1)θ) = 1 → (2t+1)θ = π/2 → t = (π/4θ) - 1/2

For large N: θ ≈ 1/√N, so:
**Optimal iterations ≈ π√N/4**

**Numerical Example (N=16):**
θ = arcsin(1/4) ≈ 0.2527 rad
t = π/(4×0.2527) ≈ 3.1 → 3 iterations
Probability of success ≈ sin²(7θ) ≈ 97%

**Grover's Circuit Diagram:**
```
|0⟩^⊗n ─[H^⊗n]─┬──[Oracle O]──[Diffusion G]──┬─ [Measure]
                 │                              │
                 └──── Repeat π√N/4 times ──────┘
```

**Summary of Grover's Key Formulas:**
| Formula | Meaning |
|---------|---------|
| O(√N) | Query complexity |
| θ = arcsin(1/√N) | Rotation angle |
| t ≈ π√N/4 | Optimal iterations |
| G = 2|s⟩⟨s|-I | Diffusion operator |
| P(success) = sin²((2t+1)θ) | Success probability |

---

# CO3: QUANTUM TREE SEARCH

## 2-Mark Questions & Answers

**1. Define quantum tree search.**
Quantum tree search is a quantum problem-solving method that uses superposition to explore multiple branches of a search tree simultaneously, providing speedup over classical depth-first or breadth-first search.

**2. What is heuristic search?**
Heuristic search is a problem-solving strategy that uses an evaluation function (heuristic) to guide the search toward the most promising states, reducing the number of nodes explored.

**3. Define generate-and-test method.**
Generate-and-test is a search method that systematically generates candidate solutions and tests each one against the goal condition; quantum version tests multiple candidates in superposition simultaneously.

---

## 8-Mark Questions & Answers

### Q1. Explain Quantum Tree Search with Example

> **Tanglish Quick Recap:** Classical tree search oru branch at a time explore panna, quantum tree search superposition use pannum so multiple paths same time la check panna mudiyum. Ithu 8-puzzle, maze solving maari problems la faster solution kudukku.

**Classical Tree Search:**
- DFS/BFS: One node at a time
- Time: O(b^d) where b=branching factor, d=depth

**Quantum Tree Search:**
- Uses superposition to explore multiple branches simultaneously
- Grover's oracle marks goal states
- Speedup: O(√(b^d)) using quantum search

**Algorithm:**
1. Encode all possible paths as quantum states
2. Apply Hadamard to create superposition of all paths
3. Apply oracle to mark goal states
4. Apply Grover's diffusion to amplify goal amplitude
5. Measure to get solution path

**Example – 3-Puzzle (Tarrataca's System):**

Initial state: [1,2,_,3] (blank = position 3)
Goal state: [1,2,3,_] (blank = position 4)

**Production System Steps:**
1. Working memory: current puzzle state
2. Production rules: legal tile moves
3. Conflict resolution: pick rule with Grover's amplification
4. Apply rule: move tile into blank

**Quantum Advantage:**
- Classical: may explore dead ends
- Quantum: amplitude of wrong paths cancels (interference)
- Quantum: amplitude of correct path amplified

---

### Q2. Discuss Tarrataca's Quantum Production System

> **Tanglish Quick Recap:** Tarrataca's system classical AI production system ah quantum computing la implement pannum. Rules are quantum states, working memory is quantum register, and conflict resolution uses Grover's search. Ithu 3-puzzle solve panna demonstrate pannaaru.

**Tarrataca's Quantum Production System Components:**

| Component | Classical | Quantum Version |
|-----------|-----------|-----------------|
| Working Memory | Current state | Quantum state vector |
| Production Rules | IF-THEN rules | Unitary operations |
| Conflict Resolution | Random/priority | Grover's algorithm |
| Goal Check | Classical comparison | Quantum oracle |

**System Architecture:**
1. **State Encoding:** Puzzle configuration → quantum state |state⟩
2. **Rule Application:** Each valid move = unitary gate
3. **Superposition:** All applicable rules applied simultaneously
4. **Oracle:** Marks states that match goal
5. **Amplification:** Grover's diffusion boosts goal probability
6. **Measurement:** Collapses to optimal move

**3-Puzzle Example:**
```
Initial: [1, _, 2, 3]   Goal: [1, 2, 3, _]

Possible moves from blank at position 2:
- Move 1 right (swap blank and 2)
- Move 3 up (swap blank and 3) [if applicable]

Quantum: both moves exist in superposition
Oracle marks path leading to goal
Grover's amplifies correct move
```

**Heuristic Quantum Tree Search:**
- Heuristic h(n) = estimated cost to goal
- Combined: f(n) = g(n) + h(n) (like A*)
- Quantum version: encode h values in amplitude phases
- Interference reduces exploration of high-cost paths

---

## 16-Mark Questions & Answers

### Q1. Explain Quantum Tree Search, Heuristic Search, Generate-and-Test, and Tarrataca's Quantum Production System

> **Tanglish Quick Recap:** Problem solving la tree search oru important technique. Classical la one path at a time explore aagum — waste of time. Quantum tree search superposition use pannum, multiple paths simultaneously explore panna. Generate-and-test quantum la parallel testing. Tarrataca's system ithu production system la apply pannaaru. Grover's oracle correct path mark panna, diffusion operator ithu ah amplify panna — oru elegant quantum AI framework.

**PART 1: Classical vs Quantum Problem Solving**

Classical search explores one state at a time. Quantum search uses superposition to represent multiple states simultaneously, with interference to amplify correct solutions.

**PART 2: Generate-and-Test Method**

*Classical Generate-and-Test:*
1. Generate candidate solution
2. Test if it satisfies goal
3. If yes → done; if no → generate next
- Worst case: O(N) tests

*Quantum Generate-and-Test:*
1. Generate ALL candidates in superposition: |s⟩ = (1/√N)Σ|x⟩
2. Test using oracle simultaneously
3. Amplify correct solutions with Grover's
4. Measure → get answer in O(√N) steps

**PART 3: Quantum Tree Search**

**Structure:**
```
Root State
├── Child 1 (move A)
│   ├── Grandchild 1.1
│   └── Grandchild 1.2
└── Child 2 (move B)
    ├── Grandchild 2.1
    └── Grandchild 2.2 ← GOAL

Quantum: all paths explored in superposition
Oracle: marks GOAL state
Grover: amplifies path to GOAL
```

**Quantum Tree Search Algorithm:**
1. Initialize: |ψ₀⟩ = |root⟩
2. Apply H^⊗n for uniform superposition
3. Apply oracle: flip phase of goal nodes
4. Apply Grover diffusion
5. Repeat √(b^d) times
6. Measure → solution path

**Speedup:** O(b^d) → O(√(b^d)) = O(b^(d/2))

**PART 4: Heuristic Quantum Search**

**A*-like Quantum Heuristic:**
f(n) = g(n) + h(n)
- g(n): actual cost from root to n
- h(n): estimated cost from n to goal (admissible: h(n) ≤ h*(n))

In quantum version:
- Encode states with their f-values
- Oracle marks states with f(n) ≤ threshold
- Grover amplifies states below threshold
- Progressively lower threshold → optimal path

**PART 5: Tarrataca's Quantum Production System**

**Architecture:**
```
[Long-term Memory: Production Rules]
         ↓
[Working Memory: Current State as |ψ⟩]
         ↓
[Match: Which rules apply?]
         ↓
[Conflict Resolution: Grover's Algorithm]
         ↓
[Apply winning rule → New state]
         ↓
[Goal Check: Quantum Oracle]
```

**3-Puzzle Implementation:**
States: 4! = 24 configurations, encoded as 5-bit strings
Working memory: superposition of applicable moves
Oracle: detects goal configuration [1,2,3,_]
Conflict resolution: Grover marks best move

**Step-by-step (3-puzzle):**
```
Initial: [1, _, 2, 3]  → encode as |0100⟩
Valid moves: right(2), down(3)
Quantum state: (1/√2)(|move_right⟩ + |move_down⟩)
After 1 Grover iteration:
 If move_right leads to goal: amplified
 Measure: move_right with high probability
New state: [1, 2, _, 3]
Repeat until goal: [1, 2, 3, _]
```

**Summary Table:**
| Method | Classical Complexity | Quantum Complexity | Speedup |
|--------|---------------------|-------------------|---------|
| Linear search | O(N) | O(√N) | Quadratic |
| Tree search | O(b^d) | O(b^(d/2)) | Square root |
| Generate-and-test | O(N) | O(√N) | Quadratic |
| Production system | Exponential | Quantum amplified | Significant |

---

# CO4: QUANTUM COMPUTER MODELS

## 2-Mark Questions & Answers

**1. Define quantum annealing.**
Quantum annealing is an optimization technique that uses quantum fluctuations (tunneling) to find the global minimum of an objective function, similar to simulated annealing but using quantum effects instead of thermal noise.

**2. What is quantum walk?**
Quantum walk is the quantum analogue of a classical random walk on a graph, where a particle evolves according to quantum superposition and interference, allowing faster exploration of the graph compared to classical random walks.

**3. Define quantum cognition.**
Quantum cognition is a framework that applies quantum probability theory to model human cognitive processes such as decision making, where classical probability fails to explain paradoxical human behaviors (e.g., conjunction fallacy, order effects).

---

## 8-Mark Questions & Answers

### Q1. Explain Quantum Computer Models

> **Tanglish Quick Recap:** Quantum computer la classical computer maari transistors illai — qubits use aagum. Different models irukkum: gate model (circuit based), adiabatic model (annealing), measurement-based, topological. Cognitive architecture oru AI framework to explain human reasoning using quantum probabilities.

**General Model of a Quantum Computer:**

Components:
1. **Quantum Register:** Collection of qubits (initial state |0⟩^⊗n)
2. **Quantum Gates:** Unitary operations on qubits
3. **Quantum Memory:** Stores quantum states
4. **Measurement Unit:** Converts quantum to classical bits

**Architecture Diagram:**
```
[Qubit Initialization |0⟩^n]
         ↓
[Quantum Circuit: Gates H, CNOT, T, ...]
         ↓
[Quantum State |ψ⟩]
         ↓
[Measurement] → [Classical Output]
```

**Models of Quantum Computers:**

| Model | Principle | Example |
|-------|-----------|---------|
| Circuit/Gate | Unitary gates on qubits | IBM Quantum |
| Adiabatic | Slow Hamiltonian evolution | D-Wave |
| Measurement-based | Entangled cluster states | Photonic QC |
| Topological | Anyons (error-resistant) | Microsoft |

**Cognitive Architecture (Quantum Cognition):**
- Uses quantum probability for human decision modeling
- Explains paradoxes: conjunction fallacy, disjunction effect
- Unpacking effect: P(A or B) ≠ P(A) + P(B) in quantum
- Decision interference: order of questions affects answers

---

### Q2. Discuss Quantum Annealing and its Applications

> **Tanglish Quick Recap:** Quantum annealing oru optimization method. Classical simulated annealing thermal fluctuations use pannum, aaana quantum annealing quantum tunneling use pannum. Quantum tunneling energy barriers ah jump panna mudiyum — classical la stuck aana local minima ah escape panna mudiyum.

**Principle of Quantum Annealing:**

Objective: Minimize H_problem (problem Hamiltonian)

**Process:**
1. Start with simple Hamiltonian H_initial (easy ground state)
2. Slowly evolve to H_problem
3. Total: H(t) = (1-t/T)H_initial + (t/T)H_problem
4. Quantum fluctuations help escape local minima
5. At t=T: ground state = solution to optimization problem

**Adiabatic Theorem:**
If evolution is slow enough, system stays in ground state.
"Slow enough": evolution time T >> 1/Δ²_min
where Δ_min = minimum energy gap during evolution.

**Quantum Tunneling:**
```
Energy
  │    ___
  │   /   \         Classical: stuck here
  │  / stuck\___/‾‾‾‾ global min
  │ /   │  quantum tunneling →
  └─────────────────── Configuration
```

**Applications:**
- Travelling Salesman Problem
- Portfolio optimization
- Drug discovery (molecular docking)
- Machine learning (training)
- Route optimization (logistics)
- VLSI placement

**Comparison:**
| Feature | Classical Annealing | Quantum Annealing |
|---------|--------------------|--------------------|
| Fluctuations | Thermal | Quantum tunneling |
| Escape mechanism | Random jumps | Tunneling through barriers |
| Speed | Slow | Faster for some problems |
| Hardware | Any computer | D-Wave (superconducting) |

---

## 16-Mark Questions & Answers

### Q1. Explain Quantum Walk, Quantum Annealing, Quantum Cognition, and General Quantum Computer Architecture

> **Tanglish Quick Recap:** Module 3 la 4 important concepts irukkum. Quantum walk classical random walk ku quantum speedup kudukku. Quantum annealing optimization problems ah global minimum kandupidika use aagum. Quantum cognition human decision making explain panna quantum probability use pannum. General quantum computer model — cognitive architecture, representation, execution — ellam oru framework la connect aagum.

**PART 1: Quantum Walk**

**Classical vs Quantum Walk:**
- Classical: particle randomly moves left or right with equal probability
- Quantum: particle exists in superposition of all positions, interferes constructively at destination

**Discrete Quantum Walk on a Line:**
State: |position⟩ ⊗ |coin⟩

Coin operator (Hadamard):
C = H ⊗ I: creates superposition of left/right

Shift operator:
S|Right⟩|x⟩ = |Right⟩|x+1⟩
S|Left⟩|x⟩ = |Left⟩|x-1⟩

**One step:** U = S·(C⊗I)

After t steps:
- Classical: spread = √t (diffusion)
- Quantum: spread = t (ballistic) → quadratically faster!

**Quantum Walk on a Graph:**
```
     1
    / \
   2   3
  / \   \
 4   5   6

Quantum walker: superposition of all paths
Interference: amplifies paths to target node
```

Applications: element distinctness, graph connectivity, spatial search

**PART 2: Quantum Annealing**

**Hamiltonian Evolution:**
H(t) = (1 - s(t))H_transverse + s(t)H_problem
where s(t): 0→1 as t: 0→T

H_transverse = -Σᵢ σᵢˣ (causes quantum tunneling/mixing)
H_problem = -Σᵢ hᵢσᵢᶻ - Σᵢⱼ Jᵢⱼσᵢᶻσⱼᶻ (Ising model — encodes optimization)

**Energy Landscape:**
```
E │   Local    Local
  │   min      min
  │  /\   /\  /
  │ /  \_/  \/  ← Global minimum (solution)
  └──────────────── States
Quantum tunneling bypasses local minima!
```

**Steps for Route Optimization Example:**
1. Encode cities as qubits
2. Distance matrix → J coupling coefficients
3. Constraints → h biases
4. Anneal: quantum fluctuations explore solution space
5. Measure: find optimal route

**PART 3: Quantum Cognition**

**Why Quantum Cognition?**
Classical probability fails to explain:
- Conjunction fallacy: P(A and B) > P(B) in human judgment
- Disjunction effect: decision changes when choices combined
- Order effects: P(A then B) ≠ P(B then A) in survey responses

**Quantum Probability Framework:**
- Events = subspaces of Hilbert space
- States = normalized vectors |ψ⟩
- Probability: P(A) = ||P_A|ψ⟩||² (projection)
- Conjunction: P(A and B) = ||P_B·P_A|ψ⟩||² (order-dependent!)

**Unpacking Effect:**
P(A ∪ B) ≠ P(A) + P(B) due to quantum interference:
P(A ∪ B) = P(A) + P(B) + 2Re(⟨ψ|P_A†P_B|ψ⟩)

**Decision Interference:**
Like two-slit experiment — options interfere
If person "observes" Option A first, then evaluates B → different result than evaluating B directly

**PART 4: General Quantum Computer Model**

**Architecture:**
```
COGNITIVE ARCHITECTURE LAYERS:
┌────────────────────────────────────┐
│ Long-term Memory (Production Rules)│
├────────────────────────────────────┤
│ Working Memory (Quantum Register)  │
├────────────────────────────────────┤
│ Attention/Match (Oracle)           │
├────────────────────────────────────┤
│ Execution (Unitary Gates)          │
├────────────────────────────────────┤
│ Measurement (Output)               │
└────────────────────────────────────┘
```

**Representation:**
- Problem state → quantum state vector |ψ⟩
- Operations → unitary matrices
- Goals → oracle f(x)
- Search space → Hilbert space

**Universal Quantum Computer:**
Requirements:
1. Scalable physical qubits
2. Initialization to |0⟩^n
3. Universal gate set {H, CNOT, T}
4. Long decoherence time
5. Efficient measurement

**Development Libraries:**
| Library | Language | Provider |
|---------|----------|---------|
| Qiskit | Python | IBM |
| Cirq | Python | Google |
| PennyLane | Python | Xanadu |
| Q# | Q# language | Microsoft |
| QuTiP | Python | Open source |

**Summary:**
| Model | Basis | Speedup Area |
|-------|-------|-------------|
| Quantum Walk | Graph traversal | Search, sampling |
| Quantum Annealing | Hamiltonian evolution | Optimization |
| Quantum Cognition | Quantum probability | Decision modeling |
| Universal QC | Gate model | General computation |

---

# CO5: QUANTUM LIBRARIES & APPLICATIONS

## 2-Mark Questions & Answers

**1. What are quantum libraries?**
Quantum libraries are open-source software frameworks (like Qiskit, Cirq, PennyLane) that allow programmers to design, simulate, and run quantum circuits on real quantum hardware or simulators.

**2. Define quantum neural computation.**
Quantum neural computation combines quantum computing with neural networks, using parameterized quantum circuits (variational circuits) as quantum neurons to achieve faster training and higher expressibility than classical neural networks.

---

## 8-Mark Questions & Answers

### Q1. Discuss Open-Source Quantum Libraries and Simulation Tools

> **Tanglish Quick Recap:** Real quantum computers expensive and rare. So researchers quantum simulation software use pannum to test algorithms classical computers la. IBM's Qiskit, Google's Cirq, Xanadu's PennyLane — ithu mella popular libraries. Ithu Python la work panna mudiyum, so learning curve kammiyah irukkum.

**Major Quantum Libraries:**

**1. Qiskit (IBM):**
- Python-based
- Circuit model: QuantumCircuit class
- Backends: IBM Quantum hardware + simulators
- Modules: Terra (circuits), Aer (simulation), Nature, Finance, ML

```python
# Qiskit example
from qiskit import QuantumCircuit, transpile
qc = QuantumCircuit(2)
qc.h(0)           # Hadamard on qubit 0
qc.cx(0, 1)       # CNOT
qc.measure_all()
```

**2. Cirq (Google):**
- Python-based
- Focus on NISQ devices (noisy intermediate-scale quantum)
- Direct gate-level control

**3. PennyLane (Xanadu):**
- Python-based
- Differentiable quantum computing
- Hybrid quantum-classical ML
- Supports backpropagation through quantum circuits

**4. Q# (Microsoft):**
- Dedicated quantum programming language
- Integration with .NET
- Focus on fault-tolerant quantum computing

**Quantum Simulation:**
- State vector simulation: exact, limited to ~30 qubits
- Density matrix simulation: includes noise models
- Tensor network: larger systems, approximate

**Comparison Table:**
| Library | Provider | Strength | Free? |
|---------|----------|---------|-------|
| Qiskit | IBM | Most popular, hardware access | Yes |
| Cirq | Google | NISQ circuits | Yes |
| PennyLane | Xanadu | Quantum ML | Yes |
| Q# | Microsoft | Fault-tolerant algorithms | Yes |
| QuTiP | Community | Open quantum systems | Yes |

---

### Q2. Explain Quantum Neural Networks and Applications

> **Tanglish Quick Recap:** Classical neural network la neurons and weights irukkum. Quantum neural network la qubits as neurons, parameterized quantum gates as weights use aagum. Quantum superposition and entanglement neural network la expressibility increase panna use aagum — fewer parameters la more powerful models create panna mudiyum.

**Quantum Neural Network (QNN) Architecture:**
```
Input → [Encoding Layer] → [Variational Quantum Circuit] → [Measurement] → Output
         (classical→quantum)  (parameterized gates)         (expectation values)
```

**Components:**
1. **Data Encoding:** Classical data → quantum state (angle encoding, amplitude encoding)
2. **Variational Layers:** Parameterized Ry, Rz rotations + CNOT entanglement
3. **Measurement:** Expectation value ⟨Z⟩ → classical output

**Training:**
- Parameters θ optimized using gradient descent
- Quantum backpropagation: parameter shift rule
- ∂L/∂θ = [L(θ+π/2) - L(θ-π/2)] / 2

**Applications of Quantum Computing:**
1. Drug discovery (molecular simulation)
2. Financial portfolio optimization
3. Machine learning (QML)
4. Cryptography (Shor's algorithm)
5. Database search (Grover's algorithm)
6. Logistics optimization (quantum annealing)
7. Quantum reinforcement learning

---

## 16-Mark Questions & Answers

### Q1. Discuss Quantum Libraries, Quantum Neural Computation, and Quantum Applications

> **Tanglish Quick Recap:** Quantum computing practical applications ku quantum libraries use pannanum. Qiskit, Cirq, PennyLane — ithu different use cases ku serve pannum. Quantum neural computation classical deep learning ah quantum speedup kudukku. Quantum reinforcement learning autonomous systems ku better exploration strategies provide pannum. Case studies — maze solving, Grover database search, route optimization — ellam exam ku important.

**PART 1: Quantum Computing Libraries**

**Qiskit Architecture:**
- Terra: Core circuit building
- Aer: High-performance simulation
- Ignis: Error characterization
- Aqua: Algorithms library

**Key Algorithms Available:**
- Grover's search
- Quantum Phase Estimation (QPE)
- Variational Quantum Eigensolver (VQE)
- Quantum Approximate Optimization Algorithm (QAOA)
- Shor's factoring algorithm

**PART 2: Quantum Neural Computation**

**Classical vs Quantum Neural Networks:**
| Feature | Classical NN | Quantum NN |
|---------|-------------|------------|
| Basic unit | Neuron (float) | Qubit |
| Weights | Real numbers | Rotation angles |
| Activation | Sigmoid, ReLU | Measurement |
| State space | Linear in parameters | Exponential (2^n) |
| Parallelism | Limited | Quantum superposition |

**Variational Quantum Circuit (VQC):**
```
|0⟩─[Encode(x)]─[Ry(θ₁)]─[CNOT]─[Ry(θ₃)]─[Measure]→ y
|0⟩─[Encode(x)]─[Ry(θ₂)]─[CNOT]─[Ry(θ₄)]─[Measure]→ y
```

Parameters θ trained by minimizing loss function.

**Quantum Superposition for Neural Encoding:**
Classical: N inputs → N neurons (1:1)
Quantum: n qubits encode 2^n states (exponential capacity)
Example: 10 qubits can represent 1024-dimensional input

**PART 3: Quantum Reinforcement Learning (QRL)**

**Classical RL Problem:**
Agent explores state space to maximize reward.
Large state spaces → slow learning.

**Quantum RL Advantage:**
- Quantum superposition explores multiple states simultaneously
- Grover-based exploration: √N speedup over random exploration
- Quantum policy: parameterized circuit maps states → actions

**QRL for Autonomous Robots:**
```
State |s⟩ → [Quantum Policy Circuit] → [Measure] → Action a
              (parameterized gates)       
              
Reward r observed → Update circuit parameters θ
```

**PART 4: Case Studies**

**Case Study 1: Intelligent Maze Solving**
- Maze = graph; Start and End nodes
- Classical: DFS/BFS explores one path at a time
- Quantum: Superposition of all paths, oracle marks EXIT
- Grover amplifies path to EXIT
- Result: O(√|paths|) vs O(|paths|) classical

**Case Study 2: Database Search with Grover's**
- N=10^6 records, find target
- Classical: 500,000 comparisons average
- Grover's: ~785 iterations (π√N/4)
- Speedup: 637× faster!
- Application: DNA sequence matching, cybersecurity

**Case Study 3: Route Optimization with Quantum Annealing**
- Problem: Minimize total delivery distance (TSP variant)
- Encode: city visits as qubits
- Constraint: each city visited exactly once → penalty terms
- QUBO formulation: minimize x^T Q x
- D-Wave annealer finds near-optimal solution
- Used by: Volkswagen (traffic optimization), logistics companies

**PART 5: Summary of CO5**

```
Quantum Computing Stack:
┌─────────────────────────────────┐
│  Applications                   │
│  (ML, optimization, crypto)     │
├─────────────────────────────────┤
│  Algorithms                     │
│  (Grover, Shor, VQE, QAOA)      │
├─────────────────────────────────┤
│  Libraries                      │
│  (Qiskit, Cirq, PennyLane)      │
├─────────────────────────────────┤
│  Simulation / Hardware          │
│  (State vector / D-Wave / IBM)  │
└─────────────────────────────────┘
```

**Quantum Advantage Summary:**
| Application | Classical | Quantum | Speedup |
|-------------|-----------|---------|---------|
| Database search | O(N) | O(√N) | Quadratic |
| Integer factoring | Exponential | O(n³) (Shor) | Exponential |
| Optimization | Polynomial/Exp | Quantum annealing | Problem-dependent |
| ML training | O(Nd) | O(log N) (some cases) | Exponential |

---

# QUICK REVISION – KEY FORMULAS

| Formula | Meaning |
|---------|---------|
| |ψ⟩ = α|0⟩ + β|1⟩ | Qubit state |
| |α|² + |β|² = 1 | Normalization |
| U†U = I | Unitary condition |
| P(xₖ) = |αₖ|² | Measurement probability |
| ΔxΔp ≥ ℏ/2 | Heisenberg uncertainty |
| T(x₁,x₂,x₃)=(x₁,x₂,(x₁∧x₂)⊕x₃) | Toffoli gate |
| QFT: |j⟩→(1/√N)Σe^(2πijk/N)|k⟩ | QFT definition |
| Grover: t≈π√N/4 iterations | Optimal Grover steps |
| G = 2|s⟩⟨s| - I | Grover diffusion |
| ΔG·ΔK ≥ |⟨[G,K]⟩|/2 | General uncertainty |

---
*All the best for your exam! Nalla padichinga, nalla marks varum!* 🎯
