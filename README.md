# DoubleSetNet

**Symmetry-Aware, Uncertainty-Calibrated Multi-Task Learning for Double-Perovskite Stability and Band-Gap Discovery**

DoubleSetNet is a research pipeline for data-driven screening of inorganic double perovskites with the general composition **A₂BB′X₆**. It combines Materials Project data acquisition, composition-based and physics-informed descriptors, classical machine-learning baselines, a permutation-invariant deep multi-task model, chemistry-aware validation, uncertainty quantification, and prospective candidate screening.

> **Important:** This repository's notebook is a research and prioritisation workflow. Its predictions are based on Materials Project PBE (and, where applicable, PBE+U) data. They are not substitutes for independent DFT calculations, phase-stability analysis, or experimental validation.

## Key features

- **Materials Project acquisition:** queries double-perovskite compositions (and single-perovskite data for transfer learning), applies stoichiometric and geometric checks, assigns charge-balanced oxidation states, and caches retrieved data.
- **Symmetry-aware descriptors:** represents the B/B′ pair using symmetric sum and absolute-difference features, so swapping B and B′ does not change the representation. Includes element properties, oxidation states, ionic radii, and geometric descriptors such as tolerance and octahedral factors and Bartel's τ.
- **DoubleSetNet architecture:** role-specific A- and X-site encoders, a shared B-site encoder, invariant B/B′ pooling, a physics-descriptor branch, and shared multi-task representation.
- **Multi-task prediction:** estimates energy above hull, formation energy, band gap, and stability classification with learned task-uncertainty weights.
- **Classical baselines:** kernel ridge regression, random forest, extra trees, and histogram gradient boosting.
- **Chemistry-aware evaluation:** random cross-validation, leave-anion-family-out, leave-A-site-out, leave-cluster-out, and theoretical-to-observed evaluation.
- **Uncertainty quantification:** deep ensembles, split-conformal intervals, conformalised quantile regression (CQR), Mondrian-CQR, and stability-probability calibration.
- **Screening and case studies:** evaluates charge-balanced hypothetical compositions, checks applicability domain, retrieves Materials Project analogues, and ranks user-specified compounds.
- **Research extensions:** open-shell, spin, crystal-field, Jahn–Teller, lone-pair and ionicity descriptors; a hurdle model for metallic/non-metallic gaps; hybrid thermodynamic analysis; and DFT input generation.
- **Reproducible outputs:** publication-style figures (PNG, PDF, SVG), result tables, configuration/environment records, model weights, and run logs.

## Repository contents

The main deliverable is the Jupyter notebook:

```text
DoubleSetNet_v4_enhanced.ipynb
```

When executed, the notebook creates an output directory named `doubleperov-ml/` with the following structure:

```text
doubleperov-ml/
├── data/
│   ├── raw/
│   └── processed/
├── models/
├── results/
│   ├── figures/
│   ├── tables/
│   ├── config.json
│   ├── environment.json
│   ├── figure_captions.txt
│   └── headline_numbers.json
└── logs/
    └── run.log
```

Depending on which sections complete successfully, the notebook may also write a DFT-ready package under `dft/Cs2KFeBr6/` containing structure files and VASP / Quantum ESPRESSO input templates.

## Requirements

The notebook uses Python and the following main packages:

- NumPy
- pandas
- SciPy
- scikit-learn
- Matplotlib
- PyTorch
- pymatgen
- Materials Project `mp-api`
- IPython
- monty

Install the dependencies in your active Python environment:

```bash
python -m pip install --upgrade numpy pandas scipy scikit-learn matplotlib torch pymatgen mp-api ipython monty
```

A GPU is not required; the notebook selects CUDA when available and otherwise runs on CPU. Full publication runs can be computationally intensive.

## Materials Project API key

A Materials Project API key is needed when the notebook must download uncached data or perform API-dependent follow-up calculations (including the optional hybrid-hull lookup).

