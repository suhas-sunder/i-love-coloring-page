# iLoveColoringPage release plan

No dates or automation. Development verifies the actual integrated candidate, including functional, responsive, accessibility, SEO and ad safety, before release is scheduled. Prioritize near-complete existing work first. When a slice has the required approval, release is a normal non-force push of its exact verified branch SHA to main from its recorded predecessor. No release-day merge/fresh tests/approval chase. If scope or ancestry drifts, return it to development. Netlify deploys from main; observe result afterward. No duplicate deploy, no ad requests during testing.

## Gallery recovery — technically staged, OWNER-HELD

- Candidate: [release/coloring-gallery-recovery](https://github.com/suhas-sunder/i-love-coloring-page/tree/release/coloring-gallery-recovery) at `087283c06a7736495eb94f59a656b53226acf18d`; expected main/live predecessor `3850567fc6c26df17d5c30b8a2d6a5c3c1ef50ec`, rollback deploy `6ad02ce7a3b81b328b9ac0e2`. No behind commits.
- Exact source [release gate](https://github.com/suhas-sunder/i-love-coloring-page/actions/runs/43559567284) succeeded, 265 tests passed, one explicit historical corpus skip, 6,920 static outputs, protected 6,352 printables. [PR #10](https://github.com/suhas-sunder/i-love-coloring-page/pull/10) records focused final compiled gallery-anchor coverage; its later head is only two Markdown reports. Prior visual/browser checks and existing QA limitations remain recorded there.
- Production CDN blocks high-resolution/download fetches from the nonproduction preview origin; validated through allowed localhost in PR evidence, production CORS unchanged. Chrome version mismatch in historical WebP byte fixture remains disclosed; current browser matches unchanged baseline. Existing clipped inherited header ad fallback unchanged. No new physical-device, real-ad or live checks claimed.
- Draft explicitly awaits owner review. Release authorization is absent; do not push to main or schedule. Preserve canonical routes, ad behavior, URLs and scoped single-package approach.

## Maturity plan

PR #9 is a documentation-only draft, not another built candidate. Keep it outside the release count until distinct implementation and acceptance exist.
