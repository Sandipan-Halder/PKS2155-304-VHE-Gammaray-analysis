# VHE gamma-ray spectral analysis of PKS 2155-304 (flare 2006 and steady state 2008)

1D spectral analysis of the blazar PKS 2155-304 with public H.E.S.S. data, carried out with
Gammapy v2.1 as part of a lab course 613 (Praktikum) on very-high-energy (VHE) gamma-ray astronomy
at Ruhr-Universität Bochum, Dec 2026.

Authors: Sandipan Halder

## Contents

| Notebook | Task |
|---|---|
| `01_task1_data_reduction.ipynb` | Data selection, counts maps, ON/OFF regions, safe energy thresholds, per-run reduction and stacking, Li & Ma significance, excess and significance vs. livetime |
| `02_task2_flare_state_fits.ipynb` | Flare: PL, LP and ECPL fits × EBL absorption, model comparison (likelihood-ratio test, AIC), residuals, physical interpretation |
| `02b_task2_binning_study.ipynb` | Flare fits repeated with 5, 8, 10 and 15 reconstructed-energy bins per decade; robustness of the conclusions |
| `03_task3_steady_state_fits.ipynb` | Steady state: same fits, model choice, simulation of the exposure needed to detect curvature |
| `04_task4_sed_both_states.ipynb` | Flux points and SED of both states (observed and EBL-corrected), comparison of the states, luminosity, size of the emitting region |
| `05_task5_ebl_constraint.ipynb` | Profile likelihood of the EBL normalisation with PL, ECPL and LP intrinsic spectra |

Folders:

- `figures/`: all figures (PDF), numbered in the order they are produced (01–09 and 11–13, plus 10b for the binning study).
- `models/`: best-fit models of Tasks 2 and 3 (YAML) with their covariance matrices.
- `datasets/`: reduced, stacked ON/OFF datasets per state. Created by notebook 01 (not included if absent).

## Data

The analysis uses the H.E.S.S. DL3 public test data release 1 (DR1), shipped with the Gammapy
datasets (`$GAMMAPY_DATA/hess-dl3-dr1`). The raw data are not included here.

This work made use of data from the H.E.S.S. DL3 public test data release 1
(HESS DL3 DR1, H.E.S.S. collaboration, 2018).

## Requirements

- Python 3.12, Gammapy 2.1 (with astropy, regions, scipy, matplotlib, iminuit) and JupyterLab.
- The environment used is given in `environment.yml`:

  ```bash
  conda env create -f environment.yml
  conda activate vhe-praktikum
  ```

- The Gammapy datasets must be downloaded (see the Gammapy documentation,
  `gammapy download datasets`) and the environment variable `GAMMAPY_DATA` set to their location.

## How to run

1. Open a terminal **in this folder** and start JupyterLab from here:

   ```bash
   jupyter lab
   ```

   All paths are relative to this folder (`Path.cwd()`), so the folder may have any name
   and location.

2. Run the notebooks in order: **01 → 02 → 02b → 03 → 04 → 05**
   (Kernel → Restart Kernel and Run All Cells).
   Notebook 01 writes `datasets/`, notebooks 02 and 03 write `models/`; later notebooks read them.

## Main analysis choices

- ON region radius 0.11° (H.E.S.S. standard cuts, checked against the PSF), reflected-region background, exclusion radius 0.3°.
- Safe energy range per run: effective area above 10 % of its maximum **and** energy bias below 10 %.
- Reconstructed energy 0.1–10 TeV with 10 bins per decade; true energy 0.05–50 TeV with 20 bins per decade.
- Fit statistic WStat; EBL absorption from Saldaña-Lopez et al. (2021) at z = 0.116, normalisation fixed to 1 except in Task 5.

## Notes

- The stacked datasets are stored in the OGIP format, which does not restore the livetime metadata;
  `info_dict()["livetime"]` therefore reads NaN after loading. The exposure used in the fits is stored correctly.
- Overflow warnings during some fits come from trial steps of the minimiser; final results are checked for convergence.

## References

- Li, T.-P. & Ma, Y.-Q. 1983, ApJ 272, 317
- H.E.S.S. collaboration 2018, H.E.S.S. DL3 DR1 release notes, arXiv:1810.04516
- Berge, D., Funk, S. & Hinton, J. 2007, A&A 466, 1219
- Aharonian, F. et al. (H.E.S.S.) 2006, A&A 457, 899, arXiv:astro-ph/0607333 (Crab Nebula)
- Aharonian, F. et al. (H.E.S.S.) 2007, ApJ 664, L71, arXiv:0706.0797 (PKS 2155-304, July 2006 outburst)
- Aharonian, F. et al. (H.E.S.S.) 2009a, A&A 502, 749, arXiv:0906.2002 (PKS 2155-304, flare spectra)
- Aharonian, F. et al. (H.E.S.S. & Fermi-LAT) 2009b, ApJ 696, L150, arXiv:0903.2924 (PKS 2155-304, 2008 campaign)
- Saldaña-Lopez, A. et al. 2021, MNRAS 507, 5144, arXiv:2012.03035 (EBL model)
