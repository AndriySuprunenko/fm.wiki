# Configuration

## The config file

fm reads `~/.config/fm/config.toml`. You can move it:

1. `$FM_CONFIG`, if set, is the full path of the file.
2. Otherwise `$XDG_CONFIG_HOME/fm/config.toml`, if `XDG_CONFIG_HOME` is set.
3. Otherwise `~/.config/fm/config.toml`.

Every setting is optional. With no file, fm uses the defaults.

### Creating it

Type `:config` in fm. The first time, it creates the file from a template that lists **every option and every default key**, all commented out, and opens it in your editor. To change something, remove the `# ` in front of that line and edit the value.

### Or use the Settings window

Press `⌘,` (or type `:settings`, or click the gear at the right end of the path bar). Its tabs cover most of the file: **General**, **Appearance** (theme, code colors, opacity, blur, every color), **Open with**, **Commands** (`[[run]]`) and **Keys**. A change is saved as soon as you let go of a slider or leave a field, and applies right away. fm edits the file in place, so your comments and the commented-out template lines stay. **Edit file…** opens the file itself.

![The Settings window, Appearance tab](https://raw.githubusercontent.com/AndriySuprunenko/fm/master/docs/screenshots/settings.jpg)

`j` / `k`, `Ctrl-d` / `Ctrl-u` and `gg` / `G` scroll the window when you aren't typing in a field; `Esc` closes it.

### Applying changes

Save the file. fm notices within a second and applies the change, with no restart. `:source` reloads it immediately. (The one exception is `hide_window_decorations`, which applies when fm starts.)

If something is wrong, fm shows a warning in the status line and uses the default for that setting. A file with broken TOML is ignored as a whole until you fix it. The full list of warnings is at the bottom of the help (`?`).

## `[general]`

| Option | Default | What it does |
|---|---|---|
| `show_hidden` | `false` | show files that start with a dot |
| `folder_sizes` | `true` | add up the size of every folder on screen in the background (like `du`) and show it in the Size column, grid and Details. `false` shows item counts instead; handy on slow network drives |
| `editor` | none | command for `:config` and bulk rename, e.g. `"kitty nvim"` or `"code --wait"` |
| `ratios` | `[1, 4, 3]` | widths of the left (places or parent) : current : preview panes |
| `zoom` | `1.0` | UI scale, from `0.5` to `3.0` |
| `left_pane` | `"places"` | What the left pane shows: `"places"` (favorites, bookmarks and disks, in every view) or `"parent"` (the parent folder, columns view only) |
| `view` | `"columns"` | How files are shown at first: `"columns"`, `"grid"` or `"split"`. Once you switch with `\`, fm remembers your choice and starts with that instead |
| `hide_window_decorations` | `"no"` | `"titlebar-only"` or `"yes"`, see [[Tiling Window Managers]] |

**editor:** the file name is added at the end of the command. fm can't show a terminal itself, so a terminal editor needs a terminal around it: `"kitty nvim"`, `"alacritty -e nvim"`, `"wezterm start nvim"`. For bulk rename fm waits until the editor exits, so GUI editors need their "wait" flag: `"code --wait"`, `"zed --wait"`, `"subl -w"`.

The environment variable `FM_EDITOR` overrides `editor`. With neither set, `:config` opens the file in the system's default text editor and bulk rename uses the built-in editor.

## `[theme]`

| Option | Default | What it does |
|---|---|---|
| `mode` | `"system"` | follow the system's light / dark mode, or a theme preset, see below |
| `syntax` | the theme's | code colors in the preview, see [[Previews]] |
| `dir` | periwinkle | folder names, normal-mode badge |
| `link` | cyan | symlinks |
| `mark` | amber | marked files, visual mode, fuzzy-match highlights, bookmark keys |
| `yank` | green | yanked files, messages, progress bars |
| `cut` | red | cut files, delete warnings |
| `opacity` | `1.0` | window background, from `0.2` (mostly see-through) to `1.0` (solid). Cards, popups and text stay solid |
| `blur` | `0` | blur what's behind a see-through window, `0` to `64` (macOS). Try `opacity = 0.8` with `blur = 30` |

Colors are `"#rrggbb"` or `"#rgb"`. The defaults come from the theme, so they always fit its background.

### Theme presets

A preset sets everything that has a color: the window, the accents above, the file-type icons and the code preview. Anything you set yourself in `[theme]` wins over the preset.

| `mode` | Look |
|---|---|
| `system` | follows the system's light / dark mode (the default), see below |
| `dark` | fm's ink blue |
| `light` | fm's light theme |
| `classic` | the original grey look |
| `tokyo-night` | Tokyo Night |
| `catppuccin-mocha`, `catppuccin-macchiato` | Catppuccin, dark |
| `catppuccin-latte` | Catppuccin, light |
| `kanagawa` | Kanagawa |
| `rose-pine` | Rosé Pine |
| `rose-pine-dawn` | Rosé Pine Dawn, light |
| `gruvbox-dark`, `gruvbox-light` | Gruvbox |
| `nord` | Nord |
| `dracula` | Dracula |
| `one-dark` | One Dark |
| `solarized-dark`, `solarized-light` | Solarized |

```toml
[theme]
mode = "kanagawa"
```

### Follow the system's light / dark mode

By default (`mode = "system"`) fm switches themes when macOS switches between light and dark, including the automatic switch between day and night:

```toml
[theme]
mode = "system"
light = "catppuccin-latte"   # default: light
dark = "nord"                # default: dark
```

In the Settings window: **Appearance → Theme → Same as system**, then pick a theme for each mode. Colors, `syntax` and `opacity` you set yourself apply in both modes.

![Every theme preset](https://raw.githubusercontent.com/AndriySuprunenko/fm/master/docs/screenshots/themes.jpg)

Picking a theme in the Settings window also sets the code previews back to the theme's own, so they match. If you set `syntax` by hand, it stays until you change it.

### `[theme.icons]`

Each row has a small icon colored by the kind of file. Change any of the colors:

```toml
[theme.icons]
folder = "#8fa8ff"
code = "#f0a35e"      # .rs .py .js .go .c .swift .sh, Makefile …
text = "#c5cbe0"      # .md .txt .pdf .doc, README, LICENSE …
image = "#d38be3"
video = "#ec8585"
audio = "#6fd3c9"
archive = "#e6c66a"   # .zip .tar .gz .dmg .iso …
data = "#8fd19e"      # .json .toml .yaml .csv .lock …
other = "#7d849c"
```

## `[keymap]`

Each line gives an action one key or a list of keys. The action names are in the **Config name** column of [[Keys]] and in the template.

```toml
[keymap]
down = ["j", "<C-n>"]   # a list of keys
find = "<C-p>"          # one key
trash = []              # unbind
```

The rules:

- Setting an action **replaces** all its default keys.
- A key you give to one action is **taken away** from any other default action that had it. (fm warns if you give the same key to two actions yourself.)
- `[]` unbinds an action.
- Sequences work: `"gx"` is `g` then `x`. A count still goes in front: `3gx`.
- fm warns when a key can never fire because a longer sequence starts with it.

### Key names

| Write | For |
|---|---|
| `a` `G` `?` `.` | a single character (case matters) |
| `gg` `gt` | a sequence |
| `<C-d>` | Ctrl-d (also `<ctrl-d>`) |
| `<D-s>` | Cmd-s on macOS (also `<cmd-s>`) |
| `<Esc>` `<CR>` `<Space>` `<Tab>` `<BS>` `<Del>` | Escape, Enter (also `<enter>`), Space, Tab, Backspace, Delete |
| `<Up>` `<Down>` `<Left>` `<Right>` | arrows |
| `<PageUp>` `<PageDown>` `<Home>` `<End>` | |
| `<lt>` | the `<` character |

## Shell commands: `[[run]]`

Bind shell commands to keys. Each `[[run]]` block is one command:

```toml
[[run]]
keys = "<C-o>"
cmd  = 'code "$@"'
desc = "open in VS Code"

[[run]]
keys = "gm"
cmd  = 'open -a Mail "$@"'
desc = "attach to a new email"

[[run]]
keys = ["gr", "<C-r>"]
cmd  = 'open -R "$1"'
desc = "reveal in Finder"
```

- The command runs with `sh -c` in the current folder.
- The marked files (or the hovered one) are the arguments: `"$@"` is all of them, `"$1"` the first. Always quote them, since file names can contain spaces.
- It runs in the background without a terminal: there's no input, and output isn't shown. If it fails, the status line shows the exit code and the last line of its error output.
- While it runs, the status bar shows its `desc` with a spinner. A command still running after a second and a half counts as an app it started (an editor, or a terminal such as `kitty -1 nvim`): it leaves the status bar and only reports back if it fails.
- `desc` is shown in the help (`?`) and in the which-key popup.
- A `[[run]]` key takes priority over a default key, like `[keymap]`.

## Opening files: `[open]`

`Enter`, `l` and double-click open a file in the system's default app. `[open]` picks another program for some types:

```toml
[open]
md = "Typora"                      # an app, by name
"jpg,png,heic" = "Pixelmator Pro"  # several extensions at once
video = "IINA"                     # a kind
code = "kitty nvim"                # a command: the file goes at the end
log = 'kitty less +G "$1"'         # or where "$1" / "$@" is
```

- **Keys** are extensions (`md`, or a comma-separated list) or kinds: `code`, `text`, `image`, `video`, `audio`, `archive`, `data`, `other` (the same kinds as `[theme.icons]`). An extension wins over a kind.
- **Values** are an app's name, opened with `open -a` (anything in /Applications, ~/Applications or the system's apps), or a shell command, run with `sh -c` in the file's folder. Terminal programs need a terminal around them, as in `kitty nvim`.
- Files not listed open in the default app as before, with two exceptions:
  - **Office files** (`doc`/`docx`, `xls`/`xlsx`, `ppt`/`pptx` and their relatives) open in Microsoft Word, Excel or PowerPoint when it's installed, since macOS often picks Pages or TextEdit.
  - **Archives** (zip, tar.gz and other tar files, 7z, rar) are unpacked right in fm, like `E`. Installers (`.pkg`), disk images (`.iso`), `.jar` and comic books (`.cbz`) still open in their apps.

  An `[open]` entry for the extension overrides both, for example `zip = "The Unarchiver"`.

## Where fm keeps its data

| File | What it holds |
|---|---|
| `~/.config/fm/config.toml` | your settings |
| `~/.local/share/fm/dirs.tsv` | folder history for `Z` |
| `~/.local/share/fm/bookmarks.tsv` | bookmarks (`m` / `'`) |
| `~/.local/share/fm/sort` | the default sort order (`:sort default`), e.g. `size reverse` |
| `~/.local/share/fm/sorts.tsv` | folders with their own sort order |
| `~/.local/share/fm/view` | the last view: `columns`, `grid` or `split` |

The data folder follows `$XDG_DATA_HOME` if it is set.
