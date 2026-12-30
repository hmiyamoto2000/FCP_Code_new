# Cross-species gut microbiome and metabolome response to compost treatment

Analysis code and data accompanying our manuscript on the cross-species gut microbiome
and metabolome response to compost treatment. The study examines how a compost treatment
(Control vs. Compost) affects the gut microbiome and metabolome across three host species
(Fish, Chicken, and Pig), and asks whether any responses occur in the same direction
across all three hosts.

The analysis proceeds from the community level to the factor level:

1. Community structure (Fig. 1, 2): ordination, PERMANOVA, and variation
   partitioning show that host species accounts for most of the community variation,
   with a smaller treatment effect at the whole-community level.
2. Factor level (Fig. 4): a species-first, bottom-up Cliff's delta analysis
   identifies the genera and metabolites that respond to compost in the same direction
   across all three species, and cross-classifies the metabolites against ELA
   state-defining factors.
3. Multivariate test (Fig. 5): a Bayesian multivariate regression fitted with
   blavaan tests whether the four cross-species metabolites shift as a group under
   compost, and summarizes their joint structure as an association network.
4. Circularity check (Fig. 6): a whole-pipeline exact permutation test and a
   ridge-regularized Mahalanobis separation test whether the group effect survives the
   feature-selection step.

Animal performance and biological defences in the treated animals are evaluated in the
supplementary figures Fig. S1, S2 and S4 (see the dedicated table below).

---

## Study design

- Hosts (`env`): Fish, Chicken, Pig.
- Treatment (`cnd`): `con` = Control, `Tst` = Compost.
- Two data scopes:
  - Whole 16S cohort: 61 samples (unbalanced; all farms), microbiome only (phylum and
    genus). Used for Fig. 1, including the control-vs-compost comparison of the displayed
    genera (Fig. 1f) and phyla (Fig. S6a).
  - Paired microbiome and metabolome subset: 24 samples, balanced (4 per species and
    treatment), with both genus-level microbiome and the metabolome. Used for Fig. 2, 4,
    5, 6, the metabolite-category comparison (Fig. S6b) and supplementary figures S8 to S16.

---

## Repository structure

Each figure is distributed as a self-contained bundle: a folder with the scripts, the
input CSVs, and a short README describing how to reproduce that figure. Download the
bundle for the figure you want and follow the enclosed README.

---

## Statistical approach (performance and biological-defence figures)

The microbiome and metabolome figures (Fig. 1, 2, 4, 5, 6 and S8 to S16) use the tools
listed in their own table. The control-vs-compost comparison of the displayed genera,
phyla and metabolite categories (Fig. 1f, Fig. S6a, Fig. S6b) uses the same permutation
framework as below: a two-sided permutation Mann-Whitney, exact where the label
assignments can be enumerated completely and Monte-Carlo otherwise, with `#` marking an
exploratory tendency (p < 0.10) rather than a significant difference. The animal-performance and biological-defence supplements
(Fig. S1, S2, S4) use permutation-based inference throughout, without distributional
assumptions (no normality, proportional-hazards, or large-sample approximation). The
test statistic is chosen to match the data:

- a permutation one-way ANOVA (F) for multi-group continuous measures (growth,
  phagocytic activity);
- a permutation / exact Mann-Whitney rank-sum for two-group comparisons (IgA,
  Salmonella detection);
- a permutation Kruskal-Wallis with a permutation Dunn post-hoc for multi-group
  ranked measures (faecal IgA across piglet/pig groups);
- a permutation log-rank test for time-to-event data (survival after challenge).

Where the conditional permutation distribution can be enumerated completely, exact p
values are reported; otherwise Monte-Carlo permutation p values (`B = 2e5`,
`set.seed(20261230)`) are reported. All of these scripts use base R only (no extra
packages); the Kaplan-Meier curves of Fig. S1 are drawn with `survival` + `survminer`.

---

## Figures (microbiome and metabolome)

