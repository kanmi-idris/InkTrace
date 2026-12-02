# NitroUI GitHub issue #945: Dynamic Type and Android text clipping

Captured: 2026-12-02
Issue: https://github.com/margelo/nitro-ui/issues/945

## Report

The reporter names two observations in NitroUI 0.2.1:

1. On iOS, `Text` did not change size after the reporter increased the system Dynamic Type / accessibility text setting.
2. On an Android Pixel 8 emulator at API 35 and density 2.625, the final letter of a `Text` item was clipped when the item became the first item in a wrapped row. The reporter says the item rendered in full after another item preceded it, after increasing the font scale, or on iOS. [src-2026-12-02-003]

## Status and evidence limits

GitHub marked the issue `Backlog` when inspected. The page lists open pull requests titled as fixes for Android final-letter clipping ([#967](https://github.com/margelo/nitro-ui/pull/967)) and iOS Dynamic Type ([#968](https://github.com/margelo/nitro-ui/pull/968)). The PRs were listed as open in the issue activity. Their merge status and release inclusion were not verified. [src-2026-12-02-003]

These are user reports, not independent tests. I did not reproduce either observation. [src-2026-12-02-003]
