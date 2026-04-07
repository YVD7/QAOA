# QAOA




# 🚀 Optimizing Scheduling Problems using QAOA

This project demonstrates how to solve a simple scheduling (resource allocation) problem using the **Quantum Approximate Optimization Algorithm (QAOA)**. It also compares the quantum solution with classical approaches like brute force.

---

## 📌 Problem Statement

We aim to assign **3 tasks to 2 workers** such that:

- Workload is **balanced**
- Conflicts are **minimized**

---

## 🧠 Key Concepts

- Combinatorial Optimization
- QUBO (Quadratic Unconstrained Binary Optimization)
- Quantum Circuits & Qubits
- QAOA (Hybrid Quantum-Classical Algorithm)
- Classical Baseline (Brute Force)

---

## 🔢 QUBO Formulation

Each task is represented using binary variables:

- `0` → Worker 1
- `1` → Worker 2

Cost function (to ensure balance):

Cost = (x1 + x2 + x3 - 1.5)^2

Expanded QUBO:

- Linear terms: -2(x1 + x2 + x3)
- Quadratic terms: 2(x1x2 + x2x3 + x1x3)

---

## ⚛️ QAOA Implementation

We implement QAOA using:

- Qiskit
- PennyLane
- Cirq (optional extension)

Steps:

1. Convert QUBO → Ising Hamiltonian
2. Build parameterized quantum circuit
3. Apply cost & mixer operators
4. Optimize parameters using classical optimizer
5. Measure output bitstrings

---

## 🖥️ Classical Baseline

A brute-force approach is used to:

- Evaluate all possible assignments
- Find the exact optimal solution

---

## 📊 Results

| Method    | Output Bitstring | Interpretation           |
| --------- | ---------------- | ------------------------ |
| QAOA      | 101              | Balanced task assignment |
| Classical | 101              | Optimal solution         |

---

## 📦 Project Structure



├── qiskit_implementation.py

├── pennylane_implementation.py

├── cirq_implementation.py

├── classical_solution.py

├── README.md
