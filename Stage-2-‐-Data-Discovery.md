### Milestone — Bank of England source profiling

**Date:** 12 December 2026

The first automated source dataset was inspected using pandas.

Observed results:

- 143 records and two source columns.
- Historical coverage from January 2015 to November 2026.
- No missing values.
- No duplicate records.
- Unique reporting dates.
- Minimum observed Bank Rate of 0.10%.
- Maximum observed Bank Rate of 5.25%.

The source grain was identified as one observation per calendar month.

The initial data dictionary and proposed Silver schema were established.

### ED-013 — Dynamic publication discovery

HM Land Registry publishes versioned monthly datasets through GOV.UK publication pages.

A dynamic discovery approach was selected instead of hardcoding individual release URLs.

The proposed implementation identifies annual collections, extracts available monthly release periods and selects the most recent publication.

### ED-014 — Streaming and temporary file handling

Large source files will be downloaded in chunks rather than loaded entirely into application memory.

Downloads will initially be written to temporary files. Completed files will be moved into their final locations, reducing the risk of downstream processes consuming incomplete downloads.

Implementation validation remains outstanding.

### Interview questions

**Why use streaming downloads?**

Streaming limits memory consumption by processing a large HTTP response incrementally.

**Why use temporary files?**

Temporary files distinguish incomplete downloads from successfully transferred files.

**What are the limitations of HTML-based source discovery?**

Changes to publication page structures, link text or URL conventions can break discovery logic. Monitoring, tests and explicit failure handling are therefore necessary.

**Why do you validate source grain?**

Understanding grain prevents duplicate records, incorrect joins and misleading aggregations in downstream analytical models.

### Milestone — Automated HM Land Registry acquisition

**Date:** 12 December 2026

**Status:** Download successful; data profiling pending.

#### Implementation

- Parsed GOV.UK publication collections using Beautiful Soup.
- Used regular expressions to identify annual collections and monthly release URLs.
- Converted publication periods into comparable datetime values.
- Dynamically selected the most recent available reference period.
- Discovered the full CSV download link.
- Implemented streamed HTTP downloads using 1 MB chunks.
- Used temporary files and atomic replacement to reduce the risk of incomplete files entering downstream pipelines.
- Implemented cleanup of temporary files following download failures.

#### Validation evidence

- Discovered release: September 2026.
- Downloaded file: `UK-HPI-full-file-2026-09.csv`.
- File size: 33.61 MB.
- Successful acquisition without manually specifying a monthly download URL.

#### Engineering decision — Reusable profiling utilities

A generic CSV profiling utility was introduced to standardise exploratory data analysis across different source systems.

The utility accepts a file path through command-line arguments and produces schema information, null percentages, column cardinality, descriptive statistics, duplicate counts and memory usage.

#### Current limitations

- HTML-based publication discovery depends on publisher page structures.
- File checksums and ingestion manifests have not yet been implemented.
- Historical release revisions require further investigation.
- Download success does not yet establish full data integrity.

#### Interview questions

**How does your pipeline discover new releases?**

It parses the publisher's collection pages, extracts reporting periods from publication URLs, identifies the latest available period and discovers its associated download link.

**Why not hardcode download URLs?**

Version-specific URLs require manual maintenance. Dynamic discovery allows the pipeline to accommodate new releases automatically.

**What is a composite key?**

A combination of columns that uniquely identifies a record when no individual column is sufficient.

**Why investigate geographical aggregation levels?**

Combining overlapping geographical levels can introduce double-counting and misleading analytical results.

**How do you prevent incomplete downloads from being consumed downstream?**

Files are initially written to temporary locations and moved into their final locations only after the download completes successfully.

### Milestone — HPI source profiling completed

**Date:** 12 December 2026

The full UK House Price Index dataset was successfully downloaded and profiled.

Results:

- 152,730 observations.
- 54 source columns.
- 405 distinct geographical identifiers.
- No duplicate rows.
- No duplicate geographical area and reporting month combinations.
- Historical coverage from April 1968 to September 2026.
- Raw file size of 33.61 MB.
- Pandas memory consumption of 67.37 MB.

### Key findings

The source contains overlapping geographical aggregation levels and substantial differences in metric availability.

The combination of geographical code and reporting month was validated as a unique composite candidate key within the inspected release.

The Bank of England monthly continuity tests also passed, confirming unique, chronological month-end observations with no missing months.

### Engineering decisions

- Standardise monthly reporting periods to month-start dates.
- Preserve meaningful null values.
- Explicitly classify geographical aggregation levels.
- Introduce release-aware historical data storage.

### Interview questions

**How did you establish the grain of your fact table?**

I profiled the source data and tested candidate composite keys. The combination of geographical identifier and reporting month uniquely identified each record within the inspected HPI release.

**Why would you not replace null values with zero?**

A missing observation and an observed value of zero represent different business meanings. Replacing null values indiscriminately can distort analytical results.

**How will you handle revised historical data?**

The proposed architecture preserves source releases in Bronze and selects appropriate observation versions downstream, maintaining provenance while preventing duplicate analytical records.

**How do you integrate datasets with different date conventions?**

I standardise observations to a shared reporting-period key while retaining their original source dates.

### Next milestone

Automated discovery and acquisition of ONS ASHE provisional and revised earnings editions.

### Milestone — ASHE workbook discovery

**Date:** 12 December 2026

Successfully inspected the internal workbook structures of the 2025 revised and 2026 provisional ASHE Table 8 archives.

Both editions contain workbooks covering multiple earnings and working-hours measures, with separate population worksheets.

### ED-021 — Earnings measure selection

Table 8.7a (gross annual pay), using the Full-Time worksheet, was selected as the primary earnings source for housing affordability analysis.

Residence-based earnings were selected to align the earnings population geographically with local housing costs.

Other employment categories and earnings measures remain available for future analytical expansion.

### ED-022 — Statistical uncertainty

Table 8.7b contains coefficients of variation associated with annual pay estimates.

The proposed analytical model will retain statistical quality information alongside earnings estimates, subject to validation of the workbook contents.

This will allow downstream reporting and AI-generated answers to communicate uncertainty rather than presenting all estimates as equally reliable.

### ED-023 — Spreadsheet schema discovery

Statistical spreadsheets will initially be inspected without assuming a predefined header row.

Raw cell inspection will establish the location of headers, geographical identifiers, observations, suppression symbols and methodological notes before transformation logic is developed.

### Interview questions

**Why use residence-based rather than workplace-based earnings?**

Residence-based earnings provide a more relevant comparison between the earnings of people living in an area and local housing costs.

**What is the coefficient of variation?**

It measures the standard error of a statistical estimate relative to the magnitude of that estimate.

**Why inspect spreadsheets with header=None?**

Statistical workbooks often contain introductory text, merged cells and multi-row headers. Reading the raw cell structure prevents premature assumptions about the physical schema.

**Why preserve entire source archives when only one workbook is currently required?**

Preserving the complete source supports reproducibility, auditing and future analytical expansion.

### Milestone — ASHE physical schema discovery

**Date:** 12 December 2026

Both the 2025 revised and 2026 provisional earnings editions were profiled.

The selected estimates and coefficients-of-variation worksheets share a consistent observed structure of 406 rows and 20 columns.

Multi-row headers, geographical codes, earnings estimates, statistical quality legends and footnotes were identified.

### ED-024 — Preserve statistical suppression reasons

Statistical suppression indicators will be retained separately from numeric observations.

Unreliable, disclosive, unavailable and inapplicable values represent different business meanings and must not be indiscriminately converted into zero.

### ED-025 — Normalise geographical identifiers

ASHE geographical codes may contain leading apostrophes.