1. Create or obtain an API key from the [Materials Project website](https://materialsproject.org/).
2. Set it as an environment variable. Do not paste the key into the notebook or commit it to version control.

Linux / macOS:

```bash
export MP_API_KEY="your_api_key"
```

Windows PowerShell:

```powershell
$env:MP_API_KEY = "your_api_key"
```

The notebook reads the key from `MP_API_KEY`. If the required data are already cached, some data-acquisition steps may not need a live API request.

## Getting started

1. Clone or download the project and place `DoubleSetNet_v4_enhanced.ipynb` in the project directory.
2. Install the dependencies listed above.
3. Set `MP_API_KEY` if fresh Materials Project access is required.
4. Launch Jupyter:

   ```bash
   jupyter lab
   ```

5. Open `DoubleSetNet_v4_enhanced.ipynb`.
6. Run the notebook **from top to bottom**. Several later sections depend on variables and models created in earlier sections.

The notebook creates its working directories automatically. By default, the working output root is `doubleperov-ml`.

## Configuration

The main configuration is defined near the beginning of the notebook in `CFG`.

| Setting | Default | Purpose |
|---|---:|---|
| `seed` | `42` | Random seed |
| `root` | `doubleperov-ml` | Output and cache directory |
| `force_fetch` | `False` | Ignore cache and re-query Materials Project |
| `ehull_stable_eV` | `0.050` | Stability threshold in eV/atom (50 meV/atom) |
| `gap_window_eV` | `(1.1, 1.6)` | Target band-gap window for screening |
| `conformal_alpha` | `0.10` | Nominal miscoverage for 90% conformal intervals |
| `cv_folds` | `5` | Number of cross-validation folds |

Other settings control the anion and space-group lists, geometric coordination checks, ensemble size, training epochs, candidate element pools, and candidate-screening limits.

### Fast mode

Set:

```python
FAST_MODE = True
```

to use smaller ensembles and fewer training epochs for a quicker end-to-end test. The default `FAST_MODE = False` uses the larger settings intended for more complete research runs. Results from fast mode should not be treated as publication-run results.

### Optional hyperparameter search

Set:

```python
RUN_HPO = True
```

to enable the notebook's random search over selected DoubleSetNet hyperparameters. The search uses an inner training/validation split rather than the held-out test folds.

## Workflow overview

The notebook is organised into numbered research sections:

1. **Setup and reproducibility** — imports, configuration, logging, output folders and random seeds.
2. **Publication figure style** — journal-oriented figure dimensions, fonts and colour palette.
3. **Materials Project data acquisition** — double- and single-perovskite queries, geometric checks, oxidation-state assignment and caching.
4. **Featurisation** — site-symmetrised elemental and physics-informed descriptors.
5. **Dataset and structure visualisation** — dataset overview and geometric maps.
6. **Validation protocols** — five evaluation settings designed to test chemical extrapolation.
7. **Classical baselines** — KRR, random forest, extra trees and histogram gradient boosting.
8. **DoubleSetNet** — invariant deep multi-task learning, ensemble training and conformal calibration.
9. **Benchmark and uncertainty figures** — parity, classification and uncertainty analysis.
10. **Ablation and transfer learning** — physics branch, invariant pooling, multi-task learning and ABX₃ pre-training.
11. **Interpretability and latent space** — grouped permutation importance, feature–property maps and learned chemical space.
12. **Hypothetical composition screening** — charge-balanced candidate generation, applicability-domain checks and joint screening scores.
13. **Stability-threshold sensitivity** — sensitivity to the chosen stability definition.
14. **Prospective case studies and design maps** — user-defined compounds and compositional trends.
15. **Statistical significance and claim audit** — paired bootstrap, Wilcoxon tests, multiple-testing correction and per-task model comparisons.
16. **Additional chemistry models** — open-shell descriptors, hurdle gap modelling, CQR/Mondrian-CQR and probability calibration.
17. **Cs₂KFeBr₆ study** — predicted properties, chemical trends and optional hybrid thermodynamic estimate.
18. **DFT-ready package and acquisition** — VASP / Quantum ESPRESSO templates and prioritisation of follow-up calculations.
19. **Export and model card** — headline results, figure captions, environment information, model artefacts, limitations and suggested next steps.

See the notebook's own section headings for the exact execution order and implementation details.

## Important scientific interpretation

### Model comparison

The notebook includes an explicit audit of the benchmark results. Do **not** assume DoubleSetNet is the best-performing model for every target or validation protocol. The notebook's revision notes report that the earlier executed results did not establish universal superiority over tree-based models, particularly for band-gap prediction. Use the exported per-task winners and the claim-audit results when reporting performance.

The defensible methodological contributions include the exact B↔B′ permutation invariance, chemistry-aware validation, uncertainty analysis, and the integrated screening workflow. Any performance claim must be supported by the executed results for the relevant target and validation protocol.

### Predictions and uncertainty

- The target values are Materials Project DFT quantities; band gaps are PBE-level labels and may systematically differ from experimental or higher-level theoretical gaps.
- Conformal intervals provide marginal coverage under exchangeability assumptions. Coverage can deteriorate under chemical or distribution shift.
- The joint probability used in candidate screening assumes stability and band-gap suitability are independent; this is an approximation.
- Applicability-domain filtering is important. Predictions for candidates outside the training chemistry should be treated with particular caution.
- The aqueous-redox comparison in the case-study screen is a qualitative chemical sanity check, not a solid-state thermodynamic calculation.
- A priority tier or ranking score is a heuristic, not a probability of synthesis success.

### Limitations

The notebook documents the following limitations:

1. Energy above hull is a 0 K Materials Project quantity relative to the competing phases available in the database; missing phases can affect the estimate.
2. Composition-only descriptors do not explicitly represent polymorphs, octahedral tilts, or detailed relaxed structures.
3. Charge-neutrality-based oxidation-state assignment may be unreliable for mixed-valence or strongly covalent compounds.
4. The redox screen uses aqueous potentials only as a qualitative proxy.
5. The joint screening probability assumes independence between stability and band-gap suitability.
6. Conformal coverage is marginal and can decline under distribution shift.
7. Magnetic ground states, spin–orbit effects, and dynamical stability are not fully represented by the prediction model.
8. For halide systems such as Cs₂KFeBr₆, the Materials Project training labels may not include a Hubbard U correction; predictions should be interpreted accordingly.

## Recommended validation before experimental claims

For high-priority candidates, the notebook recommends follow-up calculations and checks such as:

1. Spin-polarised structural relaxation (for example, PBEsol or PBE+U as chemically appropriate).
2. Competing-phase and decomposition-pathway analysis.
3. Phonon calculations to assess dynamical stability.
4. Higher-level electronic-structure calculations such as HSE06 or GW for band gaps.
5. Magnetic-ordering and sensitivity checks, including U scans where appropriate.
6. Assessment of synthesis feasibility.

The generated DFT input files are **starting templates**, not validated calculations. Verify pseudopotentials, convergence settings, magnetic configurations, structures and code-specific parameters before running production calculations.

## Reproducibility

- The default random seed is `42`.
- The notebook exports its configuration to `results/config.json`.
- It records package and Python versions in `results/environment.json`.
- It writes a run log to `logs/run.log`.
- Headline metrics and selected case-study outputs are written to `results/headline_numbers.json`.
- Figure captions are exported to `results/figure_captions.txt`.
- Trained ensemble member weights and associated metadata are saved under `models/` when the relevant training section completes.

For a reproducible report, retain the notebook, configuration, environment record, cached source data, logs, and generated result tables together.

## Citation

If you use this work in a publication, please cite the project repository or associated manuscript once a stable bibliographic record is available. Also cite the underlying data source (Materials Project) and the methodological papers relevant to the components you use, including the work by Pilania *et al.* (2016), Li *et al.* (2019), Talapatra *et al.* (2021), Kendall *et al.* (2018), and Romano *et al.* (2019), as appropriate.

Do not cite this README as evidence for numerical model performance; report the metrics from the actual executed notebook outputs.

## License

This project is licensed under the **MIT License**.

Copyright (c) 2026 Pretam Das.

The MIT License permits use, copying, modification, merging, publishing, distribution, sublicensing, and sale of copies of the software, provided that the copyright notice and permission notice are included in all copies or substantial portions of the software.

See the [`LICENSE`](LICENSE) file in the repository root for the complete license text.
