# Lesson 22: IDE Integration

**Module:** Module 5 - Integration Patterns & Professional Workflows
**Lesson Duration:** 25-30 minutes
**Skill Level:** Advanced

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Integrate tmux with VSCode, Neovim, and IntelliJ IDEA
- Create seamless workflows between IDE and terminal
- Set up debugging environments that span IDE and tmux
- Use tmux as a terminal replacement while maintaining IDE benefits
- Implement professional development layouts that maximize productivity

---

## Overview

IDE integration with tmux transforms your development workflow from fragmented to cohesive. Instead of constantly switching between your IDE and external terminals, you'll create a unified environment where your code editor and terminal work together harmoniously.

Modern development involves juggling multiple contexts: writing code, running tests, monitoring servers, debugging, and managing version control. When your IDE and terminal are isolated, context switching becomes expensive and disruptive. By integrating tmux with your preferred IDE, you create persistent workspaces that maintain state across disconnections, allow for complex multi-monitor setups, and enable powerful automation.

**Why This Matters:**

Professional developers know that context switching is the enemy of flow state. Research shows it can take up to 25 minutes to regain deep focus after an interruption. When your IDE and terminal are properly integrated, you stay in flow longer, make fewer mistakes, and ship higher quality code faster. This integration becomes a force multiplier for your productivity, especially in complex development scenarios involving microservices, remote development, or collaborative coding.

---

## Core Concepts

### The IDE-Tmux Integration Spectrum

**Level 1: Basic Terminal Integration**
- Use tmux as your IDE's integrated terminal
- Maintain tmux sessions while working in IDE
- Switch between IDE GUI and tmux CLI workflows

**Level 2: Complementary Workflows**
- IDE for code editing, tmux for execution/monitoring
- Side-by-side workflows on multiple monitors
- Shared project state between IDE and tmux

**Level 3: Unified Development Environment**
- IDE and tmux as two views of the same workspace
- Automated session management from IDE
- Seamless command execution from IDE to tmux

### Session Management Strategies

**IDE-First Approach:**
- IDE manages project structure
- tmux provides persistent terminal context
- IDE launches tmux sessions automatically

**Tmux-First Approach:**
- tmux manages entire development environment
- IDE connects to existing tmux sessions
- tmux automation sets up IDE workspaces

**Hybrid Approach:**
- Both IDE and tmux maintain independent context
- Synchronization through scripts and automation
- Flexible switching between paradigms

---

## Command Reference

### VSCode Integration Commands

**Launch VSCode from tmux:**
```bash
# Open current directory in VSCode
code .

# Open specific file/folder
code path/to/file.js
code path/to/folder

# Open in new window
code -n .

# Open with specific workspace
code my-project.code-workspace
```

**VSCode Terminal Integration:**
```bash
# Set default shell to tmux
# In VSCode settings.json:
{
  "terminal.integrated.defaultProfile.linux": "tmux",
  "terminal.integrated.defaultProfile.osx": "tmux"
}

# Or launch tmux in VSCode terminal
tmux new-session -A -s vscode-session
```

### Neovim Integration Commands

**Neovim as tmux client:**
```bash
# Attach Neovim to existing tmux session
nvim --server $TMUX

# Open Neovim in new tmux window
tmux new-window -n editor "nvim"

# Share clipboard between Neovim and tmux
# In ~/.tmux.conf:
set -g mouse on
set -g set-clipboard on
```

**Navigation between Neovim and tmux:**
```bash
# In Neovim, navigate to tmux pane
:TSNavigate

# From tmux, focus Neovim window
tmux select-window -t editor

# Smart switching (requires plugin)
# Seamless navigation between splits and panes
```

### IntelliJ IDEA Integration

**IDEA Terminal Configuration:**
```bash
# Set tmux as default shell in IDEA
# Settings � Tools � Terminal � Shell path: /bin/tmux

# Launch IDEA with specific tmux session
idea.sh --project $PWD &
tmux new-session -A -s idea-terminal
```

**Remote Development Integration:**
```bash
# SSH with tmux forwarding
ssh -t user@server "tmux new -A -s remote-dev"

# IDEA Gateway + tmux
# Connect IDEA to remote server
# Use tmux for terminal operations on remote
```

---

## Practical Examples

### Example 1: VSCode + Tmux Multi-Window Development

**Scenario:** You're developing a React application and want VSCode for editing while using tmux for running servers, tests, and monitoring.

