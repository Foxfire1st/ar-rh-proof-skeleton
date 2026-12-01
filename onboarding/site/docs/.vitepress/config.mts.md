# site/docs/.vitepress/config.mts

## Governing Overview

[Repository overview](../../../overview.md)

## Purpose

Configures VitePress base-path normalization, full HTML page title with compact navbar `siteTitle`, clean URLs, light-only editorial appearance, inline-SVG-safe router prefetch settings, build-time MathJax 3 SVG rendering, top navigation with a `Stages` dropdown, and path-keyed multi-sidebar routing for Stage 00 through Stage 07, Concept Cards and the landing page.

## Code Commentary

`normalizeBase` reads `process.env.VITEPRESS_BASE` (defaulting to `'/ar-rh-proof-skeleton/'`), trims whitespace and guarantees leading and trailing slashes. `defineConfig` keeps full HTML `title: 'Riemann Hypothesis Proof Explainer'` while setting compact `themeConfig.siteTitle: 'RH Proof Explainer'` so the navbar brand fits inside VitePress's 272px sidebar header, sets `cleanUrls: true`, locks light mode with `appearance: false`, sets `router: { prefetchLinks: false }` so VitePress 1.6.4's viewport link-prefetch handler does not throw on inline SVG anchor elements lacking an HTML `pathname`, enables native MathJax 3 build-time math via `markdown: { math: true }`, defines 5 top navigation entries (`Home`, `Proof Journey`, a `Stages` dropdown linking Stage 00 through Stage 07 overviews across all eight pillars, `Concepts`, and `Upstream Lean Repo`), wires a path-keyed multi-sidebar (`'/stages/'` with a `Concept Index` link plus 8 `collapsed: true` stage groups covering all 33 Stage 00–07 pages including `Full Proof Journey & 20-Step Map` at `/stages/00_statement/proof-journey`; `'/concepts/'` with an `All Concept Cards` link plus 8 `collapsed: true` stage-grouped concept sections covering all 56 unique `/concepts/<slug>` routes including `riemann-hypothesis` and `poincare-map`; and `'/'` as a compact `Start` and `Stages` landing fallback) so `docFooter` terminates cleanly at the Stage 07 finale instead of bleeding into Concept Cards, sets `[2, 3]` page outlines, and annotates both GitHub `socialLinks` with explicit `ariaLabel` attributes.

## Relationships

Must stay aligned with `SiteBuildConfig.base_url` in [compiler.py](../../../src/rh_pipeline/site/compiler.py.md) (preserved untouched by `_prune_managed_dirs`), clean-URL links emitted by [markdown_transforms.py](../../../src/rh_pipeline/site/markdown_transforms.py.md) and [renderers.py](../../../src/rh_pipeline/site/renderers.py.md), `markdown-it-mathjax3` in [site/package.json](../../package.json.md), the theme in [theme/index.ts](theme/index.ts.md), defensive `.VPNavBarTitle` framing rules in [theme/tokens.css](theme/tokens.css.md), and multi-sidebar structure, slug uniqueness and live Concept Card corpus alignment tests in [test_concept_corpus_alignment.py](../../../tests/unit/test_concept_corpus_alignment.py.md).

## Evidence

- `normalizeBase` reads `VITEPRESS_BASE` with default `/ar-rh-proof-skeleton/` and enforces leading and trailing slashes. [1]

- `defineConfig` sets `cleanUrls: true`, light-only `appearance: false`, `router.prefetchLinks: false` (for inline SVG link safety) and `markdown.math: true` for build-time MathJax 3 SVG math. [2]
- `themeConfig` sets compact navbar `siteTitle: 'RH Proof Explainer'`, 5 top navigation entries, path-keyed multi-sidebar (`'/stages/'` with 8 collapsed stage groups, `'/concepts/'` with 8 collapsed stage-grouped concept sections totaling 56 unique `/concepts/<slug>` routes, and `'/'` landing fallback; 16 `collapsed: true` groups), `[2, 3]` outline, `docFooter`, and `ariaLabel`-annotated GitHub `socialLinks`. [3]
