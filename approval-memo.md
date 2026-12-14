# Vendor Approval Memo: Quillon AI

**To:** VP Sales; IAM Manager; Privacy Manager; Legal; Procurement
**From:** TPRM Analyst, Security & Privacy
**Date:** 2026-12-14
**Request:** INT-2026-041

## Recommendation

Approve Quillon AI with conditions. Go-live on 2027-02-01 depends on 3 retests passing and 5 contract clauses being signed. Until then, the recommendation is no-go.

## Summary

- Quillon AI is Tier 1 (17 of 18). It records customer calls, processes EU and UK personal data, and sends meeting content to 2 AI providers.
- Due diligence produced 20 findings: 7 High, 11 Medium and 2 Low. UAT verified fixes for 5, which leaves 15 open.
- 7 of 12 UAT tests passed. 3 failures block go-live.

## Conditions before go-live

1. D-01: Transcript retention set to 90 days and retested (F-07).
2. D-02: Recording notice given before recording starts and retested (F-08).
3. D-04: Files.ReadWrite.All removed and retested (F-17).
4. Contract signed with C-01 to C-05: UK Addendum, no-training clause, 72-hour breach notice, 30 days notice of model changes, and zero-retention terms with the LLM provider.
5. Written confirmation from Quillon that the first 3 test recordings were excluded from training and deleted (D-03).

## Conditions after go-live

- SOC 2 reports for the LLM and transcription providers within 90 days (F-03).
- Time saved per rep measured during the first 90 days (F-14).
- Reassessment by 2027-12-14, or sooner if Quillon changes models or adds an AI feature.

## Residual risk accepted by the business owner

- D-05: Summaries of non-US English calls may contain errors. Rep approval before sync (UAT-09) is the compensating control.

## Evidence

`P6 Vendor Lifecycle Inventory.xlsx`