Identifiers will be standardised before joining with other geographical datasets, while original source values remain available in Bronze.

### ED-026 — Validate join cardinality

Earnings estimates and statistical quality measures will be joined by geographical identifier within the same reporting year, employment category and publication version.

One-to-one join validation will prevent unintended record multiplication.

### ED-027 — Preserve reporting-period semantics

ASHE annual earnings relate to the tax year ending 5 April, rather than a calendar-year average.

The analytical model will preserve this distinction when integrating annual earnings with monthly housing and rental data.

### Interview questions

**How did you ingest complex Excel spreadsheets?**

I inspected the physical cell structure before implementing targeted extraction logic. This allowed me to identify multi-row headers, relevant columns, footnotes and statistical suppression symbols.

**How do you prevent incorrect joins?**

I establish the expected grain, test key uniqueness, standardise identifiers and enforce the expected join cardinality.

**Can local authority median earnings be averaged to obtain a national median?**

No. Medians are non-additive statistics. National or regional medians should be obtained directly from published estimates.

**How do you communicate survey uncertainty?**

I retain coefficients of variation alongside earnings estimates and use publisher-defined quality classifications.

### Outstanding validation

- Confirm unique geographical keys.
- Confirm matching estimate and CV records.
- Validate earlier historical editions.
- Implement automated historical acquisition.

### Incident — ONS HTTP 429 rate limiting

**Date:** 12 December 2026

During historical ASHE backfilling, the ONS returned HTTP 429 (Too Many Requests) when attempting to acquire the 2019 revised edition.

Previously downloaded archives remained intact.

**Root cause:** Server-side request rate limiting. The precise request threshold and reset window have not been established.

### ED-031 — Resilient HTTP acquisition

The ingestion module was updated to incorporate:

- Persistent HTTP sessions.
- Automatic retries for transient HTTP failures.
- Exponential backoff.
- Support for Retry-After response headers.
- Delays between successful downloads.
- Bounded retry attempts.

Existing archive validation and skip logic allow interrupted backfills to resume without unnecessarily downloading previously acquired files.

**Status:** Implementation proposed; execution validation pending.

### Interview question

**How do you handle API rate limiting and transient network failures in ingestion pipelines?**

During historical data acquisition, I encountered HTTP 429 responses from the ONS. I introduced bounded automatic retries, exponential backoff and support for server-provided Retry-After headers. Existing archive validation and idempotent acquisition logic allowed the interrupted backfill to resume without duplicating previously acquired files.

### Milestone — Historical ASHE backfill completed

**Date:** 12 December 2026

Successfully acquired twelve annual ASHE editions covering 2015–2026.

Historical acquisition resumed following the earlier HTTP 429 rate-limiting incident.

### Incident — Historical workbook compatibility

Historical validation identified a consistent workbook discovery failure across the 2015–2022 editions.

All four editions from 2023–2026 passed validation, including geographical key uniqueness and one-to-one joins between earnings estimates and coefficients of variation.

The earlier failures occurred before worksheet extraction, indicating a compatibility issue with the existing workbook discovery logic.

The exact cause remains under investigation.

### ED-032 — Historical source compatibility

Source discovery logic must accommodate evidenced historical differences in file formats and naming conventions without weakening downstream data quality checks.

Original archives will remain unchanged.

Historical workbook inventories will be inspected before implementing compatibility changes.

### Interview question

**How did you handle historical schema evolution?**

I tested each annual publication independently rather than assuming the current source structure applied historically. This revealed a compatibility boundary between the 2022 and 2023 releases. I isolated the failure to workbook discovery and began investigating the original archive structures before modifying the parser.

### Root cause analysis — Historical ASHE compatibility

**Date:** 12 December 2026

Inspection of all twelve annual archive inventories established that:

