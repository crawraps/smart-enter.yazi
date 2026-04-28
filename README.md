<div align="center"><h1>smart-enter.yazi</h1></div>

Yazi plugin to enter directories or open files with a single key.

<!-- ![showcase](https://github.com/crawraps/smart-enter.yazi/assets/VIDEO_OR_IMAGE_ID) -->

## Installation

```sh
ya pack -a crawraps/smart-enter.yazi
```

Or manually:

```sh
git clone https://github.com/crawraps/smart-enter.yazi ~/.config/yazi/plugins/smart-enter.yazi
```

## Usage

Add to your `keymap.toml`:

```toml
[[mgr.prepend_keymap]]
on = [ "l" ]
run = "plugin smart-enter"
desc = "enter directory or open file"
```

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `open_multi` | boolean | `false` | When `true`, allows opening multiple selected files instead of just the hovered one |

Add to your `init.lua`:

```lua
require("smart-enter"):setup { open_multi = false }
```

Set `open_multi = true` to open all selected files rather than only the hovered file.
