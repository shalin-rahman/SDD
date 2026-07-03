# Phase 30/31 captures + doc sync

**Date:** 2026-06-30  
**Goal:** Complete P30-T04 soft-delete web PNG, P31-T04 LOW_STOCK mobile PNG, honest doc sync for R2–R4 deferrals.

## Decisions

- P30-T08 **Cancelled** — field-type screenshot pack; matrix §8 stays Demo v1 accepted.
- P30-T09/T10 **Cancelled** — assistant/rule evaluate stay Demo+ until `ai.enabled` + PNG.
- P31 R2–R4 (T05–T13) **not implemented** — backlog + plan/22 updated with R2/R3/R4 labels.
- No git commit (user preference).

## What changed

| Path | Change |
|------|--------|
| `scripts/capture-web-phase30.mjs` | `--only=w1-restore`; seed verify; auth DELETE; GET route fulfill for deleted row |
| `scripts/capture-mobile-signoff-screenshots.mjs` | `--only=low-stock`; `clickRunForReportRow` for LOW_STOCK Run |
| `docs/product/screenshots/phase14-web-soft-delete-restore.png` | 115KB — Restore button visible |
| `docs/product/screenshots/phase18-inventory-low-stock-mobile.png` | 38KB — ReportScreen run results |
| `plan/03-task-backlog.md` | P30-T04 Done; T08–T10 Cancelled; P31-T04 Done; R2–R4 notes |
| `plan/22-web-demo-plus-and-r4-execution.md` | Status section |
| `spec/sdd/07-product-readiness-matrix.md` | §8 soft delete web; §10 LOW_STOCK mobile |
| `docs/dev/HANDOFF-continue-standard-product.md` | Phase 30/31 status |
| `docs/dev/codebase-index.md` | Script flags |
| `docs/dev/known-pitfalls.md` | Web soft-delete capture GET 404 |

## Verification

```bat
node scripts/check-api-health.mjs
node scripts/capture-web-phase30.mjs --only=w1-restore
cd clients\mobile && flutter build web --release
node scripts/capture-mobile-signoff-screenshots.mjs --only=low-stock
```

- Web w1-restore: **pass** (after GET route fulfill fix).
- Mobile low-stock: **pass** (first attempt failed Run click; fixed with Y-proximity `clickRunForReportRow`).

## Open follow-ups

- Product fix (optional): allow `GET` soft-deleted record for web restore-by-URL without capture route hack.
- P31-T05–T13 per plan/22 R2–R4 schedule.
- LOW_STOCK via module nav remains **N/A (mobile)** — ReportScreen only.
