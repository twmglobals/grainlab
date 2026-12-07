# GrainLab v3.0.0

Grain-size analysis, statistics and soil classification in a plain spreadsheet workbook. Free, complete, no macros.

## What it does
- Sieve analysis by retained masses or % passing (IS 2720 Part 4:1985; ASTM D6913/D6913M-17)
- Hydrometer analysis combined with the sieve curve: IS 2720 (Part 4) density hydrometer or ASTM D7928-21e1 152H hydrometer
- Grain-size distribution curve; D5 to D95, Cu and Cc
- Folk & Ward (1957) graphic statistics and method-of-moments statistics, in phi and metric units
- Folk (1954) textural group; silt and clay-size fractions when the curve reaches them
- Soil classification in three systems: IS 1498:1970, USCS (ASTM D2487-17e1, group symbol and group name) and AASHTO M 145 / ASTM D3282 (group and group index)
- IS 383:2016 aggregate grading zones and fineness modulus
- Filter ratios and Hazen permeability as screening indicators
- Written interpretation and engineering notes from IS 1498:1970 Tables 5–7, for guidance
- One-page printable A4 report carrying the citation
- Export sheet: one named-field record per sample, with the tool version and DOI, plus the curve

## Download
The workbook is archived on Zenodo: https://doi.org/10.5281/zenodo.24372027

## How to use
1. Open GrainLab_v3.0.0.xlsx in Excel 2016 or later, or LibreOffice Calc.
2. On the Sieve sheet, fill in the yellow cells: initial dry mass and mass retained on each sieve, or % passing.
3. Optional: on the Hydrometer sheet, set "Use hydrometer" to Yes, choose the reduction method and enter the calibration and readings.
4. If fines are above 5%, enter the liquid and plastic limits on the Classification sheet.
5. Read the IS 1498 group on the Classification sheet and the USCS and AASHTO groups on the USCS sheet.
6. Print the Report sheet, or copy the Export record.

The Method sheet lists every formula with its source. The Validation sheet records the independent checks.

## Verification
Version 3.0.0 passed 219 of 219 fixed checks, and 1,200 randomly generated datasets matched an independent Python implementation on every checked output. Of these, 131 included a hydrometer test reduced to IS 2720 (Part 4) and 160 a test reduced to ASTM D7928. The workbook reproduces the worked 152H example printed in ASTM D7928-21e1 (Fig. X1.2) to within one unit of the last printed digit. On 346 datasets every formula cell (4,843 cells) gave the same value as in version 2.0.0. Recalculation was done in LibreOffice Calc 24.2.

## Requirements
Windows, macOS or Linux with Microsoft Excel 2016 or later, or LibreOffice Calc 7 or later. About 110 kB of disk space.

## Licence
Creative Commons Attribution-NoDerivatives 4.0 International (CC BY-ND 4.0). The file archived on Zenodo is the verified release. Adaptations and translations are welcome with the author's permission: support@geomantle.com

## How to cite
Khan, A. (2026), GrainLab: a grain-size distribution, statistics and soil classification package for the analysis of soils and unconsolidated sediments, version 3.0.0 [Computer software]. https://doi.org/10.5281/zenodo.24372027

Results support, and do not replace, the judgment of a qualified professional.
