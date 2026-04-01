# tmux

Personal `tmux` config.

## Files

- `tmux.conf`: main config
- `colors.conf`: theme variables
- `plugins/`: TPM plugins, ignored by Git

## Features

- prefix: `C-Space`
- `vi` copy mode
- mouse on
- pane/window index starts at `1`
- `resurrect` + `continuum`
- theme split into a separate file

## Plugins

- `tmux-plugins/tpm`
- `tmux-plugins/tmux-sensible`
- `tmux-plugins/tmux-resurrect`
- `tmux-plugins/tmux-continuum`
- `tmux-plugins/tmux-yank`
- `christoomey/vim-tmux-navigator`

## Install

```bash
git clone <repo> ~/.config/tmux
git clone https://github.com/tmux-plugins/tpm ~/.config/tmux/plugins/tpm
```

`~/.tmux.conf`:

```tmux
source-file ~/.config/tmux/tmux.conf
```

## Keys

- `prefix + s`: split down
- `prefix + v`: split right
- `prefix + c`: new window
- `prefix + S`: choose session
- `prefix + h/j/k/l`: resize pane
- `prefix + m`: zoom pane
- `prefix + R`: reload config

copy mode:

- `v`: begin selection
- `Esc`: cancel

## Notes

Colors are loaded from `colors.conf`:

```tmux
source-file -q ~/.config/tmux/colors.conf
```

`-q` means tmux skips it silently if the file does not exist.
