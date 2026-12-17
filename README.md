# Alpha Decay as Quantum Tunnelling: Schrödinger and Klein–Gordon

A self-initiated curiosity project: alpha decay of six even-even nuclei as tunnelling through a Coulomb barrier, a relativistic (Klein–Gordon) correction, and a check of WKB against an exact numerical solution.

![toy decay](results/alpha_decay_toy.gif)

**Report:** [`report.pdf`](report.pdf) · **Handwritten derivations:** [`alpha_decay_hwnotes.pdf`](alpha_decay_hwnotes.pdf) (download; GitHub may not preview PDFs)

## Background
A Floathead Physics video showed alpha decay as tunnelling. After a learning internship on relativistic quantum mechanics I wanted to compute it myself. The alpha has spin 0, so the relativistic equation is Klein–Gordon, not Dirac. Along the way I learned WKB and how to repair it at a turning point with Airy functions.

## Results (for this model only)
One correction factor `P_α`, the same for all six isotopes, fitted against the radius parameter `r0`:

| r0 (fm) | 1.0 | 1.1 | 1.2 | 1.3 | 1.4 |
|---|---|---|---|---|---|
| P_α | 70 | 2.8 | 0.13 | 0.0074 | 0.00047 |
| rms misfit (decades) | 0.66 | 0.60 | 0.56 | 0.52 | 0.50 |

- A common factor shifts all half-lives together but cannot fix isotope-to-isotope errors, so the remaining misfit shows how good the model's trend is.
- Order-of-magnitude check only: Mohr (arXiv:nucl-th/0602008) finds effective preformation factors of ~8% for even-even heavy α emitters and ~3–4% for Po-212, with a different potential.
- Klein–Gordon shortens the half-life by 1.7–4.8%, far less than the uncertainty from `r0` and `P_α`.
- WKB `e^(-2G)` is about half the exact tunnelling probability; the error comes mainly from the sudden jump in the potential at the nuclear edge and is absorbed into `P_α`.

## Running
`numpy`, `scipy`, `matplotlib`, `pillow`. Run all cells of `alpha_decay_tunnelling.ipynb` (~15 s). Plots, tables and the GIF are saved to `results/`.

## Scope
Even-even ground-state decays only (`l = 0`), square well, no shell effects or realistic nuclear potential, Dirac not included. Decay data approximate; check against NNDC.

## Acknowledgements
Idea from a Floathead Physics video. Derivations worked through with an AI assistant as a tutor and by hand; code written with AI assistance and checked against exact solutions.
