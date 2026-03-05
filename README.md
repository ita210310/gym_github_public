# gym (article calculations)

This folder contains the computational notebooks and cached data used to generate figures and numerical results for the article “To clean or not to clean: The free‑rider problem in sequentially shared resources”.

## Contents

- `figures_resub_0326V1.ipynb`: main Jupyter notebook (figure generation + numerical scans/simulations). Markdown titles include pointers to the relevant equation labels in the manuscript.
- `wolfram/check_appendix_b.nb`: Wolfram/Mathematica notebook used for the Appendix B analytic basin-boundary derivations (its `CForm` outputs are copied into the Python notebook as `rhoB(rhoA)` branch expressions).
- `dat_*.npy`: cached NumPy arrays written/read by the notebook (included to avoid re-running expensive scans). Current files:
  - `dat_boundary_x02.npy`, `dat_boundary_x05.npy`, `dat_boundary_x05_freq.npy`, `dat_boundary_x08.npy`
  - `dat_x_Wi0.npy`, `dat_x_Wi5.npy`, `dat_x_Wi10.npy`

## How to reproduce

- Open `figures_resub_0326V1.ipynb` in Jupyter and run cells top-to-bottom (Python 3; requires at least `numpy`, `scipy`, `matplotlib`).
- Generated figures are saved to `Figures_resub_0326/`.
- (Optional) Open `wolfram/check_appendix_b.nb` in Mathematica to regenerate and verify the Appendix B symbolic expressions and their solutions used to compute and validate the mixed-state basin boundary.
