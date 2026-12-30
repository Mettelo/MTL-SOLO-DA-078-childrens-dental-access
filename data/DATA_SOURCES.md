# Data sources

**Official dataset:** [NHSBSA Dental Statistics England 2025/26](https://opendata.nhsbsa.net/dataset/dental-official-statistics)

Download 'Patients seen geographical aggregations - patient location' CSV; use corrected annual summary tables from https://www.nhsbsa.nhs.uk/statistical-collections/dental-england/dental-statistics-england-202526 . If the CSV does not publish a comparable population percentage, use the published patient-location summary rate or obtain matching official ONS population denominator; do not fabricate it.

**Required scope:** Yorkshire and the Humber LAs, children, 12 months ending March 2026 vs March 2025; same patient-location geography. If comparable population denominators unavailable, report counts and changes only, no cross-area coverage rank.

**Fields to locate:** period ending; geography type; LA code/name; patient age group; patients seen; population/percentage when officially available; disclosure flag. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

NHSBSA OGL 3.0 as stated on portal; cite release and patient-location view. Use aggregate data only. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

See [source register](SOURCE_REGISTER.md) for attribution and [manifest](metadata/SOURCE_MANIFEST.md) to record acquisition.