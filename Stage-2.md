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