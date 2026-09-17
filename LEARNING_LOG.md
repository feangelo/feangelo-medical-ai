# Learning Log

This log records progress without treating study activity as proof of validated competence.

## Entry template

### YYYY-MM-DD — Topic

**What I learned**

- Add concise, verifiable notes.

**Difficulties**

- Record unresolved questions, limitations, or misconceptions corrected.

**Evidence or practice**

- Link to a public exercise, note, test, or case when available.

**Next steps**

- Define the next small, measurable action.

---

### Date not recorded — Introduction to 3D Slicer

**What I learned**

- Identified the main 3D Slicer interface areas and navigated axial, coronal, and sagittal views.
- Connected anatomical orientation labels with patient directions and learned the basic concepts of voxels and segmentation.

**Difficulties**

- Maintaining anatomical orientation while moving between different layouts and planes.
- Distinguishing image navigation, segmentation masks, and three-dimensional representations.

**Evidence or practice**

- [Lesson 01 — Introduction to 3D Slicer](learning/3d-slicer/lesson-01-introduction-to-3d-slicer.md)

**Next steps**

- Use Segment Editor to document the first lung-segmentation exercise.

### Date not recorded — First lung segmentation

**What I learned**

- Used Segment Editor, Threshold, Paint, and Grow from Seeds to organize the right lung, left lung, body, and trachea as separate segments.
- Distinguished Preview, Auto Update, and Apply and observed volume, voxel count, and mean HU in Segment Statistics.

**Difficulties**

- Placing representative seeds while maintaining separation between neighboring regions.
- Interpreting quantitative outputs without treating them as independent proof of segmentation quality.

**Evidence or practice**

- [Lesson 02 — First Lung Segmentation](learning/3d-slicer/lesson-02-first-lung-segmentation.md)

**Next steps**

- Organize Threshold and post-processing tools into a standardized, reproducible segmentation pipeline.

### 2026-08-06 — 3D Slicer segmentation pipeline

**What I learned**

- Structured the relationship between Threshold, Islands, Logical Operators, Margin, and Smoothing as a reviewable segmentation pipeline.
- Examined how operation order and parameters can affect geometry and quantitative outputs.

**Difficulties**

- Defining when geometric cleanup improves usability without removing relevant anatomical detail.
- Separating visually plausible output from evidence of quantitative or clinical validity.

**Evidence or practice**

- [Lesson 03 — Segmentation Pipeline](learning/3d-slicer/lesson-03-segmentation-pipeline.md)

**Next steps**

- Repeat the workflow with approved synthetic or open data and record exact software versions, parameters, and quality-control observations.

### 2026-08-07 — Quality control and manual editing in 3D Slicer

**What I learned**

- Structured quality control as a protocol-driven review across slice views and the 3D representation.
- Examined when Paint, Erase, Scissors, Smoothing, and Grow from Seeds are appropriate for correction or refinement.
- Connected observer variability and mask editing decisions to AI label quality and radiomics reproducibility.

**Difficulties**

- Distinguishing a limited, defensible correction from a segmentation that should be restarted.
- Balancing geometric regularity with preservation of relevant anatomical detail and quantitative stability.

**Evidence or practice**

- [Lesson 04 — Quality Control and Manual Editing](learning/3d-slicer/lesson-04-quality-control-and-manual-editing.md)

**Next steps**

- Apply the checklist to an approved synthetic or open-data exercise and record the exact 3D Slicer version, parameters, corrections, and review findings.

### 2026-08-09 — Segmentation validation and quality metrics

**What I learned**

- Distinguished overlap and boundary metrics from anatomical, visual, and clinical validation.
- Examined Ground Truth as the best available reviewed reference rather than an absolute truth.
- Connected acquisition protocols, scanners, reconstruction, segmentation methods, and preprocessing with reproducibility.
- Considered how SOPs and protocol adherence influence the interpretation of multicenter AI performance.

**Difficulties**

- Interpreting a high overlap score without overlooking small but important anatomical errors.
- Separating model limitations from acquisition, protocol, population, and operator differences between centers.

**Evidence or practice**

