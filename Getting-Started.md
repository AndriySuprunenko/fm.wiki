# Getting Started

## The window

```
┌ / › Users › me › projects ─────────────── path bar (click a part to go there)
│ parent      │ current folder        │ preview of the hovered entry
│             │ ▸ the cursor          │
└ NORMAL  name  size ─────────────── status line: mode, messages, tasks, 3/12
```

- The **middle pane** is the folder you are in. The cursor is the highlighted row.
- The **left pane** is the parent folder, with the current folder highlighted.
- The **right pane** previews whatever the cursor is on: a folder's contents, a file's text, an image… (see [[Previews]]).
- The **status line** shows the mode (`NORMAL`, `VISUAL`, `SEARCH`…), messages and errors, running copies, and your position (`3/12`).

## Five minutes with fm

1. Move with `j` / `k` (or the arrow keys). Go into a folder with `l` or `Enter`, back out with `h` or `Backspace`.
2. Jump to the top with `gg`, the bottom with `G`. Counts work like vim: `5j` moves down five.
3. Press `/`, type part of a name, and press `Enter`. `n` / `N` go to the next / previous match.
4. Press `z` and type a few letters of any file below this folder. `Enter` takes you there.
5. Copy a file: put the cursor on it, press `y`, go to another folder, press `p`. Use `x` instead of `y` to move it.
6. Press `?` to see every key. `Esc` closes the help.
7. Press `q` to close the window. fm keeps running in the background (in the app, like other Mac apps); click its Dock icon to bring it back. `Q`, `:q` or `⌘Q` quit.

## Next

- Learn the faster ways to get around in [[Navigation]]: history, tabs, `Z` jump, and bookmarks.
- Mark several files and work on them all at once: [[File Operations]].
- Make fm yours: [[Configuration]].

## The mouse

You never need it, but it works: click a row to select it, double-click to open it, click a part of the path bar or a row in the parent pane to go there, click a tab to switch, and drag the borders between panes to resize them.
