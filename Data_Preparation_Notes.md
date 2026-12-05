# Data Preparation Notes (Excel analysis documentation)

**Source:** HHS OCR Breach Portal, "Breach report" (currently under investigation) and "Archive report" files, merged into one sheet (`Merged`) with a `Source File` column. Snapshot as of November 10, 2026. Saved as `hhs_breaches.xlsx`, which is also the Excel analysis workbook:

- **Data** (first sheet, read by the app): the 5,014 reports submitted January 1, 2020 through the November 10, 2026 snapshot, plus a formula column `Comparison Group`.
- **Excluded_Pre2020**: the 3,062 earlier reports, kept for reference.
- **Cleaning_Log**: record counts for each step (formulas).
- **Analysis**: side-by-side summary, information locations and yearly trend for the two breach types (COUNTIFS/SUMIFS/MEDIAN formulas).

| Step | Records |
|---|---|
| Merged workbook (717 current + 7,359 archive) | 8,076 |
| Excluded: submitted before January 1, 2020 | 3,062 |
| Excluded: breach type lists neither Hacking/IT nor Unauthorized Access/Disclosure (theft, loss, improper disposal, other, unknown) | 198 |
| Excluded: lists both Hacking/IT and UAD (counted on neither side) | 0 in 2020+ |
| **Comparison set** | **4,816** (3,976 Hacking/IT, 840 UAD) |

**Transformations (in the workbook and repeated in app.py):**
- `Breach Submission Date` converted to a date; year extracted for the trend chart.
- `Individuals Affected` converted to a number (commas removed).
- Comparison group: a report is "Hacking/IT Incident" if its breach type lists hacking but not UAD, and "Unauthorized Access/Disclosure" if it lists UAD but not hacking. This includes mixed types such as "Theft, Unauthorized Access/Disclosure".
- `Location of Breached Information` can list several locations ("Email, Network Server"). For the location bar chart, each listed location is counted once, so shares can add up to over 100%.

**Checks:**
- No exact duplicate rows. No report appears in both the current and archive files (no matching entity name + submission date). 83 current reports share an entity name with an archive report, but on different dates, so they are separate breaches.
- Two pairs of rows are identical except for the description text (Sturgis Hospital, Original Medicine Acupuncture). They were kept because HHS lists them as separate reports. The Sturgis pair (2025) is in the comparison set and affects counts by one report; the other pair is from 2012 and is excluded.
- One record has a missing Individuals Affected value (a 2013 theft), which falls outside the comparison set.

**Date range note:** The project description says to use January 1, 2020 through the data date (November 10, 2026), so that is what the workbook and app use. The class starter README says through December 31, 2025; if your instructor wants that instead, move the date range slider to end at December 2025.
