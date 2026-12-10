# Previews

The right pane previews the entry under the cursor. Previews are built in the background, so moving quickly through a folder never blocks. Recent previews are cached.

The file name is above the preview. A **Details** card under it shows the type, size, pixel size (images), line count (text), item count and total size (folders), modification date, permissions, link target and folder. `J` / `K` scroll the preview.

## What you see

![An image preview with the details card](https://raw.githubusercontent.com/AndriySuprunenko/fm/master/docs/screenshots/image.png)

| Entry | Preview |
|---|---|
| Folder | its contents |
| Text and code | the first 300 lines (up to 64 KB), with syntax highlighting chosen by file type: the same languages as [bat](https://github.com/sharkdp/bat), including config files (TOML, INI, `.conf`, `.env`, plists) and dotfiles like `.zshrc` |
| Images | PNG, JPEG, GIF, WebP, BMP, ICO, TIFF, shown scaled to fit |
| PDF, Office, fonts, video… (macOS) | a Quick Look thumbnail |
| Other binary files | a hex dump of the first 1 KB |

## Big preview: `Space`

![The big preview over the window](https://raw.githubusercontent.com/AndriySuprunenko/fm/master/docs/screenshots/quicklook.png)

`Space` opens the preview over the window, sized to what it shows: a picture at its own size (scaled down only to fit), a text file as wide as its longest line, a folder as a grid of large icons with picture thumbnails and the size under each name. The Details card sits beside it. While it is open:

- `j` / `k` (and the other moving keys) go to the next / previous file, so you can flip through a folder of photos.
- `J` / `K` scroll it.
- `Space`, `Esc` or `q` close it. Any other command (`d`, `y`, `r` …) closes it and runs.

## Archives

![An archive's contents as a tree](https://raw.githubusercontent.com/AndriySuprunenko/fm/master/docs/screenshots/archive.png)

Zip, tar, 7z, rar and similar files show their contents as a tree with sizes. See [Archives](File-Operations#archives) for extracting them.

## Quick Look (macOS)

On macOS, fm asks Quick Look for thumbnails of these types:

- Documents: `pdf`, `doc`, `docx`, `xls`, `xlsx`, `ppt`, `pptx`, `pages`, `numbers`, `key`, `rtf`, `epub`
- Images: `svg`, `heic`, `heif`, `avif`, `psd`, `ai`, `eps`, `raw`, `cr2`, `nef`, `dng`
- Video: `mov`, `mp4`, `m4v`, `avi`, `3gp`
- Fonts: `ttf`, `otf`, `ttc`, `woff`, `woff2`
- 3D: `usdz`, `stl`, `obj`

If Quick Look can't make a thumbnail within a few seconds, fm falls back to the text or hex preview.

## Syntax theme

Code previews follow the [theme preset](Configuration#theme-presets): Catppuccin uses Catppuccin's code colors, Nord uses Nord's, and so on. Tokyo Night, Kanagawa and Rosé Pine have no ready-made theme in bat, so fm builds one from their own colors.

To use different code colors, set `theme.syntax` in the [[Configuration]] or pick one under **Code previews** in the Settings window (`⌘,`). Available themes:

`base16-ocean.dark`, `base16-eighties.dark`, `base16-mocha.dark`, `base16-ocean.light`, `InspiredGitHub`, `GitHub`, `Tokyo Night`, `Catppuccin Mocha`, `Catppuccin Macchiato`, `Catppuccin Frappe`, `Catppuccin Latte`, `Kanagawa`, `Rosé Pine`, `Rosé Pine Dawn`, `gruvbox-dark`, `gruvbox-light`, `Nord`, `Dracula`, `OneHalfDark`, `OneHalfLight`, `TwoDark`, `Monokai Extended`, `Monokai Extended Light`, `Sublime Snazzy`, `Coldark-Dark`, `Coldark-Cold`, `DarkNeon`, `zenburn`, `Solarized (dark)`, `Solarized (light)`