- [Lesson 05 — Segmentation Validation and Quality Metrics](learning/3d-slicer/lesson-05-segmentation-validation-and-quality-metrics.md)

**Next steps**

- Use approved synthetic masks to compare Dice, IoU, and boundary differences while documenting geometry, protocol, visual findings, and limitations.

### 2026-08-09 — Observer variability and scientific reproducibility

**What I learned**

- Distinguished intraobserver variability from interobserver variability in medical image segmentation.
- Examined how human factors, anatomical ambiguity, acquisition conditions, and protocol adherence influence annotations.
- Understood expert consensus as a documented process for creating a more robust reference rather than absolute truth.
- Connected SOPs, training, parameter recording, and protocol consistency with scientific reproducibility.

**Difficulties**

- Distinguishing acceptable expert variation from avoidable protocol-related inconsistency.
- Interpreting disagreement according to anatomy and application rather than assuming that one mask must be incorrect.

**Evidence or practice**

- [Lesson 06 — Observer Variability and Scientific Reproducibility](learning/3d-slicer/lesson-06-observer-variability-and-scientific-reproducibility.md)

**Next steps**

- Study introductory agreement and reliability methods before applying ICC, Cohen's Kappa, Bland–Altman, or reader-study designs.

### 2026-08-11 — Image acquisition and protocol standardization

**What I learned**

- Identified introductory CT acquisition and reconstruction parameters that may influence quantitative image analysis.
- Connected protocol standardization and acquisition documentation with reproducibility across institutions.
- Examined how image quality and acquisition conditions indirectly affect segmentation and Ground Truth quality.
- Applied practical CT experience to the interpretation of possible artifacts without treating a visual finding as confirmed pathology.

**Difficulties**

- Separating acquisition, reconstruction, preprocessing, segmentation, and model-related sources of variability.
- Interpreting multicenter differences without assuming that similarly named protocols produce equivalent images.

**Evidence or practice**

- [Lesson 07 — Image Acquisition and Protocol Standardization](learning/3d-slicer/lesson-07-image-acquisition-and-protocol-standardization.md)

**Next steps**

- Review approved, non-identifiable acquisition metadata examples before studying harmonization, normalization, or multicenter AI methods.

### 2026-08-12 — Image preprocessing and harmonization

**What I learned**

- Distinguished spatial standardization through resampling from equivalence of original image information.
- Connected partial-volume effects, feature robustness, confounding, and shortcut learning with multicenter technical variability.
- Distinguished normalization from harmonization and considered the need to preserve biological information while reducing unwanted technical variation.
- Examined overcorrection risk and the importance of retaining patient, disease, center, scanner, acquisition, reconstruction, and Ground Truth metadata.
- Connected professional CT-guided biopsy experience with spatial consistency and lesion-conspicuity considerations without treating the observation as formal evidence.

**Difficulties**

- Separating technical center effects from genuine biological or population differences when they are confounded.
- Selecting preprocessing decisions according to the scientific question without assuming that standardized grids are equivalent.

**Evidence or practice**

- [Lesson 08 — Image Preprocessing and Harmonization](learning/3d-slicer/lesson-08-image-preprocessing-and-harmonization.md)

**Next steps**

- Study approved metadata examples, interpolation principles, and feature-stability methods before applying harmonization or multicenter AI workflows.

### 2026-08-13 — DICOM metadata, geometry, and imaging quality control

**What I learned**

- Understood DICOM as pixel data combined with metadata, hierarchy, geometry, and contextual information.
- Distinguished Series Description from image-based verification and Slice Thickness from inter-slice spacing.
- Connected voxel geometry, spatial continuity, interpolation, motion, task-specific quality, and registration with pre-segmentation QC.
- Introduced false positives, false negatives, sensitivity, specificity, decision thresholds, confidence scores, and human review conceptually.
- Examined de-identification, pseudonymization, re-identification risk, and longitudinal linkage at a high level.

**Difficulties**

- Distinguishing incomplete-series warning signals from evidence about the underlying cause.
- Integrating metadata, spatial geometry, actual image content, privacy, and task-specific quality into one traceable QC decision.

**Evidence or practice**

