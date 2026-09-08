# Lesson 21 – RIDER-LUNG-CT: Native Slice-Thickness Volume Experiment

**Learning path:** 3D Slicer
**Date:** 2026-09-07
**Status:** Learning record
**Scope:** Complete single-case pilot across native 1.25, 2.5, and 5 mm STANDARD reconstructions using harmonized Grow from Seeds segmentation and lesion-volume comparison; no spatial-overlap metric, surface-distance metric, radiomics analysis, population inference, or clinical validation

## Objectives

- Extend the experimental segmentation workflow from the 1.25 mm reconstruction to native 2.5 and 5 mm reconstructions.
- Hold reconstruction kernel constant while comparing reconstruction thicknesses.
- Segment the same pulmonary lesion using a harmonized Grow from Seeds workflow.
- Perform slice-by-slice and multi-planar visual quality control before accepting each segmentation.
- Record voxel count and physical lesion volume using Segment Statistics.
- Calculate absolute and percentage volume changes across reconstruction conditions.
- Identify changing segmentation provenance as an experimental confounder.
- Correct that confounder by independently segmenting the 2.5 mm reconstruction.
- Compare the dataset-provided 2.5 mm SEG volume with the investigator-generated 2.5 mm GFS volume without assuming spatial equivalence.
- Define geometry validation, Dice, and later surface metrics as the next analytical stage.

## Scientific Background

### Progression from Lessons 15–20

Lessons 15–16 developed the study design and practical protocol. Lesson 17 audited the public
RIDER-LUNG-CT dataset. Lesson 18 selected and downloaded a pilot case, imported its DICOM data,
and performed initial SEG quality control. Lesson 19 verified the dataset-provided SEG source
references while preserving an unresolved semantic/anatomical finding. Lesson 20 created the
first experimental segmentation on the native 1.25 mm STANDARD reconstruction.

Lesson 21 extended that workflow to 2.5 and 5 mm STANDARD reconstructions and completed the
first quantitative single-case volume pilot. It remains supervised scientific learning rather
than clinical validation, a population study, diagnostic software, or evidence of generalizable
performance.

### Dataset and case

