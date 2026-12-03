# Installation

## Build and install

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

`cargo install` copies the program, so it doesn't change when the source changes. After pulling new code:

```sh
cd fm
git pull
cargo install --path .
```

Close any open fm window first; a running window keeps the old version.

## Uninstall

```sh
cargo uninstall fm
rm -rf ~/.config/fm ~/.local/share/fm   # optional: config, bookmarks and folder history
```

Remove the alias line from `~/.zshrc` too if you added it.
