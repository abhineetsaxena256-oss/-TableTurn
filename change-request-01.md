# Change Request: CR-01 — Provisional Assumptions & Data Normalization Baseline

**Date:** 28 December 2026
**Project:** TableTurn (Release 1.0)
**Requested by:** Project Team TableTurn (SPOC: Abhineet Saxena)
**Status:** Submitted for Review

## Summary of Change
Incorporate items 5–11 from the requirements proposal as provisional assumptions in `DECISIONS.md` for Release 1.0, and apply standardized data-import normalization rules (deduplicating exact duplicate `EMP_ID`s while tracking all 411 rows, normalizing text-based `PRICE` strings to GST-inclusive numeric values, and loading `ACTIVE = N` menu items as inactive on Day 1) so Slice 1 documentation and Week 2 menu loading can proceed without blockers.

## Impact
* **Scope:** Clearly separates confirmed decisions (Items 1–4) from provisional assumptions (Items 5–11) in the Slice 1 design document and decision log.
* **Data/Backend:** Ensures consistent numeric pricing and clean employee records before menu and multi-tenant data seeding in Week 2.
* **Schedule:** Unblocks Week 2 development while keeping a clear rollback/adjustment path if the client revises any assumption.

## Effort
* **Documentation (`DECISIONS.md` & Slice 1 doc labeling):** ~1–2 hours
* **Import validation & normalization script updates:** ~3–4 hours
* **Total Estimated Effort:** 0.5–1 developer day

## Risk & Mitigation
* **Risk (Low–Medium):** Client (Lavanya) may later request a change to one of the provisional assumptions (Items 5–11) or edge-case rules (e.g., daily cap auto sold-out or multi-counter checkout behavior).
* **Mitigation:** All assumptions are explicitly flagged as provisional in `DECISIONS.md`, and normalization rules keep a row-by-row audit report so changes can be re-applied cleanly without data loss.