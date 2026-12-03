# Troubleshooting

## Typing `fm` starts something else ("Foundation Models CLI")

macOS has its own `/usr/bin/fm`, which comes first in `PATH`. Add an alias, as explained in [Installation](Installation#the-fm-name-clash-on-macos):

```sh
echo 'alias fm="$HOME/.cargo/bin/fm"' >> ~/.zshrc
```

Then open a new terminal.

## A change I made (or pulled) doesn't show up

`cargo install` copies the program. Reinstall after every change, and close open fm windows first:

```sh
cargo install --path .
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

## The editor doesn't open, or bulk rename applies nothing

- A terminal editor needs a terminal around it: `editor = "kitty nvim"`, not `editor = "nvim"`.
- GUI editors need their wait flag for bulk rename: `"code --wait"`, `"zed --wait"`, `"subl -w"`. Otherwise fm sees the editor exit at once and reads the list unchanged.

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