- [Lesson 09 — DICOM Metadata, Geometry, and Data Quality Control](learning/3d-slicer/lesson-09-dicom-metadata-geometry-and-data-quality-control.md)

**Next steps**

- Study approved, non-identifiable DICOM metadata examples before implementing pydicom extraction, geometry checks, registration, or automated QC.

### 2026-08-14 — Image registration and spatial validation

**What I learned**

- Distinguished rigid, affine, and deformable registration conceptually and connected transformation flexibility with validation responsibility.
- Connected anatomical landmarks, TRE, Dice, Hausdorff Distance, and HD95 with complementary global, local, overlap, and distance-based evaluation.
- Examined why biologically meaningful longitudinal change should not be removed by an inappropriate transformation.
- Introduced similarity metrics, optimization, regularization, external-center validation, domain shift, fine-tuning, and domain adaptation conceptually.
- Developed root-cause reasoning for cross-center AI performance degradation without claiming implementation or experimental validation.

**Difficulties**

- Separating technical spatial differences from biological anatomical changes when defining a registration objective.
- Interpreting strong global metrics when a small but scientifically important target may remain locally misaligned.

**Evidence or practice**

- [Lesson 10 — Image Registration and Spatial Validation](learning/3d-slicer/lesson-10-image-registration-and-spatial-validation.md)

**Next steps**

- Perform future registration exercises in 3D Slicer before claiming practical proficiency, then study task-specific landmark and distance-based validation.

### 2026-08-15 — Medical image geometry, resampling, and interpolation

**What I learned**

- Distinguished voxel index, matrix size, and physical position through spacing, origin, and direction.
- Connected RAS/LPS conventions, isotropic and anisotropic voxels, and physical-space consistency with image-mask alignment.
- Distinguished acquisition, reconstruction, resampling, linear interpolation, and nearest-neighbor interpolation conceptually.
- Examined partial-volume effects, small-structure representation, error propagation, and the limits of computational success.
- Connected geometry and resampling decisions with future multicenter radiomics and Medical AI validation.

**Difficulties**

- Separating a denser resampled grid from genuinely finer information acquired or reconstructed from source measurements.
- Distinguishing visually plausible enhancement from anatomical information supported by acquired data.

**Evidence or practice**

- [Lesson 11 — Medical Image Geometry, Resampling and Interpolation](learning/3d-slicer/lesson-11-image-geometry-resampling-and-interpolation.md)

**Next steps**

- Perform controlled resampling exercises in 3D Slicer and Python before claiming implementation proficiency, then quantify geometry and measurement changes.

### 2026-08-16 — Quantitative imaging, measurement variability, and reliability

**What I learned**

- Understood why equal quantitative imaging values do not establish biological equivalence.
- Distinguished repeatability, reproducibility, relative consistency, and absolute agreement conceptually.
- Connected multicenter confounding, center effects, test-retest design, and feature robustness with cautious interpretation.
- Introduced ICC as a family of reliability coefficients without studying model selection or formulas.
- Related observed change to expected measurement variability and introduced the Coefficient of Variation.

**Difficulties**

- Separating possible biological change from technical and measurement variability.
- Interpreting preserved ranking when absolute measurements are not interchangeable across scanners.

**Evidence or practice**

- [Lesson 12 — Quantitative Imaging, Measurement Variability and Reliability](learning/3d-slicer/lesson-12-quantitative-imaging-measurement-variability-and-reliability.md)

**Next steps**

- Reinforce reliability concepts through controlled examples before implementing test-retest, ICC, or radiomics robustness analyses.

### 2026-08-21 — Measurement reliability, percentage change, and agreement

**What I learned**

- Calculated percentage change using the initial value as the reference and distinguished increases from decreases.
- Distinguished absolute difference from relative change and interpreted change relative to expected measurement variability.
- Introduced Bland–Altman point construction, mean difference, systematic bias, and Limits of Agreement conceptually.
- Understood why zero mean bias does not guarantee close agreement.
- Interpreted the relative importance of an absolute measurement error according to measurement magnitude.

**Difficulties**

- Consolidating percentage-change foundations before continuing into agreement analysis.
- Separating mean bias from the spread and intended-use acceptability of paired differences.