**Solution:**
```bash
# Step 1: Create tmux session for the project
tmux new-session -s react-app -n servers

# Step 2: Set up server monitoring window
tmux split-window -h -p 30
# Left pane: Package scripts
# Right pane: Development server
tmux send-keys -t 0 "npm run dev" C-m
tmux send-keys -t 1 "npm run test:watch" C-m

# Step 3: Create additional windows
tmux new-window -n git
tmux new-window -n database
tmux send-keys -t database "mongosh" C-m

# Step 4: Create monitoring window
tmux new-window -n monitor
tmux split-window -h
tmux send-keys -t 0 "htop" C-m
tmux send-keys -t 1 "npm run logs" C-m

# Step 5: Open VSCode in current directory
code .

# Step 6: Switch back to tmux for terminal operations
tmux attach -t react-app
```

**Expected Result:**
You have VSCode open for coding with a complete tmux workspace running in the background. You can access servers, tests, git, and monitoring through tmux while editing in VSCode.

**Explanation:**
This setup gives you the best of both worlds - VSCode's powerful editing features and tmux's persistent terminal environment. If your VSCode crashes or you need to restart, all your terminal processes keep running.

---

### Example 2: Neovim + Tmux Seamless Navigation

**Scenario:** You want to use Neovim as your primary editor with tmux, switching seamlessly between code and terminal.

**Solution:**
```bash
# Step 1: Install required plugins
# In Neovim (using vim-plug):
Plug 'christoomey/vim-tmux-navigator'
Plug 'preservim/vimux'

# Step 2: Configure .tmux.conf for seamless navigation
echo '
# Smart pane switching with awareness of vim splits
is_vim="ps -o state= -o comm= -t #{pane_tty} | grep -iqE '\''^[^TXZ ]+ +(\\S+\\/)?g?(view|n?vim?x?)(diff)?$'\''"
bind-key -n C-h if-shell "$is_vim" "send-keys C-h" "select-pane -L"
bind-key -n C-j if-shell "$is_vim" "send-keys C-j" "select-pane -D"
bind-key -n C-k if-shell "$is_vim" "send-keys C-k" "select-pane -U"
bind-key -n C-l if-shell "$is_vim" "send-keys C-l" "select-pane -R"
' >> ~/.tmux.conf

# Step 3: Create development session
tmux new-session -s nvim-dev -n code

# Step 4: Start Neovim in left pane
tmux send-keys "nvim" C-m

# Step 5: Split for terminal
tmux split-window -h -p 30

# Step 6: Configure Neovim for tmux integration
# Add to init.vim:
echo "
\" Navigate between vim and tmux splits
let g:tmux_navigator_no_mappings = 1
noremap <silent> <C-h> :<C-U>TmuxNavigateLeft<cr>
noremap <silent> <C-j> :<C-U>TmuxNavigateDown<cr>
noremap <silent> <C-k> :<C-U>TmuxNavigateUp<cr>
noremap <silent> <C-l> :<C-U>TmuxNavigateRight<cr>

\" Run commands in tmux from vim
nnoremap <leader>r :VimuxRunCommand<space>
nnoremap <leader>rs :VimuxRunLastCommand<cr>
" >> ~/.config/nvim/init.vim
```

**Expected Result:**
You can now use Ctrl+H/J/K/L to navigate seamlessly between Neovim splits and tmux panes. The boundary between editor and terminal disappears.

**Explanation:**
The vim-tmux-navigator plugin detects whether you're in a vim split or tmux pane and routes navigation commands appropriately. This creates a unified workspace experience where you don't have to think about which tool you're using.

---

### Example 3: IntelliJ IDEA + Tmux Remote Development

**Scenario:** You're developing on a remote server using IntelliJ IDEA Gateway and want to maintain terminal sessions for server operations.

**Solution:**
```bash
# Step 1: SSH to remote server with session management
ssh -D 1080 user@remote-server

# Step 2: Create persistent tmux session on remote
tmux new-session -s remote-dev -n terminal

# Step 3: Set up development environment
tmux split-window -h
# Left: Regular terminal
# Right: Application logs

tmux send-keys -t 1 "tail -f /var/log/app.log" C-m

# Step 4: Create additional windows
tmux new-window -n "build"
tmux new-window -n "deploy"
tmux new-window -n "monitor"

# Step 5: Disconnect and connect via IDEA Gateway
# On local machine:
# Configure IDEA Gateway to connect to remote-server
# Set tmux as default terminal in IDEA settings

# Step 6: In IDEA, open terminal - it will use tmux
# You'll see your existing session with all windows intact
```

**Expected Result:**
You have IntelliJ IDEA running locally, connected to the remote server, with full access to your persistent tmux session on the remote machine.

**Explanation:**
This setup is perfect for remote development. Your IDE handles code editing with its rich features, while tmux provides persistent terminal context on the remote server. You can disconnect and reconnect without losing any running processes.

