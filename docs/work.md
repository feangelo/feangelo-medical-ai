# Work

<p class="page-intro">Public work is added only when its source, method, limitations, and status can be documented. The portfolio now includes one in-progress medical imaging learning case alongside its repository engineering and scientific documentation infrastructure.</p>

## Case001 — RIDER-LUNG-CT slice-thickness segmentation agreement

**Type:** Quantitative imaging learning case · **Status:** In Progress

This single-case pilot compares investigator-generated Grow from Seeds masks across native 1.25,
2.5, and 5 mm STANDARD reconstructions. It documents lesion-volume variation, pairwise Dice,
Average Distance, HD95, maximum Hausdorff distance, visual quality control, provenance, and
limitations without publishing medical-image binaries.

The measured relationship was non-monotonic, and the closest pair in this case cannot establish
a generally superior reconstruction thickness. The work is exploratory, not clinical validation
or population evidence.

[View Case001 on GitHub](https://github.com/feangelo/feangelo-medical-ai/tree/main/cases/Case001_CT_Lung_Slice_Thickness){ .portfolio-button .portfolio-button--small target="_blank" rel="noopener" }

## Reproducible case standard

**Type:** Repository engineering · **Status:** In progress

The repository contains a governed template for future medical imaging cases. It separates source references, segmentations, models, measurements, statistics, radiomics, reports, and publication material while requiring explicit data classification and privacy review.

The standard currently provides:

- a structured `case.yaml` source of truth;
- privacy and provenance requirements for synthetic, open-dataset, or public data;
- reproducibility and segmentation-quality checklists;
- explicit status boundaries between planned, validated, and published work;
- reserved future-analysis areas that do not imply completed capability.

[Read the case standard](case-standard.md){ .portfolio-button .portfolio-button--small }

**Limitations:** The standard supports the current learning case, but case-specific validation and broader reproducibility evidence remain incomplete.

## Learning documentation automation

**Type:** Python tooling · **Status:** Implemented and tested

The `create_lesson.py` command creates consistently named lesson records from the repository template. It supports a non-destructive preview and refuses to overwrite an existing lesson. Focused tests cover title-to-filename conversion, dry-run behavior, creation, and overwrite protection.

This is lightweight documentation automation, not a medical image-processing pipeline.

[Review the development approach](development.md){ .portfolio-button .portfolio-button--small }

## Quality and publication pipeline

**Type:** DevOps and documentation · **Status:** Implemented

GitHub Actions validates Python code, Ruff formatting, tests, and the MkDocs site in strict mode. A separate least-privilege workflow builds the static site and publishes the reviewed artifact to GitHub Pages.

This infrastructure supports traceability and maintenance. It does not validate scientific or clinical performance.

[View the repository](https://github.com/feangelo/feangelo-medical-ai){ .portfolio-button .portfolio-button--small target="_blank" rel="noopener" }

## Case-record standard

When publishable work becomes available, each case entry will report:

| Scientific record | Required information |
|---|---|
| Problem | Specific technical question and intended use |
| Data | Modality, anatomy, provenance, license, and classification |
| Method | Tools, versions, parameters, corrections, and decisions |
| Result | Measured outputs without unsupported interpretation |
| Validation | Reference standard, quality checks, uncertainty, and metrics |
| Limitations | Data, method, scope, and generalization boundaries |
| Reproducibility | Configuration, code, versions, and repeatable instructions |

No placeholder or in-progress case is presented as validated work.