**Evidence or practice**

- [Lesson 13 — Measurement Reliability, Percentage Change and Agreement](learning/3d-slicer/lesson-13-measurement-reliability-percentage-change-and-agreement.md)

**Next steps**

- Continue agreement analysis from magnitude-dependent interpretation without claiming statistical implementation or mastery.

### 2026-08-22 — Magnitude-dependent agreement, proportional bias, and heteroscedasticity

**What I learned**

- Interpreted the same absolute difference according to measurement magnitude.
- Introduced proportional bias conceptually as a systematic directional pattern across magnitude.
- Introduced heteroscedasticity conceptually as changing spread across magnitude.
- Distinguished direction from spread using contrasting Bland–Altman patterns.
- Recognized that proportional bias and heteroscedasticity may potentially coexist.
- Reinforced that small mean bias can coexist with substantial individual disagreement.

**Difficulties**

- Distinguishing a directional pattern from changing variability when only a few illustrative pairs are available.
- Avoiding agreement conclusions based only on a small global mean bias.

**Evidence or practice**

- [Lesson 14 — Magnitude-Dependent Agreement, Proportional Bias and Heteroscedasticity](learning/3d-slicer/lesson-14-magnitude-dependent-agreement-proportional-bias-and-heteroscedasticity.md)

**Next steps**

- Continue agreement analysis later without advancing this record into formal tests, transformations, or statistical implementation.
- Resume Scientific English through contextual, attempt-first practice without treating incomplete exercises as demonstrated competence.

### 2026-08-23 — Study design, data provenance, and quantitative segmentation planning

**What I learned**

- Connected data provenance, licensing, privacy, and transparent cohort selection with reproducible study planning.
- Introduced selection bias, representativeness, external validity, and generalizability conceptually.
- Narrowed a future small-lesion measurement study to reconstruction or slice thickness using 1 mm as a reference condition and 3/5 mm as comparisons.
- Planned independent, single-observer, fixed-threshold segmentations and complementary absolute volume, relative volume, and Dice comparisons.
- Recognized that Dice depends on lesion size and geometry and can be sensitive to a few boundary voxels in small lesions.

**Difficulties**

- Separating a justified technical exclusion from its possible effect on the composition and representativeness of the analyzed sample.
- Keeping an operational reference condition distinct from ground truth and planned examples distinct from experimental findings.

**Evidence or practice**

- [Lesson 15 — Study Design, Data Provenance and Quantitative Segmentation Planning](learning/3d-slicer/lesson-15-study-design-data-provenance-and-quantitative-segmentation-planning.md)
- Conceptual planning only; no dataset, segmentation, experiment, or empirical result was produced.

**Next steps**

- Begin Lesson 16 by defining an executable protocol and verifying a suitable dataset's provenance, license, terms, privacy, and technical conditions before any download or analysis.

### 2026-08-25 — Dataset requirements, segmentation metrics, and practical study protocol

**What I learned**

- Refined the conceptual dataset and reconstruction requirements for a future slice-thickness study without selecting or evaluating a dataset.
- Distinguished an originally thin reconstruction from interpolation of originally thick data and revisited partial-volume implications.
- Connected segmentation provenance, reference segmentation, metadata, data dictionaries, and lesion-size definitions with responsible dataset evaluation.
- Defined distinct roles for diameter, volume, Dice, introductory ASD, HD, HD95, visual quality control, and magnitude-aware interpretation.
- Extended the conceptual design with an optional 1.5 mm condition, reference and adjacent comparisons, a master table, and traceable exclusions.

**Difficulties**

- Distinguishing average surface behavior from localized extreme discrepancy when ASD, HD, and HD95 were first introduced.
- Keeping the first practical protocol manageable while preserving metrics that may later provide complementary information.

**Evidence or practice**

- [Lesson 16 — Dataset Requirements, Segmentation Metrics and Practical Study Protocol](learning/3d-slicer/lesson-16-dataset-requirements-segmentation-metrics-and-practical-study-protocol.md)
- Conceptual protocol refinement only; no dataset, download, medical-image analysis, segmentation, metric calculation, or experimental result was produced.

