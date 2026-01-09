# Tmux Configuration Reference (.tmux.conf)

**Reference Guide:** Complete .tmux.conf option reference
**Last Updated:** 2025-10-04
**Version:** tmux 3.2+

---

## = Table of Contents

1. [Configuration Syntax](#configuration-syntax)
2. [Server Options (set -s)](#server-options-set--s)
3. [Session Options (set -g)](#session-options-set--g)
4. [Window Options (setw -g)](#window-options-setw--g)
5. [Pane Options](#pane-options)
6. [Key Binding Syntax](#key-binding-syntax)
7. [Environment Variables](#environment-variables)
8. [Version-Specific Features](#version-specific-features)
9. [Performance Tuning](#performance-tuning)
10. [Security Settings](#security-settings)
11. [Default Values](#default-values)

---

## =' Configuration Syntax

### Basic Syntax

```bash
# Set option globally
set -g option value

# Set option for server only
set -s option value

# Set window option globally
setw -g option value

# Set option for specific session/window
set -t session_name option value
setw -t window_name option value

# Unbind key
unbind -a  # Unbind all keys
unbind key

# Bind key
bind key command

# Load configuration file
source-file /path/to/config
```

### Configuration Scopes

| Scope | Command | Description |
|-------|---------|-------------|
| Server | `set -s` | Affects entire tmux server |
| Session | `set -g` | Global session default |
| Window | `setw -g` | Global window default |
| Client | `set -c` | Specific client settings |
| Session (local) | `set` | Current session only |
| Window (local) | `setw` | Current window only |

---

## = Server Options (set -s)

### Core Server Settings

```bash
# Escape time (milliseconds) - time to wait for escape sequences
set -s escape-time 10

# Default terminal capabilities
set -s default-terminal "screen-256color"

# Terminal overrides
set -s terminal-overrides ',xterm-256color:Tc'

# Mouse settings
set -s mouse on
set -s mouse-utf8 on

# Command history
set -s history-file ~/.tmux_history

# Buffer limit
set -s buffer-limit 50

# Maximum panes
set -s pane-limit 1000
```

### Server Performance

```bash
# Command timeout (milliseconds)
set -s command-timeout 1000

# Display timeout (milliseconds)
set -s display-time 750

# Repeat timeout (milliseconds)
set -s repeat-time 500

# Quiet mode (less logging)
set -s quiet on

# Visual activity
set -s visual-activity on
set -s visual-bell on
set -s visual-silence off
```

### Server Security

```bash
# Default shell
set -s default-shell $SHELL

# Default command
set -s default-command ""

# Default terminal for new windows
set -s default-terminal "screen-256color"

# Assume UTF-8 encoding
set -s assume-paste-time 1
```

---

## > Session Options (set -g)

### Status Bar Options

```bash
# Status bar visibility
set -g status on

# Status bar position
set -g status-position top    # or bottom

# Status bar justification
set -g status-justify left    # left, centre, right

# Status bar update interval (seconds)
set -g status-interval 1

# Status bar dimensions
set -g status-left-length 10
set -g status-right-length 40
set -g status-bg colour235
set -g status-fg colour15

# Status bar content
set -g status-left "#S"
set -g status-right "%Y-%m-%d %H:%M"

# Status key
set -g status-keys vi          # vi or emacs
```

### Window Management

```bash
# Base index for windows and panes
set -g base-index 1
set -g pane-base-index 1

# Automatic window renaming
set -g automatic-rename on
set -g automatic-rename-format "#I:#{pane_current_command}"

# Renumber windows when closed
set -g renumber-windows on

# Window size monitoring
set -g aggressive-resize on

# Window activity monitoring
set -g monitor-activity on
set -g monitor-bell on
set -g monitor-silence 0
```

### Visual Settings

```bash
# Bell settings
set -g bell-action any        # any, none, current
set -g visual-bell on
set -g bell-on-alert on
set -g visual-silence off
set -g visual-activity off

# Message settings
set -g message-limit 20
set -g message-style "fg=colour15,bg=colour240"

# Cursor settings
set -g cursor-style "block"   # block, underscore, bar
set -g cursor-colour colour15

# Clock mode
set -g clock-mode-colour colour15
set -g clock-mode-style 24    # 12 or 24
```

### Copy Mode Settings

```bash
# Copy mode key bindings
set -g mode-keys vi            # vi or emacs

# Copy mode appearance
set -g mode-style "fg=colour0,bg=colour15"

# Copy mode search
set -g copy-mode-match-style "bg=colour33,fg=colour15"
set -g copy-mode-current-match-style "bg=colour31,fg=colour15"

# Word separators for copy mode
set -g word-separisters " !\"#$%&'()*+,-./:;<=>?@[\\]^`{|}~"
```

### Display Options

```bash
# Pane border style
set -g pane-border-style "fg=colour240,bg=default"
set -g pane-active-border-style "fg=colour33,bg=default"

# Window styles
set -g window-style "fg=colour247,bg=colour236"
set -g window-active-style "fg=colour250,bg=colour232"

# Window status formatting
set -g window-status-format " #I: #W "
set -g window-status-current-format " #I: #W* "
set -g window-status-separator " "

# Window status styles
set -g window-status-style "fg=colour244,bg=colour235"
set -g window-status-current-style "fg=colour15,bg=colour31,bold"
set -g window-status-last-style "fg=colour15,bg=colour240"
set -g window-status-bell-style "fg=colour9,bg=colour235,blink"
set -g window-status-activity-style "fg=colour14,bg=colour235"
set -g window-status-silence-style "fg=colour8,bg=colour235"
```

### Session Management

```bash
# Attach/detach behavior
set -g detach-on-destroy on   # on, off

# Session locking
set -g lock-after-time 0      # 0 = disabled
set -g lock-command "lock -np"
set -g lock-server on

# Session name format
set -g session-name-format "#S"
```

---

## > Window Options (setw -g)

### Window Behavior

```bash
# Automatic window renaming
setw -g automatic-rename on
setw -g automatic-rename-format "#{pane_current_command}"

# Synchronize panes
setw -g synchronize-panes off

# Monitor activity
setw -g monitor-activity on
setw -g monitor-bell on
setw -g monitor-silence 0

# Allow renaming
setw -g allow-rename on

# Window size monitoring
setw -g aggressive-resize off

# Main pane width
setw -g main-pane-width 80
setw -g main-pane-height 24
```

### Pane Options

```bash
# Pane border status
setw -g pane-border-status off     # off, top, bottom
setw -g pane-border-format "#{pane_index}: #{pane_current_command}"

# Pane base index
setw -g pane-base-index 1

# Pane resizing
setw -g pane-resize-direction on
```

### Layout Options

```bash
# Layout style
setw -g layout-even-horizontal main-horizontal
setw -g layout-even-vertical main-vertical
setw -g layout-main-horizontal main-horizontal
setw -g layout-main-vertical main-vertical

# Xterm keys support
setw -g xterm-keys on
```

### Copy Mode Options

```bash
# Mode keys
setw -g mode-keys vi
setw -g mode-mouse on
setw -g mode-style "fg=colour0,bg=colour15"

# Clipboard settings
setw -g clipboard on
setw -g wrap-search on
```

---

## < Key Binding Syntax

### Basic Key Binding Syntax

```bash
# Bind key to command
bind key command

# Bind with specific table
bind -T key-table key command

# Unbind key
unbind key

# Unbind all keys
unbind -a

# Bind multiple keys
bind key1 command1 \; bind key2 command2
```

### Key Tables

| Table | Description |
|-------|-------------|
| `root` | Default key bindings (prefix + key) |
| `copy-mode` | Copy mode key bindings |
| `copy-mode-vi` | Vi-style copy mode |
| `copy-mode-emacs` | Emacs-style copy mode |
| `choose-session` | Session selection |
| `choose-window` | Window selection |
| `choose-tree` | Tree selection |
| `command-prompt` | Command prompt mode |

### Key Modifiers

| Modifier | Symbol |
|----------|---------|
| Ctrl | `C-` |
| Alt | `M-` (Meta) |
| Shift | `S-` |
| Super/Windows | `s-` |
| Hyper | `H-` |

### Key Binding Examples

```bash
# Basic bindings
bind c new-window
bind n next-window
bind p previous-window

# Bind with arguments
bind | split-window -h
bind - split-window -v

# Bind to command prompt
bind : command-prompt

# Bind with multiple commands
bind C new-window \; command-prompt "rename-window '%%'"

# Vi-style copy mode
bind -T copy-mode-vi v send-keys -X begin-selection
bind -T copy-mode-vi y send-keys -X copy-pipe-and-cancel "pbcopy"

# Custom table bindings
bind -T mytable r source-file ~/.tmux.conf \; display "Reloaded!"
```

### Mouse Bindings

```bash
# Mouse support
set -g mouse on

# Mouse wheel bindings
bind -n WheelUpPane if-shell -F -t = "#{mouse_any_flag}" "send-keys -M" "if -Ft= '#{pane_in_mode}' 'send-keys -M' 'select-pane -t=; copy-mode -e; send-keys -M'"

# Mouse click bindings
bind -n DoubleClick1Pane select-pane \; copy-mode -M \; send-keys -X select-word
bind -n TripleClick1Pane select-pane \; copy-mode -M \; send-keys -X select-line
```

---

## <
 Environment Variables

### Setting Environment Variables

```bash
# Set environment variable
set-environment -g VARIABLE value

# Set from shell environment
set-environment -g 'EDITOR' '/usr/bin/vim'

# Update environment variable
update-environment 'DISPLAY SSH_ASKPASS SSH_AGENT_PID SSH_CONNECTION WINDOWID XAUTHORITY'

# Remove environment variable
set-environment -ur VARIABLE
```

### Common Environment Variables

```bash
# Editor preference
set-environment -g EDITOR 'vim'
set-environment -g VISUAL 'vim'

# Shell settings
set-environment -g SHELL '/bin/bash'

# Terminal settings
set-environment -g TERM 'screen-256color'

# Development environment
set-environment -g NODE_ENV 'development'
set-environment -g RAILS_ENV 'development'
```

### Environment Variables in Status Bar

```bash
# Display environment variable in status bar
set -g status-right "#{pane_current_path} | $ENV_VAR"

# Use environment variable in commands
bind-key C run-shell 'echo $EDITOR'
```

---

## = Version-Specific Features

### Tmux 3.2+ Features

```bash
# Pane borders with multiple lines
set -g pane-border-lines single    # single, double, heavy, simple

# Cursor style
set -g cursor-style 'block'
set -g cursor-colour colour15

# Extended keys support
setw -g xterm-keys on

# Popup windows
bind-key p display-popup -E "htop"

# Modern copy mode options
setw -g copy-mode-match-style 'bg=colour33,fg=colour15'
setw -g copy-mode-current-match-style 'bg=colour31,fg=colour15'
```

### Tmux 3.1+ Features

```bash
# Window and pane styles
set -g window-style 'fg=colour247,bg=colour236'
set -g window-active-style 'fg=colour250,bg=colour232'

# Advanced status formatting
set -g status-format[0] "#[align=left range=left #{status-left}]#[align=centre range=centre #{window-list}]#[align=right range=right #{status-right}]"
set -g status-format[1] "#[align=centre]#(date)"
```

### Tmux 3.0+ Features

```bash
# Buffer size limits
set -s buffer-limit 50

# Extended command prompt
bind-key : command-prompt -p 'Command:' 'new-window "%1"'

# Hook system
set-hook -g after-new-window 'send-keys "cd #{pane_current_path}" C-m'
```

### Tmux 2.4+ Features

```bash
# Advanced key table support
bind -T copy-mode-vi 'v' send -X begin-selection
bind -T copy-mode-vi 'y' send -X copy-pipe-and-cancel "pbcopy"

# Mode mouse support
setw -g mode-mouse on
```

---

##  Performance Tuning

### Buffer and History Settings

```bash
# History limit per pane
set -g history-limit 50000

# Buffer limit
set -s buffer-limit 50

# Command history
set -s history-file ~/.tmux_history

# Reduce escape time for better response
set -s escape-time 10
```

### Update Intervals

```bash
# Status bar update interval
set -g status-interval 5          # Increase from default 1

# Reduce visual activity polling
set -g visual-activity off
set -g visual-silence off

# Command timeout
set -s command-timeout 500
```

### Memory Optimization

```bash
# Limit number of buffers
set -s buffer-limit 20

# Limit history
set -g history-limit 10000

# Disable unused features
set -s quiet on
```

### Display Performance

```bash
# Reduce message display time
set -g display-time 500

# Limit message history
set -g message-limit 10

# Disable aggressive resize
setw -g aggressive-resize off
```

---

## = Security Settings

### Access Control

```bash
# Disable shell history logging
set -s history-file ""

# Secure copy mode
setw -g mode-keys vi
setw -g clipboard off

# Disable automatic renaming in sensitive sessions
setw -g automatic-rename off

# Limit command prompt access
set -g command-prompt-history-limit 10
```

### Session Security

```bash
# Automatic session locking
set -g lock-after-time 1800        # 30 minutes
set -g lock-command "vlock"

# Secure server
set -g lock-server on

# Disable detach on destroy
set -g detach-on-destroy off
```

### Buffer Security

```bash
# Clear buffers on detach
set-hook -g client-detached 'run-shell "tmux clear-history"'
set-hook -g session-closed 'run-shell "tmux clear-history"'

# Limit buffer size
set -s buffer-limit 10
set -g history-limit 5000
```

---

## = Default Values

### Server Options Defaults

```bash
# Server defaults (set -s)
escape-time                500
default-terminal           "screen"
default-shell             $SHELL
default-command           ""
buffer-limit              50
command-timeout           1000
display-time              750
repeat-time               500
history-file              ""
quiet                     off
visual-activity           off
visual-bell               off
visual-silence            off
```

### Session Options Defaults

```bash
# Session defaults (set -g)
status                    on
status-position           bottom
status-justify            left
status-left-length        10
status-right-length       40
status-left               "#[default]"
status-right              "#[default]"
status-interval           1
status-keys               emacs
status-bg                 "default"
status-fg                 "default"
base-index                0
pane-base-index           0
automatic-rename          on
renumber-windows          off
aggressive-resize         off
monitor-activity          off
monitor-bell              on
monitor-silence           0
bell-action               any
visual-bell               off
bell-on-alert             off
message-limit             20
message-style             "default"
cursor-style              ""
cursor-colour             ""
clock-mode-colour         "blue"
clock-mode-style          24
mode-keys                 emacs
mode-style                "default"
word-separators           " !\"#$%&'()*+,-./:;<=>?@[\\]^`{|}~"
detach-on-destroy         on
lock-after-time           0
lock-command              "lock -np"
lock-server               on
```

### Window Options Defaults

```bash
# Window defaults (setw -g)
automatic-rename          on
automatic-rename-format  "#{pane_current_command}"
synchronize-panes        off
allow-rename             on
monitor-activity         on
monitor-bell             on
monitor-silence          0
aggressive-resize        off
main-pane-width          80
main-pane-height         24
pane-border-status       off
pane-border-format       "#{pane_index}:#{pane_current_command}"
pane-base-index          0
layout-even-horizontal   "main-horizontal"
layout-even-vertical     "main-vertical"
layout-main-horizontal   "main-horizontal"
layout-main-vertical     "main-vertical"
xterm-keys               off
mode-mouse               off
clipboard                on
wrap-search              on
```

---

## =
 Configuration Debugging

### Show Current Settings

```bash
# Show all session options
tmux show-options -g

# Show all server options
tmux show-options -s

# Show all window options
tmux show-window-options -g

# Show specific option
tmux show-options -g status-bg
tmux show-options -s escape-time
tmux show-window-options -g automatic-rename
```

### List All Options

```bash
# List all available options with descriptions
tmux list-options

# List options by category
tmux list-options | grep -E "^status"
tmux list-options | grep -E "^pane"
tmux list-options | grep -E "^window"
```

### Validate Configuration

```bash
# Test configuration syntax
tmux start-server \; source-file ~/.tmux.conf

# Check for errors in real-time
tmux new-session -d \; source-file ~/.tmux.conf \; attach
```

---

## = Configuration Template

### Minimal Configuration

```bash
# ~/.tmux.conf - Minimal configuration

# Basic settings
set -g base-index 1
setw -g pane-base-index 1

# Mouse support
set -g mouse on

# Status bar
set -g status-bg colour235
set -g status-fg colour15
set -g status-left "#S"
set -g status-right "%H:%M"

# Key bindings
unbind C-b
set -g prefix C-a
bind C-a send-prefix

# Reloading
bind r source-file ~/.tmux.conf \; display "Reloaded!"
```

### Full-Featured Configuration

```bash
# ~/.tmux.conf - Full-featured configuration

# Server options
set -s escape-time 10
set -s default-terminal "screen-256color"

# Session options
set -g base-index 1
setw -g pane-base-index 1
set -g renumber-windows on
set -g mouse on
set -g status-position bottom
set -g status-interval 5
set -g status-justify left
set -g status-left-length 30
set -g status-right-length 50

# Status bar
set -g status-bg colour236
set -g status-fg colour15
set -g status-left "#[fg=colour31,bg=colour236,bold] #S #[fg=colour236,bg=colour31]"
set -g status-right "#[fg=colour240,bg=colour236] %Y-%m-%d %H:%M #[fg=colour236,bg=colour240]"

# Window status
set -g window-status-format "#[fg=colour244,bg=colour236] #I:#W #[default]"
set -g window-status-current-format "#[fg=colour236,bg=colour31]#[fg=colour15,bg=colour31] #I:#W #[fg=colour31,bg=colour236]"
set -g window-status-last-style "fg=colour15,bg=colour240"

# Pane borders
set -g pane-border-style "fg=colour240,bg=default"
set -g pane-active-border-style "fg=colour31,bg=default"

# Window styles
set -g window-style "fg=colour247,bg=colour236"
set -g window-active-style "fg=colour250,bg=colour232"

# Mode settings
setw -g mode-keys vi
setw -g mode-style "fg=colour0,bg=colour15"

# Key bindings
unbind C-b
set -g prefix C-a
bind C-a send-prefix
bind r source-file ~/.tmux.conf \; display "Reloaded!"

# Splits
bind | split-window -h
bind - split-window -v

# Navigation
bind h select-pane -L
bind j select-pane -D
bind k select-pane -U
bind l select-pane -R

# Copy mode
bind -T copy-mode-vi 'v' send -X begin-selection
bind -T copy-mode-vi 'y' send -X copy-pipe-and-cancel "pbcopy"

# Hooks
set-hook -g after-new-window 'send-keys "cd #{pane_current_path}" C-m'
```

---

**This reference covers every available tmux configuration option. Use it to customize your tmux environment precisely!** =
