# Keys

These are the default keys. Press `?` inside fm to see the list with your own changes applied.

The **Config name** column is what you use in the `[keymap]` section of the config to change a key (see [[Configuration]]).

Like vim, many keys take a count: `5j` moves down 5, `3gt` goes to tab 3, `10G` goes to line 10. After a prefix such as `g`, a popup lists what can follow.

## Moving around

| Keys | Action | Config name |
|---|---|---|
| `j` `<Down>` | move down | `down` |
| `k` `<Up>` | move up | `up` |
| `h` `<Left>` `<BS>` | parent folder | `leave` |
| `l` `<Right>` `<CR>` | open folder / file | `enter` |
| `gg` `<Home>` | first entry (N gg: line N) | `top` |
| `G` `<End>` | last entry (N G: line N) | `bottom` |
| `<C-d>` | half page down | `half_page_down` |
| `<C-u>` | half page up | `half_page_up` |
| `<C-f>` `<PageDown>` | page down | `page_down` |
| `<C-b>` `<PageUp>` | page up | `page_up` |

## History and places

| Keys | Action | Config name |
|---|---|---|
| `H` | back in history | `back` |
| `L` | forward in history | `forward` |
| `gh` | go home | `go_home` |
| `gd` | go to Downloads | `go_downloads` |
| `gD` | go to Desktop | `go_desktop` |
| `g/` | go to / | `go_root` |
| `gp` | places: favorites, bookmarks and disks (`e` ejects) | `places` |
| `<C-l>` `<D-l>` (⌘L) | type a path in the path bar (Tab completes) | `edit_path` |

## Finding things

