**English** | [简体中文](README_ZH.md)

# PaletteKit for Flutter

> ### 🎮 [Try the interactive live demo →](https://stephencolor.github.io/flutter-ai-starter-kit/)
>
> A clickable HTML demo of the kits in this series — streamed markdown chat, a full voice turn and a kanban board — and all ten kits in one place. No install, no signup.

**A command palette that gets the edge cases right: ranking you can predict, results that cannot go stale, and keyboard navigation that keeps focus.**

<p align="center">
  <img src="showcase/screens-overview.png" alt="Nine screens: notes home, palette with recents, fuzzy search, tag filter, empty state, dark theme, 320 dp at 3.0x text, a running command and the async loading state" width="880">
</p>

This repository is the public showcase. The source code is a commercial package, sold on
[Gumroad — $1.90](https://stephencolor.gumroad.com/l/flutter-palette-kit?utm_source=github&utm_medium=repo&utm_campaign=flutter-palette-kit) and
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
- *Lumen* demo notes app, 194 unit/controller/widget tests, `flutter analyze` clean.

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
test/              18 files, 194 tests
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

## Verified Tests & Fixed-Bug Log

- **Test suite — 194 tests: 194 passed, 0 skipped, 0 failing.** `flutter analyze`: clean (verified on Flutter 3.50.0 / Dart 3.14.0).
- **Real bugs found after the suite was green: 1** — async race · search.
- **From the bug log (quoted from the audit record):**

> removeTag / clearTags rewrote the query text but never re-ran the async provider, so results fetched for the old query stayed on screen under the new one.

Counts match the [2026 archive](https://stephencolor.github.io/ios-flutter-2026-archive/) snapshot: 1,731 tests and 20 real bugs across the ten Flutter kits (December 2026 audit).

## Known Limitations / Out of Scope

- **This repository is the showcase, not the product.** README, licence and screenshots live here; the full source (`lib/`, 18 test files, 194 tests) is the commercial package. No `.dart` files live here.
- **Stack and requirements:** Flutter 3.35+ (verified on 3.50.0 / Dart 3.14.0), Dart 3.9+; zero third-party packages, and the search core imports only `dart:core`.
- **Recents storage is an interface.** `PaletteUsageStore` ships with an in-memory implementation; wire your own (`shared_preferences`, a file, etc.) to persist usage.
- **The demo (*Lumen*) is local:** notes, archive search and the sync command are simulations — no network calls, no keys, no accounts. Replace `providers` with your API, `PaletteUsageStore` with your storage, and `run` handlers with your navigation and commands.
- **Async providers are yours to supply.** The kit debounces queries, carries a generation token and discards an answer for a query the user has left; a failing provider shows a retryable error while local results stay on screen.
- **The package ships without `android/` or `ios/` folders**; the README inside the download explains the two-step install.

## Before You Buy (FAQ)

**What is in the ZIP, and can I try it before buying?**
The Gumroad ZIP carries the full source (`lib/`), the 18-file, 194-test suite, screenshots, README (EN + ZH), `CHANGELOG.md` and the commercial licence. Before buying, [try the clickable demo](https://stephencolor.github.io/flutter-ai-starter-kit/) — the series demo page in HTML, no install.

**What licence do I get, and can I use it in client work?**
Commercial licence, one-time purchase: unlimited personal, client and commercial applications; modification and closed-source distribution allowed, no resale or publication of the source. Full terms: `LICENSE-COMMERCIAL.md`.

**What about refunds, payment methods and the bundle?**
30-day money-back guarantee — reply to your Gumroad receipt. Gumroad checkout accepts card payments; PayPal is not offered at checkout. Or get all ten Flutter kits for **$14.90** in the [Flutter Production Suite bundle](https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-palette-kit) (vs $19.00 bought one at a time).

---

## The Flutter Production Suite

Ten zero-dependency Flutter kits, 1,731 tests between them. This one is part of the series — the
[10-in-1 bundle](https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-palette-kit) is all ten for **$14.90**, against $19.00 bought one at a time.

<p align="center">
  <a href="https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-palette-kit">
    <img src="showcase/series-cover-1280x720.png" alt="The ten kits of the Flutter Production Suite" width="880">
  </a>
</p>

| # | Kit | What it does |
|---|-----|--------------|
| 01 | [AI Starter Kit](https://github.com/StephenColor/flutter-ai-starter-kit) | streaming AI chat plus the subscription paywall behind it |
| 02 | [VoiceMode Kit](https://github.com/StephenColor/flutter-voice-mode-kit) | full-screen voice assistant: waveform, states and barge-in |
| 03 | [StreamKit](https://github.com/StephenColor/flutter-streaming-markdown-kit) | streamed Markdown chat UI with code blocks and tool-call cards |
| 04 | [PaywallFlow Kit](https://github.com/StephenColor/flutter-paywall-flow-kit) | six paywall and trial-funnel layouts on one purchase machine |
| 05 | [SyncSpool Kit](https://github.com/StephenColor/flutter-syncspool-kit) | offline-first sync queue and the sync-status UI for it |
| 06 | [FirstRun Kit](https://github.com/StephenColor/flutter-firstrun-kit) | first-run onboarding, permission priming and a spotlight tour |
| 07 | [FormCraft Kit](https://github.com/StephenColor/flutter-formcraft-kit) | multi-step forms: async validation, branching and draft resume |
| 08 | **PaletteKit** *(this kit)* | command palette with fuzzy, ranked, faceted search |
| 09 | [SlotForge Kit](https://github.com/StephenColor/flutter-slotforge-kit) | booking slots, agenda and time-zone-safe wall-clock time |
| 10 | [BoardForge Kit](https://github.com/StephenColor/flutter-boardforge-kit) | kanban engine: fractional rank keys, WIP limits, batch undo |

The licence in each repository is the same one: use it in unlimited apps, modify it, ship it closed
source. Bundle buyers get the same ten packages, with a bundle README and a manifest listing every
kit's version and test count.