**Next steps**

- Begin Lesson 17 by evaluating candidate public datasets against the requirements defined in Lessons 15–16, without assuming suitability before reviewing official documentation.

### 2026-08-27 — Practical RIDER-LUNG-CT dataset and DICOM audit

**What I learned**

- Audited RIDER-LUNG-CT Version 3 as a real public candidate through TCIA, NBIA, its metadata spreadsheet, and selected DICOM headers.
- Distinguished CT acquisition from reconstruction and recognized that console or PACS images are reconstructed rather than necessarily raw projection data.
- Used Study Instance UID, Series Instance UID, and the collection-specific Series Number rule to investigate CT–SEG correspondence.
- Verified Slice Thickness directly in DICOM metadata and distinguished it from Single Collimation Width.
- Identified 1.25, 2.5, and 5 mm STANDARD-kernel reconstructions in one inspected study and recognized kernel as a potential confounder.

**Difficulties**

- Avoiding the use of Image Count as direct evidence of Slice Thickness.
- Separating the promising technical structure of one inspected study from evidence of systematic completeness or final dataset suitability.

**Evidence or practice**

- [Lesson 17 — Practical Dataset Audit: TCIA RIDER-LUNG-CT, DICOM Reconstruction Parameters and CT–SEG Mapping](learning/3d-slicer/lesson-17-practical-dataset-audit-tcia-rider-lung-ct-dicom-reconstruction-parameters-and-ct-seg-mapping.md)
- Practical public-data audit only; no full download, quantitative segmentation experiment, metric calculation, radiomics, or AI training was performed.

**Next steps**

- Map CT–SEG correspondence and reconstruction completeness systematically, then assess segmentation provenance and small-lesion suitability before accepting a dataset or downloading a pilot.

### 2026-08-28 — RIDER-LUNG-CT first pilot download, SEG import, and visual QC

**What I learned**

- Selected one RIDER-LUNG-CT pilot case and manually mapped 1.25, 2.5, and 5 mm reconstructions while distinguishing STANDARD from LUNG kernels.
- Downloaded a 241 MB pilot containing three STANDARD CT series and the Series 2 DICOM SEG rather than the complete collection.
- Created a DICOM database in 3D Slicer 5.10.0, imported 458 instances across four series, and installed QuantitativeReporting after Slicer suggested it.
- Loaded the 2.5 mm STANDARD CT and its SEG, verified Series 2 as source geometry, and made the segmentation visible in slice and 3D views.
- Stopped before quantitative analysis after observing an unresolved discrepancy between the expected pulmonary target and the apparent upper-abdominal/hepatic-region location of the segmentation.

**Difficulties**

- Troubleshooting a segmentation that had imported but was not initially visible in the reviewed CT views.
- Distinguishing successful geometric import from verified anatomical identity and segmentation provenance.
- Describing an unexpected anatomical location without asserting that the segment is hepatic or that the source annotation is erroneous.

**Evidence or practice**

- [Lesson 18 — RIDER-LUNG-CT: First Case Selection, DICOM Download, SEG Import and Visual Quality Control](learning/3d-slicer/lesson-18-rider-lung-ct-first-case-selection-dicom-download-seg-import-and-visual-quality-control.md)
- Practical single-case pilot only; no volume, percentage change, Dice, ASD, HD95, radiomics, statistical analysis, or slice-thickness experiment was performed.

**Next steps**

- Inspect the DICOM SEG internal references and determine the segment's anatomical identity and provenance before deciding whether it is appropriate for the intended pulmonary-lesion experiment.

### 2026-08-31 — RIDER-LUNG-CT DICOM SEG source verification and quality control

**What I learned**

- Verified CT Series 2 as a 2.5 mm STANDARD reconstruction and distinguished reconstructed Slice Thickness from Single Collimation Width.
- Inspected the DICOM SEG metadata, including its binary type, single frame, semantic `lung` fields, semiautomatic method, and Weasis algorithm name.
- Used ReferencedSeriesSequence and SourceImageSequence to support the SEG association with CT Series 2 rather than relying only on equal Series Numbers.
- Distinguished a Series Instance UID from the SOP Instance UID of an individual CT image.
- Confirmed that technical source association and spatial geometry can be coherent while semantic and anatomical interpretation remains unresolved.