| Keys | Action | Config name |
|---|---|---|
| `/` | search in folder | `search` |
| `n` | next match | `search_next` |
| `N` | previous match | `search_prev` |
| `z` | fuzzy find files below this folder | `find` |
| `Z` | jump to a frequent / recent folder | `jump` |
| `m` | bookmark this place (then a letter) | `set_mark` |
| `'` | go to bookmark (then a letter; ' = back) | `go_to_mark` |

## Selecting

| Keys | Action | Config name |
|---|---|---|
| `<Tab>` | mark / unmark, move down | `toggle_mark` |
| `v` | visual mode (v again keeps range) | `visual_mode` |
| `<C-a>` | mark all | `select_all` |
| `<Esc>` | cancel / clear marks | `escape` |

## File operations

| Keys | Action | Config name |
|---|---|---|
| `y` | yank (copy) marked / hovered | `yank` |
| `x` | cut marked / hovered | `cut` |
| `p` | paste here (clashes get _1) | `paste` |
| `P` | paste, overwrite (old one → Trash) | `paste_overwrite` |
| `Y` `X` | cancel yank / cut | `clear_clipboard` |
| `d` | move to Trash | `trash` |
| `D` | delete permanently | `delete` |
| `a` | create (end with / for folder) | `create` |
| `r` | rename (marked files: bulk rename) | `rename` |
| `u` | undo trash, move, rename, copy, create | `undo` |
| `<C-r>` | redo | `redo` |
| `E` | extract archive(s) here | `extract` |
| `gz` | compress into `<name>.zip` (several: `Archive.zip`) | `compress` |
| (none) | set the image as desktop picture (also `:wallpaper`) | `set_wallpaper` |
| `<C-c>` | cancel running copies / moves | `cancel_tasks` |

## Tabs

| Keys | Action | Config name |
|---|---|---|
| `t` | new tab here | `new_tab` |
| `gt` `]` | next tab (N gt: tab N) | `next_tab` |
| `gT` `[` | previous tab | `prev_tab` |
| `<C-w>` | close tab | `close_tab` |

## Preview

| Keys | Action | Config name |
|---|---|---|
| `<Space>` | big preview (Space / Esc closes, j k next) | `quick_look` |
| `J` | scroll preview down | `preview_down` |
| `K` | scroll preview up | `preview_up` |

## Other

| Keys | Action | Config name |
|---|---|---|
| `:` | command line | `command` |
| `.` | show / hide hidden files | `toggle_hidden` |
| `Ctrl-s` | show / hide the sidebar | `toggle_sidebar` |
| `\` | switch view: columns, grid or split | `cycle_view` |
| `w` | split view: go to the other side | `switch_side` |
| `C` | split view: copy marked / hovered to the other side | `copy_to_other` |
| `M` | split view: move marked / hovered to the other side | `move_to_other` |
| `on` | sort by name (again: reverse) | `sort_name` |
| `om` | sort by date, newest first | `sort_modified` |
| `os` | sort by size, largest first (folders by their counted total) | `sort_size` |
| `ok` | sort by kind | `sort_kind` |
| `or` | reverse the order | `sort_reverse` |
| `R` | reload | `reload` |
| `?` | this help; `j` / `k`, `Ctrl-d` / `Ctrl-u`, `gg` / `G` scroll it | `help` |
| `⌘,` | the Settings window | (fixed) |
| `q` | close the window; fm keeps running (click the Dock icon to bring it back). Outside fm.app this quits | `close_window` |
| `Q` | quit | `quit` |

## In the fuzzy finder (`z` / `Z`)

| Keys | Action |
|---|---|
| type | narrow the list |
| `↓` `Ctrl-n` `Ctrl-j` `Tab` | next result |
| `↑` `Ctrl-p` `Ctrl-k` | previous result |
| `Ctrl-d` / `Ctrl-u` | half a page down / up |
| `Enter` | go there (a folder is opened; a file is shown in its folder) |
| `Esc` / `Ctrl-c` | close |

## While typing in a prompt (`/`, `:`, rename, create)

| Keys | Action |
|---|---|
| `Enter` / `Esc` | accept / cancel |
| `←` `→` / `Ctrl-b` `Ctrl-f` | move the cursor |
| `Home` `End` / `Ctrl-a` `Ctrl-e` | start / end of line |
| `Backspace` / `Delete` `Ctrl-d` | delete before / after the cursor |
| `Ctrl-w` / `Ctrl-u` / `Ctrl-k` | delete a word / to the start / to the end |
| `↑` `↓` / `Ctrl-p` `Ctrl-n` | `:` and `/`: earlier / later lines from the history |
| `Tab` / `Shift-Tab` | `:` only: next / previous suggestion |

Backspace on an empty `/` or `:` line closes it, like vim.

## Commands

Type `:` and then:

### Completion and history

As you type, a popup above the status bar suggests matching commands with what each does (`:ta` → `tabnew`, `tabclose`). `Tab` puts the next one in the line, `Shift-Tab` the previous one; `Tab` on an empty line lists them all. Arguments complete too: files and folders for `:cd` and `:e`, folders for `:tabnew` (folders come first and end in `/`; after one, `Tab` again lists what's inside), the orders for `:sort` and the views for `:view`.

`↑` recalls earlier commands, and only those that start with what you typed, like vim: type `:cd` and press `↑` to go through the folders you went to. `↓` goes forward again, back to what you typed. `/` searches have their own history. Both are kept across restarts in `~/.local/share/fm/` (`cmd_history`, `search_history`).


| Command | What it does |
|---|---|
| `:cd <path>` | go to a folder (`~` works; no path = home); a file: its folder, with the file selected |
| `:e <path>` (`:open`, `:edit`) | open a file like `Enter` (its `[open]` app, or unpack an archive); a folder opens in fm; no path = the selected item |
| `:tabnew [path]` (`:tabe`) | open a new tab, here or at `path` |
| `:tabclose` (`:tabc`) | close the tab |
| `:hidden` | show / hide hidden files |
| `:marks` | list bookmarks and pick one |
| `:delmarks a b` (`:delm`) / `:delmarks!` | delete those bookmarks / all of them |
| `:undo` (`:u`) / `:redo` (`:red`) | undo / redo the last file operation |
| `:undolist` (`:undol`) | show what can be undone and redone |
| `:extract` | extract the marked or hovered archives here |
| `:zip` (`:compress`) | zip the marked or hovered items into `<name>.zip` |
| `:wallpaper` | set the hovered image as desktop picture |
| `:settings` | open the Settings window (also `⌘,`) |
| `:view [columns\|grid\|split]` | show files that way (no name = the next view) |
| `:sort name\|modified\|size\|kind\|reverse` | sort this folder |
| `:sort default` | use this folder's order for every folder not sorted on its own |
| `:config` | open the config file (created from a template the first time) |
| `:source` | reload the config now |
| `:help` (`:h`) | show the key list |
| `:N` | go to line N |
| `:q` (`:quit`) | quit |
