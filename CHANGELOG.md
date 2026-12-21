# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

## [0.4.2] - 2026-12-21

### Changed

- design-system dependency bumped to 0.15.1; all 24 themes regenerated.
- Whitespace dots use `fg_faint` instead of `fg_disabled`, which 0.15.1 brightens on Midnight and Twilight. They now sit at about 3.2:1 on the editor in every flavor: slightly stronger than before on Midnight and Twilight, lighter on Noon, unchanged on Dawn.
- Disabled breakpoints get the brighter `fg_disabled` on Midnight and Twilight, so they clear 3:1 in the Breakpoints view too (1.44:1 before on Midnight).

## [0.4.1] - 2026-12-21

### Changed

- design-system dependency bumped to 0.15.0; all 24 themes regenerated.
- Normal file names in the sidebar are `fg` instead of `fg_muted`, so gitignored files look dimmer than their neighbours. `list.inactiveSelectionForeground` follows, so a selected row doesn't dim when the sidebar loses focus.
- Git decoration colours are read from the foundation's `workbench_color_roles.git` map instead of being picked in the port. Only the ignored colour changes.

### Fixed

- Gitignored files and folders are readable in the sidebar on all 24 themes. They used `fg_disabled`, which reached only 1.44–1.65:1 on Midnight's variant-coloured sidebar and at most 3.69:1 elsewhere; they now use the foundation's `git.ignored` role (`fg_frame_dim`, at least 6.05:1, and 4.5:1 on hovered and selected rows).

## [0.4.0] - 2026-11-16

### Changed

- design-system dependency bumped to 0.14.2; all 24 themes regenerated.
- The variant's colour now frames the grey work areas: title bar, activity bar, tab strip and inactive tabs, sidebar, status bar and the panel container use the foundation's new `frame` colour instead of `bg_sunk`. Editor and terminal share one background; the panel's tab row, in the frame colour, separates them. On Dawn the frame is a visible variant tint rather than near-white (upstream change in 0.14.2).
- Text on the frame follows the foundation's rules and the approved frame mockups: title-bar and status-bar text is `fg_muted`, the sidebar section header sits on the frame instead of a grey strip, and inactive tab, activity-bar, title-bar and panel-title labels, `descriptionForeground`, `list.deemphasizedForeground` and submodule git decorations move from `fg_subtle` to `fg_muted`; list highlight text, the selected-row icon and the list focus outline use `frame.accent_text`.
- Every translucent colour comes from a foundation overlay recipe; the port's own alpha table is gone. Selection highlights, bracket and symbol highlights, find range, merge-conflict and stack-frame backgrounds, input validation, scrollbar and minimap sliders, overview-ruler marks and the chat slash-command chip all change slightly. Hover and pressed states (lists, tabs, menu bar, status-bar items, chat bubbles) use the gated `hover` / `active` washes, so tab hover is now visible. Notebook cell hover/focus use `line_highlight` instead of a hover wash behind code.
- `button.hoverBackground` and `extensionButton.prominentHoverBackground` use the accent's emphasis step (lighter on dark flavors) instead of the accent at 90 %; `statusBarItem.prominentHoverBackground` uses `semantic.warning`'s emphasis step instead of black at 70 % / 40 %. `activityBar.activeBorder` is the plain accent.
- Dark-flavor selections are now a visible accent tint (upstream change).

## [0.3.1] - 2026-10-14

### Changed

