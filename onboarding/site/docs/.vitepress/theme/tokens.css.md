# site/docs/.vitepress/theme/tokens.css

## Governing Overview

[Repository overview](../../../../overview.md)

## Purpose

Defines the archival-paper light-monograph palette, high-contrast typography, navbar title framing, responsive narrow-viewport rules, reduced-motion overrides, print full-stack reveal rules and component styles for the explainer site.

## Code Commentary

Maps `--rh-*` semantic tokens (archival canvas, high-contrast ink, cobalt accent, amber unverified and emerald verified audit tones, terracotta analogy accents, serif/sans/mono stacks) onto VitePress `--vp-*` variables without copying Agents Remember's dark dashboard aesthetic. Enforces `overflow-x: clip`, visible `2px` `:focus-visible` outlines, defensive `.VPNavBarTitle .title` / `.VPNavBarTitle.has-sidebar .title` (and `> span`) single-line ellipsis framing inside VitePress's 272px sidebar header, a `64ch` prose measure (`1.72` line-height, tightened to `50ch` for `.vp-doc li:has(> div[class*='language-'])` source-list items interleaving inline code), `overflow-wrap: anywhere` for long Lean identifiers, horizontal scrolling on wide code blocks, tables and display MathJax SVGs, and `mjx-assistive-mml` normalization (`16px !important` and `--rh-text-primary !important`) so DOM legibility/contrast audits judge visible SVGs without changing screen-reader text or order. Styles both compiler-emitted static blocks (`.rh-analogy-breaks`, `.rh-page-glossary`, `.rh-stage-minimap`, `.rh-concept-figure`, `.rh-lean-decl`) and all four Vue components (including `--rh-card-shift` popover clamping, `22rem` hover-card width with `11rem` image max-height, quiet 1px borders without thick one-sided accent bars, and `.rh-zoom-panel__heading--sr`). At `<=640px`, converts `.rh-concept-hover__card` into a fixed bottom sheet (`max-height: 60vh`), stacks zoom tabs, collapses banner facts, and keeps diagrams legible inside horizontally scrollable frames (`overflow-x: auto` on `.rh-concept-figure` and asset paragraphs with `min-width: 52rem; max-width: none` on `.rh-concept-figure img`, `.rh-stage-minimap svg`, and asset `<img>` nodes); under `prefers-reduced-motion: reduce`, clamps transitions/animations to `0.001ms`; under `@media print`, hides interactive controls and restores all three zoom panels and headings visibly.

## Relationships

Imported by [theme/index.ts](index.ts.md), paired with compact `themeConfig.siteTitle` in [config.mts](../config.mts.md), and coupled to class names emitted by [markdown_transforms.py](../../../../src/rh_pipeline/site/markdown_transforms.py.md), [renderers.py](../../../../src/rh_pipeline/site/renderers.py.md) and the four Vue components under `components/`. Implements visual rules in `system/design-guidelines.md` and [DESIGN.md](../../../../DESIGN.md.md); its `max-width: 64ch` measure rule is asserted alongside `DESIGN.md` in [Impeccable setup tests](../../../../tests/unit/test_impeccable_setup.py.md).

## Evidence

- Defines `--rh-*` light-monograph tokens and maps them onto VitePress `--vp-*` theme and code variables. [1]

- Enforces `overflow-x: clip`, `:focus-visible` outlines, `.VPNavBarTitle` single-line ellipsis framing inside the 272px sidebar header, `64ch` prose measure (`50ch` for code-interleaved list items), Lean identifier wrapping, scrollable MathJax/code/tables, and `mjx-assistive-mml` normalization. [2]
- Styles compiler-emitted `.rh-analogy-breaks`, `.rh-page-glossary`, `.rh-stage-minimap`, `.rh-concept-figure` and `.rh-lean-decl` blocks plus all four Vue components with full 1px borders and tinted surfaces. [3]
- Provides `<=640px` bottom-sheet/stacked mobile layout and `min-width: 52rem` horizontally scrollable diagram framing, `prefers-reduced-motion: reduce` clamp, and `@media print` full-stack zoom-panel visibility. [4]
