# GMS MD-informed parametrization for excess chemical potentials and activity coefficients

This repository contains data and analysis scripts for the manuscript:

**A generalized multicomponent solution model bridging molecular solvation structure and activity coefficients, with applications to electrical double-layer dynamics**

The scripts convert molecular dynamics (MD)-derived radial distribution functions (RDFs) into potentials of mean force (PMFs), coordination numbers (CNs), and generalized multicomponent solution (GMS) parameters used to compute excess chemical potentials and activity coefficients.

## Reproduce the calculations

Use Python 3.10 or newer. From the repository root, install the dependencies and start Jupyter.

~~~bash
python -m pip install -r requirements.txt
jupyter notebook
~~~

Alternatively, create the Conda environment with `conda env create -f environment.yml` and activate `gms-md-activity`. Open the notebooks in the notebooks directory and run each from the first cell with a fresh kernel. All required structural data and exported continuum profiles are included. The notebooks use paths relative to their own directory.

| Manuscript figure | Source and workflow |
| --- | --- |
| 2 | `data/figures/Figure2_static_profiles.csv` contains the stationary COMSOL profiles for the continuum panel. The molecular drawing is schematic. |
| 3 | `notebooks/LiFSI_single_solvent_GMS.ipynb` computes GMS parameters and compares the Li⁺ chemical potential shifts with liquid Madelung energy shifts and experiment. |
| 4 | `notebooks/LiPF6_EC_EMC_parameterization.ipynb` uses the RDF and COMSOL data in `data/LiPF6_EC_EMC/`. |
| 5 and 6 | `notebooks/TMABF4_EtOH_THF_MTC_parameterization.ipynb` uses the RDF, MD, and COMSOL data in `data/TMABF4_EtOH_THF_MTC/`. The thermodynamics plot precedes the dynamics plots. |

The multicomponent notebooks export shell analyses and COMSOL parameters to the corresponding `processed/` directories. They read exported continuum results. Details of the COMSOL 6.3 simulations are in the Supporting Information (SI).

### Figure 2 stationary profiles

The 267 samples cover the first 1 nm of the five-component electrolyte at an electrode potential of −2.4 V and a domain length of 0.1 mm. The distance `x_nm` starts at the outer Helmholtz plane. The five concentrations (TMA⁺, BF₄⁻, EtOH, THF and MTC) are in mol/L. The electrolyte potential `phi_V` is in volts relative to the bulk. The export converts mm to nm and mol/m³ to mol/L on the common COMSOL grid.

### Figure 3 single-solvent LiFSI benchmark

The current notebook and inputs replace the earlier LiFSI workflow. The previous version remains available at commit [9f5d190](https://github.com/MSCE-Brown/gms-md-chemical-potentials/tree/9f5d1909808773a1497a2f097b94b09a8466f669).

The input directory `data/LiFSI_single_solvent/` contains the following files.

- `RDF_CN_7nm/<pair>/` contains 102 paired RDF and cumulative coordination-number (CN) datasets in GROMACS XVG format. The 17 compositions in SI Table S1 cover DME (3), EC (6), FEC (4) and PC (4), with six distinct molecular pairs per composition. The first column is distance in nm. The second is the dimensionless RDF or cumulative CN. The notebook converts distances to Å. Machine-specific paths have been removed from the headers.
- `Li_LMP_7nm.csv` contains precomputed Li⁺ liquid Madelung energies from Xi Tan's periodic Ewald calculations (SI Section S5). The notebook reads these values for comparison and does not require raw trajectories. `N_Solvent` is the solvent-to-Li ratio, `N_Li` and `N_solvent_molecules` are particle counts, and `box_A` is the box length in Å. Energies, relative shifts and block standard errors are in eV per Li⁺. The source worksheet row is recorded in `sheet_row`.
- `reduction_potential_exp_Li.txt` contains experimental potentials from [Ko et al. (2022), Supplementary Table S1](https://doi.org/10.1038/s41560-022-01144-0). The comparison uses the solvent name, solvent-to-Li ratio and final column (CV-average potential in V).

GMS and LMP use the final 5 ns of the same 10 ns simulations at 298 K and 1 bar in approximately 7 nm cells. The GMS notebook evaluates the thermodynamic expressions at 298.15 K. Each solvent has its own dilute reference. The notebook documents the matching of experimental and simulated compositions, peak and cutoff rules, and diagnostic plots. LMP and experimental values do not enter the GMS parameter calculation.

The notebook exports to `results/LiFSI_single_solvent/` by default. The repository includes four reference tables. Rerunning the notebook regenerates them along with additional diagnostic outputs.

| File | Contents |
| --- | --- |
| `GMS_rdf_cn_parameters.csv` | Selected peaks, cutoffs, affinities, interaction energies and CNs for all 102 pairs |
| `GMS_pointwise.csv` | Mole fractions, coordination capacities, chemical potentials and consistency checks |
| `GMS_Li_LMP_comparison.csv` | GMS and Ewald LMP results at the simulated compositions |
| `GMS_Figure3_matches.csv` | Matched experimental and calculated shifts, reference flags and residuals |

The regenerated `Figure3_GMS_LMP_experiment.png` can be compared with the manuscript copy in `data/figures/`. Plot rendering can vary with fonts and library versions.

## GMS parameters

**The definitions, parameterization settings, and numerical values of the affinity parameters $a_{ij}$ are provided in the notebooks.** Each system's notebook contains the relevant species ordering, pair definitions, structural analysis, and final parameter matrices. Consult these cells for the parameters used in that system.

The principal model inputs are:

| Parameter | Meaning |
| --- | --- |
| $X_i$ | Bulk mole fraction of species $i$ |
| $a_{ij}$ | Dimensionless affinity governing local neighbor selection |
| $\Delta\epsilon_{ij}$ | Effective pair interaction free-energy parameter, related to the affinity by $a_{ij}=\exp[-\Delta\epsilon_{ij}/(RT)]$ in molar units |
| $Z_i$ | Effective coordination number for central species $i$ |

## Citation

If you use this repository, please cite the associated manuscript.