- design-system dependency bumped to 0.13.0; all 24 themes regenerated. New `primitive_type` token rule (`int`, `bool`, `string` and kin in C#, C, C++, Java, Go), a catch-all `keyword` scope so Go's `func`/`var`/`struct`/`package` and C# preprocessor keywords no longer fall back to the foreground, and extra scopes for Java class references, C#/C++ enum members, C# parameters, C++ `std::`, Python `self` and F# operators. No colour values change.

## [0.3.0] - 2026-10-01

### Changed

- design-system dependency bumped to 0.11.0; all 24 themes regenerated. Selection, inactive selection, line highlight, find match (now with borders), word highlight, diff and terminal selection colors come from the foundation's new `overlay` recipes instead of port-side alpha steps, and `terminal.selectionForeground` is set. Several syntax colors, the Midnight/Twilight comment color and Midnight ANSI blue/magenta also change upstream.

### Fixed

- Eight list/menu/notebook selection colors (`list.activeSelectionBackground`, `menu.selectionBackground`, …) read the removed `state.selection` token and would have been silently dropped; they now use `overlay.selected`.

## [0.2.7] - 2026-09-07

### Changed

- design-system dependency bumped to 0.9.0; all 24 themes regenerated. `input.border`, `dropdown.border`, `checkbox.border`, `button.border`, `panelInput.border`, and the four `settings.*Border` tokens now use the new `border.control` token instead of `border.default` — `border.default` fails WCAG 1.4.11 (3:1 non-text contrast) against every surface on every flavor, and `border.control` is the dedicated per-flavor value verified to clear it.

## [0.2.6] - 2026-09-01

### Changed

- design-system dependency bumped to 0.7.0; all 24 themes regenerated. Twilight and Dawn now have their own ANSI shade rungs instead of sharing them with other flavors — `twilight.bg_terminal` becomes a dedicated literal (`#333333`), and `dawn.bg_terminal` now equals `bg` (`#d4d4d4`). Midnight and Noon are unaffected.

### Fixed

- `terminal.background` no longer bit-identical to `editor.background` on Twilight, closing the remaining flavor from the terminal-panel distinction fix in 0.2.4. Dawn keeps the equality deliberately — its ANSI normal set can't go lighter than `#d2d2d2` without dropping below AA — with the terminal panel still reading as a distinct region via its border and `panel.background` chrome.

## [0.2.5] - 2026-08-27

### Added

- Chat panel color coverage (`chat.*`, `chatManagement.sashBorder`) — previously unset, so the built-in Chat view fell back to VS Code's default colors instead of the flavor's palette. Bubble/code surfaces use `surface.bg_soft` (the only tier that reads as raised whether chat renders in the sidebar/panel on `bg_sunk` or as an editor tab on `bg`); avatar and slash-command chips use `ansi.cyan` rather than accent to avoid the badge-collision issue from 0.2.1–0.2.3.

### Fixed

- `statusBarItem.prominentBackground`/`prominentForeground` (used by VS Code's Workspace Trust "Restricted Mode" badge) now use the warning colors instead of a near-invisible translucent black/white overlay, so the badge visually stands out as the soft-warning indicator it is.
- `statusBarItem.offlineBackground`/`offlineForeground` (Remote Development's disconnected indicator) were previously unset; now use the danger colors, matching VS Code's own default treatment of this token.

### Changed

- design-system dependency reinstalled at the already-pinned 0.6.0 (node_modules had drifted to a stale 0.4.0 install); all 24 themes regenerated with correct `terminal.background`/`terminalCursor.background` and `ansi.bright_black` values.

## [0.2.4] - 2026-08-26

### Fixed

- `terminal.background`/`terminalCursor.background` no longer match `editor.background` — they now use `surface.bg_terminal` (design-system 0.6.0+), the first surface tier verified against all 16 `ansi.*` colors per flavor. Previously left equal to `editor.background` as a deliberate workaround pending a foundation-level fix (see `vivid-life-design-system` issue #5); the terminal pane is now visually distinct on all 4 flavors.

### Changed

- design-system dependency bumped to 0.6.0; all 24 themes regenerated

## [0.2.3] - 2026-07-09

### Fixed

- `statusBarItem.remoteBackground`/`remoteForeground` restored using `ansi.cyan` (fixed per-flavor, outside `variant_hues`) instead of the neutral `bg_sunk`/`text.fg` pairing from 0.2.2 — the remote indicator is highlighted again without colliding with `errorBackground`/`warningBackground` on the Red/Yellow/Orange variants, the issue that caused the 0.2.2 revert

## [0.2.2] - 2026-07-09

### Fixed

- `statusBarItem.remoteBackground`/`remoteForeground` reverted to a neutral `bg_sunk`/`text.fg` pairing — the accent color introduced in 0.2.1 to "highlight" the remote indicator instead made it collide visually with other accent-colored status bar badges (`activityBarBadge`, `badge`, `extensionBadge`)
- `terminalCommandDecoration.defaultBackground`/`successBackground`/`errorBackground` now use theme-aware colors instead of falling back to VS Code's hardcoded blue/red defaults, so the terminal shell-integration gutter dots match the flavor's palette

## [0.2.1] - 2026-07-07

### Fixed

- `statusBarItem.remoteBackground`/`remoteForeground` now use the flavor's accent color instead of the neutral status bar background, so the remote-connection indicator is highlighted like it is in other VS Code themes

## [0.2.0] - 2026-06-28

### Changed

- Theme token rules are now data-driven: scope assignments, extended syntax tokens, and semantic token maps are generated directly from the design-system's `scope_recommendations`, `syntax_tokens.extended`, and `semantic_token_recommendations` — replacing ~500 lines of hand-written mappings and ensuring automatic alignment with the foundation going forward
- design-system dependency bumped to 0.4.0; all 24 themes regenerated with updated tokens including the new `syntax.parameter` slot

## [0.1.1] - 2026-06-26

### Added

- New syntax token scopes across all 24 themes: `doc_keyword`, `doc_type`, `doc_param` (JSDoc/TSDoc comment highlights), `invalid` (semantic danger + italic underline), and `invalid_deprecated`
- Dedicated `parameter` color slot per flavor (previously shared with italic text foreground)
- `lang_var` scope for `this`/`self`/`super` — constant color + italic, split from builtin
- JS/TS `variable.other.constant` override for accurate constant highlighting

### Changed

- `property` now uses a foreground fallback (was `syntax.tag`)
- `decorator` now uses `syntax.function` (was `syntax.type`)
- Markdown bold uses `syntax.number`; italic uses `syntax.type`
- Semantic token mirrors updated for `parameter`, `property`, and `decorator`
- Find match background now uses `semantic.warning` so the active match is distinguishable from accent-tinted selection
- Word highlight backgrounds now use the palette cyan hue at two alphas — the previous white overlays made symbol occurrences nearly invisible
- Bracket highlight foreground 1 is now neutral `text.fg`; variant accent hues shift to levels 2–6 to reduce rainbow-bracket noise
- Activity bar active border softened to accent at 90% alpha

### Fixed

- WCAG AA compliance restored on 18 themes (design-system 0.2.1 bump)
- Remote-indicator chip is now visible against the accent status bar
- Debug status bar color is now picked per variant to avoid collision with the accent color

## [0.1.0] - 2026-06-25

### Added

- 24 themes: 4 flavors (Midnight · Twilight · Dawn · Noon) × 6 variants (Red · Orange · Yellow · Green · Blue · Purple)
- WCAG AA verified contrast across all theme/variant combinations
- Generated from the Vivid Life design-system foundation — single source of truth for all colors and syntax tokens
