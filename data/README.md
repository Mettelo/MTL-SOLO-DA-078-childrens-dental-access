# Data acquisition and preparation

**Start with [Download and access guide](DOWNLOAD_GUIDE.md).** It contains direct/alternative source links and the data readiness gate.


**Official dataset:** [NHSBSA Dental Statistics England 2025/26](https://opendata.nhsbsa.net/dataset/dental-official-statistics)

Download 'Patients seen geographical aggregations - patient location' CSV; use corrected annual summary tables from https://www.nhsbsa.nhs.uk/statistical-collections/dental-england/dental-statistics-england-202526 . If the CSV does not publish a comparable population percentage, use the published patient-location summary rate or obtain matching official ONS population denominator; do not fabricate it.

**Required scope:** Yorkshire and the Humber LAs, children, 12 months ending March 2026 vs March 2025; same patient-location geography. If comparable population denominators unavailable, report counts and changes only, no cross-area coverage rank.

**Fields to locate:** period ending; geography type; LA code/name; patient age group; patients seen; population/percentage when officially available; disclosure flag. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

## Steps
1. Open publisher landing page, select the specified file and edition using its title; download locally.
2. Confirm the licence notice and read the publisher notes. Place only local unmodified files in raw/.
3. Fill [source manifest](metadata/SOURCE_MANIFEST.md) with source URL, edition, exact filename, sheet/table, actual field mapping, size, hash, acquisition date and licence.
4. Open preview; document grain, types, missingness, exclusions and units. Follow the approved scope and keep quality counts.
5. Save cleaned data locally in processed/; export summary and quality evidence to outputs/. Do not guess missing fields or substitute an unrelated dataset.

## Data governance
NHSBSA OGL 3.0 as stated on portal; cite release and patient-location view. Use aggregate data only. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

## Key validation
- No mixed child/adult periods
- unique LA-period
- denominator consistent
- rate only with verified population
- suppressions retained
- five source cells checked.