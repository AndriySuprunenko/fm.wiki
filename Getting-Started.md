# Getting Started

## The window

![The fm window](https://raw.githubusercontent.com/AndriySuprunenko/fm/master/docs/screenshots/main.png)

```
┌ [▯] ← → ↑ │ ~ / projects / fm ─────────────────────────────── [⊞ ▥ ▯▯] ┐
│ Favorites   │ Name           Modified   Size  Kind │ preview of the     │
│ Bookmarks   │ ▸ the cursor                         │ hovered entry      │
│ Locations   │                                      │ [details card]     │
└ NORMAL  name  size ─────────────────── status line: mode, messages, 3/12 ┘
```

- The **toolbar** at the top left shows or hides the sidebar (`Ctrl-s`), goes back and forward through the folders you visited (`H` / `L`), and up to the enclosing folder (`h`).
- The **path bar** shows where you are: click a part to go there, or the empty space to type a path (`Ctrl-L`).
- The **view buttons** at the top right switch between the columns, grid and split views (`\`). The **gear** next to them opens Settings (`⌘,`).
- The **sidebar** lists your favorite folders, your `m` bookmarks and the disks that are plugged in (see [The Places sidebar](Navigation#the-places-sidebar)). With `left_pane = "parent"` it shows the parent folder instead, like yazi.
- The **middle pane** is the folder you are in, with Modified, Size and Kind columns as it gets wider. Folders show their total size, counted in the background (a big one shows `3.1G…` while counting). The cursor is the highlighted row.
- The **right pane** previews whatever the cursor is on: a folder's contents, a file's text with syntax colors, an image, an archive… with a details card below (see [[Previews]]).
- The **status line** shows the mode (`NORMAL`, `VISUAL`, `SEARCH`…), messages and errors, running copies, your position (`3/12`) and the free disk space.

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
- Make fm yours: pick a [theme preset](Configuration#theme-presets) in Settings (`⌘,`), or see [[Configuration]].

## The mouse

You never need it, but it works:

- Click a row to select it, double-click to open it, right-click for a menu (open, rename, compress, copy path, set as desktop picture …).
- Click a place in the sidebar, a part of the path bar or a column title (to sort by it).
- Use the toolbar buttons, the view buttons and the tabs.
- Drag files onto a folder or a place to move them (`⌥` copies), or out of the window to give copies to another app.
- Drag the borders between panes to resize them.
