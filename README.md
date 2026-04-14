# tmux

Personal tmux configuration with base16 colors.

## Install

```bash
git clone https://github.com/KaihoCD/tmux ~/.config/tmux
git clone https://github.com/tmux-plugins/tpm ~/.config/tmux/plugins/tpm
```

Add to `~/.tmux.conf`:

```tmux
source-file ~/.config/tmux/tmux.conf
```

## Key Bindings

**Prefix:** `Ctrl-Space`

| Key                | Action           |
| ------------------ | ---------------- |
| `prefix + s`       | Split horizontal |
| `prefix + v`       | Split vertical   |
| `prefix + c`       | New window       |
| `prefix + S`       | Choose session   |
| `prefix + h/j/k/l` | Resize pane      |
| `prefix + m`       | Toggle zoom      |
| `prefix + R`       | Reload config    |

**Copy mode:** `v` to select, `Esc` to cancel

## Files

- `tmux.conf` - main configuration
- `clrs.conf` - base16 color scheme
- `plugins/` - TPM plugins (gitignored)
