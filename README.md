# Quantum Programming with IBM Qiskit

A comprehensive guide to quantum computing and programming using IBM's Qiskit framework.

## Table of Contents

- [Introduction](#introduction)
- [What is Quantum Computing?](#what-is-quantum-computing)
- [Getting Started with Qiskit](#getting-started-with-qiskit)
- [Basic Concepts](#basic-concepts)
- [Code Examples](#code-examples)
- [Advanced Topics](#advanced-topics)
- [Resources](#resources)

## Introduction

Quantum computing leverages the principles of quantum mechanics to process information in fundamentally different ways than classical computers. IBM Qiskit is an open-source quantum computing framework that allows developers to create, simulate, and run quantum programs on real quantum hardware.

## What is Quantum Computing?

Quantum computers use quantum bits (qubits) instead of classical bits. While classical bits can only be in states 0 or 1, qubits can exist in superposition states, representing both 0 and 1 simultaneously until measured. This, combined with quantum entanglement, enables quantum computers to solve certain problems exponentially faster than classical computers.

### Key Quantum Concepts

- **Superposition**: A qubit can be in a combination of |0⟩ and |1⟩ states
- **Entanglement**: Qubits can be correlated in ways impossible for classical bits
- **Interference**: Quantum algorithms use interference to amplify correct answers
- **Measurement**: Observing a qubit collapses it to either |0⟩ or |1⟩

## Getting Started with Qiskit

### Installation

```bash
pip install qiskit
pip install qiskit-aer  # For simulation
pip install qiskit-ibm-runtime  # For IBM Quantum hardware access
```

### Verify Installation

```python
import qiskit

print(f"Qiskit version: {qiskit.__version__}")
```

## Basic Concepts

### Quantum Gates

Quantum gates are the building blocks of quantum circuits. Common gates include:

- **X Gate**: Quantum NOT gate (bit flip)
- **H Gate**: Hadamard gate (creates superposition)
- **CNOT Gate**: Controlled-NOT (creates entanglement)
- **Z Gate**: Phase flip gate
- **Y Gate**: Combination of X and Z gates

## Code Examples

### Example 1: Creating Your First Quantum Circuit

```python
from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator
from qiskit.visualization import plot_histogram
import matplotlib.pyplot as plt

# Create a quantum circuit with 2 qubits and 2 classical bits
qc = QuantumCircuit(2, 2)

# Apply Hadamard gate to qubit 0
qc.h(0)

# Apply CNOT gate with qubit 0 as control and qubit 1 as target
qc.cx(0, 1)

# Measure both qubits
qc.measure([0, 1], [0, 1])

# Draw the circuit
print(qc.draw())

# Simulate the circuit
simulator = AerSimulator()
compiled_circuit = transpile(qc, simulator)
result = simulator.run(compiled_circuit, shots=1000).result()
counts = result.get_counts()

print(f"\nMeasurement results: {counts}")
```

**Output**: This creates a Bell state, one of the simplest examples of quantum entanglement. You'll see results showing only `00` and `11`, never `01` or `10`.

### Example 2: Quantum Superposition

```python
from qiskit import QuantumCircuit
from qiskit_aer import AerSimulator

# Create a circuit with 1 qubit
qc = QuantumCircuit(1, 1)

# Put qubit in superposition
qc.h(0)

# Measure the qubit
qc.measure(0, 0)

print(qc.draw())

# Run simulation
simulator = AerSimulator()
result = simulator.run(qc, shots=1000).result()
counts = result.get_counts()

print(f"Results: {counts}")
# Expected: roughly 50% '0' and 50% '1'
```

### Example 3: Quantum Teleportation

```python
from qiskit import QuantumCircuit, ClassicalRegister, QuantumRegister

# Create quantum and classical registers
qr = QuantumRegister(3, 'q')
cr = ClassicalRegister(3, 'c')
qc = QuantumCircuit(qr, cr)

# Prepare the state to teleport (example: |1⟩)
qc.x(0)

qc.barrier()

# Create entanglement between qubits 1 and 2
qc.h(1)
qc.cx(1, 2)

qc.barrier()

# Bell measurement
qc.cx(0, 1)
qc.h(0)

# Measure qubits 0 and 1
qc.measure([0, 1], [0, 1])

qc.barrier()

# Apply corrections based on measurement results
qc.cx(1, 2)
qc.cz(0, 2)

# Measure the teleported qubit
qc.measure(2, 2)

print(qc.draw())
```

### Example 4: Quantum Fourier Transform (QFT)

```python
from qiskit import QuantumCircuit
import numpy as np

def qft(n):
    """Creates a QFT circuit for n qubits"""
    qc = QuantumCircuit(n)
    
    for j in range(n):
        qc.h(j)
        for k in range(j+1, n):
            qc.cp(np.pi/2**(k-j), k, j)
    
    # Swap qubits to reverse order
    for i in range(n//2):
        qc.swap(i, n-i-1)
    
    return qc

# Create a 3-qubit QFT
qft_circuit = qft(3)
print(qft_circuit.draw())
```

### Example 5: Grover's Algorithm (Database Search)

```python
from qiskit import QuantumCircuit
from qiskit_aer import AerSimulator
import numpy as np

def grover_oracle(marked_states):
    """Creates oracle for Grover's algorithm"""
    n = len(marked_states[0])
    qc = QuantumCircuit(n)
    
    for target in marked_states:
        # Flip the phase of the target state
        rev_target = target[::-1]
        
        # Apply X gates to qubits that are 0 in target
        for i, bit in enumerate(rev_target):
            if bit == '0':
                qc.x(i)
        
        # Multi-controlled Z gate
        qc.h(n-1)
        qc.mcx(list(range(n-1)), n-1)
        qc.h(n-1)
        
        # Undo X gates
        for i, bit in enumerate(rev_target):
            if bit == '0':
                qc.x(i)
    
    return qc

def grover_diffusion(n):
    """Creates diffusion operator for Grover's algorithm"""
    qc = QuantumCircuit(n)
    
    # Apply H gates
    qc.h(range(n))
    
    # Apply X gates
    qc.x(range(n))
    
    # Multi-controlled Z
    qc.h(n-1)
    qc.mcx(list(range(n-1)), n-1)
    qc.h(n-1)
    
    # Apply X gates
    qc.x(range(n))
    
    # Apply H gates
    qc.h(range(n))
    
    return qc

# Example: Search for '11' in 2-qubit space
n = 2
marked = ['11']

qc = QuantumCircuit(n, n)

# Initialize superposition
qc.h(range(n))

# Apply Grover iteration (1 iteration optimal for 4 states)
qc.compose(grover_oracle(marked), inplace=True)
qc.compose(grover_diffusion(n), inplace=True)

# Measure
qc.measure(range(n), range(n))

print(qc.draw())

# Simulate
simulator = AerSimulator()
result = simulator.run(qc, shots=1000).result()
counts = result.get_counts()
print(f"\nResults: {counts}")
```

### Example 6: Quantum Phase Estimation

```python
from qiskit import QuantumCircuit
import numpy as np

def qpe_circuit(n_counting, theta):
    """
    Quantum Phase Estimation circuit
    n_counting: number of counting qubits
    theta: phase to estimate (eigenvalue = e^(2πi*theta))
    """
    n_total = n_counting + 1
    qc = QuantumCircuit(n_total, n_counting)
    
    # Initialize eigenstate |1⟩
    qc.x(n_total - 1)
    
    # Hadamard on counting qubits
    for i in range(n_counting):
        qc.h(i)
    
    # Controlled unitary operations
    for i in range(n_counting):
        repetitions = 2**i
        for _ in range(repetitions):
            qc.cp(2 * np.pi * theta, i, n_total - 1)
    
    # Inverse QFT on counting qubits
    qc.compose(qft(n_counting).inverse(), range(n_counting), inplace=True)
    
    # Measure counting qubits
    qc.measure(range(n_counting), range(n_counting))
    
    return qc

# Example: Estimate phase theta = 0.25
phase = 0.25
qpe = qpe_circuit(3, phase)
print(qpe.draw())
```

### Example 7: Variational Quantum Eigensolver (VQE)

```python
from qiskit import QuantumCircuit
from qiskit.circuit import Parameter

def create_ansatz(n_qubits, depth):
    """Create a parameterized quantum circuit for VQE"""
    qc = QuantumCircuit(n_qubits)
    
    params = []
    
    for d in range(depth):
        # Rotation layer
        for i in range(n_qubits):
            theta = Parameter(f'θ_{d}_{i}')
            params.append(theta)
            qc.ry(theta, i)
        
        # Entanglement layer
        for i in range(n_qubits - 1):
            qc.cx(i, i + 1)
        
        if n_qubits > 2:
            qc.cx(n_qubits - 1, 0)
    
    return qc, params

# Example: 2-qubit VQE ansatz
ansatz, parameters = create_ansatz(2, 2)
print(ansatz.draw())
print(f"\nParameters: {[str(p) for p in parameters]}")
```

### Example 8: Running on IBM Quantum Hardware

```python
from qiskit_ibm_runtime import QiskitRuntimeService
from qiskit import QuantumCircuit, transpile

# Save your IBM Quantum account (first time only)
# QiskitRuntimeService.save_account(channel="ibm_quantum", token="YOUR_TOKEN_HERE")

# Load account
service = QiskitRuntimeService(channel="ibm_quantum")

# Create a simple circuit
qc = QuantumCircuit(2, 2)
qc.h(0)
qc.cx(0, 1)
qc.measure([0, 1], [0, 1])

# Get the least busy backend
backend = service.least_busy(operational=True, simulator=False)
print(f"Using backend: {backend.name}")

# Transpile for the backend
transpiled_qc = transpile(qc, backend)

# Run on real quantum hardware
job = backend.run(transpiled_qc, shots=1024)
print(f"Job ID: {job.job_id()}")

# Get results (may take time in queue)
result = job.result()
counts = result.get_counts()
print(f"Results: {counts}")
```

## Advanced Topics

### Quantum Error Correction

Quantum computers are susceptible to errors from decoherence and noise. Quantum error correction codes protect quantum information:

```python
from qiskit import QuantumCircuit

def bit_flip_code():
    """3-qubit bit flip code"""
    qc = QuantumCircuit(3, 1)
    
    # Encode: |ψ⟩ → |ψψψ⟩
    qc.cx(0, 1)
    qc.cx(0, 2)
    
    qc.barrier()
    
    # Error detection and correction
    qc.cx(0, 1)
    qc.cx(0, 2)
    qc.ccx(1, 2, 0)
    
    return qc

print(bit_flip_code().draw())
```

### Quantum Machine Learning

```python
from qiskit.circuit.library import ZZFeatureMap, RealAmplitudes

# Feature map for encoding classical data
feature_map = ZZFeatureMap(feature_dimension=2, reps=2)

# Variational form
var_form = RealAmplitudes(num_qubits=2, reps=3)

# Combine for quantum ML circuit
qc = QuantumCircuit(2)
qc.compose(feature_map, inplace=True)
qc.compose(var_form, inplace=True)

print(qc.draw())
```

### Hamiltonian Simulation

```python
from qiskit.quantum_info import SparsePauliOp

# Define a Hamiltonian (example: Heisenberg model)
hamiltonian = SparsePauliOp.from_list([
    ("XX", 1.0),
    ("YY", 1.0),
    ("ZZ", 1.0)
])

print(f"Hamiltonian: {hamiltonian}")
```

## Best Practices

1. **Start with simulation** before running on real hardware
2. **Use transpilation** to optimize circuits for specific backends
3. **Minimize circuit depth** to reduce decoherence effects
4. **Apply error mitigation** techniques for real hardware
5. **Batch jobs** when possible to reduce queue time

## Common Pitfalls

- **Forgetting measurements**: Quantum circuits need measurements to extract classical information
- **Incorrect qubit ordering**: Qiskit uses little-endian ordering
- **Not transpiling**: Circuits must be transpiled to match hardware constraints
- **Ignoring noise**: Real quantum computers have significant noise

## Resources

### Official Documentation
- [Qiskit Documentation](https://qiskit.org/documentation/)
- [Qiskit Textbook](https://qiskit.org/learn)
- [IBM Quantum Experience](https://quantum-computing.ibm.com/)

### Learning Resources
- [Qiskit YouTube Channel](https://www.youtube.com/c/qiskit)
- [Qiskit Community](https://qiskit.org/community)
- [Quantum Computing Stack Exchange](https://quantumcomputing.stackexchange.com/)

### Research Papers
- Nielsen & Chuang: "Quantum Computation and Quantum Information"
- Preskill's Lecture Notes on Quantum Computation

## Contributing

Feel free to contribute examples, corrections, or improvements to this guide!

## License

This guide is provided for educational purposes. Qiskit is licensed under Apache 2.0.

---

**Last Updated**: February 2026

**Author**: Majd Machlouch

For questions or suggestions, please open an issue or submit a pull request.
