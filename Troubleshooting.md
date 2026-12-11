# Troubleshooting

## Typing `fm` starts something else ("Foundation Models CLI")

macOS has its own `/usr/bin/fm`, which comes first in `PATH`. Add an alias, as explained in [Installation](Installation#the-fm-name-clash-on-macos):

```sh
echo 'alias fm="$HOME/.cargo/bin/fm"' >> ~/.zshrc
```

Then open a new terminal.

## A change I made (or pulled) doesn't show up

`cargo install` copies the program. Reinstall after every change, and quit fm first (`Q` or `⌘Q`: `q` only closes the window, and fm keeps running):

```sh
cargo install --path .
```

## I pressed `q` but fm is still in the Dock

That's on purpose: in the app, `q` and the red close button only close the window, like most Mac apps. fm keeps running, so copies and moves go on, and clicking the Dock icon (or opening fm again) brings the window back where you left it. To quit, press `Q`, type `:q`, or press `⌘Q`.

If you'd rather have `q` quit, swap the keys in the `[keymap]` section of the [[Configuration]]:

```toml
[keymap]
quit = "q"
close_window = "Q"
```

## My config change does nothing

- Check the status line, or the bottom of the help (`?`), for a warning. A typo in an option name or broken TOML is reported there.
- Make sure you removed the `# ` in front of the line.
- `hide_window_decorations` only applies when fm starts.
- `:source` reloads the config immediately.

## A key doesn't work

- Press `?`: the help shows the keys as they are now, with your config applied.
- Another action may have taken the key in your `[keymap]`; fm warns about duplicates.
- If a key is the start of a longer sequence (like `g` for `gg`), fm waits for the next key. The which-key popup shows the options.

## A warning says a key is "unreachable"

For example: *`C` ("split view: copy …") makes `C-z` ("zip into archive.zip") unreachable*. fm reads `"C-z"` as three keys, `C` then `-` then `z`, and `C` alone already does something, so the longer sequence can never be typed. Special keys go in angle brackets:

```toml
[[run]]
keys = "<C-z>"   # Ctrl-Z; "<D-z>" is ⌘Z
```

Or pick keys that don't start with a key that's already bound (see [Key names](Configuration#key-names)).

## A file opens in the wrong app

fm opens files with the system's default app, unless the `[open]` section of the [[Configuration]] names another program for that extension or kind:

```toml
[open]
md = "Typora"
video = "IINA"
```

An app's name must match its name in Applications. A command (like `kitty nvim`) that should run in a terminal needs the terminal in front of it.

Since 0.4.0, Word, Excel and PowerPoint files open in Microsoft Office when it's installed, and archives are unpacked in fm instead of opening Archive Utility. An `[open]` entry for the extension changes either, for example `docx = "Pages"` or `zip = "The Unarchiver"`.

## The theme changed but code previews kept their old colors

`theme.syntax` in the config wins over the theme preset. Remove it, or pick **Same as theme** under **Code previews** in Settings (`⌘,`). Picking a theme in Settings does this for you.

## A command fails with "kitty: command not found" (or `code`, `nvim` …)

Opened from the Dock or Finder, fm gets macOS's short `PATH` and asks your login shell (`$SHELL -ilc`) for the one a terminal has. Before 0.4.5 it waited only 3 seconds, so a slow shell config (oh-my-zsh, nvm, an update check) made it miss now and then. Update to 0.4.5 or newer.

If a program still isn't found, it lives somewhere your shell's startup files don't add to `PATH`. Use its full path in the config (`cmd = '/opt/homebrew/bin/kitty nvim "$@"'`), or add its folder to `PATH` in `~/.zprofile`.

## Dragging files to another app doesn't work

- Drag the files all the way out of fm's window (or over the other app's window). Inside fm a drag is fm's own: it moves files between folders.
- The other app gets copies; the files stay where they are in fm.
- Dragging out is macOS only.

## The status bar keeps showing a command

Since 0.3.3 a `[[run]]` command that starts an app which keeps running, like `kitty -1 nvim "$@"` (kitty stays open after nvim closes), leaves the status bar after a second and a half. On an older fm, update it (see [[Installation]]); until then the status stays until that app quits.

## The editor doesn't open, or bulk rename applies nothing

- A terminal editor needs a terminal around it: `editor = "kitty nvim"`, not `editor = "nvim"`.
- GUI editors need their wait flag for bulk rename: `"code --wait"`, `"zed --wait"`, `"subl -w"`. Otherwise fm sees the editor exit at once and reads the list unchanged.

## Every folder is sorted the same odd way (for example Z to A)

Each folder keeps its own sort order, and folders you never sorted use the default one. Sort any folder the way you want most folders to be, then run `:sort default` to make that the default. See [Sorting](Navigation#sorting-o).

## A preview shows a hex dump or nothing

- Files with NUL bytes in the first 64 KB are treated as binary and shown as hex.
- Quick Look thumbnails are only tried for the types listed in [[Previews]], and only on macOS. If Quick Look takes more than a few seconds, fm gives up and shows the text or hex preview.

## `cargo` warns "failed to write cache … Permission denied"

Some files in `~/.cargo` belong to another user, usually from running cargo with `sudo` once. Give them back to yourself:

```sh
sudo chown -R $(whoami) ~/.cargo
```

## Reporting a bug

Open an issue at [github.com/AndriySuprunenko/fm/issues](https://github.com/AndriySuprunenko/fm/issues) with what you did, what you expected, and what happened. Include your macOS version and your config if it might matter.