---

### Example 4: Multi-Monitor Professional Setup

**Scenario:** You have a multi-monitor setup and want to optimize your workspace with IDE on one monitor and tmux dashboard on another.

**Solution:**
```bash
# Step 1: Create comprehensive tmux session
tmux new-session -s workspace -n main

# Step 2: Set up main monitor (left) - Code
tmux send-keys "code . &" C-m
# This opens VSCode on your primary monitor

# Step 3: Create monitoring window
tmux new-window -n monitor
tmux split-window -h
tmux split-window -v -t 0
tmux split-window -v -t 2

# Configure quadrants:
tmux send-keys -t 0 "npm run dev" C-m     # Top-left: Dev server
tmux send-keys -t 1 "npm run test" C-m    # Top-right: Tests
tmux send-keys -t 2 "npm run lint" C-m    # Bottom-left: Linting
tmux send-keys -t 3 "htop" C-m            # Bottom-right: System monitor

# Step 4: Create git operations window
tmux new-window -n git
tmux send-keys "git status" C-m

# Step 5: Create database window
tmux new-window -n database
tmux send-keys "docker-compose up -d postgres" C-m
tmux send-keys "sleep 3" C-m
tmux send-keys "docker exec -it postgres psql" C-m

# Step 6: Detach and move tmux to second monitor
tmux detach

# On second monitor, run:
tmux attach -t workspace
```

**Expected Result:**
Your primary monitor shows VSCode for coding, while your secondary monitor displays a comprehensive tmux dashboard with server status, tests, system monitoring, and database access.

**Explanation:**
This professional setup maximizes screen real estate and maintains context separation. You can focus on coding in your IDE while keeping an eye on all system processes and services without switching applications.

---

### Example 5: Automated Development Environment Setup

**Scenario:** You want a one-command setup that launches your preferred IDE and configures tmux perfectly for your project.

**Solution:**
```bash
# Create a script called dev-setup.sh
cat > dev-setup.sh << 'EOF'
#!/bin/bash

PROJECT_NAME=$(basename "$PWD")
IDE=${1:-vscode}  # Default to vscode, accepts nvim, idea

echo "=� Setting up development environment for $PROJECT_NAME..."

# Create tmux session
tmux new-session -d -s "$PROJECT_NAME" -n editor

# Configure based on IDE choice
case $IDE in
  "vscode")
    echo "=� Setting up VSCode integration..."
    tmux send-keys -t "$PROJECT_NAME:editor" "code ." C-m
    tmux split-window -h -t "$PROJECT_NAME:editor" -p 30
    ;;

  "nvim")
    echo "=� Setting up Neovim integration..."
    tmux send-keys -t "$PROJECT_NAME:editor" "nvim" C-m
    tmux split-window -h -t "$PROJECT_NAME:editor" -p 30
    ;;

  "idea")
    echo "=� Setting up IntelliJ integration..."
    tmux send-keys -t "$PROJECT_NAME:editor" "idea.sh . &" C-m
    tmux split-window -h -t "$PROJECT_NAME:editor" -p 30
    ;;
esac

# Create additional windows
echo "=' Creating development windows..."

# Server window
tmux new-window -t "$PROJECT_NAME" -n server
if [ -f "package.json" ]; then
    tmux send-keys -t "$PROJECT_NAME:server" "npm run dev" C-m
elif [ -f "docker-compose.yml" ]; then
    tmux send-keys -t "$PROJECT_NAME:server" "docker-compose up" C-m
fi

# Testing window
tmux new-window -t "$PROJECT_NAME" -n test
if [ -f "package.json" ]; then
    tmux send-keys -t "$PROJECT_NAME:test" "npm run test:watch" C-m
fi

# Git window
tmux new-window -t "$PROJECT_NAME" -n git
tmux send-keys -t "$PROJECT_NAME:git" "lazygit" C-m 2>/dev/null || tmux send-keys -t "$PROJECT_NAME:git" "git status" C-m

# Database window (if applicable)
if [ -f "database.yml" ] || [ -f ".env" ]; then
    tmux new-window -t "$PROJECT_NAME" -n database
    tmux send-keys -t "$PROJECT_NAME:database" "echo 'Database commands ready'" C-m
fi

# Attach to session
tmux select-window -t "$PROJECT_NAME:editor"
tmux attach -t "$PROJECT_NAME"

echo " Development environment ready!"
EOF

chmod +x dev-setup.sh

# Usage examples:
./dev-setup.sh vscode    # Sets up with VSCode
./dev-setup.sh nvim      # Sets up with Neovim
./dev-setup.sh idea      # Sets up with IntelliJ
```

