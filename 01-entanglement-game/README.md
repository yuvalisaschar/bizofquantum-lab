# 01: The game that entanglement wins

Two players who can't communicate win the CHSH game at most 75% of the time on average without entanglement. I played it with entangled qubits, on a simulator and on a real IBM quantum computer.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yuvalisaschar/bizofquantum-lab/blob/main/01-entanglement-game/entanglement_game.ipynb)

[Notebook](entanglement_game.ipynb) · [Lab page](https://bizofquantum.com/lab/01) · [Essay](https://bizofquantum.com/essays/03)

## Results (December 25, 2026)

| Where | Rounds won, out of 4,000 | Win rate |
|---|---|---|
| Best possible without entanglement | | 75% |
| Perfect simulator | 3,397 | 84.93% |
| Simulator with noise (`FakeFez`) | 3,362 | 84.05% |
| **Real chip (`ibm_kingston`)** | **3,398** | **84.95%** |
| Highest possible with entanglement, in theory | | 85.36% |

Counts from the real chip, 1,000 rounds for each pair of questions, with no error mitigation switched on:

| Questions | 00 | 01 | 10 | 11 | Won |
|---|---|---|---|---|---|
| X X | 448 | 64 | 73 | 415 | 863 |
| X Y | 430 | 79 | 65 | 426 | 856 |
| Y X | 433 | 71 | 82 | 414 | 847 |
| Y Y | 83 | 408 | 424 | 85 | 832 |

This is not a strict Bell test: both qubits are on one chip, and the questions were not drawn at random each round. The notebook explains what the result does and doesn't show.

## From my circuit to the chip's gates

The chip has no Hadamard or CNOT gate of its own. This is how the first circuit was translated:

![The circuit as written, and the same circuit in the chip's own gates, grouped by the gate each group stands for](circuit-translation.png)

## Running it

The simulator parts run for free in Google Colab, with nothing to install on your computer. The real-chip part needs a free IBM Quantum account and an API key, saved in Colab under Secrets as `IBM_KEY`.

Versions used: Python 3.13, qiskit 2.6.3, qiskit-ibm-runtime 0.53.0, qiskit-aer 0.18.4.
