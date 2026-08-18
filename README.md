# niri-ocr

CleanShot X-style OCR text capture for [niri](https://github.com/niri-wm/niri). Select a screen region and the recognized text is copied to your clipboard.

## Install

```bash
yay -S niri-ocr
```


Or build manually:

```bash
git clone https://aur.archlinux.org/niri-ocr.git
cd niri-ocr
makepkg -si
```

## Setup

Add these to the `binds` block in your niri config (`~/.config/niri/config.kdl`):

```kdl
Mod+Ctrl+Print hotkey-overlay-title="OCR text capture" { spawn "niri-ocr"; }
Mod+Ctrl+Shift+Print hotkey-overlay-title="OCR text capture (compact)" { spawn "niri-ocr" "compact"; }
```


## Usage

| Action | Default Binding | Command |
|--------|----------------|---------|
| OCR (formatted) | `Mod+Ctrl+Print` | `niri-ocr` |
| OCR (compact) | `Mod+Ctrl+Shift+Print` | `niri-ocr compact` |

**Formatted** mode preserves the original text layout, including indentation. **Compact** mode joins all lines and collapses whitespace into a single line.

To use an additional tesseract language, `install the matching tesseract-data-* package` and add a keybind for that language:

```kdl
Mod+Shift+Print { spawn "sh" "-c" "OCR_LANG=deu niri-ocr"; }
```
Languages can be combined, like `eng+deu`. To change the default language for the
regular binds instead, set it in your niri config:

```kdl
environment {
    OCR_LANG "deu"
}
```

## How it works

1. niri's built-in screenshot UI opens, freezing the screen
2. Drag to select a region, then `Space` or `Enter` to confirm
3. niri writes the capture to a temporary file, which is piped to `tesseract` for OCR
4. Recognized text is copied to clipboard via `wl-copy`
5. A notification shows a preview of the captured text

Press `Escape` to cancel. If no text is recognized, the clipboard is restored to what it held before the capture.

niri shows its own "Screenshot captured" notification alongside this one. That notification is built into the compositor and cannot be turned off.

## Dependencies

- `tesseract` + `tesseract-data-eng`: OCR engine
- `wl-clipboard`: clipboard access
- `libnotify`: desktop notifications, plus a notification daemon to display them
  (mako, swaync, dunst, or a shell that provides one). Without a daemon the OCR
  still works and the text still reaches your clipboard, but you get no preview
  and no error messages on screen, only on stderr.
- `niri` 25.11 or newer: for the screenshot UI's `--path` argument

## Credits

Ported from [omarchy-cmd-ocr](https://github.com/emmgeede/omarchy-cmd-ocr) by [emmgee](https://github.com/emmgeede), which does the same job for Hyprland and [Omarchy](https://github.com/basecamp/omarchy). The OCR, formatting and clipboard handling come from that script. The capture front end was rewritten around niri's screenshot UI, replacing `wayfreeze`, `slurp`, `grim` and the `hyprctl` geometry queries.

## License

MIT
