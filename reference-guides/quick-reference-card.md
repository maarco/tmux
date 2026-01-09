# Tmux Quick Reference Card

**Reference Guide:** Essential tmux commands and shortcuts
**Last Updated:** 2025-10-04
**Version:** tmux 3.2+

---

## = Quick Start

### Prefix Key
Default: `Ctrl+b` (often changed to `Ctrl+a`)

### Basic Workflow
1. `tmux new -s session_name` - Create session
2. `prefix + c` - New window
3. `prefix + %` - Split horizontal
4. `prefix + "` - Split vertical
5. `prefix + d` - Detach
6. `tmux attach -t session_name` - Reattach

---

## = Session Commands

### Create & Manage Sessions

| Command | Description | Example |
|---------|-------------|---------|
| `tmux new` | Create new session | `tmux new` |
| `tmux new -s name` | Create named session | `tmux new -s myproject` |
| `tmux new -s name -d` | Create detached session | `tmux new -s webapp -d` |
| `tmux ls` | List all sessions | `tmux ls` |
| `tmux attach` | Attach to last session | `tmux attach` |
| `tmux attach -t name` | Attach to named session | `tmux attach -t myproject` |
| `tmux kill-session -t name` | Kill specific session | `tmux kill-session -t oldproject` |
| `tmux kill-server` | Kill all sessions | `tmux kill-server` |

### Session Navigation (Prefix Key)

| Key | Action |
|-----|--------|
| `s` | List sessions (interactive) |
| `d` | Detach from current session |
| `$` | Rename current session |
| `(` | Switch to previous session |
| `)` | Switch to next session |

---

## > Window Commands

### Create & Manage Windows

| Command | Description | Example |
|---------|-------------|---------|
| `tmux new-window` | Create new window | `tmux new-window` |
| `tmux new-window -n name` | Create named window | `tmux new-window -n server` |
| `tmux new-window -n name cmd` | Create & run command | `tmux new-window -n server "npm run dev"` |
| `tmux select-window -t n` | Select window by index | `tmux select-window -t 2` |
| `tmux select-window -t name` | Select window by name | `tmux select-window -t editor` |
| `tmux rename-window name` | Rename current window | `tmux rename-window "debug"` |
| `tmux kill-window -t n` | Kill window by index | `tmux kill-window -t 3` |
| `tmux move-window -s src -t dst` | Move window | `tmux move-window -s 2 -t 5` |

### Window Navigation (Prefix Key)

| Key | Action |
|-----|--------|
| `c` | Create new window |
| `,` | Rename current window |
| `&` | Kill current window |
| `0-9` | Go to window number |
| `n` | Next window |
| `p` | Previous window |
| `l` | Last used window |
| `w` | List windows (interactive) |
| `f` | Find window by name |

---

## =2 Pane Commands

### Create & Manage Panes

| Command | Description | Example |
|---------|-------------|---------|
| `tmux split-window -h` | Split horizontally | `tmux split-window -h` |
| `tmux split-window -v` | Split vertically | `tmux split-window -v` |
| `tmux split-window -h -p 50` | Split with 50% width | `tmux split-window -h -p 50` |
| `tmux select-pane -L` | Select left pane | `tmux select-pane -L` |
| `tmux select-pane -R` | Select right pane | `tmux select-pane -R` |
| `tmux select-pane -U` | Select upper pane | `tmux select-pane -U` |
| `tmux select-pane -D` | Select lower pane | `tmux select-pane -D` |
| `tmux select-pane -t n` | Select pane by index | `tmux select-pane -t 1` |
| `tmux kill-pane -t n` | Kill specific pane | `tmux kill-pane -t 2` |
| `tmux resize-pane -L 10` | Resize left by 10 cells | `tmux resize-pane -L 10` |
| `tmux resize-pane -R 10` | Resize right by 10 cells | `tmux resize-pane -R 10` |
| `tmux resize-pane -U 10` | Resize up by 10 cells | `tmux resize-pane -U 10` |
| `tmux resize-pane -D 10` | Resize down by 10 cells | `tmux resize-pane -D 10` |

### Pane Navigation (Prefix Key)

| Key | Action |
|-----|--------|
| `%` | Split horizontal (left/right) |
| `"` | Split vertical (top/bottom) |
| `` | Go to left pane |
| `` | Go to right pane |
| `` | Go to upper pane |
| `` | Go to lower pane |
| `x` | Kill current pane |
| `z` | Toggle zoom current pane |
| `{` | Swap current pane with previous |
| `}` | Swap current pane with next |
| `;` | Last used pane |
| `o` | Go to next pane |
| `q` | Show pane numbers (select) |
| `!` | Break pane into new window |
| `Space` | Cycle through layouts |

