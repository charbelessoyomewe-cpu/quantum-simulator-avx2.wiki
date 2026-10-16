Welcome to the quantum-simulator-avx2 wiki!
# quantum-simulator-avx2
A quantum simulator written in C that uses AVX2 SIMD instructions to accelerate quantum gate operations.

# AVX2 Quantum Simulator

A small quantum state-vector simulator written in C. It uses AVX2 SIMD instructions to process quantum amplitudes in parallel when applying gates.

## Features

- Represents a quantum state as a vector of complex amplitudes.
- Includes Hadamard (`H`) and Pauli-X (`X`) gate definitions.
- Applies a gate to a selected qubit.
- Uses AVX2 intrinsics to accelerate parts of the state update.

## Requirements

- A C compiler with AVX2 support, such as GCC.
- A processor that supports AVX2.
- The math library (`libm`).

## Build

With GCC:

```bash
gcc -O2 -mavx2 mainquant.c -o quantum_simulator -lm
```

On Windows with GCC:

```bash
gcc -O2 -mavx2 mainquant.c -o quantum_simulator.exe -lm
```

## Run

Start the program and enter the number of qubits when prompted:

```bash
./quantum_simulator
```

On Windows:

```bash
quantum_simulator.exe
```

The current test program starts in the all-zero state, applies a Hadamard gate to each qubit, and prints some of the resulting amplitudes and the execution time.

## How it works

For `n` qubits, the simulator stores `2^n` complex amplitudes. A quantum gate updates the amplitudes associated with the selected qubit. AVX2 instructions can operate on multiple values at once.

The full state vector requires memory proportional to `2^n`, so memory use grows quickly as the number of qubits increases.

## Notes

- The executable requires an AVX2-capable processor.
- This is an experimental learning project. Please verify results for your use case before relying on them.
- Contributions, bug reports, and suggestions are welcome.