**Difficulties**

- Separating verification of source-series association from verification of the segment's anatomical identity.
- Interpreting a single SEG frame without treating the `lung` label as proof of a complete pulmonary segmentation.
- Reporting an apparent hepatic-region location without asserting a diagnosis or an annotation error.

**Evidence or practice**

- [Lesson 19 — RIDER-LUNG-CT: DICOM SEG Source Verification and Quality Control](learning/3d-slicer/lesson-19-rider-lung-ct-dicom-seg-source-verification-and-quality-control.md)
- Practical audit of one public, de-identified research case; no DICOM data, metric calculation, registration, resampling, radiomics, statistical analysis, or AI training was added.

**Next steps**

- Systematically verify the native 1.25, 2.5, and 5 mm STANDARD reconstructions from the same study, define an independent-segmentation protocol, and begin quantitative work only after anatomical and geometric correspondence is established.

### 2026-09-01 — First RIDER-LUNG-CT experimental lesion segmentation

**What I learned**

- Created the first practical pilot segmentation on the 1.25 mm STANDARD reconstruction of the selected RIDER-LUNG-CT case.
- Explored HU values and observed that overlapping thoracic soft-tissue intensities limited lesion-specific isolation with a global threshold.
- Examined how connectivity in the thresholded mask limited Keep selected island when target and nontarget structures remained connected.
- Used foreground and background seeds with Grow from Seeds, iteratively refined the preview, and reviewed the lesion in axial, coronal, and sagittal views.
- Accepted and saved `Lesion_1p25mm_STANDARD` locally as `RIDER_1129164940_1p25mm_STANDARD_Lesion.seg.nrrd`.
- Recognized interactive seed placement as a potential source of variability that must be standardized before comparing reconstruction thicknesses.

**Difficulties**

- Separating the irregular lesion boundary from adjacent thoracic structures with overlapping attenuation.
- Preventing leakage or omission near pleural, chest-wall, mediastinal, vascular, and superior/inferior interfaces.
- Refining seeds without allowing condition-specific manual choices to become an undocumented experimental confounder.

**Evidence or practice**

- [Lesson 20 — RIDER-LUNG-CT: First Experimental Lesion Segmentation](learning/3d-slicer/lesson-20-rider-lung-ct-first-experimental-lesion-segmentation.md)
- One interactive semiautomatic segmentation was completed and saved locally; no imaging data or segmentation artifact was added to the repository.
- No volume, percentage change, Dice, ASD, HD95, repeatability, radiomics, statistical analysis, or cross-thickness comparison was performed.

**Next steps**

- Segment the same lesion independently on the 2.5 mm STANDARD reconstruction while standardizing seed placement, preview refinement, multi-planar QC, naming, and geometry documentation.

### 2026-09-07 — Native RIDER-LUNG-CT slice-thickness volume pilot

**What I learned**

- Extended the Grow from Seeds lesion-segmentation workflow across native 1.25, 2.5, and 5 mm STANDARD reconstructions of one public RIDER-LUNG-CT case.
- Used Segment Statistics to record voxel counts and physical volumes, then calculated absolute and percentage volume changes relative to defined reference conditions.
- Identified that the initial 2.5 mm dataset-provided SEG had different provenance from the investigator-generated 1.25 and 5 mm masks.
- Preserved the provided SEG and created an independent 2.5 mm Grow from Seeds segmentation for the primary harmonized comparison.
- Observed non-monotonic volumes of 88.6042, 102.2960, and 92.9324 cm³ across increasing thicknesses without assigning a proven causal mechanism.
- Distinguished voxel count from physical volume and recognized that similar total volumes do not establish spatial mask equivalence.

**Difficulties**

- Harmonizing the segmentation method while acknowledging that seed placement could not be identical across different spatial resolutions.
- Separating reconstruction-thickness effects from segmentation provenance, observer choices, boundary visibility, and algorithm behavior.
- Interpreting a non-monotonic single-case result without forcing a directional or population-level conclusion.