- Editions from 2015–2022 use legacy XLS workbooks.
- Editions from 2023–2026 use modern XLSX workbooks.
- The 2022 edition contains workbooks within a nested archive directory.
- Required Table 8.7a and 8.7b naming conventions remain consistent.
- All twelve archives passed integrity validation.

The original validation script excluded legacy XLS files during workbook discovery.

### ED-033 — Multi-format Excel support

**Decision:** Support both XLS and XLSX source workbooks without converting the original files.

**Implementation:**

- Introduce xlrd as a project dependency.
- Retain openpyxl for modern Excel workbooks.
- Extend workbook discovery to recognise both extensions.
- Allow pandas to select the appropriate parsing engine.
- Preserve existing schema and cardinality validation.

**Rationale:** Historical source compatibility should be handled programmatically rather than through manual file conversion.

**Status:** Implementation proposed; historical worksheet validation pending.

### Interview question

**How did you accommodate historical changes in source file formats?**

During historical ASHE backfilling, validation failed for publications before 2023. I isolated the problem to workbook discovery, inspected the archive inventories and identified a transition from XLS to XLSX. I extended the parser to support both formats while retaining the original source files and existing data quality checks.

### Milestone — Historical ASHE validation completed

**Date:** 12 December 2026

**Status:** Complete.

All twelve preferred annual ASHE editions covering 2015–2026 successfully passed historical validation following the introduction of legacy XLS support.

#### Final validation results

- Annual editions validated: 12/12.
- Geography-year observations: 4,912.
- Valid numeric median earnings estimates: 4,754.
- Missing or suppressed estimates: 158.
- Duplicate geographical keys within editions: 0.
- Unmatched earnings and CV records: 0.
- Join completeness: 100%.

### ED-034 — Historical geographical coverage

The number of published geographical observations varies across annual editions.

Historical geographical identifiers and administrative boundary changes must be considered when constructing the shared geography dimension.

### Technical debt — Excel parsing dependencies

Pandas generated deprecation warnings when using the xlrd engine.

The current implementation remains functional. Migration to python-calamine will be evaluated during production ingestion development.

### Outcome

The platform now has a validated historical earnings source supporting geographical analysis, statistical quality assessment and future housing affordability calculations.

### Milestone — ASHE compatibility and geographical audit

**Date:** 12 December 2026

#### Excel engine compatibility

Compared the existing xlrd/openpyxl parsing approach against python-calamine across all twelve annual ASHE editions.

Results:

- 24 workbook comparisons completed.
- All exact analytical value comparisons passed.
- No failed editions.
- No geographical key discrepancies between engines.

Calamine was selected as the replacement parsing engine, subject to final regression validation.

#### Historical geographical audit

- Geography-year observations: 4,912.
- Valid median earnings estimates: 4,754.
- Missing or suppressed estimates: 158.
- Distinct geographical codes: 449.
- Codes present across all twelve editions: 362.

Identified changes in geographical reporting coverage, source naming conventions, administrative restructuring and geographical code replacement.

### ED-035 — Excel engine migration

Adopt python-calamine for historical XLS and XLSX ingestion following successful equivalence testing.

Retain openpyxl for other Excel-related functionality.

Retire xlrd after regression validation.

### ED-036 — Separate geographical vintage from observation period

Revised statistical publications may use geographical boundaries introduced after their economic reference period.

Observation periods, publication versions and geographical boundary definitions must therefore be represented independently.

### ED-037 — Authoritative geographical reference data

The ONS Code History Database and associated geographical lookup products will provide authoritative geographical identifiers and change histories.

Source-specific appearance and disappearance dates will not be treated as definitive administrative validity dates.

### ED-038 — Historical geographical comparability

Preserve observations using their original published geographical definitions.

Introduce explicit geographical change mappings and comparability indicators.

Do not reconstruct merged-area median earnings by averaging predecessor medians.

### Interview questions

**How did you migrate a deprecated dependency safely?**

