# DESIGN.md

## Governing Overview

[Repository overview](overview.md)

## Purpose

Defines the committed Impeccable Read-mode design-system specification ("The Archival Monograph") capturing resolved color, typography, radius, spacing, layout, elevation, component and accessibility rules for the RH Proof Explainer site.

## Code Commentary

YAML frontmatter records resolved values (never `--rh-*` CSS custom-property names) for the 17 archival-paper/cobalt/semantic colors, Georgia display / system-sans body / `ui-monospace` type stacks, radii (`4px`, `6px`, `8px`, `999px`), spacing scale (`4px`–`40px`) and five component specs (`callout`, `lean-card`, `glossary`, `hover-card` at `22rem` width, `banner`). The Markdown body documents the Single Accent Rule (cobalt for interaction/reveal, amber/emerald for audit states, terracotta for analogy-breaks), typography hierarchy (`max 64ch` body, `0.72em–0.76rem` uppercase labels, `0.9rem` mono), VitePress layout rules (`272px` sidebar collapsing at `960px`, `64ch` prose tightened to `50ch` for code-interleaved source-list items, `<=640px` bottom sheets and single-column facts), flat elevation with soft hover shadow, shape restraint (`999px` pill reserved for the circular ConceptHover `?` trigger; no thick one-sided accent bars), and explicit Do's and Don'ts (`>=7:1` body / `>=4.5:1` label contrast, non-color-only cues, horizontal scroll wrappers, `>=10.5` authored px diagram text).

## Relationships

Paired with [editorial light tokens](site/docs/.vitepress/theme/tokens.css.md) and shared detector config [.impeccable/config.json](.impeccable/config.json.md). Checked for committed resolved frontmatter/sections and key measure, `960px` drawer, label-scale, and ConceptHover pill rules by [Impeccable setup tests](tests/unit/test_impeccable_setup.py.md).

## Evidence

- Frontmatter and body specify resolved archival-paper colors, `64ch`/`50ch` reading measure, `0.72em–0.76rem` label scale, `960px`/`640px` breakpoints, pill-only ConceptHover trigger, no thick one-sided accent bars and `>=10.5` authored px diagram text. [1]
