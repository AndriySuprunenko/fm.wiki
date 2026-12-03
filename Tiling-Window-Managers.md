# Tiling Window Managers

fm works well with tiling window managers such as [AeroSpace](https://github.com/nikitabobko/AeroSpace), yabai or Amethyst on macOS.

## Hide the title bar

Like kitty's option of the same name, `hide_window_decorations` in the `[general]` section of the [[Configuration]] removes the title bar that a tiled window doesn't need:

```toml
[general]
hide_window_decorations = "titlebar-only"
```

| Value | Result |
|---|---|
| `"no"` (default) | a normal window |
| `"titlebar-only"` | no title bar; the path bar sits at the very top. On macOS the window is otherwise a normal window, so tiling managers still manage and resize it. **Recommended for tiling.** |
| `"yes"` | no title bar and no border. On macOS this is a borderless window, which some tiling managers handle less well. |

This setting applies when fm starts. If you change it while fm is running, fm reminds you to restart.

On Linux and Windows, `"titlebar-only"` falls back to no decorations at all.

Without a title bar there's nothing to drag the window by; that's fine when the tiling manager places it.

## Pane proportions

The three panes keep their proportions (`ratios`, default 1 : 4 : 3) whenever the window is resized, including when a tiling manager enlarges the window right after it opens. If you drag a border between panes, fm remembers that proportion too.
