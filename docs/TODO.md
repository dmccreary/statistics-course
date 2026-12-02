# Zensical migration TODO

Logged during the Zensical migration (2026-12-01). Auto-excluded from the
build via `exclude_docs` (`**/*TODO*.md`) on both builders.

## Missing MicroSim screenshot images (pre-existing, not fabricated)

35 of 83 `image:`-bearing pages point at a `<sim-id>.png` screenshot that was
never generated. This predates the Zensical migration — the same files were
already missing under the old `plugins/social_override.py` + `social` plugin
setup, so their `og:image`/`twitter:image` tags, and the plain `![]()` links
from `sims/index.md`, were already broken before this migration. Left as a
flagged, un-fabricated content gap for the author to add real screenshots.
`mkdocs build --strict` reports a subset of these (the ones also referenced
as markdown image links from `sims/index.md`) as warnings; that's why strict
mode doesn't pass fully clean on this repo — it's this pre-existing gap, not
anything introduced by the migration.

- sims/undercoverage-viz/
- sims/survey-design-checklist/
- sims/combining-random-variables/
- sims/probability-distribution-bar/
- sims/expected-value-calculator/
- sims/audience-communication-matcher/
- sims/three-principles-experiment/
- sims/geometric-distribution-sim/
- sims/bias-variability-target/
- sims/four-step-process-flowchart/
- sims/experimental-designs-compare/
- sims/random-assignment-simulator/
- sims/stratified-cluster-compare/
- sims/margin-of-error-explorer/
- sims/sample-size-calculator/
- sims/random-digit-table/
- sims/household-income-boxplot/
- sims/effect-size-visualizer/
- sims/ci-construction-walkthrough/
- sims/sample-size-margin-error/
- sims/view-task-graph/
- sims/point-vs-interval-estimate/
- sims/critical-value-visualizer/
- sims/experiment-planning-flowchart/
- sims/ap-exam-checklist/
- sims/random-variable-concept-map/
- sims/factors-levels-tree/
- sims/test-scores-boxplot/
- sims/binomial-probability-explorer/
- sims/confidence-level-simulator/
- sims/blinding-flowchart/
- sims/stat-practical-sig-matrix/
- sims/generalizability-target/
- sims/question-wording-effects/
- sims/treatment-control-comparison/
