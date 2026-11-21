# vyzBOX specifications

Standard enclosure and PCB sizes for each vyzBOX configuration. Conversion: 1 mm = 39.3701 mil.

## Configuration table

Rows and columns come from the SolidCraft Display Configuration Table. The box follows the model formulas:

- Module_Length = Rows × Pitch − 2 × Channel_Width
- Module_Width = Columns × Pitch − 2 × Channel_Width

Pitch = 1600 mil and Channel_Width = 200 mil (vyzPOD, 4 rows × 2 columns). The PCB is inset from the box by 272 mil along the length and 398 mil along the width. Box values sit on a 100 mil grid. PCB values are rounded to the nearest 1 mil.

| Configuration | Rows | Columns | Box L | Box W | PCB L | PCB W |
|---|---|---|---|---|---|---|
| vyzPOD | 4 | 2 | 152.40 mm, 6000 mil | 71.12 mm, 2800 mil | 145.49 mm, 5728 mil | 61.01 mm, 2402 mil |
| vyzBIT (1x1) | 1 | 1 | 30.48 mm, 1200 mil | 30.48 mm, 1200 mil | 22.86 mm, 900 mil | 20.32 mm, 800 mil |
| vyzNUB | 2 | 1 | 71.12 mm, 2800 mil | 30.48 mm, 1200 mil | 64.21 mm, 2528 mil | 20.37 mm, 802 mil |
| vyzPAD | 4 | 4 | 152.40 mm, 6000 mil | 152.40 mm, 6000 mil | 145.49 mm, 5728 mil | 142.29 mm, 5602 mil |
| vyzPUK | 2 | 2 | 71.12 mm, 2800 mil | 71.12 mm, 2800 mil | 64.21 mm, 2528 mil | 61.01 mm, 2402 mil |
| vyzMOD | 4 | 1 | 152.40 mm, 6000 mil | 30.48 mm, 1200 mil | 145.49 mm, 5728 mil | 20.37 mm, 802 mil |

## Sources

- **Module_Length / Module_Width:** SolidCraft parameters on the Grid and Outline group (screenshot). The 152.4 mm and 71.12 mm values match Rows = 4, Columns = 2 with the pitch and channel above.
- **PCB size:** Measure panel on the purple board, 2.4024 in × 5.7283 in (2402 × 5728 mil). This matches the PCB bodies measured earlier (61.02 mm × 145.50 mm).
- **vyzBIT PCB (standard):** 800 × 900 mil, set by hand in EasyEDA as the 1u board outline (user decision, 2026-11-20). This replaces the 928 × 802 mil value derived from the vyzPOD inset.

## Open issues

- **Which configuration the PCB belongs to:** the screenshot PCB fits the vyzPOD box (4 × 2), not vyzPAD. The other PCB values assume the same inset for every configuration. Confirm this.
- **Module_Height:** 1.0000 in (Z height) is not in the table.
- **Pitch and Channel_Width:** derived from the two box values for vyzPOD. Confirm against the Pitch and Channel_Width parameters in SolidCraft.
- **Inset no longer uniform:** the 272 / 398 mil inset was measured on vyzPOD. The vyzBIT PCB is now 800 × 900 mil, which is not 1200 − 272 or 1200 − 398, so the inset doesn't apply to vyzBIT. The other PCB rows still use it and are unverified.
- **vyzBIT box:** still the formula value (1200 × 1200 mil). Not confirmed against SolidCraft.
