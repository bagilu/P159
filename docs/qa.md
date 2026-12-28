# P159 V0.001 QA
- PASS: basic JS syntax (Node VM), synthetic planar geometry fixture (known 60 × 40 cm dimensions returned 60 × 40 cm); not an actual camera accuracy test.
- PASS: static key coverage in three locales; unique HTML IDs; exactly one P101 analytics integration on index; no table CRUD or secret config. Local photo processing only.
- REVIEW: actual mobile camera capture, touch controls, image export, screen-reader navigation, visual overflow on physical devices, and print dimension validation. Local Chromium executable unavailable; public cloud browser verified homepage, JPG loading (1400 px), English/Japanese/Traditional Chinese switching, cross-page language persistence and back navigation. Mobile real camera and download/print remain pending.
- PASS: authorized central P101 registration confirmed P159 / https://bagilu.github.io / enabled=true; observed one page_view, heartbeat and session_end in central database after opening published homepage. REVIEW: P101 management dashboard and central infrastructure retention, rate limits, and opt-out must be verified by owner. No formal SDS compliance statement pending complete applicable QA.
- QA 01–13 database/auth-related rules: N/A (no app tables/RPC/auth). QA-12 applicable config/secret scan PASS. Poster/ZIP rules N/A for requested direct static repository delivery; no poster requested. QA 42–48 N/A (no dynamic content). Public-value identification and translations review pending final manual acceptance.

## V0.002
- Name and scope updated across all localized UI; geometry unchanged. Homepage states rectangular plane dimensions, with optional conditional vertical height estimation. Previous QA limitations remain.

## V0.003
- PASS: static translation coverage for new Totem naming, origin, slogan and future circular measurement note in zh-Hant/en/ja; existing geometry unchanged (measure.html only updates localization asset cache version). Actual mobile camera and print checks remain pending.
