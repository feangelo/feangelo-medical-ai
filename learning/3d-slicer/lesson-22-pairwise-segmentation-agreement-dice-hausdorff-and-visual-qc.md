# Lesson 22 – Pairwise Segmentation Agreement: Dice, Hausdorff Metrics, Visual QC, and Volume Variation

**Learning path:** 3D Slicer
**Date:** 2026-09-08
**Status:** Learning record
**Scope:** Pairwise spatial comparison of three investigator-generated Grow from Seeds segmentations from one public RIDER-LUNG-CT case; no established ground truth, cohort analysis, statistical inference, radiomics analysis, clinical validation, or claim of superior reconstruction thickness

**Continuation:** 2026-09-17 — conceptual interpretation only; no new RIDER mask measurements or visual QC were performed in this session. The experimental tables below remain the previously documented 2026-09-08 results.

## Objectives

- Compare the harmonized 1.25, 2.5, and 5 mm STANDARD segmentations pairwise.
- Use 3D Slicer Segment Comparison to calculate Dice, Average Distance, HD95, and maximum Hausdorff distance.
- Interpret overlap and boundary-distance metrics together rather than in isolation.
- Integrate pairwise metrics with coronal visual quality control and lesion-volume variation.
- Keep the dataset-provided 2.5 mm reference segmentation separate from the primary GFS comparison.
- Distinguish reconstruction-condition measurement variation from longitudinal biological growth.
- Examine why the relative importance of an absolute measurement difference depends on lesion size.
- Define the transition from a single-case pilot to a future cohort-level study.

## Scientific Background

### Continuity from Lesson 21

Lesson 21 completed the first single-case native slice-thickness volume pilot using the same
public RIDER-LUNG-CT subject, STANDARD reconstruction kernel, and harmonized general Grow from
Seeds (GFS) method. The volumes were non-monotonic across 1.25, 2.5, and 5 mm. Total volume,
however, cannot describe where masks agree or how their surfaces differ.

Lesson 22 added spatial agreement and boundary-distance measurements. It remains a single-case
exploratory learning experiment, not evidence that one slice thickness is superior.

### Dataset, case, and experimental conditions

