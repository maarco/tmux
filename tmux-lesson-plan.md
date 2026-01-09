# Tmux Mastery Lesson Plan

## Session 1: Core Concepts & Hierarchy

### Understanding the Structure
```
Session → Windows → Panes
```

**Session** = Project workspace
- Like opening your IDE for a specific project
- Contains multiple windows
- Persists when you disconnect

**Window** = Browser tab equivalent
- Full screen view
- Switch between different contexts
- Each window can have multiple panes

**Pane** = Split screen within window
- Multiple terminals in one view
- Each runs independent programs
- Move/resize as needed

### Hands-On Exercise 1: Create Your First Structured Session
```bash
# Create a development session
tmux new-session -s devwork

# Create windows for different purposes
tmux new-window -n "editor"     # Window 1: Code editing
tmux new-window -n "server"     # Window 2: Development server
tmux new-window -n "logs"       # Window 3: Log monitoring
tmux new-window -n "git"        # Window 4: Git operations
```

## Session 2: Window Management

### Window Operations
```bash
# Create named windows
tmux new-window -n "frontend"
tmux new-window -n "backend"

# Navigate windows
tmux select-window -t 1         # Go to window 1
tmux previous-window            # Previous window
tmux next-window               # Next window

# Rename windows
tmux rename-window "api-server"

# Move windows between sessions
tmux move-window -s source_session:1 -t target_session:
```

### Exercise 2: Multi-Project Workflow
Create sessions for different projects:
```bash
tmux new-session -s "kollabor" -d
tmux new-session -s "mentiko" -d
tmux new-session -s "webceive" -d

# Switch between projects
tmux switch-client -t kollabor
tmux switch-client -t mentiko
```

## Session 3: Pane Management & Layouts

### Pane Operations
```bash
# Split panes
tmux split-window -h           # Horizontal split (side by side)
tmux split-window -v           # Vertical split (top/bottom)

# Navigate panes
tmux select-pane -U            # Up
tmux select-pane -D            # Down
tmux select-pane -L            # Left
tmux select-pane -R            # Right

# Resize panes
tmux resize-pane -U 5          # Resize up 5 lines
tmux resize-pane -D 5          # Resize down 5 lines
tmux resize-pane -L 10         # Resize left 10 columns
tmux resize-pane -R 10         # Resize right 10 columns

# Zoom pane (full screen toggle)
tmux resize-pane -Z
```

### Common Development Layouts

**Layout 1: Editor + Terminal**
```bash
tmux split-window -h           # Split horizontally
# Left: Editor, Right: Terminal
```

**Layout 2: Code + Server + Logs**
```bash
tmux split-window -h           # Split horizontally
tmux split-window -v           # Split right pane vertically
# Left: Editor, Top-right: Server, Bottom-right: Logs
```

**Layout 3: Four-way Development**
```bash
tmux split-window -h           # Split horizontally
tmux split-window -v           # Split right vertically
tmux select-pane -L            # Go to left pane
tmux split-window -v           # Split left vertically
# Top-left: Editor, Bottom-left: Git
# Top-right: Server, Bottom-right: Logs
```

## Session 4: Automation & Scripting

### Send Commands to Panes
```bash
# Send commands to specific panes
tmux send-keys -t session:window.pane "command" Enter

# Example: Start development servers
tmux send-keys -t devwork:server "npm run dev" Enter
tmux send-keys -t devwork:logs "tail -f app.log" Enter
```

### Session Startup Script
Create `~/dev/tmux/startup-devwork.sh`:
```bash
#!/bin/bash
SESSION="devwork"

# Create session
tmux new-session -d -s $SESSION

# Window 1: Editor
tmux rename-window -t $SESSION:0 "editor"
tmux send-keys -t $SESSION:editor "cd ~/dev/myproject && code ." Enter

# Window 2: Server with split layout
tmux new-window -t $SESSION -n "server"
tmux split-window -t $SESSION:server -h
tmux send-keys -t $SESSION:server.0 "npm run dev" Enter
tmux send-keys -t $SESSION:server.1 "npm run test:watch" Enter

# Window 3: Git operations
tmux new-window -t $SESSION -n "git"
tmux send-keys -t $SESSION:git "cd ~/dev/myproject" Enter

# Attach to session
tmux attach-session -t $SESSION
```

