
---

## Architecture

Python (analysis layer)
    ↓
Q# (quantum circuit layer)
    ↓
Probability distribution
    ↓
Correlation extraction

---

## Installation

```bash
python -m venv qsharp-env
source qsharp-env/bin/activate
pip install qsharp numpy
python main.py >>>>>>>>>>>>>>>>



# Bloomberg Quantum Market Simulator

Hybrid Python + Microsoft Q# implementation of a 4-qubit macro market model.

## Model Structure

Qubits represent:

- SP500 (systemic equity risk)
- Nasdaq (tech beta)
- FTSE (global spillover)
- US Rates (discount factor)

Entanglement encodes macro correlations.

## Features

- Volatility amplitude encoding
- Multi-factor entanglement
- Monte Carlo quantum sampling
- Classical correlation extraction

Built using:
- Microsoft Q#
- Python
- NumPy
- ______________________________________________________________________new

# Bloomberg Quantum Market Simulator

Hybrid Python + Microsoft Q# implementation of a 4-qubit macro market model.

This project demonstrates how quantum circuits can encode multi-factor
financial market structure using amplitude encoding and entanglement.

---

## Model Overview

Each qubit represents a systemic market factor:

| Qubit | Market Factor | Interpretation |
|-------|--------------|---------------|
| q0 | S&P 500 | Broad US equity risk |
| q1 | Nasdaq | Technology / growth beta |
| q2 | FTSE 100 | International spillover |
| q3 | US 10Y Rates | Interest rate / discount factor |

Volatility is encoded via Y-rotations:

Ry(2 × volatility)

Entanglement structure models macro correlations:

- SP500 → Nasdaq
- SP500 → FTSE
- Rates → Nasdaq

---

## Features

- Volatility amplitude encoding
- Multi-factor entanglement topology
- 4-qubit systemic market state
- Monte Carlo quantum sampling
- Classical correlation extraction (NumPy)
- Hybrid quantum-classical workflow

---

## Example Output
- === 4-Qubit Macro Market Simulation ===

State Distribution:
(Zero, Zero, Zero, Zero) → 414
...

Correlations:
SP–NDX: 0.243
SP–FTSE: 0.748
RATE–NDX: 0.223
