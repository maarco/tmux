# Tmux Troubleshooting Guide

**Reference Guide:** Complete troubleshooting and problem-solving guide
**Last Updated:** 2025-10-04
**Version:** tmux 3.2+

---

## = Table of Contents

1. [Installation Issues](#installation-issues)
2. [Configuration Errors](#configuration-errors)
3. [Color & Display Problems](#color--display-problems)
4. [Clipboard Issues](#clipboard-issues)
5. [SSH & Remote Session Problems](#ssh--remote-session-problems)
6. [Plugin & Extension Conflicts](#plugin--extension-conflicts)
7. [Performance Issues](#performance-issues)
8. [Version Compatibility](#version-compatibility)
9. [Error Message Decoder](#error-message-decoder)
10. [Debugging Techniques](#debugging-techniques)
11. [Emergency Recovery](#emergency-recovery)

---

## =' Installation Issues

### macOS Installation Problems

#### Problem: tmux not found after installation
```bash
# Symptom
$ tmux
zsh: command not found: tmux

# Cause: tmux not in PATH or not installed
```

**Solutions:**

**Option 1: Homebrew (Recommended)**
```bash
# Install tmux
brew install tmux

# Verify installation
brew list tmux
tmux -V

# If still not found, check PATH
echo $PATH | grep -E "(homebrew|local)"
```

**Option 2: MacPorts**
```bash
# Install via MacPorts
sudo port install tmux

# Add to PATH if needed
echo 'export PATH="/opt/local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

**Option 3: Manual Build**
```bash
# Install dependencies
brew install libevent ncurses

# Download and compile
wget https://github.com/tmux/tmux/releases/download/3.4/tmux-3.4.tar.gz
tar xzf tmux-3.4.tar.gz
cd tmux-3.4
./configure && make
sudo make install
```

#### Problem: Outdated tmux version on macOS
```bash
# Check current version
tmux -V
# Output: tmux 2.1 (too old)

# Cause: System tmux is old, need newer version
```

**Solution:**
```bash
# Remove old version (if manually installed)
sudo rm /usr/local/bin/tmux

# Install latest with Homebrew
brew install tmux

# Verify new version
tmux -V
# Expected: tmux 3.4 or newer
```

### Linux Installation Problems

#### Problem: Permission denied during installation
```bash
# Symptom
$ sudo apt install tmux
E: Could not get lock /var/lib/dpkg/lock

# Cause: Another package manager running
```

**Solution:**
```bash
# Find and kill package manager processes
sudo ps aux | grep -E "(apt|dpkg)"
sudo pkill -f apt
sudo pkill -f dpkg

# Remove lock files
sudo rm /var/lib/dpkg/lock
sudo rm /var/cache/apt/archives/lock

# Try installation again
sudo apt update
sudo apt install tmux
```

#### Problem: tmux version too old on Ubuntu LTS
```bash
# Check version
tmux -V
# Output: tmux 2.6

# Cause: Ubuntu repositories have old versions
```

**Solution:**
```bash
# Add PPA for newer tmux (Ubuntu)
sudo add-apt-repository ppa:pi-rho/dev
sudo apt update
sudo apt install tmux

# Or build from source
sudo apt build-dep tmux
wget https://github.com/tmux/tmux/releases/download/3.4/tmux-3.4.tar.gz
tar xzf tmux-3.4.tar.gz
cd tmux-3.4
./configure
make
sudo make install
```

### Windows (WSL) Installation Problems

#### Problem: tmux not working in WSL
```bash
# Symptom
$ tmux
tmux: need UTF-8 locale (C) but have ANSI_X3.4-1968

# Cause: Locale not properly configured
```

**Solution:**
```bash
# Set locale in WSL
sudo locale-gen en_US.UTF-8
sudo update-locale LANG=en_US.UTF-8

# Add to shell profile
echo 'export LANG=en_US.UTF-8' >> ~/.bashrc
echo 'export LC_ALL=en_US.UTF-8' >> ~/.bashrc
source ~/.bashrc

# Restart WSL or run:
tmux new -s test
```

#### Problem: Mouse not working in WSL
```bash
# Symptom: Mouse clicks not registered in tmux

# Cause: Windows terminal or WSL mouse handling
```

**Solution:**
```bash
# Add to ~/.tmux.conf
set -g mouse on

# In Windows Terminal settings, ensure:
# "mouse wheel scrolling" is enabled
# "Ctrl+Shift+C/V for copy/paste" is disabled

# Restart tmux
tmux kill-server
tmux new
```

---

##  Configuration Errors

### Problem: Configuration file not loading
```bash
# Symptom: Custom settings not applied

# Test configuration
tmux source-file ~/.tmux.conf
# Output: /home/user/.tmux.conf: no such file or directory
```

**Solutions:**

**Check file location:**
```bash
# Find tmux config file
find ~ -name ".tmux.conf" -type f 2>/dev/null

# List possible locations
ls -la ~/.tmux.conf
ls -la ~/.config/tmux/tmux.conf
ls -la /etc/tmux.conf
```

**Create config if missing:**
```bash
# Create default config
touch ~/.tmux.conf

# Add basic content
cat > ~/.tmux.conf << 'EOF'
# Basic tmux configuration
set -g base-index 1
setw -g pane-base-index 1
set -g mouse on
set -g default-terminal "screen-256color"
EOF

# Reload configuration
tmux source-file ~/.tmux.conf
```

### Problem: Syntax errors in configuration
```bash
# Symptom
tmux source-file ~/.tmux.conf
/home/user/.tmux.conf: line 15: syntax error

# Cause: Invalid syntax in config file
```

**Debugging Process:**

**1. Check syntax line by line:**
```bash
# Comment out sections to isolate error
sed -i 's/^/#/' ~/.tmux.conf

# Uncomment sections one by one and test
tmux source-file ~/.tmux.conf
```

**2. Common syntax errors:**
```bash
# WRONG - Missing quotes
set -g status-right #H:#M

# CORRECT - With quotes
set -g status-right "#H:#M"

# WRONG - Invalid option
set -g invalid-option value

# CORRECT - Valid option
set -g status-bg colour240

# WRONG - Missing arguments
bind split-window

# CORRECT - With arguments
bind | split-window -h
```

**3. Validate configuration:**
```bash
# Test config without starting tmux
tmux start-server \; source-file ~/.tmux.conf

# Check for specific errors
tmux source-file ~/.tmux.conf 2>&1 | grep -i error
```

### Problem: Key bindings not working
```bash
# Symptom: Custom key bindings have no effect

# Debug key bindings
```

**Solutions:**

**Check current bindings:**
```bash
# List all key bindings
tmux list-keys

# Check specific key
tmux list-keys | grep -E "(prefix|C-b)"

# Show prefix key
tmux show-options -g prefix
```

**Common key binding issues:**
```bash
# WRONG - Using wrong prefix
bind C-t new-window  # Won't work if prefix is C-b

# CORRECT - Either use correct prefix or -n flag
bind -n C-t new-window  # No prefix needed

# WRONG - Conflicting with system
bind C-c new-window  # Ctrl+C is interrupt

# CORRECT - Use non-conflicting keys
bind C-t new-window
```

**Reset key bindings:**
```bash
# Unbind all keys and reload defaults
tmux unbind -a
tmux source-file ~/.tmux.conf

# Or restart tmux completely
tmux kill-server
tmux new
```

---

## < Color & Display Problems

### Problem: Colors not displaying correctly
```bash
# Symptom: Weird colors, no colors, or incorrect colors

# Check color support
```

**Diagnosis:**
```bash
# Check terminal color support
tput colors
# Expected: 256

# Check TERM variable
echo $TERM
# Expected: screen-256color or xterm-256color

# Check tmux terminal
tmux display-message -p '#{terminal-colors}'
```

**Solutions:**

**1. Set correct terminal:**
```bash
# Add to ~/.tmux.conf
set -g default-terminal "screen-256color"
set -ga terminal-overrides ",xterm-256color:Tc"

# Also add to ~/.bashrc or ~/.zshrc
export TERM="screen-256color"

# Restart tmux
tmux kill-server
tmux new
```

**2. Test colors:**
```bash
# Create color test script
cat > ~/tmux-color-test.sh << 'EOF'
#!/bin/bash
for i in {0..255}; do
    printf "\x1b[48;5;%sm%3d\e[0m " "$i" "$i"
    if (( i == 15 )) || (( i > 15 )) && (( (i-15) % 6 == 0 )); then
        printf "\n"
    fi
done
EOF

chmod +x ~/tmux-color-test.sh
./tmux-color-test.sh
```

**3. Fix terminal-specific issues:**
```bash
# For iTerm2
# Preferences > Profiles > Terminal > Report Terminal Type: xterm-256color

# For Terminal.app
# Preferences > Profiles > Advanced > Terminal: xterm-256color

# For gnome-terminal
# Edit > Profile Preferences > Colors > Built-in schemes: XT256
```

### Problem: Status bar formatting issues
```bash
# Symptom: Status bar looks wrong, missing elements, garbled text

# Check status configuration
```

**Diagnosis:**
```bash
# Show current status settings
tmux show-options -g status
tmux show-options -g status-left
tmux show-options -g status-right

# Show status format
tmux show-options -g status-format
```

**Common Status Bar Issues:**

**1. Incorrect formatting codes:**
```bash
# WRONG - Wrong bracket placement
set -g status-left "[#S]"

# CORRECT - Proper tmux formatting
set -g status-left "#S"

# WRONG - Invalid color codes
set -g status-bg color256

# CORRECT - Valid tmux color names
set -g status-bg colour256
```

**2. Status bar too wide/narrow:**
```bash
# Adjust status bar lengths
set -g status-left-length 30
set -g status-right-length 50

# Check available width
tmux display-message -p '#{status-left-style}'
```

**3. Missing Unicode characters:**
```bash
# Ensure UTF-8 support
set -g status-utf8 on  # tmux < 2.2
set -g mouse utf8 on   # tmux 2.2+

# Test Unicode support
printf '\xe2\x99\xa5\n'  # Should show e
```

---

## = Clipboard Issues

### Problem: Copy-paste not working (macOS)
```bash
# Symptom: Can't copy from tmux to system clipboard

# Check clipboard integration
```

**Solutions:**

**1. Install reattach-to-user-namespace:**
```bash
# Install via Homebrew
brew install reattach-to-user-namespace

# Add to ~/.tmux.conf
set -g default-command "reattach-to-user-namespace -l bash"

# Configure copy mode
setw -g mode-keys vi
bind-key -T copy-mode-vi 'v' send -X begin-selection
bind-key -T copy-mode-vi 'y' send -X copy-pipe-and-cancel "reattach-to-user-namespace pbcopy"
```

**2. Use tmux-yank plugin:**
```bash
# Install TPM (Tmux Plugin Manager)
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm

# Add to ~/.tmux.conf
set -g @plugin 'tmux-plugins/tmux-yank'

# Install plugin
prefix + I

# Reload tmux
tmux source-file ~/.tmux.conf
```

**3. Manual clipboard access:**
```bash
# Copy to clipboard manually
tmux capture-pane -p | pbcopy

# Paste from clipboard
pbpaste | tmux load-buffer -

# Create aliases in ~/.bashrc or ~/.zshrc
alias tmux-copy="tmux capture-pane -p | pbcopy"
alias tmux-paste="pbpaste | tmux load-buffer -"
```

### Problem: Copy-paste not working (Linux)
```bash
# Symptom: Can't copy to/from system clipboard

# Check clipboard tools
```

**Diagnosis:**
```bash
# Check if xclip is installed
which xclip

# Check if xsel is installed
which xsel

# Test clipboard
echo "test" | xclip -selection clipboard
xclip -selection clipboard -o
```

**Solutions:**

**1. Install xclip:**
```bash
# Ubuntu/Debian
sudo apt install xclip

# Fedora/CentOS
sudo dnf install xclip

# Arch Linux
sudo pacman -S xclip

# Configure tmux
bind-key -T copy-mode-vi 'y' send -X copy-pipe-and-cancel "xclip -selection clipboard"
```

**2. Use xsel alternative:**
```bash
# Install xsel
sudo apt install xsel

# Configure for xsel
bind-key -T copy-mode-vi 'y' send -X copy-pipe-and-cancel "xsel --clipboard --input"
```

**3. Wayland clipboard:**
```bash
# For Wayland systems
sudo apt install wl-clipboard

# Configure for Wayland
bind-key -T copy-mode-vi 'y' send -X copy-pipe-and-cancel "wl-copy"
```

### Problem: Copy-paste not working (Windows/WSL)
```bash
# Symptom: Can't access Windows clipboard from WSL tmux

# Check WSL clipboard integration
```

**Solutions:**

**1. Use Windows Terminal clipboard:**
```bash
# Enable Windows Terminal clipboard integration
# Settings > Actions > Copy to clipboard on selection

# Configure tmux for Windows Terminal
set -g mouse on
setw -g mode-keys vi
bind-key -T copy-mode-vi 'y' send -X copy-pipe-and-cancel "clip.exe"
```

**2. PowerShell clipboard:**
```bash
# Create clipboard script
cat > ~/clip.sh << 'EOF'
#!/bin/bash
# Convert Linux line endings to Windows
printf '%s\r\n' "$@" | /mnt/c/Windows/System32/WindowsPowerShell/v1.0/powershell.exe -command "Add-Content -path 'clipboard:' -value '$(cat)'"
EOF

chmod +x ~/clip.sh

# Configure tmux
bind-key -T copy-mode-vi 'y' send -X copy-pipe-and-cancel "~/clip.sh"
```

---

## < SSH & Remote Session Problems

### Problem: tmux session dies on SSH disconnect
```bash
# Symptom: tmux session terminates when SSH connection drops

# Cause: tmux not properly detached or server killed
```

**Solutions:**

**1. Use nohup and proper detachment:**
```bash
# Create persistent session
tmux new-session -d -s persistent

# Attach properly
ssh user@server -t "tmux attach -t persistent"

# Detach before disconnect (prefix + d)
# Don't just close SSH connection
```

**2. Configure SSH to keep connections alive:**
```bash
# Add to ~/.ssh/config
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 3
    TCPKeepAlive yes

# Or use SSH options
ssh -o ServerAliveInterval=60 -o ServerAliveCountMax=3 user@server
```

**3. Use tmux inside tmux (nested):**
```bash
# Local tmux session
tmux new -s local

# Inside local tmux, SSH to server
ssh user@server

# On server, start/attach to tmux
tmux attach -t remote

# Detach inner tmux first, then outer tmux
```

### Problem: Can't attach to existing session via SSH
```bash
# Symptom
$ tmux attach -t mysession
session not found: mysession

# But session exists in another SSH connection
```

**Diagnosis:**
```bash
# Check if tmux server is running
tmux list-sessions 2>/dev/null

# Check tmux server processes
ps aux | grep tmux

# Check server socket
ls -la /tmp/tmux-*/
```

**Solutions:**

**1. Find and connect to correct server:**
```bash
# Find tmux server sockets
find /tmp -name "tmux-*" -type d 2>/dev/null

# Connect to specific server
TMUX_TMPDIR=/tmp/tmux-1000 tmux attach -t mysession

# Or kill all servers and start fresh
tmux kill-server 2>/dev/null
tmux new -s fresh
```

**2. Fix permissions:**
```bash
# Check socket permissions
ls -la /tmp/tmux-*/default*

# Fix if needed
sudo chown $USER /tmp/tmux-*/default*
sudo chmod 700 /tmp/tmux-*/
```

**3. Use same user account:**
```bash
# Always attach as same user
ssh user@server -t "tmux attach"

# Don't use sudo unless necessary
# sudo tmux attach  # This creates separate server
```

### Problem: Display issues in SSH sessions
```bash
# Symptom: Garbled display, wrong colors, resizing issues

# Cause: TERM variable or terminal capabilities
```

**Solutions:**

**1. Set correct TERM:**
```bash
# Add to ~/.bashrc or ~/.zshrc on server
if [ "$TERM" != "screen-256color" ]; then
    export TERM="screen-256color"
fi

# Or force it in SSH command
ssh -t user@server 'TERM=screen-256color tmux attach'
```

**2. Fix terminal capabilities:**
```bash
# Add to ~/.tmux.conf on server
set -g default-terminal "screen-256color"
set -ga terminal-overrides ",xterm-256color:Tc"

# For older terminals
set -g terminal-overrides "xterm*:smcup@:rmcup@"
```

**3. Handle window resizing:**
```bash
# Add to ~/.tmux.conf
setw -g aggressive-resize on

# Manual resize refresh
prefix + Ctrl-l  # or prefix + r
```

---

## = Plugin & Extension Conflicts

### Problem: TPM (Tmux Plugin Manager) not working
```bash
# Symptom
$ tmux source-file ~/.tmux.conf
/.tmux/plugins/tpm/tpm: No such file or directory

# Cause: TPM not installed or path wrong
```

**Solutions:**

**1. Install TPM correctly:**
```bash
# Clone TPM to correct location
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm

# Verify installation
ls -la ~/.tmux/plugins/tpm/tpm

# Add to ~/.tmux.conf (must be at bottom)
# List of plugins
set -g @plugin 'tmux-plugins/tpm'
set -g @plugin 'tmux-plugins/tmux-sensible'

# Initialize TMUX plugin manager (keep this line at the very bottom of tmux.conf)
run '~/.tmux/plugins/tpm/tpm'
```

**2. Install plugins:**
```bash
# Reload tmux configuration
tmux source-file ~/.tmux.conf

# Install plugins (prefix + I)
# Or use command line
~/.tmux/plugins/tpm/bin/install_plugins
```

**3. Update plugins:**
```bash
# Update plugins (prefix + U)
# Or command line
~/.tmux/plugins/tpm/bin/update_plugins

# Clean plugins (prefix + alt + u)
~/.tmux/plugins/tpm/bin/clean_plugins
```

### Problem: Plugin conflicts
```bash
# Symptom: Strange behavior, key bindings not working, crashes

# Cause: Multiple plugins conflicting
```

**Diagnosis:**
```bash
# Check loaded plugins
tmux run-shell '~/.tmux/plugins/tpm/scripts/source_plugins.sh'

# Check for duplicate key bindings
tmux list-keys | grep -E "(plugin|custom)"
```

**Solutions:**

**1. Disable plugins one by one:**
```bash
# Comment out plugins in ~/.tmux.conf
# set -g @plugin 'tmux-plugins/tmux-resurrect'
# set -g @plugin 'tmux-plugins/tmux-continuum'

# Reload and test
tmux source-file ~/.tmux.conf
```

**2. Check plugin compatibility:**
```bash
# Check tmux version
tmux -V

# Check plugin requirements
cat ~/.tmux/plugins/*/README.md | grep -i "tmux version"
```

**3. Manual plugin installation:**
```bash
# Install plugin manually instead of via TPM
git clone https://github.com/tmux-plugins/tmux-resurrect ~/.tmux/plugins/resurrect

# Add to ~/.tmux.conf
run '~/.tmux/plugins/resurrect/resurrect.tmux'
```

### Problem: tmux-resurrect not saving/restoring
```bash
# Symptom: Sessions not restored after restart

# Cause: Wrong restore strategy or permissions
```

**Solutions:**

**1. Configure restore strategies:**
```bash
# Add to ~/.tmux.conf
set -g @resurrect-strategy-vim 'session'
set -g @resurrect-strategy-nvim 'session'
set -g @resurrect-capture-pane-contents 'on'
set -g @resurrect-save-bash-history 'on'

# For specific programs
set -g @resurrect-processes 'ssh psql mysql sqlite3'
```

**2. Check save file:**
```bash
# Check if save file exists
ls -la ~/.tmux/resurrect/

# Check save file contents
cat ~/.tmux/resurrect/last

# Manually save
tmux run-shell '~/.tmux/plugins/tmux-resurrect/scripts/save.sh'

# Manually restore
tmux run-shell '~/.tmux/plugins/tmux-resurrect/scripts/restore.sh'
```

**3. Fix permissions:**
```bash
# Ensure directory exists and is writable
mkdir -p ~/.tmux/resurrect
chmod 755 ~/.tmux/resurrect

# Check file permissions
ls -la ~/.tmux/resurrect/last
```

---

##  Performance Issues

### Problem: tmux is slow or laggy
```bash
# Symptom: Delayed response, slow scrolling, laggy commands

# Cause: High history limit, frequent updates, complex status bar
```

**Diagnosis:**
```bash
# Check tmux process
ps aux | grep tmux

# Check memory usage
top -p $(pgrep tmux)

# Check configuration complexity
wc -l ~/.tmux.conf
```

**Solutions:**

**1. Reduce history limit:**
```bash
# Check current history limit
tmux show-options -g history-limit

# Reduce if too high
set -g history-limit 5000  # Default is 2000

# Clear existing history
tmux clear-history
```

**2. Optimize status bar updates:**
```bash
# Reduce update frequency
set -g status-interval 5  # Default is 1 second

# Simplify status bar
set -g status-left "#S"
set -g status-right "%H:%M"

# Remove complex commands from status
# set -g status-right "#(weather.sh)"  # Slow
```

**3. Disable expensive features:**
```bash
# Disable automatic window renaming
setw -g automatic-rename off

# Disable activity monitoring
set -g monitor-activity off

# Reduce buffer limit
set -s buffer-limit 20
```

### Problem: High memory usage
```bash
# Symptom: tmux using lots of RAM

# Cause: Large history, many buffers, many sessions
```

**Solutions:**

**1. Clean up buffers:**
```bash
# List all buffers
tmux list-buffers

# Delete old buffers
tmux delete-buffer -b 1
tmux delete-buffer -b 2

# Clear all buffers
for i in $(tmux list-buffers | cut -d: -f1); do
    tmux delete-buffer -b $i
done
```

**2. Limit buffer size:**
```bash
# Set buffer limit
set -s buffer-limit 10

# Set history limit per pane
set -g history-limit 2000

# Clean up old sessions
tmux list-sessions
tmux kill-session -t old-session
```

**3. Monitor memory usage:**
```bash
# Create memory monitor
cat > ~/tmux-memory.sh << 'EOF'
#!/bin/bash
tmux_pid=$(pgrep tmux)
if [ -n "$tmux_pid" ]; then
    ps -p $tmux_pid -o pid,vsz,rss,comm
    echo "Buffers: $(tmux list-buffers | wc -l)"
    echo "Sessions: $(tmux list-sessions | wc -l)"
fi
EOF

chmod +x ~/tmux-memory.sh
./tmux-memory.sh
```

---

## =' Version Compatibility

### Problem: Command not available in older tmux
```bash
# Symptom
$ tmux display-menu
unknown command: display-menu

# Cause: Command doesn't exist in tmux version
```

**Diagnosis:**
```bash
# Check tmux version
tmux -V

# Check if command exists in this version
tmux list-commands | grep display-menu
```

**Solutions:**

**1. Check command availability:**
```bash
# List all available commands
tmux list-commands

# Check specific command
tmux list-commands | grep -E "(popup|display-menu)"
```

**2. Version-specific alternatives:**
```bash
# For tmux < 3.0 (no display-menu)
# Use command-prompt instead
bind-key x command-prompt -p "Menu:" "send-keys '%%'"

# For tmux < 2.4 (no popup windows)
# Use new-window instead
bind-key p new-window "htop"
```

**3. Upgrade tmux:**
```bash
# On macOS
brew upgrade tmux

# On Ubuntu
sudo add-apt-repository ppa:pi-rho/dev
sudo apt update
sudo apt install tmux

# Build from source
wget https://github.com/tmux/tmux/releases/download/3.4/tmux-3.4.tar.gz
tar xzf tmux-3.4.tar.gz
cd tmux-3.4
./configure && make
sudo make install
```

### Problem: Configuration syntax changes between versions
```bash
# Symptom: Configuration works on one system but not another

# Cause: Different tmux versions have different syntax
```

**Common Version Differences:**

**1. Key binding syntax (tmux 2.4+):**
```bash
# Old syntax (tmux < 2.4)
bind-key -t vi-copy 'v' begin-selection
bind-key -t vi-copy 'y' copy-selection

# New syntax (tmux 2.4+)
bind-key -T copy-mode-vi 'v' send -X begin-selection
bind-key -T copy-mode-vi 'y' send -X copy-pipe-and-cancel "pbcopy"
```

**2. Shell command syntax:**
```bash
# Old syntax
set -g default-command "reattach-to-user-namespace -l bash"

# New syntax
set -g default-command "reattach-to-user-namespace -l $SHELL"
```

**3. Status format:**
```bash
# tmux < 1.9
set -g window-status-format "#I:#W"

# tmux 1.9+
set -g window-status-format " #I:#W "
```

**Version-compatible configuration:**
```bash
# Add version checks to ~/.tmux.conf
if-shell "tmux -V | grep -q 'tmux 2\.[0-3]'" \
    "bind-key -t vi-copy 'v' begin-selection; bind-key -t vi-copy 'y' copy-selection" \
    "bind-key -T copy-mode-vi 'v' send -X begin-selection; bind-key -T copy-mode-vi 'y' send -X copy-pipe-and-cancel 'pbcopy'"

# Or use separate config files
if-shell "test -f ~/.tmux-$(tmux -V | cut -d' ' -f2).conf" \
    "source-file ~/.tmux-$(tmux -V | cut -d' ' -f2).conf"
```

---

## =
 Error Message Decoder

| Error Message | Cause | Solution |
|--------------|-------|----------|
| `session not found` | Session doesn't exist or wrong name | Use `tmux ls` to list sessions |
| `can't find session` | Session detached or server restarted | Check `tmux ls` and recreate if needed |
| `no such file or directory` | Config file path wrong | Verify config file exists at path |
| `syntax error` | Invalid config syntax | Check line numbers in error |
| `unknown command` | Tmux version too old | Upgrade tmux or use alternative |
| `duplicate session` | Session name already exists | Use different name or kill existing |
| `can't create socket` | Permission issues | Check /tmp permissions and user |
| `need UTF-8 locale` | Locale configuration wrong | Set `export LANG=en_US.UTF-8` |
| `invalid option` | Wrong option name or syntax | Check `tmux list-options` |
| `pane is dead` | Pane process terminated | Restart session or recreate pane |
| `window is dead` | All panes in window terminated | Recreate window or session |
| `server not found` | No tmux server running | Start new session or attach |

---

## = Debugging Techniques

### 1. Verbose Mode
```bash
# Start tmux with verbose output
tmux -vvv new-session -s debug

# Check tmux server logs
tmux server-info

# Show detailed session information
tmux display-message -p "#{session_name} #{window_index} #{pane_index}"
```

### 2. Test Configuration
```bash
# Test config without starting session
tmux start-server \; source-file ~/.tmux.conf

# Test specific command
tmux new-session -d \; source-file ~/.tmux.conf \; attach

# Show all options
tmux show-options -g
tmux show-window-options -g
```

### 3. Isolate Problems
```bash
# Minimal config test
cat > ~/.tmux.conf.minimal << 'EOF'
set -g base-index 1
set -g mouse on
EOF

# Test with minimal config
tmux -f ~/.tmux.conf.minimal new

# Gradually add options
```

### 4. Monitor tmux Behavior
```bash
# Monitor tmux processes
watch -n 1 "ps aux | grep tmux"

# Monitor socket files
watch -n 1 "ls -la /tmp/tmux-*/"

# Monitor session changes
tmux display-message -p "#{session_name} #{window_flags}" | watch -n 1 cat
```

---

## = Emergency Recovery

### 1. Complete Reset
```bash
# Kill all tmux sessions
tmux kill-server

# Remove all tmux files
rm -rf ~/.tmux*
rm -rf /tmp/tmux-*

# Start fresh
tmux new -s fresh
```

### 2. Backup and Restore Configuration
```bash
# Backup current config
cp ~/.tmux.conf ~/.tmux.conf.backup

# Reset to defaults
rm ~/.tmux.conf
tmux kill-server

# Restore if needed
cp ~/.tmux.conf.backup ~/.tmux.conf
tmux source-file ~/.tmux.conf
```

### 3. Safe Mode
```bash
# Start with no config
tmux -f /dev/null new

# Or with minimal config
echo "set -g mouse on" > ~/.tmux.safe
tmux -f ~/.tmux.safe new
```

---

## = Getting Help

### Command Line Help
```bash
# Show all commands
tmux list-commands

# Show all options
tmux list-options

# Show manual
man tmux
```

### Community Resources
- **tmux GitHub**: https://github.com/tmux/tmux
- **tmux FAQ**: https://github.com/tmux/tmux/wiki/FAQ
- **Stack Overflow**: Search for `[tmux]` tag
- **r/tmux**: Reddit community

### Creating Bug Reports
```bash
# Include this information in bug reports:
echo "Tmux Version: $(tmux -V)"
echo "OS: $(uname -a)"
echo "Shell: $SHELL"
echo "Terminal: $TERM"
echo "Config: $(wc -l ~/.tmux.conf) lines"
```

---

**Keep this troubleshooting guide handy for solving any tmux problems!** ='
