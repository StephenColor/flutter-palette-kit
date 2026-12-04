**English** | [简体中文](README_ZH.md)

# PaletteKit for Flutter

**A command palette that gets the edge cases right: ranking you can predict, results that cannot go stale, and keyboard navigation that keeps focus.**

<p align="center">
  <img src="showcase/screens-overview.png" alt="Nine screens: notes home, palette with recents, fuzzy search, tag filter, empty state, dark theme, 320 dp at 3.0x text, a running command and the async loading state" width="880">
</p>

This repository is the public showcase. The source code is a commercial package, sold on
[Gumroad — $2.90](https://stephencolor.gumroad.com/l/flutter-palette-kit) and
[Codester](https://www.codester.com/items/78139/palettekit-flutter-command-palette). No `.dart` files live here.

---

## The three bugs this kit designs out

**1. Ranking nobody can predict.** A short command falls below a long note because the query
matched a substring in the third line of its body. PaletteKit scores label, aliases, subtitle
and tags with explicit weights: exact, prefix, word start, camelCase hump and acronym matches
sit above scattered subsequences, and the characters that matched are highlighted so the order
is visible.

**2. Results that go stale.** A provider answers 800 ms late; the user has typed three more
characters; the old answer lands on top of the new one. Every query is debounced and carries a
generation token, and an answer for a query the user has left is discarded. A failing provider
shows a retryable error while local results stay on screen.

**3. Navigation that fights the field.** Arrow keys move the caret instead of the selection,
the highlighted row scrolls out of view, and Escape closes the wrong thing. The palette installs
its keyboard handling above the text field, skips disabled rows, keeps the highlight visible,
and traps focus in the overlay.

<p align="center">
  <img src="showcase/screen-3-query.png" width="270" alt="Fuzzy search with highlighted characters and async archive results">
  <img src="showcase/screen-4-tag-filter.png" width="270" alt="A tag facet filtering the palette">
  <img src="showcase/screen-6-dark.png" width="270" alt="The palette in dark mode">
</p>

## What it ships

- `showPalette()` — a focus-trapping Ctrl/Cmd+K overlay, and `PalettePanel` to embed the same
  surface in a page, sheet or stack.
- `PaletteItem` registry with groups, subtitles, aliases, tags, shortcut hints, icons,
  enabled and danger states, `keepOpen`, `run` and `payload`.
- A pure-Dart fuzzy matcher (prefix, word start, camelCase, acronym, subsequence) with
  highlight ranges and multi-token matching across fields.
- Query grammar: free text, quoted phrases, `tag:finance` and `#finance`.
- Grouped results with per-section counts, tag facets, deduplicated ids, disabled entries
  ranked last and skipped by navigation.
- Debounced async providers with stale-result protection, partial failure and retry.
- `PaletteUsageStore` recents with a bounded recency and frequency boost.
- `PaletteThemeData` light and dark `ThemeExtension`; `PaletteShortcuts` at the hardware level.
- *Lumen* demo notes app, 192 unit/controller/widget tests, `flutter analyze` clean.

## Screens

| | |
| --- | --- |
| ![Home](showcase/screen-1-home.png) | ![Palette with recents](showcase/screen-2-palette-recent.png) |
| ![No results](showcase/screen-5-no-results.png) | ![Command running](showcase/screen-8-running.png) |
| ![Async loading](showcase/screen-9-loading.png) | ![320 dp at 3.0x text](showcase/screen-7-narrow-320.png) |

## Structure of the package

```
lib/
  src/core/        pure Dart: query parser, fuzzy matcher, ranker, usage model
  src/model/       PaletteItem and activation result
  src/controller/  PaletteController (ChangeNotifier)
  src/theme/       PaletteThemeData ThemeExtension
  src/widgets/     panel, rows, highlight, keyboard bindings, overlay route
  src/demo/        Lumen notes app
test/              18 files, 192 tests
```

The search core imports only `dart:core`, so ranking is testable without a widget tree, and
the widget layer never re-implements it.

## Requirements

Flutter 3.35 or newer (verified on 3.50.0), Dart 3.9 or newer, zero third-party packages.
The package ships without `android/` or `ios/` folders; the README inside the download explains
the two-step install.

## Licence

Commercial licence: use the source in unlimited apps, modify it, ship closed source. Do not
resell or publish the source itself. Full terms in [`LICENSE-COMMERCIAL.md`](LICENSE-COMMERCIAL.md).
