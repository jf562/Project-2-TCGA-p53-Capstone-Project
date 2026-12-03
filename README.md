# TCGA p53 Capstone Project: BAX Expression in LUAD

## Title & Purpose
This project investigates whether **BAX** expression responds to loss of p53 function in human **lung adenocarcinoma (LUAD)** tumours, and in which direction.

**One sentence answer:** In LUAD, BAX expression significantly decreases by around 7% (-0.102 log2 TPM, p = 0.042) in TP53-mutant tumours compared to wild-type, suggesting BAX is at least partially activated by p53.

## How to Run the Program
Open `01_cohort_table.ipynb`, `02_p53_analysis.ipynb`, or `03_extension.ipynb` in Google Colab. Run the setup cell at the top first (with `STUDENT_ID = "jf562"`), then run the remaining cells in order. For `03_extension.ipynb`, run only the setup cells and **Option A** rather than *Restart and run all*, as Options B and C are intentionally left unimplemented.

## Inputs and Outputs
The setup cells automatically download two TCGA/GTEx CSV files: `phenotype_raw_LUAD.csv` (Notebook 01) and `expression_BAX_LUAD.csv` (Notebooks 02 and 03).
- **Notebook 01** outputs a cleaned cohort DataFrame and Table 1 (514 patients, 574 samples: 515 tumour / 59 normal, median follow-up 1.8 years, 213 deceased).
- **Notebook 02** outputs a 12-cancer expression landscape, two Mann-Whitney U comparison dictionaries, a three-group boxplot with overlaid points, and a final `run_analysis` summary (`verdict: "down"`).
- **Notebook 03 (Option A)** outputs a copy-number deletion comparison for TP53 wild-type LUAD tumours (`diff = -0.041`, `p = 0.665`).

## Code Design
1. **Single reusable test function:** Rather than writing separate functions for tumour vs normal and TP53-mutant vs wild-type comparisons, `compare_groups` accepts any `group_col` and pair of labels. This eliminates duplicated statistical logic and allowed direct reuse inside `compare_tp53_deletion` in Notebook 03.
2. **Plot clarity:** In `plot_comparison`, I combined `sns.boxplot(showfliers=False)` with a semi-transparent `sns.stripplot` instead of a bare boxplot. Turning off boxplot fliers avoids plotting outlier points twice, while the stripplot reveals the underlying sample density.
3. **Copy-number cutoff:** For Option A, I chose a `-0.3` log2 ratio threshold after inspecting the WT histogram and checking sensitivity across `-0.2` to `-0.5`, balancing separation of the deletion tail against retaining at least 20 samples per group (33 deleted vs 210 diploid).

## Testing
Beyond the supplied worked-example checks, I wrote custom tests to verify edge cases:
1. **Group-reversal symmetry (`compare_groups`):** Swapping `group_a` and `group_b` confirmed that `difference` flips sign while `p_value` stays unchanged.
2. **Missing-data handling (`compare_groups`):** Injecting artificial `NaN` values into `log2_tpm` and `tp53_status` verified that incomplete rows are dropped cleanly without producing `NaN` p-values.
3. **Threshold behaviour (`compare_tp53_deletion`):** Comparing `-0.3` against a stricter `-0.5` cutoff confirmed that fewer tumours are labelled deleted while the total wild-type tumour count stays constant and normal samples remain excluded.
