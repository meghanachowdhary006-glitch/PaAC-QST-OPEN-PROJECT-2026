# Appendix: Mathematical Summary of Results

This appendix summarizes the key mathematical definitions and numerical results obtained throughout the project.

## Definitions

### Fidelity ($F$)
The fidelity between two quantum states $\rho$ and $\sigma$ is defined as:
$$
F(\rho, \sigma) = \left( \text{Tr} \sqrt{\sqrt{\rho} \sigma \sqrt{\rho}} \right)^2
$$
For pure states $|\psi\rangle$ and $|\phi\rangle$, this simplifies to:
$$
F(|\psi\rangle, |\phi\rangle) = |\langle\psi|\phi\rangle|^2
$$

### Trace Distance ($D$)
The trace distance is a metric on the space of density matrices, defined as:
$$
D(\rho, \sigma) = \frac{1}{2} \text{Tr} |\rho - \sigma|
$$
where $|A| = \sqrt{A^\dagger A}$.

## Scalability Analysis (Assignment 3)

We analyzed the scalability of our hardware-efficient ansatz for $N \in \{2, 3, 4\}$ qubits.

| N Qubits | Mean Runtime (s) | Mean Fidelity |
| :--- | :--- | :--- |
| **2** | 0.19 | 0.77 |
| **3** | 0.37 | 0.67 |
| **4** | 0.74 | 0.47 |

**Observation**: Fidelity decreases significantly as the system size increases, suggesting the need for deeper circuits or more expressive ansätze to capture the complexity of random pure states in larger Hilbert spaces. Runtime scales approximately linearly with the Hilbert space dimension ($2^N$).

## Ablation Study (Assignment 3)

We investigated the effect of circuit depth (number of layers) on reconstruction fidelity for $N=3$.

| Layers | Mean Fidelity |
| :--- | :--- |
| **1** | ~0.50 |
| **2** | ~0.67 |
| **3** | ~0.70 |
| **4** | ~0.72 |

**Conclusion**: Increasing the number of layers improves fidelity, but with diminishing returns. A depth of 2-3 layers provides a good trade-off between accuracy and computational cost for small systems.
