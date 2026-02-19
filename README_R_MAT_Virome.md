# Stratified MAT Virome (Cuatro Ciénegas): Taxonomic Profiles, Layer Exclusivity, and Prokka Functional Signals (R)

This repository contains R scripts to reproduce **paper-ready figures** for the virome of a **vertically stratified microbial mat (MAT)** (Mat 1 = surface → Mat 6 = depth).  
The workflow covers: (i) **taxonomic composition** across layers, (ii) **layer exclusivity** of viral genera (≥ 0.5% threshold), and (iii) **Prokka-based functional profiles** for reconstructed bins/contigs.

---

## 1) Repository structure (recommended)

```
.
├── data/
│   ├── VirusesEspecie_filtrado.csv
│   ├── GO1CC4SS01.tsv
│   ├── GO1CC4SS02.tsv
│   ├── GO1CC4SS03.tsv
│   ├── GO1CC4SS04.tsv
│   ├── GO1CC4SS05.tsv
│   └── GO1CC4SS06.tsv
├── scripts/
│   ├── 01_taxonomy_profiles.R
│   ├── 02_layer_exclusivity_alluvial.R
│   └── 03_prokka_functional_profile.R
├── outputs/
│   ├── Top10_Viral_Phyla_MAT_stacked.png
│   ├── Top10_Species_MAT_points.png
│   ├── MAT_layer_exclusivity_alluvial.png
│   ├── MAT_layer_unique_genera.csv
│   ├── MAT_Prokka_composite.png
│   └── (optional) .pdf vector versions
└── README.md
```

> Tip: Keep all input files in `data/` and all figures/tables in `outputs/` for clean reproducibility.

---

## 2) Dependencies

Install required packages:

```r
install.packages(c(
  "tidyverse",
  "RColorBrewer",
  "ggalluvial",
  "stringr",
  "ggrepel",
  "patchwork",
  "scales"
))
```

---

## 3) Input files

### A) Viral taxonomic table (filtered)
`data/VirusesEspecie_filtrado.csv`

Expected columns (case-insensitive after your `tolower()` step):
- Taxonomy: `kingdom`, `phylum` (optional), `class`, `order`, `family`, `genus`, `species`
- Abundance per MAT layer (counts or comparable quantitative measure):
  - `go1cc4ss01`, `go1cc4ss02`, `go1cc4ss03`, `go1cc4ss04`, `go1cc4ss05`, `go1cc4ss06`

Your script converts these to **relative abundance (%) within each layer**:
> abundance% = 100 × value / sum(values in that layer)

### B) Prokka summary tables per MAT layer
`data/GO1CC4SS01.tsv` … `data/GO1CC4SS06.tsv`

Each file must include at least these columns (your script lowercases names):
- `frecuencia`  (numeric)
- `ftype`       (e.g., `CDS`, `tRNA`)
- `product`     (annotation label)

These are used to build the **Prokka composite figure**.

---

## 4) What each script produces

### `scripts/01_taxonomy_profiles.R`
Goal: describe the virome composition across layers.

Outputs:
- **Top viral phyla** stacked barplot (Top 10 + Other).
- **Top viral species** dot plot across MAT layers.
- (Optional) **Kruskal–Wallis** test per genus across layers (BH-adjusted), and a barplot of significant genera (if any).

Suggested saved outputs (enable `ggsave()`):
- `outputs/Top10_Viral_Phyla_MAT_stacked.png` (+ optional PDF)
- `outputs/Top10_Species_MAT_points.png` (+ optional PDF)
- `outputs/Significant_genera_KW.png` (only if significant genera exist)

---

### `scripts/02_layer_exclusivity_alluvial.R`
Goal: quantify and visualize **layer exclusivity** of viral genera.

Key definitions:
- A genus is **present** in a layer if `Abundance ≥ 0.5%` (threshold configurable).
- A genus is **layer-unique** if present in **exactly one** layer.

Outputs:
- **Alluvial plot**: MAT layer → Genus, colored by `Layer-unique` vs `Shared`.
- **CSV export** listing genera that are unique to a single layer:
  - `outputs/MAT_layer_unique_genera.csv`

Recommended saved output:
- `outputs/MAT_layer_exclusivity_alluvial.png` (+ optional PDF)

---

### `scripts/03_prokka_functional_profile.R`
Goal: summarize **functional annotation patterns** across layers using Prokka.

Figure: **2×2 composite** (paper-ready)
- **A)** Feature composition (ftype; e.g., CDS vs tRNA)
- **B)** Fraction of hypothetical proteins among CDS
- **C)** Top 15 annotated products (excluding “hypothetical protein”)
- **D)** Keyword-based functional proxy (CDS categories)

Recommended saved output:
- `outputs/MAT_Prokka_composite.png` (+ optional PDF)

---

## 5) How to run (from terminal)

From repository root:

```bash
Rscript scripts/01_taxonomy_profiles.R
Rscript scripts/02_layer_exclusivity_alluvial.R
Rscript scripts/03_prokka_functional_profile.R
```

---

## 6) Reproducibility notes (important)

### Avoid absolute paths
Your current Prokka section uses:
```r
setwd('/Users/katiaavinapadilla/Downloads/')
```
For GitHub, replace with **relative paths**, e.g.:
- read inputs from `data/`
- write outputs to `outputs/`

### Layer order is fixed (surface → depth)
All figures assume:
- `Mat 1` … `Mat 6` (Mat 1 = surface)

---

## 7) Key parameters you can tune

### Taxonomy plots
- `topN <- 10` (Top phyla / Top species)
- Ordering of legend (e.g., keep `Other` at the end)

### Exclusivity analysis
- `presence_threshold <- 0.5`  
  Increase (e.g., 1.0) to focus on stronger signals; decrease (e.g., 0.25) if few genera/edges pass.

### Prokka functional summary
- `topN <- 15` (top products in panel C)
- Keyword mapping in panel D (edit `keyword_map` to match your biology)

---

## 8) Outputs for the paper

Recommended export options:
- PNG at **300 dpi** for drafts/slides.
- PDF (vector) for final submission:

```r
ggsave("outputs/MAT_Prokka_composite.pdf",
       plot = final,
       width = 16, height = 10,
       device = cairo_pdf)
```

---

## 9) Citation / Acknowledgments

If you use these scripts in a manuscript, cite:
- Prokka (for annotation)
- ggalluvial/patchwork/tidyverse packages as appropriate
- and include your pipeline reference (MetaConexus, etc.) if this repo is linked to the workflow.

---

## Maintainer

Katia Aviña-Padilla  
Project: Stratified MAT virome (Cuatro Ciénegas, Mexico)
