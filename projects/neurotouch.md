# NeuroTouch

Biologically grounded computational neuroscience, built from single neurons upward.

NeuroTouch is a software-only research and learning project. Its long-term aim is to study how simulated neural networks process sensory, touch-like signals.

A single-neuron model is not a model of a brain or of a touch receptor. See [`docs/equations.md`](docs/equations.md) for every simplification.

---

## ✅ Progress

**Milestone 1: Single-neuron Hodgkin–Huxley model (complete)**

- Single-compartment Hodgkin–Huxley neuron with two independent integrators
- Spike analysis, plots, and a validation test suite
- Neuron Laboratory, an interactive GUI for running and exploring simulations

**Milestone 2: Coupled neurons (initial slice complete)**

- Two Hodgkin–Huxley neurons joined by a directed, spike-triggered exponential conductance synapse
- Model assumptions and limitations are documented in [`docs/architecture.md`](docs/architecture.md) and [`docs/equations.md`](docs/equations.md)

**Milestone 3: Multi-neuron networks (initial slice complete)**

- Multiple Hodgkin–Huxley cells and directed synapses on one shared time grid
- Inputs can be broadcast to all cells or supplied per cell, and multiple synaptic currents into one cell are summed
- Results include per-cell states, spike times, and per-edge synaptic traces

---

## 🛠️ Setup

Requires macOS and Python 3.11+.

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
