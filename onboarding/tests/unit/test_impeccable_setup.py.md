# tests/unit/test_impeccable_setup.py

## Governing Overview

[Repository overview](../../overview.md)

## Purpose

Regression-tests the committed Impeccable Read-mode design-system artifacts, `.gitignore` local-state exclusions, and key `DESIGN.md` specifications paired with the `64ch` measure rule in `site/docs/.vitepress/theme/tokens.css`.

## Code Commentary

Contains three unit tests against the repository checkout: `test_impeccable_config_and_design_md_are_committed` confirms `.impeccable/config.json` enables hooks and `DESIGN.md` starts with YAML frontmatter carrying `name: RH Proof Explainer`, `## Overview`, `## Do's and Don'ts`, and resolved values without `--rh` CSS variable names; `test_gitignore_excludes_local_impeccable_state_but_not_shared_config` confirms `.impeccable/config.local.json` and `.impeccable/hook.cache.json` are gitignored while `.impeccable/config.json` remains tracked; and `test_design_md_matches_theme_measure_breakpoint_and_label_scale` checks `"max-width: 64ch"` in `site/docs/.vitepress/theme/tokens.css` while checking `DESIGN.md` for `"max 64ch"` and `"50ch"` measure rules, the `960px` VitePress sidebar drawer note, the `"0.72em"`/`"0.76rem"` label scale, and the `"999px"` pill radius reserved for the ConceptHover question trigger.

## Relationships

Guards [DESIGN.md](../../DESIGN.md.md), [.impeccable/config.json](../../.impeccable/config.json.md), [.gitignore](../../.gitignore.md) and [editorial light tokens](../../site/docs/.vitepress/theme/tokens.css.md). Executed by [the quality runner](../../scripts/check-quality.sh.md).

## Evidence

- Verifies `.impeccable/config.json` and resolved `DESIGN.md` are committed, local Impeccable hook state is gitignored while shared config stays tracked, `tokens.css` carries `"max-width: 64ch"`, and `DESIGN.md` documents the `64ch`/`50ch` measure, `960px` drawer note, `0.72em`/`0.76rem` label scale, and `999px` ConceptHover trigger pill. [1]
