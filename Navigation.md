# Navigation

## Moving

| Keys | What it does |
|---|---|
| `j` `k` | down / up (`5j`: five rows) |
| `h` `l` | parent folder / into a folder (on a file, `l` opens it in its default app) |
| `gg` `G` | first / last entry (`10gg` or `10G`: line 10) |
| `Ctrl-d` `Ctrl-u` | half a page down / up |
| `Ctrl-f` `Ctrl-b` | a page down / up |

fm remembers where the cursor was in each folder, so going back into a folder puts you where you left off.

## History

Every folder change is recorded, like a browser:

- `H`: back to the previous folder.
- `L`: forward again.

## Going places

| Keys | Goes to |
|---|---|
| `gh` | your home folder |
| `gd` | Downloads |
| `gD` | Desktop |
| `g/` | `/` |
| `:cd <path>` | any folder (`~` and relative paths work) |
| `Ctrl-L` / `⌘L`, or click the path bar | type any path |
| `gp` | pick from the Places sidebar (below) |

After `g`, a small popup lists what can follow.

### The toolbar

The buttons left of the path bar show or hide the sidebar (`Ctrl-s`), go back and forward through the folders you visited (`H` / `L`), and go up to the enclosing folder (`h`). Back and forward are dimmed when there is nowhere to go.

### The Places sidebar

