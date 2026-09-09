# Case001 Publication Checklist

## Governance

- [x] Case uses a non-identifying project identifier.
- [x] `case.yaml` declares an open dataset.
- [x] Dataset provenance, version, DOI, license, and access date are recorded.
- [x] Public TCIA research identifier is distinguished from private identity.
- [x] No private clinical data or direct identifiers are included.
- [x] No raw DICOM, NRRD, MRML scene, segmentation binary, or screenshot is published.

## Reproducibility

- [x] Objective and reconstruction conditions are defined.
- [x] Software version and modules are recorded.
- [x] Segmentation method and segment labels are recorded.
- [x] Dataset-provided and investigator-generated segmentation provenance are separated.
- [x] Volume and pairwise metric values are documented with their source modules.
- [x] Completed work is separated from future work.

## Segmentation and quantitative quality

- [x] Slice thickness and kernel were verified from metadata.
- [x] Segmentations underwent multi-planar and pairwise visual QC.
- [x] Measurements include units, computational source, and limitations.
- [x] Dice is interpreted with distance metrics and visual QC.
- [x] Average Distance retains the module's displayed terminology.
- [x] No GFS mask is presented as established ground truth.
- [ ] Independent geometry and alignment validation is complete.
- [ ] Intraobserver and interobserver analyses are complete.

## Publication

- [x] Claims match a single-case exploratory experiment.
- [x] Non-clinical status and limitations are visible.
- [x] TCIA attribution and DOI are included.
- [x] Repository owner requested publication.
- [x] Case remains In Progress while its reviewed documentation is publicly available.
