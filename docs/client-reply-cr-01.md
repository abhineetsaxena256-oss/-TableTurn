# Client Reply — Change Request CR-01

- **From:** Lavanya
- **Date:** 29 December 2026
- **Basis:** Message-only confirmation (GitHub link could not be opened on client side; not audited against source files)

## Confirmed Points
1. **EMP_ID deduplication:** Remove exact duplicates on import; report must still account for all 411 rows.
2. **GST-inclusive prices:** Convert price strings to numeric GST-inclusive values.
3. **ACTIVE = N rows:** Load as inactive on Day 1.

## Scope Boundary
Any change beyond these three points requires Lavanya's written approval before building.
