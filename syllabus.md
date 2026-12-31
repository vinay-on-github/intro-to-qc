# Introduction to Quantum Computing: 10-week syllabus [DRAFT]
Dr. Ramesh Babu D.R, Dr. Ramya, Prof. Ripu Daman Singh, Prof. Dhananjaya Sharma, Mr. Bhaskar

Dec 31, 2026 · @Vinay

This course takes Computer Science undergraduates from vectors and matrices to designing small quantum algorithms and running them in Qiskit. Linear algebra is taught inside the course, each idea in the week it is first needed.

## Format and outcomes

Each week has one 90-minute lecture and one assignment of about 4 hours, done outside class. The final project needs about 10 further hours per student. Linear algebra takes about 3.7 of the 15 lecture hours, most of it in weeks 1–3.

**Prerequisites:** Python (functions, lists, loops) and school-level trigonometry. No prior linear algebra or physics is needed. Before week 1, students complete a 2-hour worksheet on complex numbers, matrix multiplication and basic NumPy.

By the end of week 10, students can:

- Calculate the state and measurement probabilities of a 1 to 3 qubit circuit by hand
- Turn a Boolean condition into a reversible oracle and clean up its helper qubits
- Explain how interference, phase kickback and the quantum Fourier transform produce an answer
- Implement Deutsch-Jozsa, Bernstein-Vazirani, Grover, phase estimation and QAOA in Qiskit
- Adapt one of these algorithms to a new small problem, run it, and report its qubit count, depth and success rate

## Schedule

| Week | Linear algebra taught | Minutes | Quantum topic | Assignment |
| --- | --- | --- | --- | --- |
| 1 | Complex numbers, vectors, inner product, orthonormal bases | 40 | Qubits and measurement | A1: One-qubit simulator in NumPy |
| 2 | Matrix multiplication, conjugate transpose, unitary matrices | 40 | Gates, phase, interference | A2: Gates and interference |
| 3 | Tensor (Kronecker) products | 35 | Multiple qubits, entanglement | A3: Bell and GHZ states, first hardware run |
| 4 | Permutation matrices, projectors | 20 | Reversible circuits, oracles | A4: Majority oracle |
| 5 | Eigenvalues and eigenvectors | 20 | Phase kickback, Deutsch-Jozsa, Bernstein-Vazirani | A5: Two oracle algorithms |
| 6 | Reflections and rotations in a plane | 15 | Grover’s search | A6: Solve a small puzzle |
| 7 | Roots of unity, change of basis | 20 | Quantum Fourier transform | A7: QFT from scratch |
| 8 | Eigenvalues of a unitary as phases | 15 | Phase estimation, overview of Shor | A8: Phase estimation and factoring 15 |
| 9 | Hermitian matrices, expectation values | 15 | QAOA for Max-Cut | A9: QAOA on a small graph |
| 10 | None | 0 | Noise, hardware, algorithm design | Final project |

## Week-by-week plan

Assignments mix hand calculation, NumPy and Qiskit. The minutes below add up to 90 per lecture.

### Week 1: Vectors and qubits

- **Linear algebra (40 min):** complex numbers (including the form e^(iθ)), column vectors, length, inner product, orthonormal bases
- **Quantum (50 min):** a qubit as a unit vector, Dirac notation, measurement probabilities, qubits versus random bits
- **Assignment A1:** write a one-qubit simulator in NumPy that stores a state, checks its length is 1, and samples measurements. Install Qiskit and reproduce one result.

### Week 2: Matrices and gates

- **Linear algebra (40 min):** matrix-vector and matrix-matrix products, conjugate transpose, why unitary matrices preserve length
- **Quantum (50 min):** X, Z, H, S, T and rotation gates, relative phase, interference, brief use of the Bloch sphere
- **Assignment A2:** show by hand and in Qiskit that H·H = I but H·Z·H = X. Explain which amplitudes cancel.

### Week 3: Tensor products and entanglement

- **Linear algebra (35 min):** tensor products of vectors and matrices, why n qubits need 2ⁿ amplitudes
- **Quantum (55 min):** CNOT, Bell states, how to show a state is entangled, no-cloning
- **Assignment A3:** build Bell and GHZ states, prove a Bell state is not a tensor product, and run one circuit on real hardware. Compare it with the simulator. Supply the hardware code from the Qiskit setup section, because transpilation is not taught until week 10.