**Expected Result:**
Running `./dev-setup.sh vscode` automatically:
1. Creates a named tmux session for your project
2. Launches VSCode
3. Sets up server, test, git, and database windows
4. Attaches you to the development environment

**Explanation:**
This automation script creates a consistent, professional development environment in seconds. It adapts to your project structure (Node.js vs Docker projects) and IDE preferences, ensuring you can start working immediately without manual setup.

---

## Hands-On Exercises

### Exercise 1: VSCode Integration Setup
**Difficulty:** Medium

**Task:**
Set up a complete VSCode + tmux development environment with automated workspace creation.

**Steps:**
1. Create a new directory for a test project
2. Write a script that creates a tmux session with multiple windows
3. Configure VSCode to use tmux as its integrated terminal
4. Test the integration by opening VSCode and accessing tmux windows
5. Verify that tmux sessions persist when VSCode is closed

**Success Criteria:**
- [ ] Script creates named tmux session automatically
- [ ] VSCode launches and opens the project directory
- [ ] VSCode terminal uses tmux integration
- [ ] Can access all tmux windows from VSCode terminal
- [ ] tmux session persists after VSCode closes

**Solution:**
```bash
#!/bin/bash
# File: setup-vscode-tmux.sh

PROJECT_NAME=$(basename "$PWD")
echo "Setting up VSCode + tmux environment for $PROJECT_NAME"

# Create tmux session
tmux new-session -d -s "$PROJECT_NAME" -n vscode

# Create development windows
tmux new-window -t "$PROJECT_NAME" -n server
tmux new-window -t "$PROJECT_NAME" -n test
tmux new-window -t "$PROJECT_NAME" -n git

# Start VSCode
tmux send-keys -t "$PROJECT_NAME:vscode" "code . --new-window" C-m

# Attach to session
tmux attach -t "$PROJECT_NAME"
```

---

### Exercise 2: Neovim Seamless Navigation
**Difficulty:** Hard

**Task:**
Configure Neovim and tmux for seamless navigation between splits and panes.

**Steps:**
1. Install vim-tmux-navigator plugin in Neovim
2. Configure tmux for smart pane switching
3. Set up key bindings for navigation
4. Create a complex layout with both Neovim splits and tmux panes
5. Test navigation across all boundaries

**Success Criteria:**
- [ ] Ctrl+H/J/K/L works across all splits and panes
- [ ] Can navigate from Neovim to tmux and back seamlessly
- [ ] No conflicts with existing key bindings
- [ ] Navigation works in complex layouts
- [ ] Configuration is persistent across sessions

**Solution:**
```bash
# Install vim-plug if not already installed
sh -c 'curl -fLo "${XDG_DATA_HOME:-$HOME/.local/share}"/nvim/site/autoload/plug.vim --create-dirs https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim'

# Add to ~/.config/nvim/init.vim
cat >> ~/.config/nvim/init.vim << 'EOF'

call plug#begin()
Plug 'christoomey/vim-tmux-navigator'
call plug#end()

" Seamless navigation
noremap <silent> <C-h> :<C-U>TmuxNavigateLeft<cr>
noremap <silent> <C-j> :<C-U>TmuxNavigateDown<cr>
noremap <silent> <C-k> :<C-U>TmuxNavigateUp<cr>
noremap <silent> <C-l> :<C-U>TmuxNavigateRight<cr>

" Disable tmux navigator's default mappings
let g:tmux_navigator_no_mappings = 1
EOF

# Add to ~/.tmux.conf
cat >> ~/.tmux.conf << 'EOF'

# Smart pane switching with awareness of vim splits
is_vim="ps -o state= -o comm= -t '#{pane_tty}' | grep -iqE '^[^TXZ ]+ +(\S+\/)?g?(view|n?vim?x?)(diff)?$'"
bind-key -n C-h if-shell "$is_vim" "send-keys C-h" "select-pane -L"
bind-key -n C-j if-shell "$is_vim" "send-keys C-j" "select-pane -D"
bind-key -n C-k if-shell "$is_vim" "send-keys C-k" "select-pane -U"
bind-key -n C-l if-shell "$is_vim" "send-keys C-l" "select-pane -R"
bind-key -n C-\ if-shell "$is_vim" "send-keys C-\" "select-pane -l"
EOF

# Reload tmux configuration
tmux source-file ~/.tmux.conf
```

---

### Exercise 3: Multi-IDE Project Setup
**Difficulty:** Hard

**Task:**
Create a flexible development environment that can work with VSCode, Neovim, or IntelliJ based on user preference.

