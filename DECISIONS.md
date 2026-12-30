
# Decision Log - TableTurn (Plateful Food Courts Pvt. Ltd.)

## Confirmed Decisions (Agreed with Lavanya Reddy)
- DEC-001 (Q1): Halcyon night-shift dinner (8:00 PM-2:00 AM) allowance belongs to the shift's start date.
- DEC-002 (Q2): No ordering on behalf of colleagues; each employee orders from their own wallet.
- DEC-003 (Q3): No per-employee override; use company contract rules from BRD Section 11.
- DEC-004 (Q4): On `Left` status, wallet is frozen and refunded by the company on request.

## Provisional Assumptions (Working Basis for Release 1.0)
- DEC-005 (Q5): Partial refunds refund the employee share to wallet, reduce company monthly share proportionally, and do not restore daily subsidy cap.
- DEC-006 (Q6): Map `CT` counter code to Coffee; flag unmapped codes in import report.
- DEC-007 (Q7): Map `B/L` slot to Breakfast & Lunch; blank `SLOT` defaults to `ALL_DAY`.
- DEC-008 (Q8): Blank `PRICE` rows are skipped/flagged in report; duplicate `CODE` rows per site are deduplicated deterministically and logged.
- DEC-009 (Q9): Keep `CYB` prices as-is on import (verify against `Read me` note) rather than blindly adding Rs 10 twice.
- DEC-010 (Q10): Blank `STATUS` defaults to `ACTIVE`; blank/`see contract` `MEAL_RULE` falls back to Section 11 contract rule (flagged as corrected).
- DEC-011 (Q11): Store amounts in paise, show 2 decimals on monthly bill, keep `"GST included"` note without extra tax breakdown.
- DEC-012 (CR-01): Deduplicate exact `EMP_ID` matches on import; report must still account for all 411 rows (provisional message-only confirmation from Lavanya; link could not be opened on client side).
- DEC-013 (CR-01): Convert price strings to numeric GST-inclusive values (provisional message-only confirmation).
- DEC-014 (CR-01): Load `ACTIVE = N` rows as inactive on Day 1 (provisional message-only confirmation).
- DEC-015 (Slice 1 Design Approval): Design approved for Slice 1 only based on written summary/confirmations (link could not be opened on client side). Subsidy rules stored per company in a configurable setting (changeable without code change). All builds past Slice 1 remain on hold until written approval from Lavanya.
- DEC-016 (Company Subsidy Display): Confirmed with Lavanya Reddy (30 Dec) — order screen and receipt will show both shares plainly and at equal weight (company-paid and employee-paid). No "big and bold" figure or "you saved Rs X" banners will be added. No new scope added beyond Slice 1.
- DEC-017 (Prepaid Meal Plan - Cancellations/Closures): Provisional assumption (next release) — cancelled orders or days with no counter open restore the lunch credit with no penalty.
- DEC-018 (Prepaid Meal Plan - Joiners/Leavers): Provisional assumption (next release) — mid-month joiners get pro-rated credits based on remaining active days. For leavers, unused credits are frozen on the exit date and refunded to the company at `(unused credits) × (monthly plan price ÷ 22)` as a credit/adjustment line in the next monthly settlement bill (no post-exit usage).
- DEC-019 (Prepaid Meal Plan - Expiry): Provisional assumption (next release) — unused monthly lunch credits lapse at month-end with no carry-forward.

## Scope Guard
- Any change beyond `DEC-012` to `DEC-019` (and any build past Slice 1) requires Lavanya's written approval before building (see `docs/client-reply-cr-01.md`).