### Week 4: Circuits as programs

- **Linear algebra (20 min):** permutation matrices for reversible logic, projectors for measuring part of a system
- **Quantum (70 min):** Toffoli gate, computing a Boolean function reversibly, helper qubits, uncomputation, oracles
- **Assignment A4:** build an oracle for the majority of three bits, using three helper qubits. Test all 8 inputs and confirm that the helpers return to 0. Teleportation from IBM’s notebook is an optional extra.

### Week 5: First quantum algorithms

- **Linear algebra (20 min):** eigenvalues and eigenvectors, worked for X and Z
- **Quantum (70 min):** phase kickback as an eigenvalue effect, Deutsch-Jozsa (and why its advantage disappears against randomised algorithms), Bernstein-Vazirani
- **Assignment A5:** run Deutsch-Jozsa on the majority oracle from A4, which qualifies because majority is balanced. Build a separate CNOT oracle for Bernstein-Vazirani. Then remove the uncomputation from the majority oracle and explain what breaks.
- **Check value:** Deutsch-Jozsa on majority never measures 000. Without uncomputation it does so about 31% of the time.

### Week 6: Grover’s search

- **Linear algebra (15 min):** reflections, and two reflections as one rotation
- **Quantum (75 min):** oracle and diffuser, choosing the iteration count (about π/4 × √(N/M) for M solutions among N candidates), limits of a quadratic speedup
- **Assignment A6:** solve a small constraint puzzle with Grover. Use a puzzle with 1 or 2 solutions among 16 candidates, and count them by brute force first. Plot success rate against iteration count.
- **Check value:** one marked item out of 8 is found about 78%, 95% and 33% of the time after 1, 2 and 3 iterations

### Week 7: Quantum Fourier transform

- **Linear algebra (20 min):** roots of unity, the Fourier matrix as a change of basis
- **Quantum (70 min):** periodic states, the QFT circuit, gate count against the classical FFT, why the output cannot be read directly
- **Assignment A7:** build a 3-qubit QFT from H, controlled-phase and swap gates. Check its matrix against `np.fft.ifft(np.eye(8), norm="ortho")`, taking qubit 2 as the most significant bit. NumPy's `fft` uses the opposite sign and will not match.

### Week 8: Phase estimation and Shor

- **Linear algebra (15 min):** the eigenvalues of a unitary matrix have the form e^(2πiθ)
- **Quantum (75 min):** phase estimation, order finding (continued fractions stated, not derived), how factoring reduces to order finding
- **Assignment A8:** estimate the phase of the T gate, then factor 15 using a supplied modular multiplication circuit.
- **Check values:** the T gate gives θ = 1/8, or 001 with 3 counting qubits. The order of 7 modulo 15 is 4, which yields the factors 3 and 5.

### Week 9: Variational algorithms

- **Linear algebra (15 min):** Hermitian matrices, expectation value as an average of measurements
- **Quantum (75 min):** cost Hamiltonians, QAOA for Max-Cut, the classical optimisation loop, the limited evidence for advantage so far
- **Assignment A9 (short):** run one-layer QAOA on a 4-node ring and compare it with brute force.
- **Check value:** the best average cut with one layer is 3 of the 4 edges, while the true maximum is 4

### Week 10: Hardware and algorithm design

- **Noise and hardware (45 min):** error sources, transpilation, circuit depth, error mitigation versus error correction
- **Design workshop (45 min):** match a new problem to a known algorithm, estimate its cost, and decide whether quantum helps at all
- **Assignment:** revise the project design after the workshop, then finish the project

## Assessment and final project

| Component | Weight | What it tests |
| --- | --- | --- |
| Assignments A1–A9, best 8 count | 40% | Steady practice in maths and Qiskit |
| 45-minute written quiz in week 6 on weeks 1–5, outside lecture time | 20% | Hand calculation and circuit tracing, without a computer |
| Final project, in pairs | 40% | Designing, implementing and evaluating an algorithm |

Project milestones:

1. **Week 6:** choose a partner and a problem
2. **Week 8:** submit a one-page design with the oracle or cost function, qubit estimate and test plan
3. **One week after the last lecture:** submit code, a 3-page report and a 5-minute recorded demo

Suitable projects:

- Grover search for graph colouring on 3–4 nodes
- Simon’s algorithm, which is not covered in lectures
- QAOA for Max-Cut on a weighted 5-node graph, comparing one and two layers
- Quantum random walk on a cycle, compared with a classical walk
- Quantum counting, which combines Grover with phase estimation

Grade the project on a correct design (30%), working and tested code (30%), analysis of noise and resources (25%), and clear explanation (15%).

## Qiskit setup

Use the same package versions for the whole course. The code below ran correctly on Python 3.13 with these versions:

```bash
pip install qiskit==2.6.3 qiskit-aer==0.18.4 qiskit-ibm-runtime==0.53.0
```

This first program builds a Bell state. It should print roughly equal counts of `00` and `11`:

```python
from qiskit import QuantumCircuit
from qiskit.primitives import StatevectorSampler

qc = QuantumCircuit(2)
qc.h(0)
qc.cx(0, 1)
qc.measure_all()

result = StatevectorSampler().run([qc], shots=1000).result()
print(result[0].data.meas.get_counts())
```

Real devices need the circuit transpiled first. This continues the program above on a simulated noisy device, so a few `01` and `10` results should appear:

```python
from qiskit.transpiler import generate_preset_pass_manager
from qiskit_ibm_runtime import SamplerV2
from qiskit_ibm_runtime.fake_provider import FakeManilaV2

backend = FakeManilaV2()
pm = generate_preset_pass_manager(optimization_level=1, backend=backend)
result = SamplerV2(mode=backend).run([pm.run(qc)], shots=1000).result()
print(result[0].data.meas.get_counts())
```

For real hardware, save an IBM account, import `QiskitRuntimeService` and set `backend = QiskitRuntimeService().least_busy(min_num_qubits=2)`. That line has not been tested against a live account.

- **Teleportation (A4) needs Aer.** `StatevectorSampler` rejects circuits that use `if_test`, so use `SamplerV2` from `qiskit_aer.primitives`.
- **Noise without a queue.** The backends in `qiskit_ibm_runtime.fake_provider` imitate real devices locally, for use when hardware is unavailable.
- **Hardware access.** An IBM [Classroom Account](https://ibm.com/quantum/blog/classroom-accounts)

## Readings and sources

| Weeks | Watrous lesson |
| --- | --- |
| 1–2 | 1: Single Systems |
| 3 | 2: Multiple Systems; 3: Quantum Circuits |
| 4 | 4: Entanglement in Action; 6: Quantum Algorithmic Foundations |
| 5 | 5: Quantum Query Algorithms |
| 6 | 8: Grover’s Algorithm |
| 7–8 | 7: Phase Estimation and Factoring |
| 10 | 13: Correcting Quantum Errors (optional) |

- [Understanding Quantum Information and Computation](https://arxiv.org/pdf/2507.11536), John Watrous: free, at advanced undergraduate level or above
- [Introduction to Classical and Quantum Computing](http://www.thomaswong.net/), Thomas Wong: free e-book that assumes only trigonometry and teaches the linear algebra
- [Qiskit in Classrooms: computer science modules](https://quantum.cloud.ibm.com/learning/modules/computer-science), IBM: notebooks on teleportation, Deutsch-Jozsa and Bernstein-Vazirani, useful for A4 and A5. Instructors can request answer keys.

* *Quantum Computation and Quantum Information*, Michael Nielsen and Isaac Chuang (Cambridge University Press): the standard reference, for the instructor and for students who want more depth. Section 2.1 covers linear algebra (weeks 1–5), chapter 4 circuits (weeks 2–4), chapter 5 the Fourier transform, phase estimation and factoring (weeks 7–8), and chapter 6 search (week 6).
* [Quantum approximate optimization algorithm](https://quantum.cloud.ibm.com/docs/en/tutorials/quantum-approximate-optimization-algorithm), IBM: reading for week 9. Use only the small simulator example, because IBM estimates 22 minutes of hardware time for the full tutorial and each student gets 10 a month.