**Steps:**
1. Create a universal project setup script
2. Implement IDE detection and configuration
3. Set up consistent tmux windows for all IDE scenarios
4. Add IDE-specific optimizations
5. Test with all three IDEs

**Success Criteria:**
- [ ] Script supports all three IDEs (vscode, nvim, idea)
- [ ] Consistent tmux session structure across IDEs
- [ ] IDE-specific optimizations are applied
- [ ] Can switch between IDEs without losing tmux state
- [ ] Documentation explains usage for each IDE

**Solution:**
```bash
#!/bin/bash
# File: universal-dev-setup.sh

set -e

PROJECT_NAME=$(basename "$PWD")
IDE=${1:-"auto"}

# Auto-detect IDE if not specified
if [ "$IDE" = "auto" ]; then
    if command -v code &> /dev/null; then
        IDE="vscode"
    elif command -v nvim &> /dev/null; then
        IDE="nvim"
    elif [ -d "/Applications/IntelliJ IDEA.app" ] || [ -d "$HOME/Applications/IntelliJ IDEA.app" ]; then
        IDE="idea"
    else
        echo "L No supported IDE found"
        exit 1
    fi
fi

echo "=� Setting up $IDE development environment for $PROJECT_NAME..."

# Create base tmux session
tmux new-session -d -s "$PROJECT_NAME" -n main

# Configure IDE-specific setup
case $IDE in
    "vscode")
        setup_vscode
        ;;
    "nvim")
        setup_nvim
        ;;
    "idea")
        setup_idea
        ;;
esac

# Common setup for all IDEs
setup_common

echo " $IDE environment ready for $PROJECT_NAME"
tmux attach -t "$PROJECT_NAME"

setup_vscode() {
    echo "=� Configuring VSCode integration..."
    tmux send-keys -t "$PROJECT_NAME:main" "code . --new-window &" C-m
    sleep 2
    tmux send-keys -t "$PROJECT_NAME:main" "clear" C-m
}

setup_nvim() {
    echo "=� Configuring Neovim integration..."
    tmux send-keys -t "$PROJECT_NAME:main" "nvim ." C-m
}

setup_idea() {
    echo "=� Configuring IntelliJ integration..."
    if [[ "$OSTYPE" == "darwin"* ]]; then
        tmux send-keys -t "$PROJECT_NAME:main" "open -a 'IntelliJ IDEA' ." C-m
    else
        tmux send-keys -t "$PROJECT_NAME:main" "idea.sh ." C-m
    fi
    sleep 3
    tmux send-keys -t "$PROJECT_NAME:main" "clear" C-m
}

setup_common() {
    echo "=' Creating common development windows..."

    # Server window
    tmux new-window -t "$PROJECT_NAME" -n server
    if [ -f "package.json" ]; then
        tmux send-keys -t "$PROJECT_NAME:server" "echo 'Ready: npm run dev'" C-m
    fi

    # Test window
    tmux new-window -t "$PROJECT_NAME" -n test
    if [ -f "package.json" ]; then
        tmux send-keys -t "$PROJECT_NAME:test" "echo 'Ready: npm test'" C-m
    fi

    # Git window
    tmux new-window -t "$PROJECT_NAME" -n git
    tmux send-keys -t "$PROJECT_NAME:git" "git status" C-m

    # Select main window
    tmux select-window -t "$PROJECT_NAME:main"
}
```

---

## Real-World Use Cases

### Use Case 1: Full-Stack Team Development

**Scenario:** A development team uses different IDEs (VSCode, IntelliJ, Neovim) but needs consistent terminal environments for their microservices application.

**Implementation:**
```bash
# Team-wide dev environment script
#!/bin/bash
# File: team-dev-setup.sh

TEAM_PROJECT="ecommerce-platform"
SERVICES=("frontend" "backend" "payment-service" "notification-service")

# Create main session
tmux new-session -d -s "$TEAM_PROJECT" -n dashboard

# Create service windows
for service in "${SERVICES[@]}"; do
    tmux new-window -t "$TEAM_PROJECT" -n "$service"
    tmux send-keys -t "$TEAM_PROJECT:$service" "cd services/$service" C-m
    tmux send-keys -t "$TEAM_PROJECT:$service" "echo 'Service: $service ready'" C-m
done

# Monitoring window
tmux new-window -t "$TEAM_PROJECT" -n monitor
tmux split-window -h
tmux send-keys -t "$TEAM_PROJECT:monitor.0" "docker-compose ps" C-m
tmux send-keys -t "$TEAM_PROJECT:monitor.1" "echo 'Service logs ready'" C-m

echo "Team environment ready! Each developer can now:"
echo "1. Attach: tmux attach -t $TEAM_PROJECT"
echo "2. Use their preferred IDE"
echo "3. Work in their service window"
```

