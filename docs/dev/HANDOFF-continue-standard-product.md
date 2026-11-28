# Continue here — standard product (new chat handoff)

**Copy into a new Cursor chat** to continue without re-exploring the repo.

**Last updated:** 2026-06-30 — Phase **30** **9/10 Done** (T08–T10 Cancelled); Phase **31** R1 **4/4 Done**; **37** mobile PNGs

**Honest gate:** Mobile Product-ready where device PNG exists under `docs/product/screenshots/` (**37** files). Phase **30** web Demo+ quick wins **complete**. R2–R4 (P31-T05–T13) **scheduled, not started**.

---

## Current focus

| Phase | Scope | Status |
|-------|--------|--------|
| **24–29** | Residual polish + mobile UX hardening | **Done** |
| **Mobile sign-off** | 33 PNG pack incl. branding, invoice-print, locale-format | **Complete** 2026-06-29 |
| **30** | Web Demo+ → Product-ready | **9/10 Done** — T08–T10 Cancelled (v1 Demo/Demo+ accepted) |
| **31** | R4 v2 platform depth | **R1 4/4 Done** — reports/dashboards/notifications/LOW_STOCK mobile; **R2–R4 pending** (T05–T13) |

**Plan:** `plan/22-web-demo-plus-and-r4-execution.md` · **Memo:** `docs/dev/session-memos/2026-06-13-remaining-signoff-plan.md`

**Do not commit** unless user explicitly asks.

---

## Mobile sign-off complete (2026-06-29)

- M2 PRODUCT detail + grid pack (7 PNGs incl. error-retry)
- P17 platform trio + P24 document preview
- P24 admin + movement lines; P25 finance (6 PNGs incl. invoice-print)
- P26 org profile + logo; P27 locale switch + locale-format
- §19 **branding** — `phase19-settings-branding-mobile.png` (42KB); capture script `expandBrandingSettings()`
- §16–§17 WAREHOUSE, STOCK_MOVEMENT, CRM LEAD/CONTACT
- Milestones **M4** and **M5 Signed (mobile)**

---

## Honest gaps (not blocking mobile sign-off)

| Area | Disposition | Backlog |
|------|-------------|---------|
| Web §8 soft delete restore | Product-ready (web) | **P30-T04 Done** |
| Web §8 field types | Demo v1 accepted | **P30-T08 Cancelled** |
| Web §9 loading + error retry | Product-ready (web) | **P30-T05 Done** |
| Web §19 logo/branding/invoice/PDF | Product-ready (web) | **P30-T01–T04, T07 Done** |
| Assistant / rule evaluate web | Demo+ | **P30-T09/T10 Cancelled** — stay Demo+ until `ai.enabled` PNG |
| Mobile reports/dashboards/notifications | Product-ready (mobile) | **P31-T01–T03 Done** |
| Mobile LOW_STOCK report | Product-ready (mobile) | **P31-T04 Done** — `phase18-inventory-low-stock-mobile.png` |
| Admin v2 (permission matrix, security policy) | R4 **R2** | **P31-T05–T07** — not started |
| Dashboard charts / rule mobile / i18n sweep | R4 **R3** | **P31-T08–T10** — not started |
| Backend movement/finance UX depth | R4 **R4** | **P31-T11–T13** — Demo rows remain |

---

## Flutter test session — learnings

**Prefer one `flutter test` file at a time in foreground** (~20–30s/file).

| Issue | Fix |
|-------|-----|
| `pumpAndSettle()` hangs | `screen_test_harness.dart` — `pumpUntilFound` |
| Missing mock on record screen | `getPlatformConfig()` on `EmcapClient` mock |
| `admin_signoff_test.dart` analyze | `import 'dart:ui';` for `Size` |

**PATH:** `$env:Path = "C:\Users\u1074139\flutter\flutter_windows_3.44.2-stable\flutter\bin;" + $env:Path`

---

## Verify snapshot

| Layer | Result |
|-------|--------|
| Flutter | **542/542** pass; **85.71%** line (2026-06-25) |
| Web Karma | **543/543** pass; **80.79%** branches |
| Mobile sign-off tests | **31/31** (locale, bulk, a11y) — 2026-06-29 |
| API | `GET /api/v1/health` → 200 |

```bat
node scripts/check-api-health.mjs
cd clients\web && npm run test:ci
cd clients\mobile && flutter test --coverage
node scripts\capture-web-phase30.mjs --only=w1
node scripts\capture-web-phase30.mjs --only=w2
node scripts\capture-mobile-signoff-screenshots.mjs --only=p17-platform
```

---

## Suggested prompt (new chat)

> Continue EMCAP from `docs/dev/HANDOFF-continue-standard-product.md`. Mobile sign-off **complete** (33 PNGs). Execute **Phase 30** web Demo+ elevation per `plan/22` — start P30-T01 (§19 branding web, PNG exists). Then Phase **31** R4 v2 as scheduled. **542/542** flutter; **543/543** karma. No commit before review.

---

## Key paths

| Need | Path |
|------|------|
| Execution plan | `plan/22-web-demo-plus-and-r4-execution.md` |
| Backlog | `plan/03-task-backlog.md` Phase 30–31 |
| Product matrix | `spec/sdd/07-product-readiness-matrix.md` |
| Capture script | `scripts/capture-mobile-signoff-screenshots.mjs` (`--only=branding`, …) |
| Pitfalls | `docs/dev/known-pitfalls.md` § branding capture, grid-empty |