![The Places sidebar: favorites, bookmarks with their letters, and disks with free space](https://raw.githubusercontent.com/AndriySuprunenko/fm/master/docs/screenshots/places.png)

The left pane lists places, like Finder's sidebar:

- **Favorites:** your home folder, Desktop, Documents, Downloads, iCloud Drive and Applications (the ones that exist).
- **Bookmarks:** your `m` bookmarks, with their letters.
- **Locations:** the startup disk and every disk that is plugged in or mounted (USB drives, external disks, disk images, network shares), with the space left on each.

Click a place to go there. The place you're in is highlighted. Disks that can be ejected have an eject button; fm first moves any open folder on that disk to your home folder, so it doesn't keep the disk busy. The list notices disks coming and going within a couple of seconds.

From the keyboard, `gp` moves the cursor into the list: `j` / `k` move, `Enter` or `l` goes there, `e` ejects a disk, `Esc` goes back.

`Ctrl-s` or the sidebar button at the top left hides the left pane (and shows it again); fm remembers which you chose. `gp` shows it if it was hidden.

Prefer the parent folder there, like yazi? Set `left_pane = "parent"` in the [[Configuration]]. `h` always goes to the parent folder either way.

### Typing a path

![Typing a path in the path bar; Tab completes folder names](https://raw.githubusercontent.com/AndriySuprunenko/fm/master/docs/screenshots/goto.png)

Click the empty part of the path bar (or the current folder's name), or press `Ctrl-L` / `⌘L`. The bar turns into a text field holding the current path. Edit it and press `Enter`: a folder opens, and a file is shown selected in its folder. `Tab` completes a file or folder name; when several match it completes as far as they agree and lists them in the status bar. `~` and relative paths work, and `Esc` cancels. Clicking a folder name in the bar still goes straight there.

## Search in the folder: `/`

Type `/` and part of a name. The cursor jumps to the first match as you type. `Enter` keeps it, `Esc` goes back to where you were. Then `n` / `N` find the next / previous match.

The search ignores case unless you type a capital letter ("smart case").

## Fuzzy find: `z`

![Fuzzy find with the matched letters highlighted](https://raw.githubusercontent.com/AndriySuprunenko/fm/master/docs/screenshots/find.png)

`z` searches every file and folder **below** the current folder, not only the visible ones.

- Results start appearing at once while fm keeps scanning in the background. The count in the corner shows matches / scanned.
- Letters don't need to be next to each other: `mnrs` finds `src/main.rs`. Matched letters are highlighted.
- Files ignored by `.gitignore` are skipped, and so is the `.git` folder. Hidden files are included only when hidden files are shown (`.`).
- `Enter` on a folder opens it. `Enter` on a file opens its folder with the cursor on the file.
- If you press `Enter` before the scan has found anything, fm waits for the scan and then takes the best match.
- The scan stops after 300,000 entries, so starting `z` from `/` stays responsive.

Move through the results with `↓` / `↑`, `Ctrl-n` / `Ctrl-p`, `Ctrl-j` / `Ctrl-k` or `Tab`; close with `Esc`.

## Jump to a recent folder: `Z`

![Jump: recent folders ranked by frecency](https://raw.githubusercontent.com/AndriySuprunenko/fm/master/docs/screenshots/jump.png)

fm remembers every folder you visit and ranks them by **frecency**, the way [zoxide](https://github.com/ajeetdsouza/zoxide) does: each visit adds to a folder's score, and recent visits count much more (within the last hour ×4, the last day ×2, the last week ×½, older ×¼).

Press `Z` to see the list, best first. Type to narrow it down; `Enter` goes there.

Folders that no longer exist are dropped automatically. The history lives in `~/.local/share/fm/dirs.tsv` (or `$XDG_DATA_HOME/fm/`).

## Bookmarks: `m` and `'`

![The bookmarks popup: folder plus the file under the cursor](https://raw.githubusercontent.com/AndriySuprunenko/fm/master/docs/screenshots/marks.png)

Bookmarks work like vim marks:

- `m` then a letter (or digit) saves the current folder **and the entry under the cursor**. Setting an existing letter replaces it.
- `'` then the letter goes back there, with the cursor on the same entry.
- `''` goes back to the previous folder.

After `m` or `'`, a popup lists your bookmarks. `:marks` shows the same list.

Delete bookmarks with `:delmarks a b` (or `:delm a`), or all of them with `:delmarks!`.

Bookmarks are saved in `~/.local/share/fm/bookmarks.tsv`, so they survive restarts.

## Tabs

Each tab has its own folder, cursor and history.

| Keys | What it does |
|---|---|
| `t` | new tab in the current folder |
| `gt` or `]` | next tab (`3gt`: tab 3) |
| `gT` or `[` | previous tab |
| `Ctrl-w` | close the tab |
| `:tabnew <path>` | new tab at a folder |

The tab bar appears above the panes when there is more than one tab. You can also click a tab.

## Views: `\`

![The grid view with image thumbnails](https://raw.githubusercontent.com/AndriySuprunenko/fm/master/docs/screenshots/grid.png)

fm can show folders three ways. Press `\` to go through them, type `:view grid` (or `columns`, `split`), or click the buttons at the top right.

| View | What you see |
|---|---|
| Columns (default) | the parent folder, the current one and the preview, like yazi or ranger. The current folder has **Modified**, **Size** and **Kind** columns: the date appears once the pane is about 500 points wide, the kind at about 720. Folders show how many items they hold (counted in the background) |
| Grid | tiles with big icons, and thumbnails for images, PDFs, videos and other files Quick Look can draw |
| Split | two folders side by side, with the same columns, for copying and moving between them (see below) |

In the grid, `h` / `l` (and the arrow keys) move to the tile on the left or right and `j` / `k` move a whole row; `Enter` opens and `Backspace` goes to the parent folder. Thumbnails are made in the background, the ones on screen first. fm remembers the view you last picked and starts with it; `view` in the [[Configuration]] is only the first-time default.

## Split view

![Split view: two folders side by side](https://raw.githubusercontent.com/AndriySuprunenko/fm/master/docs/screenshots/split.png)

The split view shows two folders side by side, the way two-pane file managers do. The first time, both sides show the current folder.

- The side with the cursor has an outlined title; every key acts on it. The other side keeps its own folder, history and cursor (outlined).
- `w` moves the cursor to the other side. Clicking a file on the other side does too.
- `C` copies the marked files (or the one under the cursor) into the other side's folder; `M` moves them. Both run in the background with progress, and `u` undoes them.
- `y` / `x` and `p` also work across: yank on one side, `w`, paste on the other.
- Tabs belong to the side with the cursor: `gt` changes that side's folder, the other side stays put.
- The preview is hidden to make room; `Space` still opens the big preview.

## Sorting: `o`

| Keys | Order |
|---|---|
| `on` | name, A → Z |
| `om` | date modified, newest first |
| `os` | size, largest first (folders by the total size inside, once counted) |
| `ok` | kind ("PNG image", "Rust source"…), then name |
| `or` | reverse the current order |

Pressing the same sort again also reverses it. In the columns view you can click a column title instead; an arrow shows the current order. Folders always stay above files.

Each folder keeps its own order, like in Finder: sorting Downloads by date doesn't change how your projects are sorted, and fm remembers it between runs. Folders you never sorted use the default order, by name. `:sort default` makes the current folder's order the default for all of them. `:sort size` (or `name`, `modified`, `kind`, `reverse`) sorts like the keys.

## Staying up to date

fm watches the folders on screen. When another app adds, deletes or changes files there (a download finishing, an editor saving), the list updates by itself within a moment. `R` still reloads by hand.

## Hidden files

`.` shows or hides hidden files. fm hides what Finder hides: names that start with a dot, files with the hidden flag (`chflags hidden`, or the hidden attribute Windows sets on USB drives), and Windows system files such as `$RECYCLE.BIN`, `System Volume Information`, `desktop.ini` and `Thumbs.db`. To show them by default, set `show_hidden = true` in the [[Configuration]].
