# S. Eshwar Rao

Final-year ECE student (graduating 2027) at Sarala Birla University, Ranchi. First author of an IEEE paper on sub-nanometer interconnects. I'm looking for an industry R&D role in VLSI design, timing or chip design.

I like finding where a standard model of a chip or a network stops working, building something better, and testing it against an independent estimate or real data. I use AI tools for much of my coding and analysis. The design and the checking are mine, and I say so in each repo.

## What I work on

- *Statistical static timing analysis:* a Cornish-Fisher margin for non-Gaussian delay tails, checked against a saddlepoint estimate (within 0.5% at a 6-sigma-equivalent tail).
- *Chips on open-source flows (OpenLane, SKY130):* two chips submitted to the SCL 0.8 µm shuttle (a 32-bit serial ALU, and a small sparse 7×7 INT8 matrix-vector chip built on the Fano plane, 21 multiplications instead of 49), and a cryogenic switch fabric on an expander topology that is still being prepared for submission.
- *Sparse neural networks:* attention on Ramanujan expander graphs. On CIFAR-10 it reaches 76.6% with 5.5% of a dense CNN's parameters, but pruning at the same size reaches 92.6%, so it trails for now. I report that plainly.
- *Interconnects and heat:* first-author IEEE DICCT 2026 paper, plus a 1D fin-equation model of heat flow in 2D-material growth.

## Repositories

| Repo | What it is |
|---|---|
| [alu32-serial-chip-scl](https://github.com/profibruder-dot/alu32-serial-chip-scl) | 32-bit ALU with a serial interface, submitted to the SCL 0.8 µm shuttle |
| [alu32-serial demo](https://profibruder-dot.github.io/alu32-serial/) | Animated page that follows bits through the ALU, from RTL line to gates to transistors (a simulation, not the fabricated chip) |
| [rtl-timing-xai](https://github.com/profibruder-dot/rtl-timing-xai) | Reproduction of a 2026 preprint on predicting timing slack, on synthetic data |
| [drift_sense_submission_final](https://github.com/profibruder-dot/drift_sense_submission_final) | Classical image matching for a semiconductor hackathon problem |
| [physical-design-interview-placement-book](https://github.com/profibruder-dot/physical-design-interview-placement-book) | Physical design study notes and practice questions (written with AI help) |
| [ai-anc](https://github.com/profibruder-dot/ai-anc) | Hybrid AI noise cancellation for defence communication (SIH26052), with an FPGA filter |

## Tools

Verilog · VHDL · OpenLane · Yosys · Magic · KLayout · SKY130 · Python (AI-assisted) · PyTorch · LaTeX · Linux. Learning Cadence Virtuoso.

## Find me

[Email](mailto:sunkareshwarrao@gmail.com) · [LinkedIn](https://www.linkedin.com/in/s-eshwar-rao-1707203b4/) · [ORCID](https://orcid.org/0009-0003-2831-6103) · [IEEE paper](https://doi.org/10.1109/DICCT69099.2026.11536006) · [Website](https://eshwar-rao-portfolio.vercel.app)