I ran exact analytical value comparisons across 24 workbooks spanning twelve annual releases before replacing the existing parsing engine. This established equivalence before dependency removal.

**Why is an SCD Type 2 dimension insufficient for geographical restructuring?**

An SCD Type 2 dimension preserves changing entity attributes, but mergers, splits and boundary changes require additional predecessor-successor relationships and comparability rules.

**Why distinguish observation period from geographical boundary vintage?**

Revised statistical publications may report historical economic observations using newer administrative boundaries. Assuming both dates are identical can produce incorrect geographical joins.

### Remaining checks

- Complete Calamine regression testing.
- Remove xlrd.
- Inspect 2015 uncoded geographical aggregates.
- Acquire authoritative geographical history and lookup data.
- Verify boundary vintages across economic sources.

### Incident — Missing geographical identifiers in ASHE 2015

**Date:** 12 December 2026

Historical profiling established that national and regional earnings observations were published in the 2015 edition without corresponding geographical identifiers.

The original validation process excluded these observations because it required valid GSS codes.

The economic estimates and corresponding statistical quality measures were present in the original workbooks.

### ED-039 — Controlled geographical identifier recovery

Use an explicit reference lookup to recover missing national and regional geographical identifiers.

Mappings are based on established UK geographical codes.

Only missing identifiers are eligible for recovery. Existing published identifiers must not be overwritten.

Unrecognised observations must not receive invented geographical codes.

### ED-040 — Geographical identifier lineage

Preserve the original geographical identifier alongside its normalised value.

Record whether the analytical identifier originated directly from the source or was assigned through a controlled reference lookup.

Implement geographical normalisation as a reusable utility rather than duplicating transformation logic.

**Status:** Implementation proposed; recovery validation pending.

### Interview question

**How do you handle missing dimension keys?**

I investigate whether the underlying observation is missing or whether only its identifier is unavailable. In the historical ASHE data, economic observations were present without geographical codes. I implemented a controlled reference lookup to recover identifiers while preserving the original source values and recording transformation lineage.

### Root cause — Final unresolved 2015 geographical identifier

The remaining unresolved national geography was published under the bilingual name "Wales / Cymru".

The controlled geographical alias lookup was extended to associate this description with GSS code W92000004.

### ED-041 — Geographical alias management

Maintain explicit, configuration-driven geographical aliases to accommodate historical, bilingual and alternative source naming conventions.

Avoid fuzzy matching for automatic geographical identifier assignment because incorrect mappings could silently compromise downstream economic analysis.

The shared geographical normalisation utility is being integrated into the main ASHE validator.

Unclassified observations and spreadsheet footnotes remain excluded from geographical analysis while original source archives are preserved.

**Status:** Final regression validation pending.

### Milestone — ASHE final historical regression validation

**Date:** 12 December 2026

#### Final dataset statistics

- Historical coverage: 2015–2026.
- Annual editions validated: 12/12.
- Geography-year observations: 4,928.
- Valid median earnings estimates: 4,770.
- Missing or suppressed estimates: 158.
- Median earnings completeness: 96.79%.
- Duplicate geographical keys: 0.
- Unmatched statistical quality records: 0.
- Recovered geographical identifiers: 16.

#### Dependency migration

Calamine successfully replaced xlrd for historical Excel parsing.

All twelve annual editions passed regression validation following dependency removal.

Installed dependency versions:

- pandas: 3.1.2
- python-calamine: 0.10.0
- openpyxl: 3.1.5

#### ED-042 — Dependency reproducibility

Final engineering validation identified a malformed requirements entry combining Ruff and BeautifulSoup.

An internally consistent installed environment does not guarantee that its dependency specification is valid.

Dependency validation must therefore include both installed-package consistency checks and verification that declared requirements can be resolved.

#### ED-043 — Historical audit preservation

The original Excel engine compatibility audit is retained as historical engineering evidence.

Archived diagnostic scripts are distinguished from active ingestion and transformation code.

