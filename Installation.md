# Installation

There are two ways to get fm: download the app, or build it from source. The app is the easiest; building from source also gives you the `fm` command for the terminal.

## Download the app

1. Go to [Releases](https://github.com/AndriySuprunenko/fm/releases) and download **fm-x.y.z.dmg** (the newest one).
2. Open it and drag **fm** onto **Applications**.
3. Open fm from Applications, Launchpad or Spotlight.

It needs macOS 11 or newer and runs on both Apple silicon and Intel Macs.

### "fm can't be opened" / "Apple could not verify fm"

Test builds aren't signed with an Apple Developer ID, so macOS blocks the first launch. You only need to allow it once:

- **macOS 15 and newer:** try to open fm and click **Done**. Then open **System Settings → Privacy & Security**, scroll down to the message about fm, and click **Open Anyway**.
- **macOS 14 and older:** right-click fm in Applications, choose **Open**, then click **Open**.
- **Or in Terminal:** `xattr -dr com.apple.quarantine /Applications/fm.app`

### When opened as an app

- fm starts in your home folder.
- It reads your shell's `PATH` in the background, so commands in your config (`kitty`, `code`, `nvim`…) are found just like in a terminal. Homebrew's folders, `~/.local/bin` and `~/.cargo/bin` always work, even before your shell answers.
- To use the app from a terminal too, point your alias at it: `alias fm=/Applications/fm.app/Contents/MacOS/fm`.

## Build from source

You need a recent stable Rust toolchain (edition 2024, so Rust 1.85 or newer). Install Rust from [rustup.rs](https://rustup.rs) if you don't have it.

```sh
git clone https://github.com/AndriySuprunenko/fm
cd fm
cargo install --path .
```

This builds an optimized binary and copies it to `~/.cargo/bin/fm`.

## Run

```sh
fm              # open the current folder
fm ~/Downloads  # open another folder
```

## The `fm` name clash on macOS

macOS ships its own `/usr/bin/fm` (Apple's "Foundation Models CLI"). `/usr/bin` usually comes before `~/.cargo/bin` in `PATH`, so typing `fm` starts Apple's tool instead.

Fix it with an alias in `~/.zshrc`:

```sh
echo 'alias fm="$HOME/.cargo/bin/fm"' >> ~/.zshrc
```

Open a new terminal (or run `source ~/.zshrc`) and `fm` is this file manager. Apple's tool is still there as `/usr/bin/fm`.

You can check which one runs with:

```sh
type fm
```

## Update

**The app:** download the newest DMG from [Releases](https://github.com/AndriySuprunenko/fm/releases) and drag **fm** onto **Applications** again, replacing the old one. Quit fm first with `Q` (`q` only closes the window). Your config, bookmarks and history are kept. The changes in each version are in the [changelog](https://github.com/AndriySuprunenko/fm/blob/master/CHANGELOG.md).

**From source:** `cargo install` copies the program, so it doesn't change when the source changes. After pulling new code:

```sh
cd fm
git pull
cargo install --path .
```

Quit fm first (`Q`, `:q` or `⌘Q`); a running fm keeps the old version. `q` only closes the window and leaves fm running.

## Build the app and DMG yourself

The repository has a script that builds `fm.app` and a drag-to-install DMG:

```sh
scripts/make-dmg.sh             # dist/fm.app and dist/fm-<version>.dmg
scripts/make-dmg.sh --install   # …and copy fm.app to /Applications
scripts/make-dmg.sh --native    # only for this Mac's CPU (faster)
scripts/make-dmg.sh --publish   # …and upload the DMG to a GitHub pre-release
```

- By default the app is **universal** (Apple silicon + Intel). That needs both Rust targets: `rustup target add aarch64-apple-darwin x86_64-apple-darwin`. The script uses rustup's toolchain even if another Rust (e.g. Homebrew's) comes first in `PATH`.
- The version comes from `Cargo.toml`; `--publish` creates (or updates) the release `v<version>` and needs the `gh` CLI signed in.
- The app is signed **ad hoc**, which is enough on your own Mac. With an Apple Developer ID you can sign and notarize instead, so others get no warning: set `SIGN_ID="Developer ID Application: Your Name (TEAMID)"` and `NOTARY_PROFILE=<name>` (saved with `xcrun notarytool store-credentials`).
- The icon is `assets/icon.png`, drawn by `scripts/make-icon.swift`.

## Uninstall

```sh
rm -rf /Applications/fm.app             # the app, if you installed it
cargo uninstall fm                      # the terminal command, if you built it
rm -rf ~/.config/fm ~/.local/share/fm   # optional: config, bookmarks, folder history, sort orders
```

Remove the alias line from `~/.zshrc` too if you added it.