| Field | Verified value |
|---|---|
| Dataset | RIDER-LUNG-CT |
| Source | The Cancer Imaging Archive (TCIA) |
| DOI | [`10.7937/k9/tcia.2015.u1x8a5nr`](https://doi.org/10.7937/k9/tcia.2015.u1x8a5nr) |
| Public research case | `RIDER-1129164940` |
| Study date | 2006-09-05 |
| Study Instance UID | `1.3.6.1.4.1.14519.5.2.1.295526028989915648257590762384148204592` |
| Manufacturer | GE MEDICAL SYSTEMS |
| Scanner model | LightSpeed16 |
| Software version | 06MW03.5 |
| Tube voltage | 120 kVp |
| Image matrix | 512 × 512 |

The experiment used native reconstruction series rather than synthetically creating thicker
images by resampling the 1.25 mm reconstruction. Native reconstruction and post hoc resampling
are different operations and should not be treated as interchangeable.

### Reconstruction kernel as a controlled variable

RIDER-LUNG-CT contains both STANDARD and LUNG reconstruction kernels. Kernel may influence image
noise, spatial resolution, edge appearance, lesion boundary representation, segmentation
behavior, intensity distributions, and future radiomic features. Changing both kernel and slice
thickness would introduce an additional experimental variable.

Only STANDARD reconstructions were used in this pilot to reduce that source of confounding and
focus the comparison on reconstruction thickness. This control does not eliminate other
confounders.

### Native CT reconstruction series

| Slice Thickness | Kernel | Series Number | Image Count |
|---:|---|---:|---:|
| 1.25 mm | STANDARD | 100 | 262 |
| 2.5 mm | STANDARD | 2 | 131 |
| 5.0 mm | STANDARD | 101 | 64 |

The decreasing image counts helped during dataset exploration, but **Image Count is not evidence
of Slice Thickness**. Reconstructed thickness must be verified from DICOM metadata.

Previously inspected metadata for Series 2 included `Slice Thickness = 2.5 mm`,
`Convolution Kernel = STANDARD`, `Reconstruction Diameter = 428 mm`,
`Pixel Spacing ≈ 0.835938 × 0.835938 mm`, `Single Collimation Width = 1.25 mm`,
`Rescale Intercept = -1024`, `Rescale Slope = 1`, and `Rescale Type = HU`.
Single Collimation Width describes an acquisition-related parameter; it does not redefine the
reconstructed Slice Thickness. Series 2 remains a 2.5 mm reconstruction.

### Reference condition and geometry

The 1.25 mm STANDARD reconstruction was the operational **reference condition** for volume-change
calculations. Reference condition does not mean anatomical ground truth.

Because the experiment compares different native series, geometry and voxel-wise correspondence
must not be assumed. Frame of Reference UID, Image Position (Patient), Image Orientation
(Patient), Pixel Spacing, slice spacing, and reconstruction geometry require review before Dice,
ASD, or HD95 can be interpreted.

## Practical Workflow

### 1. Harmonized segmentation workflow

3D Slicer was used with DICOM, Segment Editor, Grow from Seeds, and Segment Statistics. The
general workflow for the experimental masks was:

1. Load the selected native STANDARD CT reconstruction.
2. Create lesion and Background segments in Segment Editor.
3. Place lesion foreground seeds and surrounding background seeds.
4. Run Grow from Seeds and inspect the preview.
5. Scroll through the full lesion extent and review multiple planes.
6. Refine seeds where boundaries, adjacent anatomy, or included regions were inadequate.
7. Apply the result only after visual quality control.
8. Run Segment Statistics and record voxel count and physical volume.
9. Save the scene, segmentation, and statistics.

The segmentation **method** was harmonized, but seed initialization was not identical. Spatial
resolution, number of slices representing the lesion, visual boundary presentation, and
observer-dependent seed placement differed across reconstruction conditions.

### 2. Continuation from the 1.25 mm result

Lesson 20 created `Lesion_1p25mm_STANDARD`. Segment Statistics was subsequently run and the local
TSV was inspected for this lesson:

| Measure | 1.25 mm result |
|---|---:|
| Voxel count | 101,437 |
| Volume | 88,604.2 mm³ |
| Volume | 88.6042 cm³ |

This measurement became the primary reference condition for the volume comparisons.

### 3. Initial 2.5 mm segmentation-provenance confound

The first three-condition table did not use fully comparable segmentation provenance:

| Thickness | Initial segmentation provenance |
|---:|---|
| 1.25 mm | Investigator-generated Grow from Seeds segmentation |
| 2.5 mm | Dataset-provided DICOM SEG |
| 5.0 mm | Investigator-generated Grow from Seeds segmentation |

The dataset-provided 2.5 mm segment, named `Lesion_2p5mm_STANDARD` in the working scene, produced:

| Measure | Dataset-provided 2.5 mm SEG |
|---|---:|
| Voxel count | 58,601 |
| Volume | 102,375 mm³ |
| Volume | 102.375 cm³ |

This introduced a central confound: reconstruction thickness and segmentation provenance changed
together. Differences could reflect reconstruction thickness, segmentation methodology,
observer behavior, algorithm behavior, or a combination. The issue was identified during the
pilot rather than hidden in the final comparison.

### 4. Independent 2.5 mm Grow from Seeds segmentation

The dataset-provided segmentation was preserved and not edited or overwritten. A new
segmentation was created on the 2.5 mm STANDARD CT using the same general Grow from Seeds method
as the experimental masks. The target was named:

```text
Lesion_2p5mm_STANDARD_GFS
```

A Background segment was created, foreground and background seeds were placed, the preview was
reviewed visually, and Apply was used after quality control. The new result was:

| Measure | 2.5 mm GFS result |
|---|---:|
| Voxel count | 58,556 |
| Volume | 102,296 mm³ |
| Volume | 102.2960 cm³ |

This value became the primary 2.5 mm measurement for the harmonized comparison. Repeating the
general workflow improved experimental control but did not remove observer-dependent or
resolution-dependent variability.

### 5. Dataset-provided SEG versus experimental GFS at 2.5 mm

The two independently obtained total volumes were:

```text
Dataset-provided SEG:             102.3750 cm³
Investigator-generated GFS mask: 102.2960 cm³
Absolute difference:               0.0790 cm³
```

This small total-volume difference is an interesting single-case observation, but **similar
volumes do not imply identical masks**. Local contours, lesion boundaries, spatial overlap,
surface position, and included or excluded voxels may differ even when total volumes are close.
Dice, ASD, and HD95 were not calculated in this lesson.

### 6. Five-millimeter segmentation and qualitative observation

`Lesion_5mm_STANDARD` was created on the native 5 mm STANDARD reconstruction using the
harmonized Grow from Seeds workflow and visual QC. Segment Statistics produced:

| Measure | 5 mm result |
|---|---:|
| Voxel count | 26,598 |
| Volume | 92,932.4 mm³ |
| Volume | 92.9324 cm³ |

While scrolling through the lesion, its superior-to-inferior extent was traversed in relatively
few axial slices compared with the thinner reconstruction. This qualitative observation is
consistent with reduced z-axis sampling at greater reconstructed thickness.

Possible implications include fewer slices representing the lesion, increased partial-volume
effects, reduced superior-inferior detail, and greater uncertainty at the first and last slices
containing the lesion. These are possible mechanisms and methodological considerations, not
proven causes of the measured volume differences.

### 7. Primary harmonized results

| Slice Thickness | Kernel | Segmentation Workflow | Voxel Count | Volume (cm³) |
|---:|---|---|---:|---:|
| 1.25 mm | STANDARD | Grow from Seeds | 101,437 | 88.6042 |
| 2.5 mm | STANDARD | Grow from Seeds | 58,556 | 102.2960 |
| 5.0 mm | STANDARD | Grow from Seeds | 26,598 | 92.9324 |

The calculations used:

```text
Absolute change = Vcomparison - Vreference

Percentage change =
    (Vcomparison - Vreference) / Vreference × 100
```

| Comparison | Reference Volume | Comparison Volume | ΔV (cm³) | ΔV (%) |
|---|---:|---:|---:|---:|
| 1.25 → 2.5 mm | 88.6042 | 102.2960 | +13.6918 | +15.45% |
| 1.25 → 5.0 mm | 88.6042 | 92.9324 | +4.3282 | +4.88% |
| 2.5 → 5.0 mm | 102.2960 | 92.9324 | −9.3636 | −9.15% |

The adjacent 2.5→5 mm comparison uses the investigator-generated 2.5 mm GFS measurement, not the
earlier dataset-provided value. The unrounded independently verified percentages were
approximately `+15.4528%`, `+4.8849%`, and `−9.1534%`, respectively.

### 8. Non-monotonic volume behavior

The harmonized volumes followed:

```text
88.6042 → 102.2960 → 92.9324 cm³
```

Volume increased from 1.25 to 2.5 mm and then decreased from 2.5 to 5 mm. This non-monotonic
single-case behavior does not support a simple claim that thicker reconstructions always produce
larger or always produce smaller lesion volumes.

Partial-volume effects, lesion boundary representation, z-axis sampling, segmentation
initialization, resolution-dependent algorithm behavior, and observer decisions were considered
as possible contributors. No mechanism was isolated or proven.

### 9. Physical volume versus voxel count

Voxel count decreased markedly across the three conditions, but this does not mean that physical
volume decreased proportionally. Voxel dimensions differ across reconstruction conditions, and
physical volume incorporates voxel geometry. The 5 mm segmentation therefore contained far
fewer voxels than the 1.25 mm segmentation while its measured physical volume was 92.9324 cm³
versus 88.6042 cm³.

Voxel count and physical volume are related but are not interchangeable quantities across grids
with different voxel dimensions.

### 10. Verified local artifacts and data governance

The following small analysis artifacts were verified locally but deliberately kept outside the
public repository together with the medical image data.

| Condition | Verified local artifacts |
|---|---|
| 1.25 mm GFS | `RIDER_1129164940_1p25mm_STANDARD.mrml`; `RIDER_1129164940_SEG_1p25mm_STANDARD.seg.nrrd`; `RIDER_1129164940_Statistics_1p25mm_STANDARD.tsv` |
| 2.5 mm dataset-provided | `RIDER_1129164940_2p5mm_STANDARD.mrml`; `RIDER_1129164940_SEG_2p5mm_STANDARD.seg.nrrd`; `RIDER_1129164940_Statistics_2p5mm_STANDARD.tsv` |
| 2.5 mm GFS | `RIDER_1129164940_2p5mm_STANDARD_GFS.mrml`; `RIDER_1129164940_CT_2p5mm_STANDARD.nrrd`; `RIDER_1129164940_SEG_2p5mm_STANDARD_GFS.seg.nrrd`; `RIDER_1129164940_Statistics_2p5mm_STANDARD_GFS.tsv` |
| 5 mm GFS | `RIDER_1129164940_5mm_STANDARD.mrml`; `RIDER_1129164940_SEG_5mm_STANDARD.seg.nrrd`; `RIDER_1129164940_Statistics_5mm_STANDARD.tsv` |

An earlier 1.25 mm segmentation file named
`RIDER_1129164940_1p25mm_STANDARD_Lesion.seg.nrrd` also remained locally. No raw DICOM, NRRD,
segmentation, scene, statistics export, or screenshot was added to GitHub. The public record
contains provenance, workflow, aggregate measurements, limitations, and the public TCIA research
identifier only.

### Scientific interpretation

Within this one-case pilot, the 2.5 mm reconstruction produced approximately 15.45% greater
volume and the 5 mm reconstruction approximately 4.88% greater volume than the 1.25 mm reference
condition. The result demonstrates that measured lesion volume varied across the three native
reconstruction conditions under the harmonized general segmentation method.

It does not establish that slice thickness alone caused the differences. The sample size was
`n = 1`; no population inference, clinical inference, segmentation validation, or generalized
directional relationship is justified.

## Quality Checklist

- [x] RIDER-LUNG-CT public research case selected.
- [x] Same patient and pulmonary lesion evaluated across conditions.
- [x] Native 1.25, 2.5, and 5 mm reconstruction series identified.
- [x] Slice thickness verified from metadata rather than inferred from image count.
- [x] STANDARD reconstruction kernel held constant.
- [x] Grow from Seeds used as the harmonized general segmentation method.
- [x] Slice-by-slice and multi-planar visual QC performed.
- [x] Segment Statistics calculated for the experimental masks.
- [x] Voxel counts and physical lesion volumes recorded.
- [x] Absolute and percentage volume changes calculated independently.
- [x] Changing segmentation provenance identified as a confound.
- [x] A new independent 2.5 mm Grow from Seeds segmentation created.
- [x] Dataset-provided 2.5 mm SEG preserved separately.
- [x] Dataset-provided SEG and 2.5 mm GFS total volumes compared.
- [x] Non-monotonic single-case volume behavior documented.
- [x] Remaining limitations and possible contributors documented without causal claims.
- [ ] Validate inter-series geometry and alignment formally.
- [ ] Calculate Dice, ASD, or HD95.
- [ ] Perform intraobserver repeat segmentation or interobserver analysis.
- [ ] Analyze multiple cases or stratify by lesion size.
- [ ] Perform statistical inference or radiomics analysis.

## Lessons Learned

1. Reconstruction thickness must be verified from DICOM metadata rather than inferred from image count.
2. Single Collimation Width and reconstructed Slice Thickness are different parameters.
3. Reconstruction kernel is an important quantitative-imaging variable that should be controlled when possible.
4. A dataset-provided segmentation and an investigator-generated segmentation have different provenance.
5. Changing segmentation provenance together with reconstruction thickness introduces confounding.
6. Detecting a confound in a pilot permits protocol correction before a study is scaled.
7. Grow from Seeds can harmonize the general workflow while initialization remains observer dependent.
8. Thicker reconstructed slices reduce z-axis sampling and can change lesion boundary representation.
9. Possible partial-volume or sampling mechanisms should not be reported as proven causes without dedicated testing.
10. Physical lesion volume and voxel count are not equivalent across different voxel geometries.
11. Similar total volumes do not demonstrate spatial mask agreement.
12. Non-monotonic results should not be forced into a simple directional or causal narrative.
13. Quantitative imaging requires transparent acquisition, reconstruction, segmentation, QC, and analysis records.
14. A reference reconstruction condition is an operational comparator, not ground truth.
15. Single-case findings motivate further controlled study but do not support population or clinical conclusions.

## Future Learning Directions

- Begin the next practical lesson with spatial mask comparison, not with additional volume claims.
- Load the relevant masks together and verify geometry, coordinate systems, Frame of Reference UID, and alignment.
- Determine whether direct comparison is valid and whether any resampling is methodologically required.
- Keep resampling and registration decisions explicit and separate from independent segmentation.
- Calculate Dice only after geometric comparability is established, then interpret overlap together with volume differences and visual QC.
- Compare the dataset-provided 2.5 mm SEG spatially against the investigator-generated 2.5 mm GFS mask.
- Introduce ASD and HD95 progressively after the overlap workflow is verified.
- Expand beyond one patient, evaluate smaller lesions, and investigate lesion-size-dependent variability in later work.
- Defer radiomics until reconstruction, segmentation, geometry, and measurement procedures are sufficiently controlled.
- Continue Scientific English through quantitative-imaging equations, DICOM documentation, paper reading, GitHub writing, professional communication, and spoken interpretation of limitations.
- Do not present the pilot as clinical validation, diagnostic performance, production-ready software, or evidence of expert-level competence.
