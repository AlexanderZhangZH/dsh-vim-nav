# dsh-vim-nav (personal build)

Vim- and Vimium-style keyboard navigation for the
[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) Web UI.

`j`/`k` to scroll, `d`/`u` for half pages, `/` to search the transcript, `f` to
hint links, `i` to write, `h`/`l` to move focus between columns, and `J`/`K` to
move between sessions — without ever fighting the composer.

This branch is a personal build of [dsh-vim-nav](https://github.com/Endermy/dsh-vim-nav)
that keeps the upstream package identity and adds a Vimium-parity keymap plus an
in-transcript find. It is not an official release of the upstream plugin, of
DSH, or of Vimium.

## Credits

This plugin stands on two projects, and both are credited in `NOTICE.md`:

- **[dsh-vim-nav](https://github.com/Endermy/dsh-vim-nav)** by **Endermy** (MIT,
  Copyright (c) 2026 Endermy) — the original DSH plugin this package is derived
  from. `client.js`, `index.js`, the bundle patch, the locale files, and the
  icon all started as their code.
- **[Vimium](https://github.com/philc/vimium)** by **Phil Crosby and Ilya
  Sukhar** (MIT) — the interaction model: hold-to-scroll, half pages, `gg`/`G`,
  `f` hints, `/` search, `J`/`K` switching. No Vimium source code is included;
  the implementation here is written against the DSH DOM.

## Why this fork

Upstream is a good plugin; a few defaults fight ordinary writing or Vimium
muscle memory. This fork changes exactly those:

- **`jk` no longer leaves Insert.** Typing `j` then `k` dropped you out of the
  composer. `Escape` is the only exit now.
- **`d`/`u` are half pages** instead of a `dd`-style prefix. Draft clearing
  moved to `D`.
- **`/` searches the conversation** instead of rebinding the host's session
  search, and `n`/`N` step through the hits.
- **`[`/`]` jump between messages**, so `Ctrl+J`/`Ctrl+K` are free again.
- **The archive chord is gone.** `c` then `x` was too easy to fire by accident.
- **`n` starts nothing.** Find repeats on `n`; new sessions are `t`.

## Features

- **Hold-to-scroll `j`/`k`** — constant velocity, linear, stops on the next frame
  after key release. No queued smooth scroll, no acceleration, no glide.
- **`kk` at the top loads earlier history** — clicks the host's own "Load
  earlier" control and releases the host's paging position hold on the next
  scroll key, so the view does not stick mid-page.
- **Half pages on `d`/`u`**, `gg`/`G` for the boundaries.
- **Message jumps on `[`/`]`** — previous/next top-level user or assistant
  message, with a short linear glide.
- **Transcript find** — `/` opens a find bar, `Enter` commits and closes it,
  `n`/`N` step through matches, `Esc` clears the highlight but keeps the query.
  Matches are painted with the CSS Custom Highlight API, so the DOM is never
  mutated; the current hit gets its own red highlight and the rest stay faint
  yellow.
- **Vimium-style link hints** — `f` labels the visible links in the
  conversation; type a label to open it. `Escape` cancels, `Backspace` edits the
  prefix, and a key no remaining label starts with exits hint mode.
- **Three-column focus** — `h`/`l` move between the workspace list, the
  conversation, and the built-in Browser. A chat has no horizontal scroll, so
  these stay panel movements rather than Vimium's `scrollLeft`/`scrollRight`.
- **Session switching** — `J` opens the next session row, `K` the previous one;
  `t` starts a new session in the workspace under the cursor.
- **Workspace rows** — `Space`/`Enter` activates the row under the cursor
  (session, workspace, or the "show more sessions" row).
- **Insert mode that stays put** — opening or switching a conversation never
  turns Normal into Insert, or the reverse.
- **`Ctrl+W` is inert** outside the built-in Browser page, where it closes that
  page through the host's own command.
- **Built-in Browser Vim layer** — on desktop the Browser page gets `j`/`k`,
  `gg`/`G`, and `f` hints of its own; editable fields are left alone.

## Keymap

| Key | Mode | Action |
| --- | --- | --- |
| `j` / `k` | Normal | Hold to scroll down / up |
| `kk` | Normal | At the conversation top: load one page of earlier history |
| `d` / `u` | Normal | Half a page down / up |
| `gg` / `G` | Normal | Conversation top / bottom |
| `[` / `]` | Normal | Previous / next top-level message |
| `h` / `l` | Normal | Focus left / right: workspace ↔ conversation ↔ Browser |
| `i` | Normal | Enter the composer (Insert) |
| `Escape` | Insert | Leave Insert |
| `D` | Normal | Clear the composer draft |
| `f` | Normal | Show hint labels on visible links; type a label to open |
| `Backspace` | Hint | Delete the typed hint prefix |
| `Escape` | Hint | Cancel link hints |
| `/` | Normal | Find in the conversation transcript |
| `Enter` | Find | Commit the query and close the bar |
| `n` / `N` | Normal | Next / previous match of the last query |
| `Escape` | Find | Clear the highlight (the query is kept) |
| `t` | Normal | New session in the workspace under the cursor |
| `J` / `K` | Normal | Next / previous session |
| `Space` / `Enter` | Normal | Activate the row under the workspace cursor |
| `Ctrl+W` | Any | Inert, except inside the built-in Browser where it closes that page |

`[`/`]` target top-level `user` and `assistant-step` rows; tool calls and turn
tails are skipped, and the jump stops at the first/last message.

### Built-in Browser page

Keys inside the Browser page go to the page, not to the conversation:

| Key | Action |
| --- | --- |
| `j` / `k` | Scroll down / up (linear, 35 % of the viewport) |
| `gg` / `G` | Top / bottom |
| `f` | Hint the visible page links |
| `Alt+H` (Linux/Windows) / `Ctrl+H` (macOS) | Return to the conversation |
| `Escape` / `Backspace` | Cancel hints / edit the typed label |

`h`/`l` are not bound by the page layer; they reach the visited page normally,
which is why returning from the page uses a modifier chord.

## Install

This branch is installed from a checkout, not from npm. Clone it and add the
directory as a local bundle in the profile that runs the Web UI:

```bash
git clone -b personal https://github.com/AlexanderZhangZH/dsh-vim-nav.git
dsh plugin --profile desktop add link:$PWD/dsh-vim-nav
```

Then reload the Web UI. The plugin appears as **Vim navigation** in the plugin
list, and it replaces the upstream package of the same name — the two cannot be
installed side by side.

Requirements: a DSH build that provides the client APIs this plugin injects
(`locale`, `ui-conversation`, `ui-layout`). There is no build step: `client.js`
is loaded directly by the DSH client module loader.

## Differences from upstream 1.5.1

See `CHANGELOG.md` for the full list. In short: `Escape`-only Insert exit,
`d`/`u` half pages, `D` for the draft, `/` find with `n`/`N`, `[`/`]` message
jumps, `t` new session, `J`/`K` session switching, no archive chord, and dead
code from the replaced bindings removed.

## Package layout

| File | Purpose |
| --- | --- |
| `package.json` | Bundle manifest (`dsh.bundle`, `dsh.client`) and exports |
| `cordis.patch.yml` | Inserts the `vim-nav` Loader row |
| `index.js` | Host half (display/row entry) |
| `client.js` | Browser half: overlay, keyboard controller, scroll driver, find, hints |
| `locale/*.json` | English/Chinese plugin title and description |
| `icon.svg` | Plugin icon (recoloured derivative of the upstream MIT icon) |
| `NOTICE.md` | Attribution and license review |

The DOM hooks and client services are DSH-specific
(`[data-conversation-scroll]`, `[data-composer-input]`, `[data-chat-anchor-key]`,
`[data-row-key]`, `slots`/`locale`/`layout`/`shortcuts`), so a future DSH change
may require a matching update.

## Development

```bash
node --check client.js
node --check index.js
npm run check
```

Edit `client.js`, reinstall or reload the bundle, then reload the page. The UI
is a `shell.overlay` slot; there is no dev server.

## 中文说明

这是 [dsh-vim-nav](https://github.com/Endermy/dsh-vim-nav) 的独立分支，按
[Vimium](https://github.com/philc/vimium) 的操作习惯改过键位。

- `j`/`k` 按住线性滚动，松开即停；顶部连按 `kk` 加载更早历史
- `d`/`u` 翻半页，`gg`/`G` 到会话顶部/底部，`[`/`]` 上一条/下一条消息
- `f` 显示链接提示，输入字母打开，`Esc` 取消，`Backspace` 改前缀
- `/` 在对话里搜索：`Enter` 提交并收起，`n`/`N` 上下跳命中，`Esc` 清除高亮
- `i` 进入输入框，`Esc` 退出（不再用 `jk` 退出，避免打字时误触发）
- `D` 清空草稿，`t` 在光标所在工作区新建会话，`J`/`K` 切换上/下一个会话
- `h`/`l` 在工作区、对话、内置浏览器之间移动焦点；`Space`/`Enter` 选中工作区行
- 内置浏览器页有独立的 Vim 层，`Alt+H`（Windows/Linux）或 `Ctrl+H`（macOS）回到对话

致谢见 `NOTICE.md`：上游 dsh-vim-nav 与 Vimium 均为 MIT，本包保留了上游版权声明，
且未包含任何 Vimium 源码。

## License

MIT. Copyright (c) 2026 Endermy (original work) and the dsh-vim-nav
contributors (modifications). See `LICENSE` and `NOTICE.md`.