### Pane Layouts (Prefix Key + Space)

| Layout | Description |
|--------|-------------|
| `even-horizontal` | Panes spread evenly horizontally |
| `even-vertical` | Panes spread evenly vertically |
| `main-horizontal` | One large pane on top, others below |
| `main-vertical` | One large pane on left, others right |
| `tiled` | Panes arranged in a grid |

---

## = Copy Mode

### Enter Copy Mode (Prefix Key)

| Key | Action |
|-----|--------|
| `[` | Enter copy mode |
| `]` | Paste from buffer |
| `=` | Choose buffer to paste |

### Vi-style Copy Mode

| Key | Action |
|-----|--------|
| `v` | Begin selection |
| `y` | Copy selection |
| `Escape` | Exit copy mode |
| `/` | Search forward |
| `?` | Search backward |
| `n` | Next search result |
| `N` | Previous search result |
| `j/k` | Move down/up |
| `h/l` | Move left/right |
| `gg/G` | Go to top/bottom |
| `Space/Enter` | Start/end selection |

### Emacs-style Copy Mode

| Key | Action |
|-----|--------|
| `Space` | Begin selection |
| `M-w` | Copy selection |
| `C-g` | Exit copy mode |
| `C-s` | Search forward |
| `C-r` | Search backward |
| `M-n` | Next search result |
| `M-p` | Previous search result |
| `C-n/p` | Move down/up |
| `C-f/b` | Move forward/backward |
| `M-<` | Go to top |
| `M->` | Go to bottom |

---

##  Configuration Commands

### Reload Configuration

| Command | Description |
|---------|-------------|
| `tmux source-file ~/.tmux.conf` | Reload configuration |
| `tmux show-options -g` | Show global options |
| `tmux show-window-options -g` | Show window options |
| `tmux list-keys` | List all key bindings |
| `tmux list-sessions` | List sessions |
| `tmux list-windows` | List windows |
| `tmux list-panes` | List panes |

### Show Information

| Command | Description |
|---------|-------------|
| `tmux info` | Show tmux server information |
| `tmux display-message -p '#S'` | Show session name |
| `tmux display-message -p '#I'` | Show window index |
| `tmux display-message -p '#P'` | Show pane index |
| `tmux capture-pane -p` | Print pane content |

---

## = Scripting Patterns

### Basic Session Creation Script

```bash
#!/bin/bash
# create-session.sh

SESSION_NAME="myproject"

# Check if session exists
if tmux has-session -t "$SESSION_NAME" 2>/dev/null; then
    echo "Session $SESSION_NAME already exists. Attaching..."
    tmux attach -t "$SESSION_NAME"
    exit 0
fi

# Create new session
tmux new-session -d -s "$SESSION_NAME"

# Create windows
tmux new-window -n "editor"
tmux new-window -n "server"
tmux new-window -n "git"

# Split first window
tmux select-window -t "editor"
tmux split-window -h

# Attach to session
tmux attach -t "$SESSION_NAME"
```

### Multi-Window Startup Script

```bash
#!/bin/bash
# dev-session.sh

SESSION_NAME="dev"

tmux new-session -d -s "$SESSION_NAME"

# Window 1: Editor
tmux new-window -n "editor" -c "$PWD"
tmux send-keys "vim" C-m

# Window 2: Server
tmux new-window -n "server" -c "$PWD"
tmux send-keys "npm run dev" C-m

# Window 3: Git
tmux new-window -n "git" -c "$PWD"
tmux send-keys "git status" C-m

# Window 4: Logs (split)
tmux new-window -n "logs" -c "$PWD"
tmux split-window -h
tmux select-pane -t 0
tmux send-keys "tail -f app.log" C-m
tmux select-pane -t 1
tmux send-keys "tail -f error.log" C-m

# Select editor window
tmux select-window -t "editor"

# Attach
tmux attach -t "$SESSION_NAME"
```

### Conditional Session Creation

```bash
#!/bin/bash
# smart-session.sh

SESSION_NAME=$1

if [ -z "$SESSION_NAME" ]; then
    echo "Usage: $0 <session-name>"
    exit 1
fi

# Create or attach
if ! tmux has-session -t "$SESSION_NAME" 2>/dev/null; then
    tmux new-session -d -s "$SESSION_NAME"
    tmux send-keys -t "$SESSION_NAME" "cd $(pwd)" C-m
    echo "Created new session: $SESSION_NAME"
else
    echo "Session exists: $SESSION_NAME"
fi

tmux attach -t "$SESSION_NAME"
```