**Evidence or practice**

- [Lesson 21 — RIDER-LUNG-CT: Native Slice-Thickness Volume Experiment](learning/3d-slicer/lesson-21-rider-lung-ct-native-slice-thickness-volume-experiment.md)
- Local Segment Statistics TSV files verified voxel counts and volumes for all three harmonized conditions and the separately preserved dataset-provided 2.5 mm SEG.
- Absolute changes were +13.6918 cm³ for 1.25→2.5 mm, +4.3282 cm³ for 1.25→5 mm, and −9.3636 cm³ for 2.5→5 mm; corresponding changes were approximately +15.45%, +4.88%, and −9.15%.

**Next steps**

- Verify mask geometry and alignment before calculating Dice, then compare overlap together with volume and visual QC; introduce ASD and HD95 only after the spatial-comparison workflow is established.

### 2026-09-08 — Pairwise segmentation agreement and first published case

**What I learned**

- Used 3D Slicer Segment Comparison to measure Dice, Average Distance, HD95, and maximum Hausdorff distance for all three pairs of harmonized GFS masks.
- Interpreted overlap and surface-distance metrics together with coronal visual QC and Segment Statistics volume variation.
- Distinguished the pair-specific volumes displayed by Segment Comparison from the primary Segment Statistics measurements rather than mixing computational sources.
- Observed that 1.25 versus 5 mm had the closest spatial metrics in this case without inferring general superiority of 5 mm.
- Distinguished technical measurement variation across reconstructions from longitudinal biological growth.
- Published Case001 with governed metadata, derived results, provenance, QC notes, and explicit single-case limitations.

**Difficulties**

- Interpreting a higher Dice without treating it as proof that either segmentation or reconstruction was anatomically superior.
- Relating maximum Hausdorff distance, HD95, and Average Distance to localized contour differences seen during visual QC.
- Preserving the different computational provenance of Segment Statistics and Segment Comparison volume values.

**Evidence or practice**

- [Lesson 22 — Pairwise Segmentation Agreement](learning/3d-slicer/lesson-22-pairwise-segmentation-agreement-dice-hausdorff-and-visual-qc.md)
- [Case001 — RIDER-LUNG-CT Native Slice-Thickness Segmentation Agreement](cases/Case001_CT_Lung_Slice_Thickness/README.md)
- Pairwise Dice values were 0.864277, 0.882508, and 0.867326; the corresponding Average Distance, HD95, and maximum Hausdorff results remain documented with their exact pair assignments.

**Next steps**

- Define the cohort design, descriptive summaries, paired analysis strategy, lesion-size stratification, and observer-variability plan before expanding beyond this single case.

### 2026-09-17 — Lesson 22 conceptual interpretation continuation

**What I learned**

- Worked through hypothetical voxel intersections to understand why equal volumes can disagree spatially and why full containment of a smaller mask need not produce Dice 1.
- Distinguished overlap from surface-distance information and corrected the interpretation of HD95: a high percentile is not necessarily one distant outlier.
- Used the reasoning sequence metric → observation → hypothesis → visual QC → limited interpretation; metrics alone cannot explain a discrepancy's cause.
- Rejected a monotonic slice-thickness conclusion from the single-case pilot and considered lesion size when interpreting an absolute boundary discrepancy.
- Ended at the simplified 2 mm versus 4 mm (50%) and 2 mm versus 40 mm (5%) dimensional comparison; these percentages are not volume or Dice errors.

**Evidence or practice**

- [Lesson 22 — Pairwise Segmentation Agreement](learning/3d-slicer/lesson-22-pairwise-segmentation-agreement-dice-hausdorff-and-visual-qc.md), conceptual continuation only.
- No new RIDER Dice, Hausdorff, or HD95 computation; no new mask QC, patient, statistical analysis, or AI evaluation. Hypothetical values remain outside experimental result tables.
- Conceptual interpretation is at an introductory understanding stage, not independent practical mastery.

**Next steps**

- Independently verify actual RIDER mask geometry and alignment, then continue pairwise spatial comparison and interpret the recorded metrics with visual QC.
