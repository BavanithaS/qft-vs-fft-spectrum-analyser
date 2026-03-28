# QFT vs FFT — Spectrum Analyser

A comparative study of the **Fast Fourier Transform (FFT)** and the **Quantum Fourier Transform (QFT)** applied to the same composite signal, implemented in Python using NumPy and Qiskit.

## What this notebook covers

- Generating a composite signal with three frequency components (5 Hz, 12 Hz, 30 Hz) and additive noise
- Computing the classical FFT spectrum using NumPy
- Building a QFT circuit from scratch using Qiskit (Hadamard gates, controlled-phase rotations, bit-reversal SWAP)
- Applying the QFT to the same signal via statevector simulation
- Side-by-side comparison of both spectra
- Asymptotic complexity analysis: O(N log N) vs O((log N)²)

## Key insight

The FFT and QFT compute the same mathematical transform. The difference is not *what* they compute but *how efficiently* — and critically, *what you can do with the output*. The QFT's exponential gate-count advantage is only useful as a subroutine inside larger quantum algorithms (Shor's algorithm, Quantum Phase Estimation) where full readout of the spectrum is not required.

## Connection to the wave packet project

The position-momentum duality in [quantum wave packet simulation](https://github.com/BavanithaS/quantum_wavepacket) is governed by the same Fourier transform that underpins both the FFT and QFT. This project explores that connection from the computational side.

## Requirements

```bash
pip install numpy matplotlib qiskit qiskit-aer
```

## References

- Nielsen & Chuang, *Quantum Computation and Quantum Information*, Ch. 5
- Qiskit Textbook — Quantum Fourier Transform
- Cooley & Tukey (1965) — original FFT algorithm
- Shor (1994) — polynomial-time factoring via QFT