| Bundle | Manuscript figure | Analysis | Key tools |
|--------|-------------------|----------|-----------|
| `Fig1e` | Fig. 1e | NMDS ordination (Bray-Curtis) of the whole-community microbiome, with PERMANOVA | R `vegan`; Python matplotlib |
| `Fig1f_FigS6_stats` | Fig. 1f | Per-species control-vs-compost comparison of the displayed faecal genera (full 16S cohort), by exact or Monte-Carlo permutation Mann-Whitney | base R |
| `Fig2` | Fig. 2 | dbRDA and variation partitioning (microbiome and metabolome) | R `vegan`; Python matplotlib, matplotlib-venn |
| `Fig4` | Fig. 4 | Species-first, bottom-up Cliff's delta: metabolites responding in the same direction across all three hosts, cross-classified against ELA factors | R `effsize`, `compositions`; Python matplotlib |
| `Fig5_FigS16_bayesian` | Fig. 5 | Bayesian multivariate regression of the four cross-species metabolites (blavaan/Stan), rendered as an association network, with a convergence / LOO diagnostics table; shares its model fit with Fig. S16 | R `blavaan` + Stan, `DiagrammeR`; Python matplotlib, python-docx |
| `Fig6` | Fig. 6 | Circularity check: whole-pipeline exact permutation (343,000 assignments) and ridge-regularized Mahalanobis separation | Python numpy, matplotlib |
| `Fig1f_FigS6_stats` | Fig. S6a | Per-species control-vs-compost comparison of the displayed faecal phyla (full 16S cohort), by permutation Mann-Whitney | base R |
| `Fig1f_FigS6_stats` | Fig. S6b | Per-species control-vs-compost comparison of the metabolite categories (paired subset, n = 4), by exact Mann-Whitney | base R |
| `FigS8` | Fig. S8 | Variation partitioning at the metabolite-category level (supplement to Fig. 2) | R `vegan`; Python matplotlib-venn |
| `FigS9` | Fig. S9 | Variation partitioning without feature selection | Python numpy, scipy, pandas, matplotlib |
| `FigS10` | Fig. S10 | Stability of dbRDA forward selection | Python numpy, scipy, pandas, matplotlib |
| `FigS12` | Fig. S12 | Reproducibility of the energy landscape analysis | R `ELAplus` |
| `FigS13` | Fig. S13 | Host-specific faecal bacterial response, per-species CLR | R `zCompositions`, `compositions`; Python matplotlib |
| `FigS14` | Fig. S14 | Prior sensitivity of the Bayesian model | Python numpy, matplotlib |
| `FigS15` | Fig. S15 | Structure among the four metabolites: correlation, covariance, and group balance | Python numpy, matplotlib |
| `Fig5_FigS16_bayesian` | Fig. S16 | Bayesian group-importance of the four metabolites (supplement to Fig. 5), panels a to c; same bundle and model fit as Fig. 5 | R `blavaan` + Stan; Python matplotlib |

Each README carries the exact commands, inputs, and outputs for that figure.

> Fig. 5 and Fig. S16 share one bundle. Both derive from the same blavaan fit, so
> they ship together as `Fig5_FigS16_bayesian`: `Fig5_bayes_4met.R` writes the shared
> CSVs into `blavaan_result/`, then `Fig5/Fig5_network_assoc_4met.R` draws Fig. 5 (the
> association network) and `FigS16/plot_figS16_bayes_4met.py` draws Fig. S16 (panels a
> to c). An optional `diagnostics/make_diagnostics_table.py` writes the convergence / LOO
> table.

> Fig. 1f, Fig. S6a and Fig. S6b share one bundle (`Fig1f_FigS6_stats`). Each panel
> compares, within a host species, the displayed feature between control and compost.
> Fig. 1f (genera) and Fig. S6a (phyla) pool all farms of the full 16S cohort
> (fish 6 vs 12, chicken 14 vs 13, pig 9 vs 8); Fig. S6b (metabolite categories) uses the
> paired metabolome subset (4 vs 4). The farms are pooled, not treated as blocks, because
> the panels are a cohort-level overview and animal houses differ even within one farm.
> `#` marks an exploratory tendency (p < 0.10), not a significance claim.

