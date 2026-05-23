# VQE for H₂O with Noise Mitigation

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Qiskit](https://img.shields.io/badge/Qiskit-1.3-blue)](https://qiskit.org/)
[![Python 3.12](https://img.shields.io/badge/Python-3.12-blue)](https://www.python.org/)

This repository implements a **Variational Quantum Eigensolver (VQE)** simulation of the water (H₂O) molecule using the **STO‑3G** minimal basis set. It demonstrates active space reduction, noise modelling (depolarising + thermal relaxation), and zero‑noise extrapolation (ZNE) for error mitigation. The work is intended as a prototype for near‑term quantum chemistry simulations on noisy quantum hardware.

## 🔬 Key Features
- H₂O molecule in STO‑3G basis with **frozen core** (oxygen 1s) and **active space (4 electrons, 4 spatial orbitals)** → **8 qubits** after Jordan‑Wigner mapping.
- **UCCSD** ansatz with Hartree‑Fock initial state.
- **Noiseless PES** for symmetric O–H bond lengths (0.9, 1.0, 1.1 Å).
- **Noise model**: depolarizing error (1‑qubit: 0.1%, 2‑qubit: 1%) + thermal relaxation (T₁ = 50 µs, T₂ = 70 µs).
- **Zero‑noise extrapolation (ZNE)** by scaling depolarizing probabilities (factors 1.0, 1.5, 2.0) and linear extrapolation.
- **Comparison** with exact noiseless VQE energy and full‑space CCSD(T) reference.

## 📊 Results

### Noiseless potential energy surface (active space)
| Bond length (Å) | VQE Energy (Ha) |
|----------------|------------------|
| 0.9            | -6.2609          |
| 1.0            | -6.0907          |
| 1.1            | -5.9241          |

### Noise analysis at equilibrium (1.0 Å)
| Method                   | Energy (Ha) | Error (Ha) |
|--------------------------|-------------|------------|
| Noiseless exact (VQE)    | -6.090664   | –          |
| Noisy raw                | -4.376360   | 1.714304   |
| ZNE (linear extrapolation) | -4.411471 | 1.679193   |

![Energy comparison](energy_comparison_1.0A.png)

The ZNE correction is modest, indicating that more advanced mitigation (e.g., probabilistic error cancellation) would be necessary for practical quantum advantage.

## 🛠️ Requirements
- Python ≥ 3.10
- [Qiskit](https://qiskit.org/) 1.3+
- [Qiskit Nature](https://qiskit.org/ecosystem/nature/) 0.7+
- [Qiskit Aer](https://qiskit.org/ecosystem/aer/) 0.17+
- [PySCF](https://pyscf.org/) 2.13+
- NumPy, SciPy, Matplotlib

## 🚀 Usage

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/vqe-h2o-noise-mitigation.git
   cd vqe-h2o-noise-mitigation
