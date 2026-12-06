# fm

fm is a keyboard-first file manager for the desktop, written in Rust. It looks like [yazi](https://github.com/sxyazi/yazi) (three panes: a sidebar with your places or the parent folder, the current folder, and a preview) and uses vim keys, but it is a regular GUI window, not a terminal app.

![fm: Places sidebar, the current folder with Modified / Size / Kind columns, and a syntax-highlighted preview](https://raw.githubusercontent.com/AndriySuprunenko/fm/master/docs/screenshots/main.png)

## Start here

- [[Installation]]: build it, run it, and fix the `fm` name clash on macOS.
- [[Getting Started]]: the first five minutes.
- [[Keys]]: every key and `:` command.

## Guides

- [[Navigation]]: moving around, history, tabs, search, fuzzy find, jump and bookmarks.
- [[File Operations]]: selecting, copy / move with progress, Trash, delete, create, rename and bulk rename.
- [[Previews]]: what the preview pane can show.
- [[Configuration]]: the config file, keymap, theme and shell commands.
- [[Tiling Window Managers]]: hide the title bar and keep the layout when tiled.
- [[Troubleshooting]]

## Status

fm is developed and tested on macOS. Trash, Quick Look previews and opening files with the default app are macOS-specific today. It may build on Linux and Windows, but that is untested.

The source is at [github.com/AndriySuprunenko/fm](https://github.com/AndriySuprunenko/fm) under the MIT license.
