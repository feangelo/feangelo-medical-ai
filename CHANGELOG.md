# Changelog

All notable changes to this project will be documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions will follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Extended Lesson 22 with a dated conceptual continuation on Dice, surface-distance interpretation, visual QC reasoning, single-case limits, and lesion-size-dependent relative error, explicitly separating teaching examples from earlier RIDER measurements.
- Technical SEO metadata, structured data, crawlable canonical Lesson pages, and robots discovery.
- Initial repository architecture and governance documents.
- Privacy-conscious case template and data classification model.
- Python 3.12 project metadata, quality configuration, and documentation scaffold.
- Initial GitHub Actions and Dependabot configuration.
- Reconstructed Lesson 01 introduction to 3D Slicer.
- Reconstructed Lesson 02 first lung segmentation workflow.
- Reconstructed Lesson 03 standardized segmentation pipeline.
- Reusable lesson template and safe lesson-generation script.
- Learning Journey navigation in the main README.
- Lesson 04 documentation for quality control and manual editing in 3D Slicer.
- Lesson 05 documentation for segmentation validation and quality metrics.
- Lesson 06 documentation for observer variability and scientific reproducibility.
- Lesson 07 documentation for image acquisition and protocol standardization.
- Lesson 08 documentation for image preprocessing and harmonization in multicenter medical imaging.
- Lesson 09 documentation for DICOM metadata, image geometry, and pre-segmentation quality control.
- Lesson 10 documentation for image registration, spatial validation, and multicenter generalization concepts.
- Lesson 11 documentation for medical image geometry, resampling, interpolation, and scientific validity.
- Lesson 12 documentation for quantitative imaging, measurement variability, reliability, and introductory coefficient of variation.
- Lesson 13 documentation for percentage change, introductory Bland–Altman agreement, bias, Limits of Agreement, and magnitude-dependent interpretation.
- Lesson 14 documentation for magnitude-dependent agreement, conceptual proportional bias, heteroscedasticity, and cautious interpretation of mean bias.
- Lesson 15 documentation for study design, data provenance, cohort selection, generalizability, and conceptual quantitative segmentation planning.
- Lesson 16 documentation for dataset requirements, reconstruction conditions, segmentation provenance, introductory surface-distance metrics, visual quality control, and traceable study-protocol design.
- Lesson 17 documentation for practical RIDER-LUNG-CT auditing, DICOM reconstruction metadata, CT–SEG correspondence, kernel control, and preparation for systematic pilot selection.
- Lesson 18 documentation for RIDER-LUNG-CT pilot selection, selective DICOM download, Slicer SEG import, visualization troubleshooting, and an unresolved anatomical/provenance QC discrepancy.
- Lesson 19 documentation for RIDER-LUNG-CT DICOM SEG source-reference verification, metadata and geometry auditing, semantic-label review, and unresolved visual QC.
- Lesson 20 documentation for the first RIDER-LUNG-CT pilot lesion segmentation on the 1.25 mm STANDARD reconstruction, including Threshold and Islands exploration, iterative Grow from Seeds, multi-planar visual QC, and local artifact naming.
- Lesson 21 documentation for the complete single-case RIDER-LUNG-CT native slice-thickness pilot across 1.25, 2.5, and 5 mm STANDARD reconstructions, segmentation-provenance correction, harmonized Grow from Seeds workflow, and quantitative lesion-volume comparison.
- Lesson 22 documentation for pairwise Dice, Average Distance, HD95, maximum Hausdorff distance, visual QC, and volume-variation interpretation in the RIDER-LUNG-CT pilot.
- Case001 public learning-case documentation for the RIDER-LUNG-CT native slice-thickness segmentation-agreement experiment, including governed metadata, methods, derived measurements, QC observations, and limitations without medical-image binaries.
- Portfolio Home, Work, Cases, and Roadmap updates reflecting Case001 as in-progress public learning documentation without implying scientific or clinical validation.

### Fixed

- Synchronized the `learning/README.md` lesson index through Lesson 20 and added an automated test that prevents canonical lesson files from being omitted from maintained public indexes.