---

## = Common Operations

### Session Management

```bash
# Create detached session and run command
tmux new-session -d -s "app" "npm run dev"

# List all sessions with details
tmux list-sessions -F "#{session_name}: #{session_windows} windows"

# Kill all sessions except current
for session in $(tmux list-sessions | grep -v attached | cut -d: -f1); do
    tmux kill-session -t "$session"
done

# Rename session
tmux rename-session -t "oldname" "newname"
```

### Window Management

```bash
# Move window between sessions
tmux move-window -s "src:window-name" -t "dst:"

# Link window to multiple sessions
tmux link-window -s "src:window-name" -t "dst:"

# Unlink window
tmux unlink-window -t "window-name"

# Swap windows
tmux swap-window -s 2 -t 5
```

### Pane Management

```bash
# Join pane from another window
tmux join-pane -s "other-window:pane-index"

# Break pane into new window
tmux break-pane -t "pane-index"

# Resize pane to specific dimensions
tmux resize-pane -x 80 -y 24

# Send keys to specific pane
tmux send-keys -t "session:window.pane" "ls -la" C-m
```

---

## =' Advanced Commands

### Buffer Operations

```bash
# List all buffers
tmux list-buffers

# Save buffer to file
tmux save-buffer buffer_name > output.txt

# Load file into buffer
tmux load-buffer < input.txt

# Paste from specific buffer
tmux paste-buffer -b buffer_name

# Delete buffer
tmux delete-buffer -b buffer_name
```

### Search and Navigation

```bash
# Search for window
tmux find-window "pattern"

# Jump to word in copy mode
# In copy mode, use: C-s search-term

# Show command history
tmux list-commands | grep -i "pattern"
```

### System Integration

```bash
# Run command in specific window
tmux run-shell -t "session:window" "command"

# Get current working directory
tmux display-message -p "#{pane_current_path}"

# Show current command
tmux display-message -p "#{pane_current_command}"

# Execute tmux command from shell
tmux command-prompt "new-window '%%'"
```

---

## < Custom Key Bindings

### Common Custom Bindings

```bash
# Reload config
bind r source-file ~/.tmux.conf \; display "Reloaded!"

# Better splits
bind | split-window -h -c "#{pane_current_path}"
bind - split-window -v -c "#{pane_current_path}"

# Vi-style navigation
bind h select-pane -L
bind j select-pane -D
bind k select-pane -U
bind l select-pane -R

# Window switching
bind -n C-h select-window -t :-
bind -n C-l select-window -t :+

# Mouse support
set -g mouse on
```

### Advanced Bindings

```bash
# Create new session with current directory name
bind C-c new-session

# Kill session
bind K confirm-before -p "Kill session #S? (y/n)" "kill-session"

# Clear screen
bind C-l send-keys 'C-l'

# Copy to system clipboard
bind -T copy-mode-vi y send-keys -X copy-pipe-and-cancel "pbcopy"

# Toggle synchronize panes
bind S setw synchronize-panes

# Quick access to config
bind e split-window -h "vim ~/.tmux.conf"
```

---

## = Quick Troubleshooting

| Problem | Solution |
|---------|----------|
| Can't scroll | Enter copy mode with `prefix + [` |
| Keys not working | Check prefix key (default `Ctrl+b`) |
| Session lost | List sessions with `tmux ls` |
| Can't paste | Use `prefix + ]` to paste from buffer |
| Colors wrong | Check `TERM=screen-256color` |
| Mouse not working | Add `set -g mouse on` to config |
| Config not loading | Run `tmux source-file ~/.tmux.conf` |

---

## = One-Liners

### Essential Commands

```bash
# Quick session with current directory name
tmux new -s $(basename $(pwd))

# Kill all sessions
tmux kill-server

# List all sessions with windows
tmux ls -F "#{session_name}: #{window_list}"

# Attach to most recent session
tmux attach -t $(tmux ls | head -1 | cut -d: -f1)

# Show tmux version
tmux -V

# Show all key bindings
tmux list-keys | grep -E "(prefix|copy)"

# Show current session info
tmux display-message -p "Session: #S, Window: #I:#W, Pane: #P"
```

---

**Keep this reference handy for quick tmux operations!** =
