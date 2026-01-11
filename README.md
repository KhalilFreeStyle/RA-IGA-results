# RA-IGA Results (Verification Package)

This repository contains the numerical results supporting the figures and tables of the manuscript:

**“RA-IGA: A Redundancy-Aware Island Genetic Algorithm for Energy-Efficient Target Coverage in Wireless Sensor Networks”**.

## Folder structure
- `data/raw/` : run-level results (CSV)
- `data/processed/` : aggregated summaries used in the manuscript (CSV)
- `figures/` : exported figure files (if included)
- `archive/` : extra intermediate files kept for reference (not required to reproduce paper tables)

## Mapping to the manuscript

### Main comparison (N=300, sweep of target count K, 20 matched seeds)
- **Fig. 5** (active nodes vs. K, both deployments) → `data/raw/algorithm_comparison_N300_targets_sweep.csv`
- **Table 4** (mean±std active nodes) → `data/processed/table4_active_nodes_summary.csv`
- **Table 5** (win–tie–loss vs. baselines) → `data/processed/table5_win_tie_loss.csv`
- **Table 6** (Friedman + Nemenyi) → `data/processed/table6_friedman_nemenyi.csv`
- **Fig. 9** (distributions/boxplots across seeds) → `data/raw/algorithm_comparison_N300_targets_sweep.csv`

### N-sweep at K=75 (10 seeds)
- **Fig. 6** → `data/raw/fig6_N_sweep_K75_raw.csv`

### Scalability scenarios S1–S3
- **Fig. 7** → `data/raw/scalability_S1_S2_S3_active_nodes.csv`

### Energy curves (representative run)
- **Fig. 8** → `data/raw/energy_curves_raw.csv`

### Sensitivity to sensing/communication ranges
- **Fig. 10** → `data/raw/sensitivity_Rs_Rc_raw.csv`

### Channel robustness
- **Figs. 11–12** → `data/raw/channel_effect_raw.csv`

### Runtime (N=300, K=80)
- **Table 3** → `data/processed/table3_runtime_N300_K80.csv`

### Ablation (S3: N=400, K=200; 10 seeds as reported)
- **Table 7** (Random) → `data/processed/table7_ablation_random.csv`
- **Table 8** (Grid) → `data/processed/table8_ablation_grid.csv`
  - Note: a separate per-seed ablation log from an additional run is kept in `archive/` for reference.

### Weight sensitivity (N=300, K=70; 10 seeds as reported)
- **Table 9** summary → `data/processed/table9_weight_sensitivity.csv`
- **Table 9** raw values → `data/raw/weight_sensitivity_N300_K70_raw.csv`

## Contact
For questions: khalil_benhaya@outlook.com