#### Outstanding work

- Complete final repository linting checks.
- Verify corrected dependency declarations.
- Confirm post-recovery geographical coverage statistics.
- Acquire authoritative geographical reference data.
- Implement production ingestion and transformation tests in subsequent stages.

### Stage 2.7 — Private rental price source discovery

**Date:** 12 December 2026

#### Source findings

- Identified the ONS Price Index of Private Rents monthly statistical dataset.
- Confirmed successful HTTP access.
- Discovered 33 published editions spanning March 2024 to November 2026.
- Identified inconsistent source filename conventions.
- Latest published workbook approximately 18 MB.

### ED-044 — Dynamic rental publication discovery

Discover release dates and download URLs directly from the ONS publication page rather than constructing filenames from assumed naming conventions.

### ED-045 — Latest-release acquisition strategy

Initially acquire the latest PIPR workbook and establish its historical observation coverage before determining whether earlier publications are required.

Publication history must not be confused with economic observation history.

### ED-046 — Reusable Excel profiling

Introduce a generic Excel workbook profiler using Calamine.

Reuse common profiling functionality across statistical datasets rather than developing unnecessary source-specific diagnostic scripts.

**Status:** Source discovery complete. Downloader and workbook profiling implementation pending execution validation.

### Milestone — PIPR automated acquisition completed

**Date:** 12 December 2026

- Successfully discovered 33 monthly ONS PIPR editions.
- Automatically acquired the latest available release, dated 18 November 2026.
- Downloaded and integrity-validated an 18 MB Excel workbook.
- Confirmed repeat-execution safety by validating and skipping an existing download.
- Successfully used Calamine for Excel parsing.
- Implemented a reusable Excel workbook profiler.
- Identified one analytical worksheet containing 40 source columns.
- Confirmed that the published dataset covers monthly observations from January 2015 onwards.

### ED-047 — Rental statistical missingness

Distinguish unavailable observations ([x]) from inapplicable observations ([z]).

Preserve source missingness semantics when converting measures to nullable numeric types.

### ED-048 — Rental index precision and methodology

Retain January 2023 as the rental index base period.

Preserve published numeric precision and distinguish rental levels from rental price indices.

Document that PIPR covers new and existing tenancies and is not seasonally adjusted.

### ED-049 — Candidate rental fact normalisation

Investigate transforming wide rental metric families into a category-based analytical fact table.

Finalise the analytical grain following complete source profiling.

**Status:** Acquisition and structural profiling complete. Detailed statistical profiling pending.

### ED-050 — Non-GSS geographical entities

PIPR contains eight Northern Irish Broad Rental Market Areas with a shared [z] geographical identifier.

This produced 994 apparent duplicate geographical-month keys across 142 reporting periods.

Investigation confirmed that these observations represent distinct geographical entities rather than duplicate records.

Introduce stable internal geographical identifiers through an explicit configuration-driven mapping.

Preserve official geographical codes separately from internal identifiers and original source values.

### ED-051 — Methodological missingness validation

The eighteen unavailable rental price and index observations were traced to Northern Ireland and its eight Broad Rental Market Areas for September and October 2026.

This is consistent with the publisher's stated reporting lag.

Missing observations must not be interpreted automatically as ingestion failures.

### ED-052 — Rental category normalisation

The source contains nine rental categories, each comprising four economic measures.

The proposed normalised fact grain is geographical entity, reporting month, rental category and publication release.

Bedroom count and property type represent alternative statistical breakdowns rather than jointly observed attributes.

The expected normalised dataset contains 456,246 observations.

### ED-053 — Shared geographical identity model

Extend the shared geographical utility to accommodate both official GSS identifiers and source-specific internal geographical identifiers.

Retain the original published identifier and record the origin of the resolved geographical identity.

Official reference validation and geographical boundary harmonisation remain outstanding.

**Status:** Source investigation complete. Final PIPR validation pending execution.

