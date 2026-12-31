# tmux Cheat Sheet

A vault-ready [tmux](https://github.com/tmux/tmux) cheat sheet organized by workflow, designed to drop straight into an [Obsidian](https://obsidian.md/) vault or read directly on GitHub.

> **Prefix Key:** Default is `Ctrl+b`. Press **both keys**, **release them**, then press the command key (for example: `Ctrl+b`, release, then `d` to detach).

## What's Inside

- `tmux-cheat-sheet.md` — Obsidian note with YAML frontmatter (`tags`, `aliases`, `created`, `source`), callouts, and internal anchor links.
- `config/tmux.conf` — Optional starter config (mouse support, vi copy mode, and optional prefix/split bindings).

## Sessions

| Action | Command / Key |
| :--- | :--- |
| Start unnamed session | `tmux` |
| Start named session | `tmux new -s <name>` |
| List sessions | `tmux ls` |
| Attach to session | `tmux attach -t <name>` |
| Detach (keep running) | `Prefix` → `d` |
| Kill session | `tmux kill-session -t <name>` |

## Windows

| Action | Key (after `Prefix`) |
| :--- | :--- |
| New window | `c` |
| Rename window | `,` |
| Previous / Next window | `p` / `n` |
| Interactive window picker | `w` |
| Kill window (confirms) | `&` |

## Panes

| Action | Key (after `Prefix`) |
| :--- | :--- |
| Split left / right | `%` |
| Split top / bottom | `"` |
| Focus pane | Arrow keys |
| Resize pane | Hold `Prefix` + Arrow keys |
| Toggle fullscreen zoom | `z` |
| Kill pane (confirms) | `x` (or `exit` / `Ctrl+d`) |

## Copy & Scroll Mode

| Action | Key |
| :--- | :--- |
| Enter copy/scroll mode | `Prefix` → `[` |
| Scroll | Arrows, `PgUp`/`PgDn`, or `j`/`k` |
| Start selection (vi mode) | `Space` |
| Copy selection (vi mode) | `Enter` |
| Paste buffer | `Prefix` → `]` |
| Exit copy mode | `q` |
| Mouse select (bypass tmux) | Hold `Shift` (Win/Linux) or `Option` (macOS) + drag |

## General

| Action | Key (after `Prefix`) |
| :--- | :--- |
| List all keybindings | `?` (`q` to quit) |
| Command prompt | `:` |

## Optional Config

Copy `config/tmux.conf` to `~/.tmux.conf`, then reload live with:

```bash
tmux source ~/.tmux.conf
```

### Enable mouse support (replaces deprecated mode-mouse options)
set -g mouse on


### Vi-style keys in copy mode (Space to select, Enter to copy)
setw -g mode-keys vi


### Optional: ergonomic prefix (Ctrl+a)
set -g prefix C-a
unbind C-b
bind C-a send-prefix

### Optional: intuitive split bindings
bind | split-window -h
bind - split-window -v


