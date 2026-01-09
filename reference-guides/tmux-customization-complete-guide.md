# Tmux Customization Complete Guide

**Reference Guide:** Comprehensive customization documentation for tmux
**Last Updated:** 2025-10-04
**Version:** tmux 3.2+

---

## < Table of Contents

1. [Color System (256 Colors)](#color-system-256-colors)
2. [Status Bar Customization](#status-bar-customization)
3. [Window and Pane Styling](#window-and-pane-styling)
4. [Mouse Configuration](#mouse-configuration)
5. [Visual Bell and Notifications](#visual-bell-and-notifications)
6. [Copy Mode Styling](#copy-mode-styling)
7. [Clock and Date Formatting](#clock-and-date-formatting)
8. [Unicode Symbols and Powerline](#unicode-symbols-and-powerline)
9. [Active/Inactive Pane Highlighting](#activeinactive-pane-highlighting)
10. [Complete Configuration Examples](#complete-configuration-examples)

---

## < Color System (256 Colors)

### Understanding Color Codes

Tmux supports 256 colors using the following format:
- `colour0` to `colour15`: ANSI colors (0-15)
- `colour16` to `colour231`: Color cube (16-231)
- `colour232` to `colour255`: Grayscale (232-255)

### Basic 16 ANSI Colors

```bash
# Standard colors (0-7)
set -g status-bg colour0      # Black
set -g status-bg colour1      # Red
set -g status-bg colour2      # Green
set -g status-bg colour3      # Yellow
set -g status-bg colour4      # Blue
set -g status-bg colour5      # Magenta
set -g status-bg colour6      # Cyan
set -g status-bg colour7      # White

# Bright colors (8-15)
set -g status-bg colour8      # Bright Black (Gray)
set -g status-bg colour9      # Bright Red
set -g status-bg colour10     # Bright Green
set -g status-bg colour11     # Bright Yellow
set -g status-bg colour12     # Bright Blue
set -g status-bg colour13     # Bright Magenta
set -g status-bg colour14     # Bright Cyan
set -g status-bg colour15     # Bright White
```

### Color Cube (16-231)

The color cube follows RGB values where:
- R = 0-5 (6 levels)
- G = 0-5 (6 levels)
- B = 0-5 (6 levels)

Formula: `colour16 + (36  R) + (6  G) + B`

```bash
# Examples from color cube
set -g status-bg colour27     # Blue (R=0, G=0, B=3)
set -g status-bg colour46     # Green (R=0, G=5, B=0)
set -g status-bg colour196    # Red (R=5, G=0, B=0)
set -g status-bg colour226    # Yellow (R=5, G=5, B=0)
set -g status-bg colour208    # Orange (R=5, G=3, B=0)
set -g status-bg colour141    # Purple (R=2, G=0, B=5)
```

### Grayscale Colors (232-255)

```bash
# Grayscale progression from black to white
set -g status-bg colour232    # Dark gray
set -g status-bg colour233    #
set -g status-bg colour234    #
set -g status-bg colour235    #
set -g status-bg colour236    #
set -g status-bg colour237    #
set -g status-bg colour238    #
set -g status-bg colour239    #
set -g status-bg colour240    # Medium gray
set -g status-bg colour241    #
set -g status-bg colour242    #
set -g status-bg colour243    #
set -g status-bg colour244    #
set -g status-bg colour245    #
set -g status-bg colour246    #
set -g status-bg colour247    #
set -g status-bg colour248    # Light gray
set -g status-bg colour249    #
set -g status-bg colour250    #
set -g status-bg colour251    #
set -g status-bg colour252    #
set -g status-bg colour253    #
set -g status-bg colour254    #
set -g status-bg colour255    # Nearly white
```

### Common Color Schemes

#### Solarized Dark
```bash
# Solarized color palette
set -g status-bg colour235    # Base03
set -g status-fg colour240    # Base01
set -g pane-border-fg colour235
set -g pane-active-border-fg colour240
set -g message-bg colour238   # Base02
set -g message-fg colour144   # Blue
```

#### Nord Theme
```bash
# Nord color palette
set -g status-bg colour236    # Nord0
set -g status-fg colour248    # Nord4
set -g pane-border-fg colour236
set -g pane-active-border-fg colour109  # Nord8
set -g window-status-current-fg colour68  # Nord9
```

#### Dracula Theme
```bash
# Dracula color palette
set -g status-bg colour17     # Background
set -g status-fg colour212    # Foreground
set -g pane-border-fg colour237
set -g pane-active-border-fg colour212
set -g window-status-current-fg colour212
set -g message-fg colour117   # Cyan
```

---

## = Status Bar Customization

### Status Bar Anatomy

```
[Left Section]           [Window List]           [Right Section]
```

### Basic Status Bar Configuration

```bash
# Enable status bar
set -g status on

# Status bar update interval (seconds)
set -g status-interval 1

# Status bar position (top/bottom)
set -g status-position bottom

# Status bar justification (left/centre/right)
set -g status-justify left

# Status bar dimensions
set -g status-left-length 40
set -g status-right-length 50
```

### Status Bar Formatting Codes

| Code | Description | Example |
|------|-------------|---------|
| `#H` | Hostname | `#H`  `myserver` |
| `#S` | Session name | `#S`  `mysession` |
| `#I` | Window index | `#I`  `2` |
| `#W` | Window name | `#W`  `editor` |
| `#T` | Window title | `#T`  `vim main.py` |
| `#F` | Window flags | `#F`  `*` (current) |
| `#P` | Pane index | `#P`  `0` |
| `#D` | Current date | `#D`  `2025-10-04` |
| `#T` | Current time | `#T`  `14:30:25` |
| `#[attr]` | Attributes | `#[fg=red,bg=black]` |

### Status Bar Left Section

```bash
# Basic left section with session name
set -g status-left "#S"

# Left section with hostname and session
set -g status-left "#[fg=green,bg=black] #H #[fg=white,bg=blue] #S "

# Advanced left section with icons
set -g status-left '#[fg=colour16,bg=colour254,bold] #S #[fg=colour254,bg=colour238]#[fg=colour247,bg=colour238] #h #[fg=colour238,bg=colour235]'

# Left section with time
set -g status-left "#[fg=blue,bg=black] %H:%M:%S #[fg=white]#S"
```

### Status Bar Right Section

```bash
# Basic right section with date and time
set -g status-right "%Y-%m-%d %H:%M"

# Right section with system load
set -g status-right "#[fg=yellow]Load: #(cut -d' ' -f-3 /proc/loadavg) #[fg=green]%H:%M"

# Right section with battery (laptops)
set -g status-right "#[fg=green]Battery: #{battery_percentage} #[fg=blue]%Y-%m-%d %H:%M"

# Advanced right section with multiple components
set -g status-right '#[fg=colour235,bg=colour233]#[fg=colour240,bg=colour235] %H:%M #[fg=colour254,bg=colour240]#[fg=colour16,bg=colour254] %Y-%m-%d '
```

### Window List Styling

```bash
# Window list format
set -g window-status-format " #I: #W "
set -g window-status-current-format " #I: #W "

# Window list colors
set -g window-status-fg colour244
set -g window-status-bg colour235
set -g window-status-current-fg colour15
set -g window-status-current-bg colour31
set -g window-status-activity-fg colour14
set -g window-status-bell-fg colour9

# Window list with icons
set -g window-status-format ' #F#[fg=colour250] #I#[fg=colour244]: #W '
set -g window-status-current-format '#[fg=colour236,bg=colour31]#[fg=colour15,bg=colour31] #F #I: #W #[fg=colour31,bg=colour236]'
```

### Powerline Status Bar

```bash
# Powerline-style status bar
set -g status-left-length 32
set -g status-right-length 150
set -g status-left '#[fg=colour16,bg=colour254,bold] #S #[fg=colour254,bg=colour238]#[fg=colour247,bg=colour238] #h #[fg=colour238,bg=colour235]'
set -g window-status-current-format '#[fg=colour235,bg=colour27]#[fg=colour15,bg=colour27] #I #W #[fg=colour27,bg=colour235]'
set -g status-right '#[fg=colour235,bg=colour233]#[fg=colour240,bg=colour235] %H:%M #[fg=colour254,bg=colour240]#[fg=colour16,bg=colour254] %Y-%m-%d '
```

---

## > Window and Pane Styling

### Window Options

```bash
# Window activity monitoring
setw -g monitor-activity on
setw -g monitor-bell on

# Automatic window renaming
setw -g automatic-rename on
setw -g automatic-rename-format "#I:#T"

# Window base index
set -g base-index 1
setw -g pane-base-index 1
```

### Pane Border Styling

```bash
# Basic pane borders
set -g pane-border-style 'fg=colour240,bg=default'
set -g pane-active-border-style 'fg=colour33,bg=default'

# Thick pane borders
set -g pane-border-style 'fg=colour240,bg=default'
set -g pane-active-border-style 'fg=colour33,bg=default'
set -g pane-border-status bottom
set -g pane-border-format "#{pane_index} #{pane_current_command}"

# Minimal pane borders
set -g pane-border-style 'fg=colour235,bg=default'
set -g pane-active-border-style 'fg=colour235,bg=default'
```

### Active Pane Highlighting

```bash
# Active pane background color
set -g window-style 'bg=colour237'
set -g window-active-style 'bg=colour232'

# Active pane with colored borders
set -g window-active-style 'bg=colour232'
set -g pane-active-border-style 'fg=colour33,bg=default'

# Highlight active pane only
set -g window-active-style 'fg=default,bg=colour232'
```

### Window Status Styling

```bash
# Current window styling
setw -g window-status-current-style 'fg=colour15,bg=colour31,bold'

# Last window styling
setw -g window-status-last-style 'fg=colour15,bg=colour31'

# Activity alert styling
setw -g window-status-activity-style 'fg=colour14,bg=colour235'

# Bell alert styling
setw -g window-status-bell-style 'fg=colour9,bg=colour235,underscore'

# Window separators
set -g window-status-separator "  "
```

---

## = Mouse Configuration

### Enable Mouse Support

```bash
# Enable mouse support for all tmux versions
set -g mouse on

# Alternative syntax for older versions
setw -g mode-mouse on
set -g mouse-resize-pane on
set -g mouse-select-pane on
set -g mouse-select-window on
```

### Mouse Button Configuration

```bash
# Mouse wheel in copy mode
set -g mouse on
bind -n WheelUpPane if-shell -F -t = "#{mouse_any_flag}" "send-keys -M" "if -Ft= '#{pane_in_mode}' 'send-keys -M' 'select-pane -t=; copy-mode -e; send-keys -M'"
bind -n WheelDownPane select-pane -t= \; send-keys -M

# Double-click to select word
bind -n DoubleClick1Pane select-pane \; copy-mode -M \; send-keys -X select-word

# Triple-click to select line
bind -n TripleClick1Pane select-pane \; copy-mode -M \; send-keys -X select-line
```

### Mouse Cursor Styling

```bash
# Mouse cursor in copy mode
set -g mode-style 'fg=black,bg=colour33'

# Mouse selection highlighting
set -g copy-mode-position-mouse 'bg=colour240,fg=white'
```

---

## = Visual Bell and Notifications

### Visual Bell Configuration

```bash
# Enable visual bell (flashes screen instead of beeping)
set -g visual-bell on
set -g bell-action any

# Visual bell duration (default is 1 second)
set -g bell-on-alert on

# Custom visual bell styling
set -g visual-bell-style 'fg=colour9,bg=colour1,bold'

# Silent mode (no bell)
set -g bell-action none
```

### Activity Monitoring

```bash
# Monitor activity in other windows
setw -g monitor-activity on
set -g visual-activity on

# Activity notification styling
set -g visual-activity-style 'fg=colour14,bg=colour235'

# Bell monitoring
setw -g monitor-bell on
set -g visual-bell on
```

### Message Styling

```bash
# Command line messages
set -g message-style 'fg=colour15,bg=colour240,bold'
set -g message-command-style 'fg=colour15,bg=colour238'

# Message timeout (milliseconds)
set -g display-time 2000

# Message limit
set -g message-limit 20
```

---

## = Copy Mode Styling

### Copy Mode Configuration

```bash
# Copy mode colors
setw -g mode-style 'fg=black,bg=colour33'

# Copy mode selection
setw -g mode-keys vi  # or emacs
setw -g copy-mode-match-style 'bg=colour252,fg=black'
setw -g copy-mode-current-match-style 'bg=colour255,fg=black'

# Copy mode cursor
set -g cursor-style 'block'
set -g cursor-colour colour33
```

### Copy Mode Indicators

```bash
# Copy mode indicator in status bar
set -g status-left "#[bg=colour33,fg=black] COPY MODE #[default]"

# Copy mode position indicator
set -g status-right "#{copy_cursor_line}/#{copy_cursor_column}"
```

---

##  Clock and Date Formatting

### Clock Mode Configuration

```bash
# Enable clock mode (prefix + t)
set -g clock-mode-colour colour33
set -g clock-mode-style 24  # or 12

# Clock in status bar
set -g status-right '%Y-%m-%d %H:%M %Z'
set -g status-right '%d %b %Y %H:%M'
set -g status-right '%a %d %b %H:%M:%S'

# Date formatting codes
# %a - Abbreviated weekday name
# %A - Full weekday name
# %b - Abbreviated month name
# %B - Full month name
# %d - Day of the month (01-31)
# %m - Month (01-12)
# %Y - Year
# %H - Hour (00-23)
# %M - Minute (00-59)
# %S - Second (00-59)
# %Z - Time zone
```

### Advanced Time Display

```bash
# Multiple time zones
set -g status-right '#[fg=colour240]Local: #[fg=colour15]%H:%M #[fg=colour240]UTC: #[fg=colour15] #(env TZ=UTC date +%%H:%%M)'

# Time with uptime
set -g status-right '#[fg=colour15]%H:%M #[fg=colour240]Uptime: #(uptime | cut -d, -f1)'

# Time with system load
set -g status-right '#[fg=colour15]%H:%M #[fg=colour240]Load: #(cut -d" " -f-3 /proc/loadavg)'
```

---

## =# Unicode Symbols and Powerline

### Unicode Symbols

```bash
# Unicode symbols for status bar
set -g status-left ' #S '
set -g status-left '  #S '
set -g status-left ' = #S '
set -g status-left ' =  #S '

# Window symbols
set -g window-status-current-format '  #I:#W '
set -g window-status-format '  #I:#W '

# Branch symbols for git
set -g status-right ' #{pane_current_path} '
set -g status-right ' #{pane_current_path} '
set -g status-right ' #(git rev-parse --abbrev-ref HEAD) '
```

### Powerline Configuration

```bash
# Powerline fonts (requires powerline-patched fonts)
set -g status-left-length 60
set -g status-right-length 60

# Powerline separators
set -g status-left '#[fg=colour16,bg=colour254,bold] #S #[fg=colour254,bg=colour238]#[fg=colour247,bg=colour238] #h #[fg=colour238,bg=colour235]'
set -g window-status-current-format '#[fg=colour235,bg=colour27]#[fg=colour15,bg=colour27] #I #W #[fg=colour27,bg=colour235]'
set -g status-right '#[fg=colour235,bg=colour233]#[fg=colour240,bg=colour235] %H:%M #[fg=colour254,bg=colour240]#[fg=colour16,bg=colour254] %Y-%m-%d '

# Arrow variations
set -g status-left '#[fg=colour237,bg=colour238]#[fg=colour247,bg=colour237] #S #[fg=colour236,bg=colour237]'
set -g status-right '#[fg=colour236,bg=colour235]#[fg=colour247,bg=colour236] %H:%M #[fg=colour235,bg=colour236]'

# Alternative powerline
set -g status-left ' #[fg=colour16,bg=colour254,bold]#S#[fg=colour254,bg=colour238]#[fg=colour247,bg=colour238]#h'
set -g status-right '#[fg=colour240,bg=colour235]%H:%M#[fg=colour254,bg=colour240]%Y-%m-%d '
```

### Icon Fonts (Requires Font Installation)

```bash
# Nerd Fonts icons
set -g status-left '  #S '
set -g window-status-current-format ' #I:#W '
set -g status-right '  %H:%M '

# Weather icons (with weather script)
set -g status-right '#[fg=colour33]#(weather.py) #[fg=colour15]%H:%M'

# Git branch with icon
set -g status-right '#[fg=colour240] #(git rev-parse --abbrev-ref HEAD) #[fg=colour15]%H:%M'
```

---

## < Active/Inactive Pane Highlighting

### Pane Background Highlighting

```bash
# Inactive pane background
set -g window-style 'fg=colour247,bg=colour236'

# Active pane background
set -g window-active-style 'fg=colour250,bg=colour232'

# Subtle highlighting
set -g window-style 'bg=colour235'
set -g window-active-style 'bg=colour232'

# Strong highlighting
set -g window-style 'fg=colour240,bg=colour234'
set -g window-active-style 'fg=colour15,bg=colour232'
```

### Border Highlighting

```bash
# Active pane border
set -g pane-border-style 'fg=colour238'
set -g pane-active-border-style 'fg=colour33'

# Active pane with background
set -g window-active-style 'bg=colour232'
set -g pane-active-border-style 'fg=colour33,bg=default'

# Highlight all borders
set -g pane-border-lines single
set -g pane-border-style 'fg=colour240'
set -g pane-active-border-style 'fg=colour14'
```

### Pane Status Bar

```bash
# Enable pane status bar
set -g pane-border-status bottom

# Pane status format
set -g pane-border-format "#P: #{pane_current_command} #{pane_current_path}"

# Styled pane status
set -g pane-border-format "#[fg=colour240]#{pane_index}#[fg=colour244]:#[fg=colour250]#{pane_current_command}"
```

---

## < Complete Configuration Examples

### Minimal Configuration

```bash
# Minimal but functional
set -g status-bg colour235
set -g status-fg colour15
set -g pane-border-style 'fg=colour235'
set -g pane-active-border-style 'fg=colour15'
set -g window-status-current-style 'bold'
set -g status-left "#S"
set -g status-right "%H:%M"
set -g mouse on
```

### Professional Dark Theme

```bash
# Professional dark theme
set -g status-bg colour236
set -g status-fg colour248
set -g pane-border-style 'fg=colour236'
set -g pane-active-border-style 'fg=colour31'
set -g window-status-current-style 'fg=colour15,bg=colour31,bold'
set -g window-status-style 'fg=colour244,bg=colour235'
set -g window-active-style 'bg=colour232'
set -g window-style 'bg=colour236'
set -g status-left '#[fg=colour31,bg=colour236,bold] #S #[fg=colour236,bg=colour31]#[fg=colour15,bg=colour31] #h '
set -g status-right '#[fg=colour240,bg=colour236] %Y-%m-%d %H:%M '
set -g message-style 'fg=colour15,bg=colour31'
set -g mouse on
```

### Powerline Colorful Theme

```bash
# Colorful powerline theme
set -g status-bg colour233
set -g status-fg colour15
set -g pane-border-style 'fg=colour233'
set -g pane-active-border-style 'fg=colour33'
set -g window-status-current-format '#[fg=colour236,bg=colour33]#[fg=colour15,bg=colour33] #I:#W #[fg=colour33,bg=colour236]'
set -g window-status-format '#[fg=colour250,bg=colour236] #I:#W #[default]'
set -g status-left '#[fg=colour16,bg=colour254,bold] #S #[fg=colour254,bg=colour238]#[fg=colour247,bg=colour238] #h #[fg=colour238,bg=colour236]'
set -g status-right '#[fg=colour236,bg=colour233]#[fg=colour240,bg=colour236] %H:%M #[fg=colour254,bg=colour240]#[fg=colour16,bg=colour254] %Y-%m-%d '
set -g window-active-style 'bg=colour232'
set -g window-style 'bg=colour236'
set -g mouse on
```

### Solarized Theme

```bash
# Solarized dark theme
set -g status-bg colour235
set -g status-fg colour240
set -g pane-border-style 'fg=colour235'
set -g pane-active-border-style 'fgcolour240'
set -g window-status-current-style 'fg=colour15,bg=colour240'
set -g window-status-style 'fg=colour244,bg=colour235'
set -g status-left '#[fg=colour15,bg=colour240] #S #[fg=colour240,bg=colour235]'
set -g status-right '#[fg=colour240,bg=colour235]#[fg=colour15,bg=colour240] %H:%M '
set -g message-style 'fg=colour15,bg=colour240'
set -g mouse on
```

### High Contrast Theme

```bash
# High contrast for accessibility
set -g status-bg colour16
set -g status-fg colour15
set -g pane-border-style 'fg=colour8,bg=colour16'
set -g pane-active-border-style 'fg=colour15,bg=colour16'
set -g window-status-current-style 'fg=colour16,bg=colour15,bold'
set -g window-status-style 'fg=colour15,bg=colour8'
set -g window-active-style 'fg=colour15,bg=colour16'
set -g window-style 'fg=colour8,bg=colour16'
set -g status-left '#[fg=colour16,bg=colour15,bold] #S '
set -g status-right '#[fg=colour15,bg=colour16] %H:%M '
set -g mouse on
```

### Before/After Comparisons

#### Default vs Customized Status Bar

**Default:**
```
[0] 1:bash*                                  2025-10-04 14:30
```

**Customized:**
```
 myproject  14:30  2025-10-04
```

#### Default vs Customized Panes

**Default borders:**
```
 vim             bash

<$
    logs        server

```

**Customized borders:**
```
 vim          bash


 logs      server

```

---

## =' Configuration Testing

### Testing Colors

```bash
# Test all 256 colors
for i in {0..255}; do
  printf "\x1b[48;5;%sm%3d\e[0m " "$i" "$i"
  if (( i == 15 )) || (( i > 15 )) && (( (i-15) % 6 == 0 )); then
    printf "\n"
  fi
done

# Test specific colors in tmux
tmux display-message -p "#{?client_prefix,Prefix pressed!,Prefix not pressed}"
```

### Reloading Configuration

```bash
# Reload configuration without restarting tmux
tmux source-file ~/.tmux.conf

# Or use prefix key combination
# Prefix + : then type "source-file ~/.tmux.conf"
```

### Debugging Configuration

```bash
# Show current settings
tmux show-options -g
tmux show-window-options -g

# Show specific option
tmux show-options -g status-bg
tmux show-options -g pane-border-style
```

---

## = Quick Reference

### Color Codes
- `colour0-15`: Standard colors
- `colour16-231`: Color cube
- `colour232-255`: Grayscale

### Common Attributes
- `bold`: Bold text
- `underscore`: Underlined text
- `blink`: Blinking text
- `reverse`: Reverse video
- `dim`: Dim text

### Style Format
```bash
set -g option 'fg=colourX,bg=colourY,attr1,attr2'
```

### Status Bar Format
```bash
set -g status-left '#[attr]text'
set -g status-right '#[attr]text'
```

---

**This guide covers all tmux customization options. Use it as a reference to create your perfect terminal environment!** <
