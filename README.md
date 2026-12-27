# Cross-species gut microbiome and metabolome response to compost treatment

Analysis code and data accompanying our manuscript on the cross-species gut microbiome
and metabolome response to compost treatment. The study examines how a compost treatment
(Control vs. Compost) affects the gut microbiome and metabolome across three host species
(Fish, Chicken, and Pig), and asks whether any responses occur in the same direction
across all three hosts.

The analysis proceeds from the community level to the factor level:

1. **Community structure** (Fig. 1, 2): ordination, PERMANOVA, and variation
   partitioning show that host species accounts for most of the community variation,
   with a smaller treatment effect at the whole-community level.
2. **Factor level** (Fig. 4): a species-first, bottom-up Cliff's delta analysis
   identifies the genera and metabolites that respond to compost in the same direction
   across all three species, and cross-classifies the metabolites against ELA
   state-defining factors.
3. **Multivariate test** (Fig. 5): a Bayesian multivariate regression (path analysis,
   fitted with blavaan) tests whether the four cross-species metabolites shift as a
   group under compost.
4. **Circularity check** (Fig. 6): a whole-pipeline exact permutation test and a
   ridge-regularized Mahalanobis separation test whether the group effect survives the
   feature-selection step.

---

## Study design

- **Hosts (`env`):** Fish, Chicken, Pig.
- **Treatment (`cnd`):** `con` = Control, `Tst` = Compost.
- **Two data scopes:**
  - **Whole 16S cohort:** 61 samples (unbalanced), microbiome only (phylum and genus).
    Used for Fig. 1.
  - **Paired microbiome and metabolome subset:** 24 samples, balanced (4 per species and
    treatment), with both genus-level microbiome and the metabolome. Used for Fig. 2, 4,
    5, 6 and supplementary figures S8, S9, and S11 to S16.

---

## Repository structure

Each figure is distributed as a self-contained bundle: a folder with the scripts, the
input CSVs, and a short README describing how to reproduce that figure. Download the
bundle for the figure you want and follow the enclosed README.

---

## Figures

| Bundle | Manuscript figure | Analysis | Key tools |
|--------|-------------------|----------|-----------|
| `Fig1e` | **Fig. 1e** | NMDS ordination (Bray-Curtis) of the whole-community microbiome, with PERMANOVA | R `vegan`; Python matplotlib |
| `Fig2` | **Fig. 2** | dbRDA and variation partitioning (microbiome and metabolome) | R `vegan`; Python matplotlib, matplotlib-venn |
| `Fig4` | **Fig. 4** | Species-first, bottom-up Cliff's delta: metabolites responding in the same direction across all three hosts, cross-classified against ELA factors | R `effsize`, `compositions`; Python matplotlib |
| `Fig5` | **Fig. 5** | Bayesian multivariate regression of the four cross-species metabolites (blavaan/Stan): association network, diagnostics table, group scores | R `blavaan` + Stan, `DiagrammeR`; Python matplotlib, python-docx |
| `Fig6` | **Fig. 6** | Circularity check: whole-pipeline exact permutation (343,000 assignments) and ridge-regularized Mahalanobis separation | Python numpy, matplotlib |
| `FigS8` | **Fig. S8** | Variation partitioning at the metabolite-category level (supplement to Fig. 2) | R `vegan`; Python matplotlib-venn |
| `FigS9` | **Fig. S9** | Host-specific faecal bacterial response, per-species CLR | R `zCompositions`, `compositions`; Python matplotlib |
| `FigS11` | **Fig. S11** | Bayesian group-importance of the four metabolites (supplement to Fig. 5), panels a to c | R `blavaan` + Stan; Python matplotlib |
| `FigS12` | **Fig. S12** | Variation partitioning without feature selection | Python numpy, scipy, pandas, matplotlib |
| `FigS13` | **Fig. S13** | Stability of dbRDA forward selection | Python numpy, scipy, pandas, matplotlib |
| `FigS14` | **Fig. S14** | Structure among the four metabolites: correlation, covariance, and group balance | Python numpy, matplotlib |
| `FigS15` | **Fig. S15** | Prior sensitivity of the Bayesian model | Python numpy, matplotlib |
| `FigS16` | **Fig. S16** | Reproducibility of the energy landscape analysis | R `ELAplus` |

Each README carries the exact commands, inputs, and outputs for that figure.

> **Fig. S10 (ELA).** Its inputs come from the raw data workbook (`DataFCP_final.xlsx`),
> so it is not shipped as a separate code bundle; the ELA reproducibility analysis is
> covered by the Fig. S16 bundle.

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
| `genus_RAWcounts_24_clean.csv` | Subset microbiome as raw counts (269 genera), input to the per-species CLR of Fig. S9. |
| `Chemical_data.csv` | Metabolite table (339 compounds). |
| `Chemical_Category_data.csv` | Metabolites collapsed into 5 categories (phosphate, carbohydrate, amino acid, SCFAs, others). |
| `interactions_list_040625.csv` | ELA interaction edge list (used for the ELA cross-classification in Fig. 4). |

---

## Software requirements

The bundles use a mix of R and Python. Install what a given figure needs (see its
README); the union across all figures is:

**R (>= 4.0)**

```r
install.packages(c(
  "vegan",                              # ordination, PERMANOVA, varpart (Fig. 1, 2, S8)
  "effsize", "compositions",            # Cliff's delta, CLR (Fig. 4)
  "zCompositions",                      # Bayesian zero replacement for per-species CLR (Fig. S9)
  "blavaan", "loo", "future",           # Bayesian model (Fig. 5, S11), needs a Stan backend
  "rstan", "posterior",                 # Stan and diagnostics (Fig. 5, S11)
  "DiagrammeR", "DiagrammeRsvg", "rsvg" # association network (Fig. 5)
))
# ELAplus (Fig. S16) is installed separately; see the Fig. S16 README.
```

`blavaan` compiles models through Stan, so a working C++ toolchain and `rstan` or CmdStan
are required for Fig. 5 and Fig. S11.

**Python (>= 3.8)**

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
transform to produce the log then z-scored table.

---

## Notes

- **Analysis vs. manuscript numbering.** Some scripts carry legacy figure labels in their
  comments (for example, the Cliff's delta script refers internally to "Fig. 3"). The
  manuscript numbering in the table above is authoritative.
- **Circularity figure moved.** The circularity analysis is now main Fig. 6; it was
  previously a supplementary figure. The supplementary figure numbers after it were
  shifted accordingly (what were S15, S16, S17 in earlier drafts are now S14, S15, S16).
- **Reproducibility.** Random seeds are set (`set.seed(123)` for the vegan analyses,
  `seed = 1` for the Bayesian sampler), and the Fig. 6 permutation test enumerates all
  343,000 label assignments exactly, so results are stable up to backend and version
  differences.
- **Per-bundle prerequisites.** A few bundles depend on a file that also lives with
  another figure (for example, Fig. S8 uses the same `List.csv` as Fig. 2, and Fig. 4
  uses `Chemical_Category_data.csv`). Each README lists these; make sure each bundle
  contains everything its README names before running.

---

## Acknowledgement

Code in this repository was written with assistance from Claude (Anthropic) and was
reviewed, tested, and validated by H. Miyamoto.