## Session 5: Marco's Custom Shortcuts

### Your Current Aliases Integration
```bash
# Session management with shortcuts
alias tm='team-mux'             # Your team orchestration
alias tns='tmux new-session -s' # Quick named sessions
alias tsa='tmux attach-session -t' # Quick attach
alias ts='tmux switch-client -t'   # Quick switch

# Your new Ctrl shortcuts:
# Ctrl+N: Type session name + instant create
# Ctrl+P: Split pane right
# Ctrl+O: Split pane below
# Ctrl+;: Close current pane
```

### Advanced Workflow Patterns

**Pattern 1: Project Session Template**
```bash
# Create standardized project session
create_project_session() {
    local project=$1
    tmux new-session -d -s "$project"
    tmux rename-window -t "$project:0" "code"
    tmux new-window -t "$project" -n "server"
    tmux new-window -t "$project" -n "test"
    tmux new-window -t "$project" -n "git"
    tmux switch-client -t "$project"
}
```

**Pattern 2: Multi-Service Development**
```bash
# Kollabor.ai development session
kollabor_session() {
    SESSION="kollabor"
    tmux new-session -d -s $SESSION

    # Agent coordination window
    tmux rename-window -t $SESSION:0 "agents"
    tmux split-window -t $SESSION:agents -h
    tmux send-keys -t $SESSION:agents.0 "cd ~/dev/kollabor && npm run agent:coordinator" Enter
    tmux send-keys -t $SESSION:agents.1 "npm run agent:monitor" Enter

    # API window
    tmux new-window -t $SESSION -n "api"
    tmux send-keys -t $SESSION:api "cd ~/dev/kollabor && npm run dev" Enter

    # Testing window
    tmux new-window -t $SESSION -n "test"
    tmux split-window -t $SESSION:test -v
    tmux send-keys -t $SESSION:test.0 "npm run test:watch" Enter
    tmux send-keys -t $SESSION:test.1 "npm run lint:watch" Enter

    tmux attach-session -t $SESSION
}
```

## Practice Exercises

### Exercise 1: Development Environment Setup
1. Create session "practice"
2. Create 4 windows: "code", "server", "test", "deploy"
3. In "server" window, create 3 panes
4. Send different commands to each pane
5. Practice navigating between all panes and windows

### Exercise 2: Session Linking
1. Create two sessions: "frontend" and "backend"
2. Create a shared "logs" window
3. Link the logs window to both sessions
4. Practice switching between sessions while monitoring shared logs

### Exercise 3: Automation Script
1. Write a script that creates your ideal development session
2. Include automatic command execution
3. Set up your preferred layout
4. Test the script and refine

## Advanced Topics for Later

### Session Sharing & Pairing
- Multiple users connecting to same session
- Read-only session access
- Session broadcasting

### Tmux Configuration
- Custom key bindings in `.tmux.conf`
- Status bar customization
- Plugin ecosystem (tmux-plugins)

### Integration Patterns
- IDE integration with tmux
- Git workflow optimization
- CI/CD pipeline monitoring
- Log aggregation across services

## Quick Reference Card

### Essential Commands
```bash
# Sessions
tmux new-session -s name       # Create named session
tmux attach-session -t name    # Attach to session
tmux switch-client -t name     # Switch to session
tmux list-sessions             # List all sessions

# Windows
tmux new-window -n name        # Create named window
tmux select-window -t number   # Go to window number
tmux rename-window name        # Rename current window

# Panes
tmux split-window -h           # Split horizontal
tmux split-window -v           # Split vertical
tmux select-pane -U/D/L/R      # Navigate panes
tmux resize-pane -Z            # Zoom toggle

# Automation
tmux send-keys "command" Enter # Send command to pane
tmux kill-session -t name      # Kill session
```

### Marco's Shortcuts
- `Ctrl+N`: Create session from typed name
- `Ctrl+P`: Split right
- `Ctrl+O`: Split below
- `Ctrl+;`: Close pane
