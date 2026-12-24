# NursiHub 2.0 — QA and Content Audit

## Automated source checks

- JavaScript syntax: passed (`node --check` on embedded scripts).
- Question count: 637.
- Model tests: 6.
- Questions assigned to model tests: 600 (100 per test).
- Extra questions outside the six tests: 37.
- Question structure / correct-answer index validation: 0 invalid records found.
- Explicitly unverified questions: 12.
- Questions without explanation text: 537.
- Repeated question stems (case-insensitive exact stem match): 70 repeated occurrences beyond the first instance.
- Model-test references outside the question bank: 0.

## Changes in 2.0.0

- Fixed malformed heading CSS declaration.
- Updated service worker cache version and changed document loading to network-first with an offline fallback, reducing stale-page update issues.
- Added actual service-worker update request instead of always claiming the app is already current.
- Added JSON export and validated JSON restore for local student data.
- Custom questions now support one or multiple correct answers and store the optional explanation.
- Clarified that the score list is local-device-only, not a shared/global leaderboard.
- Added an initial Supabase SQL schema for profiles, question bank, quiz attempts and row-level security.

## Not yet completed / requires owner setup

- Supabase project creation, credentials, Auth configuration and client integration.
- Global leaderboard and cross-device sync (cannot work until backend integration is deployed and tested).
- Admin dashboard with secure server-side role checks.
- Full browser interaction and Android installation testing on a live HTTPS deployment.
- Academic/clinical validation of the entire question bank.

## Clinical safety

This is a study aid, not a clinical decision-support system. Do not use its answers as the sole source for patient care, drug calculations or treatment decisions. A qualified educator must validate the question bank before public exam preparation use.
