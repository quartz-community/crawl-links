# Changelog

## 1.1.2

### Patch Changes

- d0a50e4: Built with `@quartz-community/utils` 1.3.6 instead of 1.3.2. The plugin bundles utils, so these link fixes reach it only now:

  - Links resolve as Obsidian resolves them (utils 1.3.5): when several pages match a name, those under the linking page's folder come first; a `./` target is relative to the page; a `/` target is a path from the root.
  - A target starting with `../` stays under the site's base path (utils 1.3.4).
  - A path ending in "undefined" keeps it: `[[JavaScript undefined]]` links to `javascript-undefined` (utils 1.3.3).
  - Resolving a link no longer scans every page of the site (utils 1.3.6).

## 1.1.1

### Patch Changes

- 5fb27d5: Bundles `@quartz-community/utils` 1.3.2: links to blocks are `#^id` (they were `#id`, which a heading of the same name could take), matching the block ids rehype-obsidian 1.6 writes. This plugin is deprecated (link handling is built into Quartz 5.1+).

## 1.1.0

### Minor Changes

- 4c0cc15: `disableBrokenWikilinks` is on by default: internal links to pages that don't exist get the `broken` class, as Obsidian marks unresolved links (`is-unresolved`), so Quartz's and Obsidian themes' unresolved-link styles apply. Tag and folder pages, which are generated later, count as existing. Set it to `false` for the old behaviour.

### Patch Changes

- 6343858: Footnote references and back-links keep the `internal` class but no longer get `internal-link`: Obsidian doesn't treat them as note links, and themes' link styles (underline, colour) overrode their footnote styles.

## 1.0.3

### Patch Changes

- 48cb82e: Uses Quartz's own `preact` instead of bundling a second copy (`noExternal` in the build overrode the externals). Components now share one Preact instance with Quartz and other plugins, so hooks and context work across them, and the bundle is smaller.

## 1.0.2

### Patch Changes

- 48af359: A same-page link written as a heading's text, such as `[x](<#My Heading>)` or `[x](#监听%20127.0.0.1（推荐）)`, now points at the heading's id instead of an anchor that matches nothing, and `#^block` links point at the block. Anchors are slugged with the shared `slugHeading` from `@quartz-community/utils`, the same function heading ids are made with. An anchor that already names an id on the page is left unchanged.

## 1.0.1

### Patch Changes

- 59ba15c: Resolve `<object data>` and `<source src>` links like image sources, fixing 404s for embedded SVGs (e.g. `![[star.svg]]`).

## 1.0.0

### Major Changes

- Stable 1.0 release. All `@quartz-community/*` dependencies now use `^1.0.0` ranges.

  Pre-1.0 caret ranges pinned the minor version (`^0.2.1` means `>=0.2.1 <0.3.0`), so
  published fixes to shared packages could never be resolved by dependents. Moving the
  ecosystem to 1.0 makes caret ranges behave conventionally.

## 0.1.1

### Patch Changes

- c8a04da: Fix prettyLinks truncating explicit wikilink aliases that contain a slash. Previously `path.basename()` was applied to all link text, turning an alias like `Part 1/Part 2` into just `Part 2`. prettyLinks now skips links that have an explicit alias.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Initial Quartz community plugin template.
- `disableBrokenWikilinks` option: when enabled, internal links whose resolved slug is not present in `ctx.allSlugs` gain a `broken` CSS class alongside `internal` so broken links can be styled distinctly. The check lives here (rather than in `ObsidianFlavoredMarkdown`) because this plugin owns link resolution and already computes the canonical slug.

### Changed

- **BREAKING (inherited from `@quartz-community/utils`)**: internal link resolution is now case-insensitive. Links resolve to lowercased slugs regardless of how they're typed (`[[MyNote]]`, `[[mynote]]`, `[[MYNOTE]]` all produce href `my-note`). Matches Obsidian's link-matching behavior.