**Benefit:** Consistent terminal environment across the team while allowing individual IDE preferences.

---

### Use Case 2: Remote Pair Programming

**Scenario:** Two developers need to pair program remotely, one using VSCode, the other using Neovim, with shared terminal sessions.

**Implementation:**
```bash
# Host setup
tmux new-session -d -s pair-programming -n shared

# Create shared panes
tmux split-window -h
tmux split-window -v -t 0
tmux split-window -v -t 2

# Configure shared environment
tmux send-keys -t pair-programming:0 "echo 'Driver: Code here'" C-m
tmux send-keys -t pair-programming:1 "echo 'Navigator: Commands here'" C-m
tmux send-keys -t pair-programming:2 "echo 'Testing pane'" C-m
tmux send-keys -t pair-programming:3 "echo 'Documentation pane'" C-m

# Allow multiple users to attach
chmod 666 /tmp/tmux-*/default*

# Each developer can then:
# 1. SSH to the host machine
# 2. Run: tmux attach -t pair-programming
# 3. Use their preferred IDE locally
# 4. Share terminal operations through tmux
```

**Benefit:** Seamless collaboration regardless of IDE preferences, with shared terminal context.

---

### Use Case 3: Consulting Multi-Client Setup

**Scenario:** A consultant works with multiple clients, each using different development stacks and requiring different IDEs.

**Implementation:**
```bash
#!/bin/bash
# File: client-dev-env.sh

CLIENT_NAME=$1
CLIENT_TYPE=$2  # startup, enterprise, agency
IDE_TYPE=$3     # vscode, idea, nvim

create_client_environment() {
    local client_dir="$HOME/clients/$CLIENT_NAME"
    mkdir -p "$client_dir"
    cd "$client_dir"

    # Create client-specific tmux session
    tmux new-session -d -s "client-$CLIENT_NAME" -n workspace

    case $CLIENT_TYPE in
        "startup")
            setup_startup_env
            ;;
        "enterprise")
            setup_enterprise_env
            ;;
        "agency")
            setup_agency_env
            ;;
    esac

    # Launch IDE
    launch_ide

    tmux attach -t "client-$CLIENT_NAME"
}

setup_startup_env() {
    echo "=� Setting up startup environment..."
    tmux new-window -t "client-$CLIENT_NAME" -n "dev-server"
    tmux new-window -t "client-$CLIENT_NAME" -n "deploy"
    tmux new-window -t "client-$CLIENT_NAME" -n "analytics"
}

setup_enterprise_env() {
    echo "<� Setting up enterprise environment..."
    tmux new-window -t "client-$CLIENT_NAME" -n "jira"
    tmux new-window -t "client-$CLIENT_NAME" -n "vpn"
    tmux new-window -t "client-$CLIENT_NAME" -n "compliance"
}

setup_agency_env() {
    echo "<� Setting up agency environment..."
    tmux new-window -t "client-$CLIENT_NAME" -n "design"
    tmux new-window -t "client-$CLIENT_NAME" -n "preview"
    tmux new-window -t "client-$CLIENT_NAME" -n "client-demo"
}

launch_ide() {
    case $IDE_TYPE in
        "vscode")
            tmux send-keys -t "client-$CLIENT_NAME:workspace" "code ." C-m
            ;;
        "idea")
            tmux send-keys -t "client-$CLIENT_NAME:workspace" "idea ." C-m
            ;;
        "nvim")
            tmux send-keys -t "client-$CLIENT_NAME:workspace" "nvim ." C-m
            ;;
    esac
}

create_client_environment
```

**Usage:**
```bash
./client-dev-env.sh techcorp enterprise idea
./client-dev-env.sh startuphub startup vscode
./client-dev-env.sh creative-co agency nvim
```

**Benefit:** Instant, context-appropriate development environments for different client types while maintaining IDE preferences.

---

## P Pro Tips & Best Practices

### Tip 1: Use Environment-Specific Configurations

Create different tmux configurations for different IDE integrations to avoid conflicts and optimize workflows.

```bash
# ~/.tmux.conf.vscode (VSCode optimized)
set -g default-terminal "screen-256color"
set -g mouse on
set -g focus-events on  # Better integration with VSCode

# ~/.tmux.conf.nvim (Neovim optimized)
set -g default-terminal "tmux-256color"
set -ag terminal-overrides ",*256col*:Tc"
set -g focus-events on

# Load specific config
tmux -f ~/.tmux.conf.vscode new-session -s vscode-project
```

### Tip 2: Implement Session Recovery

