# Changelog

## 2.0.0 — personal build

First commit of the `personal` branch, derived from
[dsh-vim-nav](https://github.com/Endermy/dsh-vim-nav) `1.5.1` (MIT,
Copyright (c) 2026 Endermy). It keeps the upstream package name
`@local/dsh-vim-nav`, so it can replace the plugin in an existing profile.
See `NOTICE.md`.

### Changed from upstream

- **Insert mode is left with `Escape` only.** The `jk` sequence used to exit
  Insert, so typing an ordinary `j` then `k` dropped out of the composer.
  `j`/`k` now pass through while writing.
- **`d` / `u` are half pages** (Vimium `scrollPageDown` / `scrollPageUp`) with a
  180 ms glide, replacing the upstream `d`-as-prefix handling.
- **Draft clearing moved to `D`**, because the old `dd` chord cannot share `d`
  with the half page.
- **`/` opens an in-transcript find bar** instead of the plugin rebinding the
  host's session search. `Enter` commits, `Esc` closes, `n`/`N` step between
  matches and paint them with the CSS Custom Highlight API, so the DOM is never
  mutated. The current match is drawn separately
  (`rgba(255, 42, 42, 0.5)` + underline) from the remaining hits
  (`rgba(242, 201, 76, 0.22)`).
- **`n` no longer starts a new session**; it repeats a find. `t` starts a new
  session in the workspace under the cursor.
- **`[` / `]` jump to the previous / next top-level message**, replacing the
  upstream `Ctrl+J` / `Ctrl+K` bindings, which are no longer intercepted.
- **`J` / `K` switch to the next / previous session row.** This deliberately
  mirrors the sidebar order rather than Vimium's tab order.
- **`c` then `x` (archive) was removed.** It fired too easily by accident; use
  the session row's own `⋯` menu.
- **`kk` at the top still loads one earlier page**, now releasing the host's
  paging position hold on the next scroll key.

### Fixed

- Find highlights survive a client hot reload: the injected stylesheet is
  rewritten on every `apply()` instead of being skipped when the old `<style>`
  element is still mounted.
- Find no longer counts invisible matches: ranges without a layout box, under
  `position: fixed | sticky`, `display: none`, `visibility: hidden`,
  `aria-hidden="true"` or `hidden` are dropped, and the composer and floating
  session panel are excluded from the text walk.
- `n` no longer renumbers matches while virtualized rows mount, and skips a
  hit that lost its box between collection and the keypress.
- A match already inside the comfortable band (8 %–88 % of the scroller height)
  is left alone instead of being re-centred on every press.

### Removed (dead code inherited from upstream)

`handleDelete` (`dd`), `archiveWorkspaceCursor` (`cx`), `sessionSearchButton`,
`removeTrailingJs` / `countJBeforeCaret` (`jk` cleanup), and the timer state
`pendingDeleteAt`, `pendingArchiveAt`, `lastJAt`, `jRun`, `JK_TIMEOUT_MS`,
`DD_TIMEOUT_MS`, `CX_TIMEOUT_MS`.

### Packaging

- Package version `2.0.0`; the package name, client module id, Loader row id and
  locale namespace stay at the upstream values, so this branch is a drop-in
  replacement rather than a second plugin.
- `LICENSE` carries both copyright holders; `NOTICE.md` documents the fork and
  the Vimium credit.