| Field | Value |
|---|---|
| Dataset | RIDER-LUNG-CT |
| Source | The Cancer Imaging Archive (TCIA) |
| DOI | [`10.7937/k9/tcia.2015.u1x8a5nr`](https://doi.org/10.7937/k9/tcia.2015.u1x8a5nr) |
| Public research subject | `RIDER-1129164940` |
| Study date | 2006-09-05 |
| Study Instance UID | `1.3.6.1.4.1.14519.5.2.1.295526028989915648257590762384148204592` |
| Scanner | GE MEDICAL SYSTEMS LightSpeed16 |
| Reconstruction kernel | STANDARD |
| Native slice thicknesses | 1.25, 2.5, and 5 mm |

The primary comparison used three investigator-generated segmentations:

| Thickness | Segment label | Method |
|---:|---|---|
| 1.25 mm | `Lesion_1p25mm_STANDARD` | Grow from Seeds |
| 2.5 mm | `Lesion_2p5mm_STANDARD_GFS` | Grow from Seeds |
| 5.0 mm | `Lesion_5mm_STANDARD` | Grow from Seeds |

The dataset-provided native 2.5 mm SEG remained separate as a **dataset-provided reference
segmentation**. It was not called ground truth and was not substituted into the primary
slice-thickness comparison.

### Complementary metric roles

Dice measures volumetric overlap on a scale from 0 to 1. It does not fully characterize where
surface discrepancies occur. Boundary metrics provide complementary information:

- **Average Distance** reports the module's average surface-distance result. This exact label is
  retained because equivalence with another specifically named average-surface metric was not
  established in this lesson.
- **Maximum Hausdorff distance** is highly sensitive to the most extreme surface discrepancy.
- **HD95** uses the 95th percentile of the surface-distance distribution, reducing domination by
  the most extreme 5% of distances while preserving a high-end boundary-disagreement measure.

HD95 is not arbitrary outlier removal. A localized contour discrepancy can strongly influence
maximum Hausdorff distance while having less influence on HD95.

### Technical variation is not biological growth

A difference between reconstructions of the same examination is a measurement difference across
technical and segmentation conditions. It is **not longitudinal tumor growth**. Biological
growth requires comparison across time points. Technical measurement variability can mimic or
obscure biological change, so method repeatability and expected variability should be understood
before longitudinal changes are interpreted.

The relative importance of an absolute difference also depends on lesion magnitude:

```text
2 cm³ / 100 cm³ × 100 = 2%
2 cm³ / 10 cm³ × 100  = 20%
```

Small lesions may also contain a larger proportion of boundary voxels, potentially increasing
sensitivity to partial-volume and contour effects. This motivates future lesion-size
stratification; it was not tested in the present case.

## Practical Workflow

### 1. Primary volume context

The primary GFS volumes from Lesson 21 were retained from Segment Statistics:

| Slice Thickness | Volume (cm³) |
|---:|---:|
| 1.25 mm | 88.6042 |
| 2.5 mm GFS | 102.2960 |
| 5.0 mm | 92.9324 |

Using the first condition in each pair as the reference:

| Comparison | Absolute Volume Change (cm³) | Percentage Volume Change |
|---|---:|---:|
| 1.25 → 2.5 mm | +13.6918 | +15.45% |
| 1.25 → 5.0 mm | +4.3282 | +4.88% |
| 2.5 → 5.0 mm | −9.3636 | −9.15% |

These are reconstruction/segmentation-condition measurement differences, not change over time.

### 2. Segment Comparison workflow

The three GFS masks were loaded for pairwise evaluation in 3D Slicer Segment Comparison. Each
pair was assigned a reference and comparison segment, the module computed overlap and distance
results, and the displayed values were recorded. The module-reported reference volumes differed
slightly from the Segment Statistics values for two masks. These representation-dependent values
were preserved with the pairwise output but were not silently substituted into the primary
volume-change calculations.

### 3. Pairwise quantitative results

| Comparison | Dice | Average Distance (mm) | HD95 (mm) | Maximum Hausdorff (mm) |
|---|---:|---:|---:|---:|
| 1.25 vs 2.5 mm GFS | 0.864277 | 1.33425 | 5.14387 | 18.0645 |
| 1.25 vs 5.0 mm | 0.882508 | 0.932315 | 4.22333 | 12.5669 |
| 2.5 mm GFS vs 5.0 mm | 0.867326 | 1.02908 | 4.66605 | 16.4045 |

The full module output context was:

| Reference → Comparison | Reference Volume (cc) | Compare Volume (cc) | Dice | Average Distance (mm) | HD95 (mm) | Maximum Hausdorff (mm) |
|---|---:|---:|---:|---:|---:|---:|
| 1.25 → 2.5 mm GFS | 88.7064 | 102.296 | 0.864277 | 1.33425 | 5.14387 | 18.0645 |
| 1.25 → 5.0 mm | 88.4985 | 92.9324 | 0.882508 | 0.932315 | 4.22333 | 12.5669 |
| 2.5 mm GFS → 5.0 mm | 102.156 | 92.9324 | 0.867326 | 1.02908 | 4.66605 | 16.4045 |

Segment Statistics remained the source for the harmonized volume table and percentage-change
calculations. Segment Comparison values remained the source for the pair-specific module output.

### 4. Coronal visual quality control

Visual QC was performed primarily in the coronal plane by toggling segmentation visibility and
reviewing overlap and contour differences.

#### 1.25 versus 2.5 mm GFS

The 2.5 mm segmentation included more peripheral contour regions than the 1.25 mm segmentation.
This coincided with its approximately 15.45% greater Segment Statistics volume. The peripheral
regions were not called definitively outside the lesion because no ground truth was established.

#### 1.25 versus 5.0 mm

Visual overlap appeared closer in this case, with smaller and more localized differences at
peripheral and superior/inferior boundaries. This was consistent with this pair having the
highest Dice and the lowest Average Distance, HD95, and maximum Hausdorff distance among the
three comparisons. It does not show that 5 mm is generally superior.

#### 2.5 mm GFS versus 5.0 mm

Central overlap was relatively good. Differences were more evident at peripheral contours and
near superior/inferior extents where the lesion appeared or disappeared.

### 5. Integrated single-case interpretation

In this case:

- 1.25 versus 5 mm had greater measured spatial agreement than 1.25 versus 2.5 mm;
- the 2.5 mm GFS segmentation produced the largest Segment Statistics volume;
- volume behavior was non-monotonic as thickness increased;
- the pair appearing closest during coronal QC also had the highest Dice and lowest recorded
  distance metrics.

The result does not establish a causal thickness effect or reconstruction superiority. Possible
contributors include partial-volume effects, reconstruction-dependent boundary representation,
boundary ambiguity, segmentation-method sensitivity, observer-dependent seed placement, and
lesion geometry. These remain hypotheses. Respiratory differences were not attributed to the
thickness conditions because separate acquisitions were not established for this comparison.

### 6. Case-study publication

The experiment was organized as
[`Case001_CT_Lung_Slice_Thickness`](https://github.com/feangelo/feangelo-medical-ai/tree/main/cases/Case001_CT_Lung_Slice_Thickness).
The public case record contains metadata, derived numerical tables, visual-QC notes, provenance,
and limitations. It does not contain raw DICOM, NRRD, MRML scenes, segmentation files, or
screenshots.

### 7. Conceptual interpretation continuation (2026-09-17)

This discussion revisited the meaning of the existing measurements; it did **not** repeat Segment
Comparison, calculate new RIDER Dice/HD95 values, or perform new visual QC. The examples in this
subsection are hypothetical teaching examples, not experimental RIDER-LUNG-CT results.

**From volume to overlap.** Two masks may each contain 100 voxels yet occupy different locations.
Equal volume is therefore not spatial agreement. Dice begins with their intersection: if two
100-voxel masks share 80 voxels, `2 × 80 / (100 + 100) = 0.80`. If they contain exactly the same
voxels, Dice is 1. A 60-voxel mask fully contained in a 100-voxel mask instead gives
`2 × 60 / (100 + 60) = 0.75`: containment of one mask is not perfect agreement between both.
Dice 0.80 does not mean “80% of the lesion is correct”; correctness requires an appropriately
defined reference standard and validation design.

**From overlap to surface distance.** A small, distant component or localized contour extension
may leave most voxels overlapping and Dice high while producing a large maximum Hausdorff
distance. For example, a hypothetical Dice of 0.98 could coexist with an approximately 30 mm
extreme surface discrepancy. Maximum Hausdorff distance is sensitive to such extremes. HD95
summarizes a high percentile of surface distances and is less dominated by a single extreme
point. In another hypothetical comparison, two masks or models could both have Dice 0.94 while
their HD95 values are 2 and 12 mm. An HD95 of 12 mm does **not** itself identify one isolated
outlier 12 mm away; it is a percentile, not the maximum point. These examples do not establish
clinical correctness or model performance.

**Metric → observation → hypothesis → visual QC → qualified interpretation.** Dice describes
global overlap; Hausdorff-type metrics add surface-distance information; visual QC helps locate
and investigate disagreement. No metric alone identifies its cause. Segmentation behavior,
image characteristics, partial volume, reconstruction, preprocessing, geometry, artifacts,
manual editing, and lesion anatomy are possible contributors, not causes demonstrated here.
Likewise, a smaller mask might represent biological change in a different longitudinal design;
mask difference is not automatically segmentation error. That treatment example is not part of
this same-study reconstruction pilot.

A separate **hypothetical teaching example — not an experimental result** compared 1.25 vs
2.5 mm (`Dice 0.82`, `HD95 6 mm`) with 1.25 vs 5 mm (`Dice 0.90`, `HD95 3 mm`). The latter pair
would have higher overlap and lower high-percentile surface distance *under those assumed
values*, prompting boundary review in 3D Slicer rather than an immediate causal conclusion.
A described contour extending outward at 2.5 mm was also a teaching scenario, not a new QC
observation. The actual RIDER results remain only in the experimental tables above.

**Limits of interpretation.** Neither the existing non-monotonic single-case pattern nor the
hypothetical comparison proves that increasing slice thickness progressively worsens agreement;
neither proves that thickness has no effect. This pilot is exploratory and useful for pipeline
development and hypothesis generation, not generalization. Different segmentation approaches,
image/reconstruction characteristics, contour definitions, and lesion properties may contribute
to variability, but their individual effects were not isolated.

The final concept studied was lesion-size-dependent *relative* importance of an absolute spatial
discrepancy. With a hypothetical 2 mm boundary difference, `2 / 4 × 100 = 50%` for a 4 mm
structure, whereas `2 / 40 × 100 = 5%` for a 40 mm structure. These are simplified dimensional
comparisons, **not** volume errors or Dice reductions: three-dimensional geometry and the area
of affected boundary matter. This connects to the magnitude-dependent measurement reasoning in
[Lesson 14](lesson-14-magnitude-dependent-agreement-proportional-bias-and-heteroscedasticity.md).
No lesion-size analysis was performed here. The concepts prepare future Medical AI validation
reasoning, but no AI model was evaluated.

### Lesson 22 checkpoint

**Completed on 2026-09-08:** three pairwise Segment Comparison measurements, volume-variation
context, coronal visual QC, integrated single-case interpretation, and a governed public case record.

**Studied on 2026-09-17:** conceptual Dice examples, the complementary roles and limits of
surface-distance metrics and visual QC, metric-to-hypothesis reasoning, single-case limits, and
the relative importance of spatial discrepancy by lesion size. No new practical analysis was done.

**Observed:** 1.25 versus 5 mm was the closest measured pair in this case; 2.5 mm GFS had the
largest volume; the volume relationship was non-monotonic; contour differences were most visible
peripherally and near superior/inferior extents.

**Uncertain:** the causal contribution of slice thickness, partial-volume effects, algorithm
behavior, seed placement, boundary ambiguity, and lesion geometry remains unresolved.

**Not completed:** cohort analysis, repeatability, interobserver analysis, statistical inference,
lesion-size stratification, comparison with an established ground truth, or radiomics. Independent
critical validation and professional mastery of Dice, Hausdorff distance, or HD95 are not claimed;
conceptual interpretation is at an introductory understanding stage.

## Quality Checklist

- [x] Public RIDER-LUNG-CT case and study documented.
- [x] Same subject and lesion compared across conditions.
- [x] Native 1.25, 2.5, and 5 mm reconstructions used.
- [x] STANDARD kernel held constant.
- [x] Primary GFS masks kept separate from the dataset-provided 2.5 mm reference segmentation.
- [x] Segment Statistics volumes and pairwise volume changes retained from Lesson 21.
- [x] Segment Comparison used for all three pairwise spatial comparisons.
- [x] Dice recorded for all three pairs.
- [x] Average Distance recorded under the module's displayed label.
- [x] HD95 and maximum Hausdorff distance recorded for all three pairs.
- [x] Coronal visual QC performed by toggling segmentation visibility.
- [x] Quantitative results interpreted together with visual observations.
- [x] Segment Comparison and Segment Statistics volume values kept methodologically separate.
- [x] Technical measurement differences distinguished from longitudinal growth.
- [x] Limitations and hypotheses documented without causal claims.
- [x] Governed Case 1 documentation created without medical-image binaries.
- [x] Conceptual continuation distinguishes hypothetical examples from earlier measured results.
- [x] No new RIDER metric computation or QC claimed for the 2026-09-17 session.
- [ ] Validate mask geometry and alignment independently of successful module execution.
- [ ] Compare the dataset-provided 2.5 mm reference segmentation spatially with the 2.5 mm GFS mask.
- [ ] Perform intraobserver repeatability or interobserver reproducibility analysis.
- [ ] Analyze multiple subjects or stratify lesions by size.
- [ ] Perform cohort-level statistical inference or radiomics analysis.

## Lessons Learned

1. Volume similarity and spatial agreement answer different questions.
2. Dice should be interpreted with boundary metrics and visual QC.
3. Average Distance describes typical surface separation, while HD95 and maximum Hausdorff characterize high-end and extreme discrepancies.
4. Maximum Hausdorff distance can be strongly influenced by a localized contour discrepancy.
5. HD95 provides a robust high-end summary without being arbitrary outlier removal.
6. Segment Comparison outputs and Segment Statistics measurements should retain their computational provenance.
7. Reconstruction-condition volume differences are not longitudinal biological growth.
8. Technical measurement variability can mimic or obscure biological change.
9. The relative importance of an absolute difference depends on lesion magnitude.
10. Small lesions may be especially sensitive to boundary and partial-volume effects.
11. A result from one case cannot establish a generally superior reconstruction thickness.
12. Non-monotonic findings should not be forced into a simple thickness-response narrative.
13. Dataset-provided and investigator-generated segmentations must not be mixed silently.
14. Detecting and documenting uncertainty is part of quantitative-imaging quality control.
15. Equal volume does not imply equal spatial overlap; Dice depends on the intersection of masks.
16. Complete containment of a smaller mask does not imply Dice 1 or establish correctness.
17. A high Dice can coexist with localized surface disagreement; HD95 is a percentile, not a
    label for one extreme outlier.
18. Metrics quantify disagreement but do not identify its cause; a hypothesis needs visual QC
    and an explicitly limited interpretation.
19. The same absolute boundary difference can have different relative importance for different
    lesion sizes; a dimensional percentage is not a volume or Dice error.

## Future Learning Directions

- First verify geometry and alignment of the actual RIDER masks independently, then continue
  their pairwise spatial comparison and review the recorded metrics against those checks.
- Define a cohort protocol before inspecting cohort-level outcomes.
- Study descriptive statistics, including mean, median, standard deviation, and distributions of percentage volume changes.
- Preserve paired comparisons because reconstruction conditions belong to the same subjects.
- Plan lesion-size stratification and examine magnitude-dependent measurement variability.
- Add intraobserver repeat segmentation and interobserver analysis when additional observations become available.
- Distinguish systematic patterns from random variability and technical variation from biological change.
- Verify the assumptions of any future inferential method before calculating p-values.
- Spatially compare the dataset-provided 2.5 mm reference segmentation with the investigator-generated 2.5 mm GFS mask in an appropriately controlled analysis.
- Expand surface-metric interpretation only with documented geometry, computational definitions, and QC.
- Defer radiomics until reconstruction, segmentation, geometry, and measurement procedures are sufficiently controlled.
- Continue Scientific English through metric definitions, paper and standards reading, GitHub documentation, professional reporting, and oral interpretation of uncertainty.
- Do not present this educational case as medical-device validation, diagnostic evidence, a clinical service, or population-level proof.