Automate IDE and tmux session recovery after system restarts or crashes.

```bash
#!/bin/bash
# File: recover-dev-env.sh

# Find all tmux sessions
SESSIONS=$(tmux list-sessions 2>/dev/null | cut -d: -f1)

if [ -z "$SESSIONS" ]; then
    echo "No tmux sessions to recover"
    exit 0
fi

echo "Found sessions: $SESSIONS"
read -p "Recover all sessions? (y/n): " choice

if [[ $choice =~ ^[Yy]$ ]]; then
    for session in $SESSIONS; do
        if [[ $session == *"vscode"* ]]; then
            echo "Recovering VSCode session: $session"
            tmux attach -t "$session" -d
            # Additional VSCode recovery logic
        fi
    done
fi
```

### Tip 3: Synchronize Project Context

Keep IDE and tmux synchronized with the same project context and working directory.

```bash
# Function to sync current directory to tmux
sync_to_tmux() {
    local current_dir=$(pwd)
    local session_name=$(basename "$current_dir")

    # Check if session exists
    if ! tmux has-session -t "$session_name" 2>/dev/null; then
        tmux new-session -d -s "$session_name" -c "$current_dir"
    fi

    # Attach to session
    tmux attach -t "$session_name"
}

# Add to shell profile
alias dev="sync_to_tmux"
```

### Tip 4: Optimize for Multi-Monitor Setups

Use tmux sessions to organize work across multiple monitors with different IDEs.

```bash
#!/bin/bash
# File: multi-monitor-setup.sh

# Monitor 1: Primary development (VSCode)
tmux new-session -d -s "primary-dev" -n editor
tmux send-keys -t "primary-dev:editor" "code . --new-window" C-m

# Monitor 2: Terminal operations
tmux new-session -d -s "terminal-ops" -n servers
tmux split-window -h -t "terminal-ops:servers"
tmux send-keys -t "terminal-ops:servers.0" "npm run dev" C-m
tmux send-keys -t "terminal-ops:servers.1" "npm run test" C-m

# Monitor 3: Monitoring and debugging
tmux new-session -d -s "monitoring" -n dashboard
tmux split-window -v -t "monitoring:dashboard"
tmux send-keys -t "monitoring:dashboard.0" "htop" C-m
tmux send-keys -t "monitoring:dashboard.1" "docker ps" C-m

echo "Multi-monitor setup ready!"
echo "Monitor 1: tmux attach -t primary-dev"
echo "Monitor 2: tmux attach -t terminal-ops"
echo "Monitor 3: tmux attach -t monitoring"
```

### Tip 5: Create IDE-Specific Aliases

Create convenient aliases for common IDE + tmux workflows.

```bash
# Add to ~/.bashrc or ~/.zshrc

# VSCode + tmux
alias vst='tmux new-session -s $(basename $PWD) -n vscode \; send-keys "code ." C-m \; attach'

# Neovim + tmux
alias nvt='tmux new-session -s $(basename $PWD) -n nvim \; send-keys "nvim ." C-m \; attach'

# IntelliJ + tmux
alias idea='tmux new-session -s $(basename $PWD) -n idea \; send-keys "idea.sh ." C-m \; attach'

# Quick terminal without IDE
alias tt='tmux new-session -s $(basename $PWD)'

# Attach to existing or create new
alias ta='tmux attach -t $(basename $PWD) || tmux new-session -s $(basename $PWD)'
```

**Best Practices:**

-  DO: Use descriptive session names that include project and IDE context
-  DO: Implement automated session recovery for resilience
-  DO: Create IDE-specific tmux configurations to avoid conflicts
-  DO: Use environment variables to pass context between IDE and tmux
-  DO: Document your IDE-specific workflows for team consistency

- L DON'T: Mix incompatible key bindings between IDE and tmux
- L DON'T: Create sessions that depend on specific IDE instances
- L DON'T: Forget to handle IDE startup delays in automation scripts
- L DON'T: Use the same session name across different projects
- L DON'T: Ignore platform differences when sharing configurations

---

## Common Pitfalls & Troubleshooting

### Pitfall 1: Key Binding Conflicts

**Symptom:** Ctrl+ keys work in IDE but not in tmux, or vice versa.

**Cause:** IDE and tmux are both trying to handle the same key combinations.

**Solution:**
```bash
# Check current key bindings
tmux list-keys | grep C-

# Rebind conflicting keys in tmux
unbind C-b
set -g prefix C-a
bind C-a send-prefix

# Or disable IDE integration for specific keys
# In VSCode settings.json:
{
  "terminal.integrated.commandsToSkipShell": [
    "workbench.action.terminal.split",
    "workbench.action.terminal.unsplit"
  ]
}
```

