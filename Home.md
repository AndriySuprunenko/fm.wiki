# fm

fm is a keyboard-first file manager for the desktop, written in Rust. It looks like [yazi](https://github.com/sxyazi/yazi) (three panes: a sidebar with your places or the parent folder, the current folder, and a preview) and uses vim keys, but it is a regular GUI window, not a terminal app.

![fm: Places sidebar, the current folder with Modified / Size / Kind columns, and a syntax-highlighted preview](https://raw.githubusercontent.com/AndriySuprunenko/fm/master/docs/screenshots/main.png)

## Start here

- [[Installation]]: build it, run it, and fix the `fm` name clash on macOS.
- [[Getting Started]]: the first five minutes.
- [[Keys]]: every key and `:` command.

## Guides

- [[Navigation]]: moving around, the toolbar and Places sidebar, history, tabs, search, fuzzy find, jump, bookmarks, the grid and split views, and sorting.
- [[File Operations]]: selecting, copy / move with progress, drag and drop (also to and from other apps), the right-click menu, Trash, delete, undo, create, rename, bulk rename, archives and compressing.
- [[Previews]]: what the preview pane can show.
- [[Configuration]]: the Settings window, theme presets (Tokyo Night, Catppuccin, Kanagawa, Rosé Pine, Gruvbox, Nord, Dracula, Solarized …), a see-through blurred window, the keymap, which app opens which files, and shell commands.
- [[Tiling Window Managers]]: hide the title bar and keep the layout when tiled.
- [[Troubleshooting]]

## Status

fm is developed and tested on macOS. Trash, Quick Look previews, the blurred window, dragging files out to other apps, setting the desktop picture and opening files with the default app are macOS-specific today. It may build on Linux and Windows, but that is untested.

The source is at [github.com/AndriySuprunenko/fm](https://github.com/AndriySuprunenko/fm) under the MIT license.