### Stage 2.8 — Geographical reference discovery

**Date:** 12 December 2026

### ED-056 — Platform-independent geographical reference acquisition

The ONS Code History Database documentation confirms that geographical reference information is available through Microsoft Access databases and downloadable CSV collections.

Select CSV reference products to ensure compatibility with macOS, Python and Databricks without introducing Microsoft Access dependencies.

### ED-057 — REST catalogue discovery

Investigate the ArcGIS REST catalogue API to discover official ONS geographical reference products programmatically.

Verify publisher identity, product metadata, publication version and downloadable resources before implementing automated acquisition.

### ED-058 — Geographical reference scope

Prioritise geographical identifiers, classifications, historical validity dates, administrative changes and hierarchy relationships.

Exclude postcode-level, address-level and spatial boundary datasets from the initial analytical scope.

**Status:** Source documentation inspected. REST catalogue discovery pending execution.

### ED-059 — Official catalogue publisher verification

The ArcGIS REST catalogue returned 28 entries for the Code History Database and 28 entries for the Register of Geographic Codes.

Both selected products are published under the ONSGeography_data account and organisation ESMARspQHYMw9BZ9.

Future automated searches will restrict product discovery using publisher organisation, owner, product type and product tags.

### ED-060 — Publication date versus catalogue modification date

Historical catalogue items may have been modified after newer statistical releases were published.

Select reference editions using publication dates and version identifiers extracted from product metadata rather than relying solely on catalogue modification timestamps.

### ED-061 — Catalogue resource resolution

CSV Collection search results do not expose direct download URLs.

Inspect individual ArcGIS item metadata, data and resource endpoints to establish the appropriate automated download mechanism.

Supplementary local authority hierarchy and historical boundary lookup services were identified but will only be acquired if the primary reference products are insufficient.

**Status:** Catalogue discovery complete. Download endpoint investigation pending.

### ED-062 — Binary response validation

ArcGIS item inspection identified a downloadable ZIP attachment returned with an application/json content type.

The original diagnostic script attempted JSON deserialisation and encountered a JSONDecodeError.

Separate metadata requests from binary acquisition requests and inspect file signatures independently of HTTP content-type declarations.

### ED-063 — Reference metadata inconsistencies

The June 2026 Code History Database catalogue item contains a December 2025 reference date in its description.

The descriptive archive size also differs from the attachment size reported by the download endpoint.

Distinguish catalogue release titles, reference data vintages and actual downloaded file sizes.

Validate archive contents and accompanying documentation before assigning authoritative reference dates.

**Status:** Binary endpoint identified. Download signature confirmation pending.

### ED-064 — ArcGIS binary endpoint resolution

Confirmed that both geographical reference products expose downloadable archives through the ArcGIS item data endpoint.

Removing the JSON response-format parameter from binary requests resolved the misleading content-type declaration.

Both products returned successful HTTP responses, application/zip content types and valid ZIP signatures.

### ED-065 — Catalogue pagination and release selection

Implement paginated catalogue searches restricted to the official ONS publisher organisation, account, product type and product tags.

Select releases using parsed publication months and version numbers rather than catalogue modification timestamps alone.

### ED-066 — Acquisition metadata and checksums

Introduce source-specific JSON acquisition manifests containing publication metadata, source item identifiers, acquisition timestamps, archive sizes and SHA-256 checksums.

Validate existing archives against their recorded checksums before skipping repeat acquisition.

Preserve publisher metadata for subsequent provenance and reference vintage assessment.

A shared acquisition manifest framework will be developed during Stage 3.

### ED-067 — Non-destructive reference archive profiling

Inspect ZIP inventories and preliminary CSV schemas without extracting complete reference datasets.

Identify relevant geographical reference tables before implementing selective ingestion.

**Status:** Binary download endpoints verified. Automated acquisition and archive profiling pending execution validation.