---

### Pitfall 2: Terminal Integration Issues

**Symptom:** VSCode terminal doesn't properly connect to existing tmux sessions.

**Cause:** Terminal shell configuration or permissions preventing tmux session access.

**Solution:**
```bash
# Ensure tmux socket is accessible
chmod 755 /tmp/tmux-*/default

# Check VSCode terminal settings
# In settings.json:
{
  "terminal.integrated.shell.linux": "/bin/bash",
  "terminal.integrated.shellArgs.linux": ["-l"],
  "terminal.integrated.env.linux": {
    "TMUX": ""
  }
}

# Test terminal integration
echo $TMUX  # Should be empty in VSCode integrated terminal
```

---

### Pitfall 3: Performance Issues with Multiple IDEs

**Symptom:** System becomes slow when running IDE and large tmux sessions simultaneously.

**Cause:** Resource contention between IDE and tmux for memory and CPU.

**Solution:**
```bash
# Limit tmux history to reduce memory usage
set -g history-limit 5000

# Disable unused features
set -g status off
setw -g monitor-activity off

# Create performance-optimized session
tmux new-session -s "perf-test" \; \
  set-option -g history-limit 1000 \; \
  set-option -g status off

# Monitor resource usage
htop --pid=$(pgrep tmux)
```

---

### Pitfall 4: Session Corruption

**Symptom:** tmux sessions become corrupted or unresponsive after IDE crashes.

**Cause:** IDE termination doesn't properly clean up tmux connections.

**Solution:**
```bash
# Force kill unresponsive sessions
tmux kill-session -t problematic-session

# Clean up orphaned tmux servers
tmux kill-server

# Restart tmux server safely
tmux start-server

# Create session recovery script
#!/bin/bash
for session in $(tmux list-sessions 2>/dev/null | cut -d: -f1); do
    if ! tmux has-session -t "$session" 2>/dev/null; then
        echo "Session $session is corrupted, cleaning up..."
        tmux kill-session -t "$session" 2>/dev/null || true
    fi
done
```

---

### Pitfall 5: Clipboard Integration Failures

**Symptom:** Copy/paste doesn't work between IDE and tmux across different platforms.

**Cause:** Clipboard integration not properly configured or available.

**Solution:**
```bash
# Install clipboard utilities
# macOS: brew install reattach-to-user-namespace
# Linux: sudo apt-get install xclip

# Configure tmux for clipboard integration
if-shell 'test "$(uname)" = "Darwin"' \
  'set-option -g default-command "reattach-to-user-namespace -l bash"'

if-shell 'test "$(uname)" = "Linux"' \
  'bind-key -T copy-mode-vi MouseDragEnd1Pane send-keys -X copy-pipe-and-cancel "xclip -selection clipboard -i"'

# Test clipboard integration
tmux run-shell 'echo "clipboard test" | xclip -selection clipboard'
```

---

## Quick Reference

| Command | Description | Example |
|---------|-------------|---------|
| `code .` | Open VSCode in current directory | `code . --new-window` |
| `nvim .` | Open Neovim in current directory | `nvim -S Session.vim` |
| `idea .` | Open IntelliJ in current directory | `idea.sh . &` |
| `tmux new -s name -n editor` | Create IDE session | `tmux new -s webapp -n editor` |
| `tmux send-keys "cmd" C-m` | Send command to tmux | `tmux send-keys "npm run dev" C-m` |
| `tmux split-window -h -p 30` | Split with 30% width | `tmux split-window -h -p 30` |
| `tmux new-window -n name` | Create named window | `tmux new-window -n testing` |
| `tmux select-window -t name` | Switch to window | `tmux select-window -t servers` |

---

## What's Next

In the next lesson, you'll learn:
- Advanced Git workflow optimization with tmux
- Creating powerful branch management layouts
- Automated merge conflict resolution workspaces
- Multi-repository management strategies
- Git hooks integration with tmux

**Recommended Practice:**

Before moving to the next lesson, practice these tasks:
1. Set up your preferred IDE with tmux integration
2. Create automated development environment scripts
3. Test key binding configurations to avoid conflicts
4. Implement session recovery procedures
5. Practice switching between different IDE workflows

**Additional Resources:**
- VSCode Terminal documentation: https://code.visualstudio.com/docs/terminal
- Neovim + tmux integration guide: https://neovim.io/doc/user/terminal.html
- IntelliJ IDEA Terminal configuration: https://www.jetbrains.com/help/idea/terminal.html

---

**You've completed Lesson 22! You now have professional IDE integration skills that will dramatically improve your development workflow.**
