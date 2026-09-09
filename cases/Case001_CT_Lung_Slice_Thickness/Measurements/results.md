# Case001 Measurement Record

This record separates measurements by software module and segmentation provenance. It contains
derived aggregate values only; no medical images or segmentation binaries are included.

## Segment Statistics: primary GFS masks

| Thickness | Segment | Voxel Count | Volume (mm³) | Volume (cm³) |
|---:|---|---:|---:|---:|
| 1.25 mm | `Lesion_1p25mm_STANDARD` | 101,437 | 88,604.2 | 88.6042 |
| 2.5 mm | `Lesion_2p5mm_STANDARD_GFS` | 58,556 | 102,296 | 102.2960 |
| 5.0 mm | `Lesion_5mm_STANDARD` | 26,598 | 92,932.4 | 92.9324 |

## Pairwise volume variation

```text
Absolute change = Vcomparison - Vreference
Percentage change = (Vcomparison - Vreference) / Vreference × 100
```

| Comparison | Absolute Volume Change (cm³) | Percentage Volume Change |
|---|---:|---:|
| 1.25 → 2.5 mm | +13.6918 | +15.45% |
| 1.25 → 5.0 mm | +4.3282 | +4.88% |
| 2.5 → 5.0 mm | −9.3636 | −9.15% |

These values compare technical reconstruction and segmentation conditions from one study. They
are not longitudinal tumor-growth measurements.

## Segment Comparison: pairwise output

| Reference → Comparison | Reference Volume (cc) | Compare Volume (cc) | Dice | Average Distance (mm) | HD95 (mm) | Maximum Hausdorff (mm) |
|---|---:|---:|---:|---:|---:|---:|
| 1.25 → 2.5 mm GFS | 88.7064 | 102.296 | 0.864277 | 1.33425 | 5.14387 | 18.0645 |
| 1.25 → 5.0 mm | 88.4985 | 92.9324 | 0.882508 | 0.932315 | 4.22333 | 12.5669 |
| 2.5 mm GFS → 5.0 mm | 102.156 | 92.9324 | 0.867326 | 1.02908 | 4.66605 | 16.4045 |

The reference-volume values displayed by Segment Comparison differ slightly from the Segment
Statistics values for two masks. Their module provenance is retained rather than silently
mixing them in the volume-change table.

## Visual QC notes

| Comparison | Observation |
|---|---|
| 1.25 vs 2.5 mm GFS | The 2.5 mm mask included more peripheral contour regions; no ground truth established whether these regions should be included. |
| 1.25 vs 5.0 mm | Closer visual overlap in this case, with smaller localized peripheral and superior/inferior differences. |
| 2.5 mm GFS vs 5.0 mm | Relatively good central overlap with more evident peripheral and superior/inferior differences. |

## Interpretation boundary

- Results describe one subject, one lesion, one primary observer, and semiautomatic GFS masks.
- The 1.25-versus-5 mm pair had the closest recorded metrics in this case only.
- No reconstruction thickness is established as generally superior.
- No ground truth, causality, population effect, clinical inference, or radiomics result is claimed.
