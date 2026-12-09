# File Operations

## Choosing what to act on

![Visual mode: a range of files selected](https://raw.githubusercontent.com/AndriySuprunenko/fm/master/docs/screenshots/select.png)

Every operation acts on the **marked** entries, or on the entry under the cursor when nothing is marked.

| Keys | What it does |
|---|---|
| `Tab` | mark / unmark the entry and move down |
| `v` | visual mode: move to select a range, then press an operation key (`y`, `x`, `d`, `D`, `r`…) |
| `Ctrl-a` | mark everything in the folder |
| `Esc` | leave visual mode, or clear the marks |

Marks are kept by path, so you can mark files in several folders and act on them all at once.

## Copy and move

1. Press `y` (yank = copy) or `x` (cut = move) on the files you want.
2. Go to the destination folder.
3. Press `p` to paste.

- If a name is already taken, the new copy gets a suffix: `photo.jpg` becomes `photo_1.jpg`.
- `P` pastes and **overwrites** instead: the existing item is moved to the Trash first, so you can still get it back.
- `Y` or `X` forgets what you yanked or cut.
- fm refuses to paste a folder into itself.

### Drag and drop

You can also drag files with the mouse:

- Drag a file (or one of several marked files, to take them all) onto a folder, the other side of the [split view](Navigation#split-view), the parent pane or a place in the sidebar. The target is outlined, and a label says what will happen.
- A drop **moves** the files; hold `⌥` while dropping to **copy** them.
- Files dragged in from Finder or another app are **copied** to the folder under the pointer (or to the folder on screen).
- Drops are ordinary copies and moves: they show progress, and `u` undoes them.

- **Out to other apps** (macOS): drag files out of fm's window, or over another app's window, and drop them on Finder, the Desktop, Mail, a browser's upload box, an editor… The other app gets **copies**; nothing is moved out of fm's folder.

### Progress and cancelling

Copies and moves run in the background, so you can keep working. The status line shows a progress bar with the size copied, the speed and the time left:

```
Copying 3 items…  [███████░░░ 73%]  4.3G / 5.9G · 410M/s · 4s
```

`Ctrl-c` cancels. Everything that already finished stays, and the item that was half-copied is removed, so you never end up with a broken partial file. For a move, the original stays where it was until it has been copied completely.

Moving within the same disk is instant (a rename). Moving to another disk copies and then deletes the original.

## Trash and delete

| Keys | What it does |
|---|---|
| `d` | move to the Trash (asks first) |
| `D` | delete permanently (asks first; this cannot be undone) |

Both show the list of files and wait for `y`. Any other key cancels.

## Undo and redo

`u` undoes the last file operation, `Ctrl-r` redoes it. A count works too: `3u` undoes three.

| What you did | What undo does |
|---|---|
| Move to Trash (`d`) | puts the items back where they were |
| Move (`x`, `p`), rename (`r`), bulk rename | moves them back to their old names and places |
| Copy (`y`, `p`), create (`a`), extract (`E`) | moves the new items to the Trash |
| Paste and overwrite (`P`) | removes the pasted item and puts the overwritten one back from the Trash |

Undo never deletes anything permanently: what it removes goes to the Trash, so redo can bring it back. If something else has taken a name in the meantime, undo leaves that item alone and tells you. `:undolist` shows what can be undone and redone.

Only `D` (permanent delete) can't be undone. The history is kept while fm runs and starts empty the next time.

## Create

Press `a` and type a name.

- `notes.txt` creates an empty file.
- End the name with `/` to create a folder: `drafts/`.
- Paths work: `src/new/mod.rs` creates the folders on the way.

## Rename

Press `r` to rename the entry under the cursor. The name is pre-filled with the cursor before the extension, so you can type a new name and keep `.jpg`.

## Bulk rename

Mark several files (or select them with `v`) and press `r`. fm opens all their names as text, one per line:

- Edit the names on the right. The old names are shown on the left for reference.
- Keep the same number of lines, in the same order.
- `Ctrl-s` (or `⌘S`) applies, `Esc` cancels.

You can use any text-editing tricks you like, for example your own editor's multi-cursor or search-and-replace. Set `editor` in the [[Configuration]] and fm opens the list in that editor instead; save and quit the editor to apply.

fm checks the new names before touching anything: it refuses empty names, `..`, two files with the same new name, and names that already exist. Renames happen in two steps through temporary names, so swapping `a` and `b` works.

## Archives

The preview of a zip, tar (`.tar.gz`, `.tgz`, `.tar.bz2`, `.tar.xz`, `.tar.zst`), 7z, rar, jar or iso file lists what is inside, as a tree with sizes. The details card shows how many files it holds and their unpacked size.

`E` (or `:extract`) extracts the marked or hovered archives into the current folder:

- If everything is inside one top-level folder (or it is a single file), that item lands here directly.
- Otherwise a new folder named after the archive holds it all: `photos.zip` → `photos/`.
- Nothing is overwritten: a taken name gets `_1`.

Opening an archive (`Enter`, `l` or a double-click) does the same for that one archive, instead of handing it to Archive Utility (which unpacks it and jumps to Finder). Installers, disk images, `.jar` files and comic books still open in their own apps; see [Opening files](Configuration#opening-files-open).

`u` undoes an extraction (the extracted folder goes to the Trash).

### Compress

`gz` (or `:zip`, or **Compress** in the right-click menu) zips the marked or hovered items into the current folder:

- One item is named after itself: the folder `photos` becomes `photos.zip`, `notes.txt` becomes `notes.txt.zip`.
- Several items become `Archive.zip`, like Finder.
- A taken name gets `_1`: `photos_1.zip`.

The zip holds `photos/…`, not the whole path, and leaves out `.DS_Store` files. The cursor lands on it, and `u` removes it again.

fm uses `bsdtar` (libarchive), which macOS ships as `tar`. On Linux, install `libarchive-tools` (Debian, Ubuntu) or `libarchive` (Arch, Fedora); without it only tar files work.

## The right-click menu

Right-click a file or folder for **Open**, **Quick Look**, **Rename…**, **Copy**, **Cut**, **Compress**, **Copy Path**, **Reveal in Finder** and **Move to Trash**. The cursor moves to what you clicked; if it is marked, the menu acts on all the marked files, like the keys do.

### Set as desktop picture

Images also get **Set as Desktop Picture**, which sets it on every screen, like Finder. From the keyboard, type `:wallpaper`, or give the `set_wallpaper` action a key in `[keymap]` (or Settings → Keys).

## Shell commands

You can bind your own shell commands to keys, for example "open in VS Code" or "attach to an email". They run on the marked (or hovered) files. See [Shell commands](Configuration#shell-commands-run) in the configuration.
