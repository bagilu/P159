# P159 照相測距 | Photo Distance Measurement | 写真測距

Web Version **V0.001** · adoption target **SBI-P-SDS v4.0** (verification pending).
Owner confirmed three languages (default zh-Hant) and custom JPG explanatory homepage 2026-12-28. Original Totem Measure v0.4 preserved at legacy/totem-measure.html. The operational version preserves the computational geometry and adds localized UI, navigation, keyboard controls and card-type switching. No markerless mode implemented.

- index.html: explanatory homepage; measure.html: local photo processing; totem.html: print templates, actual size 100%.
- Orange card 10 × 10 cm, black/white card 9 × 5.5 cm. Intended for rectangular furniture; width/depth and optional height are estimates, not guaranteed accuracy.
- No application database, Auth, Storage or Edge Function needed. No photo uploaded. config-sample.js is intentionally empty of credentials. Fixed UI translated into zh-Hant/en/ja with project-local preference; no editable/published dynamic content, §21 N/A.
- JPG hero: original AI-generated illustrative image approved by owner; no claims of real measurements.
- Analytics homepage only: centralized P101 shared code. database/P159_P101_Analytics_Register.sql is an administrator-only P101 governance registration file, **not** a P159 migration; verify via the SELECT and P101 management interface.
- Deploy static files at https://bagilu.github.io/P159/ from main root. Existing index-only baseline preserved via Git history and legacy page.
- Measurements and image export are browser-local. Homepage analytics does not receive measurement photos.
- See docs/qa.md and docs/identification-review.md.