> Fig. S11 (ELA). Its inputs come from the raw data workbook (`DataFCP_final.xlsx`),
> so it is not shipped as a separate code bundle; the ELA reproducibility analysis is
> covered by the Fig. S12 bundle.

---

## Figures (animal performance and biological defences)

All scripts below are base R only. Each reads one input CSV (reconstructed from the
raw data workbook `DataFCP_final.xlsx`) and writes result CSVs plus a text log.

| Bundle | Manuscript figure | Scripts | Analysis |
|--------|-------------------|---------|----------|
| `FigS1` | Fig. S1 | `Fig_S1cd_exact_logrank.R`, `Fig_S1cd_number_at_risk.R`, `Fig_S1cd_plot.R`, `Fig_S1b_growth_permutation.R` | FE-Test (fish). Survival after *Edwardsiella tarda* challenge (panels c, d) by exact permutation log-rank (pairwise comparisons by full enumeration; overall test by permutation) plus Fisher's exact at the endpoint; body-weight and fork-length gain (panel b) by permutation ANOVA with pairwise permutation tests (Holm). |
| `FigS2` | Fig. S2 | `Fig_S2c_salmonella_exact.R`, `Fig_S2_chick_growth_permutation.R` | CC-Test (chicken). *Salmonella* detection in cecum, liver and ovary (panel of the challenge) by exact Mann-Whitney (full enumeration) and permutation Kruskal-Wallis; chick body weight at 9 and 18 weeks by permutation ANOVA. Hen-farm productivity tables are descriptive (single commercial unit per arm; no inferential test). |
| `FigS4` | Fig. S4 | `Fig_S4a_phagocytosis_exact.R`, `Fig_S4b_CW_IgA_exact.R`, `Fig_S4c_PKPF_IgA_exact.R`, `Fig_S4c_PI_IgA_exact.R` | Biological defences. Serum phagocytic activity (panel a) by exact permutation ANOVA (full enumeration); faecal IgA by exact Mann-Whitney (laying hens; pigs, per month) and permutation Kruskal-Wallis with a permutation Dunn post-hoc (piglets). |

Input CSVs by bundle

| Bundle | Input CSVs |
|--------|-----------|
| `FigS1` | `fish_survival_records.csv` (per-fish time-to-event), `fish_growth_gains.csv` (per-fish BW/FL gain) |
| `FigS2` | `salmonella_detection.csv` (per-bird detection by tissue), `chick_growth_BW.csv` (per-bird BW at 9 w and 18 w) |
| `FigS4` | `phagocytosis_FE.csv`, `CW_IgA.csv`, `PKPF_IgA.csv`, `PI_IgA.csv` |

> Fig. S4 data note. In the piglet IgA analysis, two PF γ-compost samples recorded
> "with blood in the stool" and one non-detected PF-compost sample are excluded as
> contaminated/below detection; the deposited `PKPF_IgA.csv` already reflects this, and
> the remaining data reproduce the reported Kruskal-Wallis statistic. The serum
> phagocytic-activity values in `phagocytosis_FE.csv` are taken from the original
> flow-cytometry file and supersede an earlier table that contained transcription errors.

> Fig. S3 (pig productivity). Presented descriptively (mean +/- SE); each arm is a
> single farm, so no inferential test is applied and no code bundle is shipped.

---

## Shared input data

Several CSVs recur across bundles. They share the same sample ordering within each cohort
(the first column of every abundance table is the sample ID, matched to the metadata by
row position).

