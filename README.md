# LightCDC CDC benchmark reproduction — CS877 Deliverable 3

This repository package contains the Results and Discussion report, the executed Jupyter notebook, the notebook-generated visual evidence, and compact CSV result summaries.

## Main files

- `main.pdf` — compiled 11-page report.
- `main.tex` — LaTeX source for the report.
- `refs.bib` — BibTeX bibliography. The EnCropNet author list and publication metadata have been completed from the publisher record.
- `manuscript_plan.tex` — project manuscript plan.
- `notebook/LightCDC_v11_architecture_comparison.ipynb` — executed notebook with saved cell outputs.
- `figs/` — report figures and original notebook-exported images, including crop examples, five-seed confusion matrices, Confident Learning galleries and blind-audit galleries.
- `results/` — CSV summaries for architecture comparisons, per-seed results, confusion matrices, Confident Learning conditions and blind audits.
- `scripts/verify_package.py` — checks that the report figures, bibliography, notebook outputs and result summaries are present (it does not retrain models).
- `cas-dc.cls`, `cas-common.sty`, `cas-model2-names.bst` — Elsevier CAS template files.
- `fonts/` — bundled Tinos font files used for Times-family typography.

## Compile the report

The report uses `fontspec`, so compile with **XeLaTeX** (not pdfLaTeX):

```bash
xelatex main.tex
bibtex main
xelatex main.tex
xelatex main.tex
```

In Overleaf, select **XeLaTeX** under Menu → Settings → Compiler, and set `main.tex` as the main document.

## Notebook execution status

The notebook's saved final output records completion without errors on 12 December 2026 and a total runtime of 195.1 minutes. The architecture-comparison section records 20 completed runs (four architectures × five seeds; 2.74 hours). The notebook also contains saved outputs for the five-seed LightCDC runs, confusion matrices, sensitivity sweep, Confident Learning experiments and blind audits. The report uses those saved notebook outputs; the training pipeline depends on the original Colab/Google Drive dataset and checkpoint paths and is not automatically rerun by compiling the LaTeX report.

## Reproducibility notes

- The official test set contains 2,000 images (1,000 per class).
- The primary LightCDC result uses five seeds and the authors' validation-loss checkpoint-selection rule: **87.77 ± 0.26%**.
- The confusion-matrix CSV and figure give the exact per-seed counts.
- Confident Learning flags are candidates for review, not proof that a label is wrong. Blind-audit rates are disagreements by one auditor and are described with that limitation in the report.
- The ZIP includes notebook-exported sample images and audit galleries, not the underlying full CDC dataset or training checkpoints.

## Font note

The bundled font is **Tinos**, a metrically compatible Times-family substitute. It is not the proprietary Microsoft Times New Roman font. If exact Times New Roman is required, provide the licensed `.ttf` files and replace the font selection in `cas-dc.cls`.


## Figure scope in the report

The manuscript contains a compact damaged/non-damaged crop example figure only in the novelty section. The five confusion matrices are for the five LightCDC seeds in notebook Section 6D. The four additional backbones in the five-model comparison have saved per-seed metrics, but the executed notebook did not save per-image predictions for those runs, so their confusion matrices are not fabricated or inferred. The bibliography is text-only; all figures are kept in the relevant report sections and flushed before the references.

