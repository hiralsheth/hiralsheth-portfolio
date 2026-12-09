# BUG-003 — Incorrect coupon discount (intentional lab defect)
Environment: QA Lab mock cart V2; browser evidence pending.
Severity: major; priority: high (proposed).
Steps: open Bug Hunt; enter quantity 2; enter SAVE10; calculate.
Expected: $45.00. Designed observed behavior: $47.50 (5% discount).
Impact: incorrect amount in simulated checkout. No real customer impact.
Retest: quantity 1, 2, 10; valid and invalid coupons; no-coupon baseline.