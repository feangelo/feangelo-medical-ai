# Case001 – RIDER-LUNG-CT Native Slice-Thickness Segmentation Agreement

> Public, single-case exploratory learning study. This case is not clinical validation, diagnostic software, a medical service, or evidence that one reconstruction thickness is superior.

## Overview

| Field | Value |
|---|---|
| Case ID | `Case001` |
| Status | In Progress; public learning documentation |
| Data classification | Open dataset |
| Modality | CT |
| Anatomy | Lung / pulmonary lesion |
| Public research subject | `RIDER-1129164940` |
| Study date | 2006-09-05 |
| Study Instance UID | `1.3.6.1.4.1.14519.5.2.1.295526028989915648257590762384148204592` |
| Equipment | GE MEDICAL SYSTEMS LightSpeed16 |
| Reconstruction kernel | STANDARD |

## Objective

Explore lesion-volume variation and pairwise spatial agreement across native 1.25, 2.5, and
5 mm STANDARD reconstructions while using the same general investigator-generated Grow from
Seeds segmentation method.

## Data source and governance

- **Dataset:** RIDER-LUNG-CT, Version 3.
- **Provider:** The Cancer Imaging Archive (TCIA).
- **DOI:** [`10.7937/k9/tcia.2015.u1x8a5nr`](https://doi.org/10.7937/k9/tcia.2015.u1x8a5nr).
- **Image-data license:** CC BY 4.0, as recorded during the dataset audit.
- **Identifier status:** the subject code is a public, de-identified TCIA research identifier.
- **Repository content:** documentation, public metadata, aggregate derived measurements, and QC observations only.
- **Excluded:** raw DICOM, NRRD volumes, segmentation binaries, MRML scenes, and screenshots.

The original dataset and its licenses remain under their source terms. Repository documentation
does not grant additional rights to third-party data.

## Segmented structure

One pulmonary lesion was segmented independently on each native reconstruction condition:

| Thickness | Series | Segment | Primary method |
|---:|---:|---|---|
| 1.25 mm | 100 | `Lesion_1p25mm_STANDARD` | Grow from Seeds |
| 2.5 mm | 2 | `Lesion_2p5mm_STANDARD_GFS` | Grow from Seeds |
| 5.0 mm | 101 | `Lesion_5mm_STANDARD` | Grow from Seeds |

A dataset-provided 2.5 mm reference segmentation was preserved separately and was not used as a
replacement for the primary 2.5 mm GFS mask.

## Tools and environment

| Tool | Version | Purpose |
|---|---|---|
| 3D Slicer | 5.10.0 | DICOM review, Grow from Seeds segmentation, Segment Statistics, Segment Comparison, and visual QC |
| TCIA / NBIA | Public collection interface and Data Retriever | Dataset provenance, series selection, and download |

## Method

1. Select the native 1.25, 2.5, and 5 mm STANDARD CT series from the same public study.
2. Create investigator-generated lesion masks with the same general Grow from Seeds workflow.
3. Inspect every mask through multi-planar, slice-by-slice visual QC before acceptance.
4. Record physical volume with Segment Statistics.
5. Preserve the dataset-provided 2.5 mm SEG separately from the experimental GFS mask.
6. Compare the three GFS masks pairwise with Segment Comparison.
7. Review coronal overlap and contour differences by toggling mask visibility.
8. Interpret overlap, distance, volume, and visual findings together.

Seed placement remained observer and resolution dependent; the general method was harmonized,
not identically initialized.

## Challenges and decisions

- STANDARD kernel was held constant to avoid intentionally mixing kernel and thickness effects.
- The initial use of a dataset-provided 2.5 mm SEG created a segmentation-provenance confound.
- The provided SEG was preserved, and a new 2.5 mm GFS mask was created for the primary comparison.
- Small differences between Segment Statistics and Segment Comparison volumes were not mixed silently.
- Pairwise metrics were interpreted with visual QC and not as stand-alone proof of correctness.

## Results

### Segment Statistics volume

| Slice Thickness | Kernel | Workflow | Voxel Count | Volume (cm³) |
|---:|---|---|---:|---:|
| 1.25 mm | STANDARD | Grow from Seeds | 101,437 | 88.6042 |
| 2.5 mm | STANDARD | Grow from Seeds | 58,556 | 102.2960 |
| 5.0 mm | STANDARD | Grow from Seeds | 26,598 | 92.9324 |

### Volume variation

| Comparison | Absolute Volume Change (cm³) | Percentage Volume Change |
|---|---:|---:|
| 1.25 → 2.5 mm | +13.6918 | +15.45% |
| 1.25 → 5.0 mm | +4.3282 | +4.88% |
| 2.5 → 5.0 mm | −9.3636 | −9.15% |

These are technical measurement differences across reconstruction and segmentation conditions,
not longitudinal tumor growth.

### Pairwise spatial agreement

| Comparison | Dice | Average Distance (mm) | HD95 (mm) | Maximum Hausdorff (mm) |
|---|---:|---:|---:|---:|
| 1.25 vs 2.5 mm GFS | 0.864277 | 1.33425 | 5.14387 | 18.0645 |
| 1.25 vs 5.0 mm | 0.882508 | 0.932315 | 4.22333 | 12.5669 |
| 2.5 mm GFS vs 5.0 mm | 0.867326 | 1.02908 | 4.66605 | 16.4045 |

The result table and computational provenance are expanded in
[`Measurements/results.md`](Measurements/results.md).

## Visual quality control

- **1.25 vs 2.5 mm GFS:** the 2.5 mm mask included more peripheral contour regions; these were not classified as definitively outside the lesion.
- **1.25 vs 5.0 mm:** overlap appeared closer, with smaller localized peripheral and superior/inferior differences.
- **2.5 mm GFS vs 5.0 mm:** central overlap was relatively good, with greater differences at peripheral and superior/inferior extents.

In this case, 1.25 versus 5 mm had the highest Dice and lowest recorded distance metrics. This
does not establish general superiority of the 5 mm reconstruction.

## Limitations

- One subject and one lesion.
- One primary observer using semiautomatic Grow from Seeds.
- Observer- and resolution-dependent seed placement.
- No established ground truth for the GFS comparison.
- No independently completed repeatability or reproducibility analysis.
- No causal or population-level inference.
- The dataset-provided 2.5 mm reference and investigator-generated 2.5 mm GFS masks have different provenance.
- Possible partial-volume, boundary, algorithm, observer, and geometry contributions remain unresolved.

## Conclusion

The single case showed measurable, non-monotonic volume variation and incomplete spatial
agreement across native reconstruction thicknesses. The 1.25-versus-5 mm pair was closest by the
recorded overlap and distance metrics, but the result cannot establish a generally preferable
thickness or isolate a causal mechanism.

## Next steps

- Move from one case to a pre-specified multi-subject cohort.
- Add descriptive summaries and paired comparisons without premature inferential claims.
- Evaluate repeatability, observer variability, lesion size, and magnitude-dependent effects.
- Compare the dataset-provided 2.5 mm reference segmentation with the 2.5 mm GFS mask spatially.
- Maintain geometry, segmentation, metric, and visual-QC provenance throughout expansion.

See [Lesson 22](../../learning/3d-slicer/lesson-22-pairwise-segmentation-agreement-dice-hausdorff-and-visual-qc.md).
