# .impeccable/config.json

## Governing Overview

[Repository overview](../overview.md)

## Purpose

Stores the shared, version-controlled Impeccable Read-mode detector and hook configuration for the VitePress explainer theme and built HTML verification.

## Code Commentary

Enables quiet hook execution (`hook.enabled: true`, `hook.quiet: true`), leaves `detector.ignoreRules` and `detector.ignoreFiles` empty, and records three narrowly scoped `detector.ignoreValues` exceptions with explicit rationales: `text-occlusion` on `**/stages/**/*.html` and `**/concepts/**/*.html` for visually hidden MathJax assistive MathML behind rendered SVGs, and `line-length` on `**/concepts/gram-determinant.html` and `**/concepts/schur-jet.html` for verbatim Lean source lines inside horizontally scrollable code blocks. Local hook cache and per-workstation overrides stay out of Git via `.gitignore`.

## Relationships

Paired with [DESIGN.md](../DESIGN.md.md), [editorial light tokens](../site/docs/.vitepress/theme/tokens.css.md), and local-state exclusions in [.gitignore](../.gitignore.md). Verified by [Impeccable setup tests](../tests/unit/test_impeccable_setup.py.md).

## Evidence

- Enables Impeccable hook execution with empty global ignores and three narrowly scoped `detector.ignoreValues` entries for hidden MathJax assistive MathML and verbatim Lean code lines. [1]