| File | Meaning |
|------|---------|
| `List.csv` / `list_whole.csv` | Sample metadata (`sample`, `cnd`, `env`) for the 24-sample subset and the 61-sample whole cohort. |
| `Bacteria_whole_genus.csv`, `Bacteria_whole_phylum.csv` | Whole-cohort microbiome (388 genera, 17 phyla). |
| `B_Genus_bacdata.csv` | Subset microbiome (207 genera). |
| `genus_RAWcounts_24_clean.csv` | Subset microbiome as raw counts (269 genera), input to the per-species CLR of Fig. S13. |
| `Chemical_data.csv` | Metabolite table (339 compounds). |
| `Chemical_Category_data.csv` | Metabolites collapsed into 5 categories (phosphate, carbohydrate, amino acid, SCFAs, others). |
| `interactions_list_040625.csv` | ELA interaction edge list (used for the ELA cross-classification in Fig. 4). |

---

## Software requirements

The bundles use a mix of R and Python. Install what a given figure needs (see its
README); the union across all figures is:

R (>= 4.0)

```r
install.packages(c(
  "vegan",                              # ordination, PERMANOVA, varpart (Fig. 1, 2, S8)
  "effsize", "compositions",            # Cliff's delta, CLR (Fig. 4)
  "zCompositions",                      # Bayesian zero replacement for per-species CLR (Fig. S13)
  "blavaan", "loo", "future",           # Bayesian model (Fig. 5, S16), needs a Stan backend
  "rstan", "posterior",                 # Stan and diagnostics (Fig. 5, S16)
  "DiagrammeR", "DiagrammeRsvg", "rsvg",# association network (Fig. 5)
  "survival", "survminer"               # Kaplan-Meier curves (Fig. S1)
))
# ELAplus (Fig. S12) is installed separately; see the Fig. S12 README.
```

`blavaan` compiles models through Stan, so a working C++ toolchain and `rstan` or CmdStan
are required for Fig. 5 and Fig. S16. The Fig. S1, S2 and S4 statistics run on base R
alone; only the Fig. S1 survival-curve plot needs `survival` + `survminer`.

Python (>= 3.8)

```bash
pip install pandas numpy matplotlib seaborn scipy matplotlib-venn python-docx
```

`matplotlib-venn` is used only for the Venn diagrams in Fig. 2 and Fig. S8. `python-docx`
is optional and only used for the Word diagnostics table in Fig. 5.

---

## Getting started

1. Download the bundle for the figure you want (for example, `Fig2`).
2. Open its README and run the commands in order.

Most figures follow the same pattern: an R script produces result CSVs, then a Python
script renders the figure. Figures that use the metabolome first run the metabolite
transform to produce the log then z-scored table. The performance and biological-defence
bundles (Fig. S1, S2, S4) are single base-R scripts of the form
`Rscript <script>.R <input>.csv`, each writing its result CSVs and a text log to an
output folder.

---

## Notes

- Analysis vs. manuscript numbering. Some scripts carry legacy figure labels in their
  comments (for example, the Cliff's delta script refers internally to "Fig. 3"). The
  manuscript numbering in the tables above is authoritative.
- Circularity figure moved. The circularity analysis is now main Fig. 6; it was
  previously a supplementary figure. The remaining supplementary figures were renumbered
  to follow their order of first citation in the text.
- Reproducibility. Random seeds are set (`set.seed(123)` for the vegan analyses,
  `seed = 1` for the Bayesian sampler, `set.seed(20261230)` for the permutation tests of
  Fig. S1, S2, S4), and the Fig. 6 permutation test enumerates all 343,000 label
  assignments exactly, so results are stable up to backend and version differences. The
  Fig. 1f, S6a, S1, S2 and S4 exact tests enumerate their permutation distributions
  completely; the Monte-Carlo permutation p values (the chicken comparisons of Fig. 1f and
  Fig. S6a, and the cases noted for Fig. S1, S2 and S4) are stable to about +/-0.002 at
  `B = 2e5`.
- Per-bundle prerequisites. A few bundles depend on a file that also lives with
  another figure (for example, Fig. S8 uses the same `List.csv` as Fig. 2, and Fig. 4
  uses `Chemical_Category_data.csv`). Each README lists these; make sure each bundle
  contains everything its README names before running.

---

## Acknowledgement

Code in this repository was written with assistance from Claude (Anthropic) and was
reviewed, tested, and validated by H. Miyamoto.
