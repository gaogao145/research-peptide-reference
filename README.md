---
license: cc-by-4.0
language:
- en
pretty_name: Research Peptide Physicochemical Reference
tags:
- chemistry
- peptides
- biochemistry
- reference-data
size_categories:
- n<1K
configs:
- config_name: default
  data_files: research_peptides.csv
---

# Research Peptide Physicochemical Reference
Published by **OmicPeptide** — [omicpeptide.com](https://omicpeptide.com/) · Official dataset page: [omicpeptide.com/research/dataset](https://omicpeptide.com/research/dataset/)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25322618.svg)](https://doi.org/10.5281/zenodo.25322618) [![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/) [![Hugging Face](https://img.shields.io/badge/Hugging%20Face-dataset-yellow)](https://huggingface.co/datasets/OmicPeptide/research-peptide-reference) [![Kaggle](https://img.shields.io/badge/Kaggle-dataset-20BEFF)](https://www.kaggle.com/datasets/omicpeptide/research-peptide-reference)

A small, clean reference table of **61 synthetic peptides and related research compounds**, with CAS number, molecular formula, molecular weight and a one-line description of what each compound is studied for in the laboratory.

Official dataset page (citation, corrections log and full table): https://omicpeptide.com/research/dataset/

Useful for molecular-weight and molarity look-ups, teaching, cheminformatics exercises and quick look-ups.

## Quick start

```python
import pandas as pd

url = "https://raw.githubusercontent.com/gaogao145/research-peptide-reference/main/research_peptides.csv"
df = pd.read_csv(url)
print(df[["name", "molecular_formula", "molecular_weight_g_mol"]].head())
```

## How to cite

Please cite the concept DOI, which always resolves to the latest version: [10.5281/zenodo.25322618](https://doi.org/10.5281/zenodo.25322618). GitHub's "Cite this repository" button uses `CITATION.cff`.

## Files

| File | Format |
|---|---|
| `research_peptides.csv` | CSV, one row per compound |
| `research_peptides.json` | Same data as JSON |

## Columns

| Column | Description |
|---|---|
| `name` | Common research name |
| `cas_number` | CAS Registry Number (blank where no CAS number is assigned or none could be verified, e.g. some short bioregulator peptides) |
| `molecular_formula` | Hill-notation molecular formula |
| `molecular_weight_g_mol` | Average molecular weight in g/mol |
| `category` | Broad research area |
| `research_summary` | One-sentence description of the compound's laboratory research context |
| `reference_page` | Longer reference article for the compound |

## Version history

- v1.2 (2026-12-21): corrected GHK-Cu and AHK-Cu (copper complex, minus 2 H), IGF-1 LR3 (CAS 143045-27-6; disulfide-bonded MW) and IGF-1 DES (disulfide-bonded MW); Gonadorelin and Triptorelin now list the free-peptide CAS matching the free-peptide formula; MGF CAS removed (no verifiable registry record).
- v1.1 (2026-12-21): removed the per-compound calculator link column; data values unchanged.
- v1.0 (2026-12-17): initial release.

## Quality checks

- Every molecular weight was re-calculated from its molecular formula using standard atomic weights; all 61 agree within 1%.
- Every CAS number passes the CAS check-digit test.
- Blends, recombinant proteins, cosmetic complexes and multi-ingredient mixtures were **excluded**, because they have no single defined formula.

Please open an issue if you spot an error.

## Intended use

Reference data for laboratory and educational purposes only. Nothing here is medical advice, dosing guidance or a statement that any compound is safe or effective for human or veterinary use.

## License and citation

CC BY 4.0. Please credit:

> OmicPeptide Research Center, *Research Peptide Physicochemical Reference* (2026). https://omicpeptide.com/research/encyclopedia/

## Disclosure

This dataset is maintained by OmicPeptide (https://omicpeptide.com), an online supplier of research-use-only peptides. The dataset contains no prices or product listings.

Published by **OmicPeptide** — [omicpeptide.com](https://omicpeptide.com/) · Official dataset page: 
Published by **OmicPeptide** — [omicpeptide.com](https://omicpeptide.com/) · Official dataset page: 
