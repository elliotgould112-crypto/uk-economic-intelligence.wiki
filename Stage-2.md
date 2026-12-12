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