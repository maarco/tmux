# Lesson 1: Understanding Tmux Hierarchy

**Module:** Module 1 - Tmux Fundamentals
**Lesson Duration:** 20-25 minutes
**Skill Level:** Beginner

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Explain the three-layer tmux hierarchy (Session � Window � Pane)
- Identify when to use sessions vs windows vs panes
- Visualize and navigate the tmux structure
- Map real-world development workflows to tmux hierarchy
- Create mental models for organizing your work in tmux

---

## Overview

Tmux operates on a three-tier hierarchy that forms the foundation of everything you'll do with the tool. Understanding this structure is absolutely critical - it's like learning the difference between files, folders, and drives before using a computer.

The hierarchy is simple but powerful:
- **Sessions** are your top-level workspaces (think: entire projects)
- **Windows** are full-screen views within a session (think: browser tabs)
- **Panes** are split sections within a window (think: split-screen terminals)

**Why This Matters:**

Without understanding this hierarchy, tmux feels chaotic and confusing. With it, tmux becomes an incredibly powerful workspace manager that lets you organize complex development environments with ease. Professional developers use this structure to manage multiple projects, monitor services, and maintain context even when disconnecting from remote servers.

This is the foundation. Master this lesson, and everything else in tmux will make sense.

---

## Core Concepts

### The Three-Layer Hierarchy

```
 TMUX SERVER

   SESSION: myproject

     WINDOW 0: editor

       PANE 0    PANE 1

         vim          terminal




     WINDOW 1: server

       PANE 0

         npm run dev





   SESSION: otherproject
     [Additional windows and panes...]



```

### Sessions: Your Project Workspaces

**Mental Model:** A session is like opening your IDE for a specific project.

- Each session is a completely isolated workspace
- Sessions persist even when you disconnect
- You can have multiple sessions running simultaneously
- Each session maintains its own set of windows and environment variables

**When to use sessions:**
- Different projects or clients
- Different roles (personal work vs company work)
- Long-running processes you need to check periodically
- Work you want to pause and resume later

### Windows: Your Context Tabs

**Mental Model:** Windows are like browser tabs - different views of your project.

- Each window takes up the full terminal screen
- Windows belong to a specific session
- You can quickly switch between windows
- Windows can be named for easy identification

**When to use windows:**
- Different contexts within a project (code, server, logs, git)
- Different parts of your application (frontend, backend, database)
- Different stages of your workflow (development, testing, deployment)

### Panes: Your Split Views

**Mental Model:** Panes are like split-screen multitasking within a single view.

- Panes divide a window into multiple visible sections
- Each pane runs its own shell/program independently
- You can have as many panes as fit on your screen
- Panes can be resized, moved, and rearranged

**When to use panes:**
- When you need to see multiple things simultaneously
- Editor + terminal side-by-side
- Code + logs + tests in one view
- Monitoring multiple services at once

---

## Command Reference

### Session Commands

**List all sessions:**
```bash
tmux list-sessions
# Shorthand
tmux ls
```

**Create a new session:**
```bash
# Create with automatic name
tmux new-session

# Create with specific name
tmux new-session -s myproject

# Create detached (in background)
tmux new-session -s myproject -d
```

**Attach to existing session:**
```bash
tmux attach-session -t myproject
# Shorthand
tmux attach -t myproject
tmux a -t myproject
```

**Switch between sessions:**
```bash
tmux switch-client -t othersession
```

### Window Commands

**Create new window:**
```bash
# Create window with automatic name
tmux new-window

# Create window with specific name
tmux new-window -n editor

# Create window and run command
tmux new-window -n server "npm run dev"
```

**List windows:**
```bash
tmux list-windows
```

**Select specific window:**
```bash
# By index
tmux select-window -t 0

# By name
tmux select-window -t editor
```

### Pane Commands

**Split panes:**
```bash
# Split horizontally (left/right)
tmux split-window -h

# Split vertically (top/bottom)
tmux split-window -v
```

**List panes:**
```bash
tmux list-panes
```

**Select pane:**
```bash
# By direction
tmux select-pane -U  # Up
tmux select-pane -D  # Down
tmux select-pane -L  # Left
tmux select-pane -R  # Right

# By index
tmux select-pane -t 0
```

---

## Practical Examples

### Example 1: Single Project Development Environment

**Scenario:** You're working on a web application and need separate spaces for coding, running the dev server, and monitoring logs.

**Solution:**
```bash
# Create a session for your project
tmux new-session -s webapp

# This creates Window 0 automatically
# Rename it to "code"
tmux rename-window -t webapp:0 "code"

# Create a window for the dev server
tmux new-window -t webapp -n "server"

# Create a window for logs
tmux new-window -t webapp -n "logs"

# Create a window for git operations
tmux new-window -t webapp -n "git"
```

**Expected Result:**
You now have a session called "webapp" with 4 windows:
- Window 0: code
- Window 1: server
- Window 2: logs
- Window 3: git

**Explanation:**
This structure lets you keep different contexts separated but instantly accessible. You can code in window 0, switch to window 1 to check the server, peek at logs in window 2, and handle git operations in window 3 - all without leaving tmux.

---

### Example 2: Multi-Project Workspace

**Scenario:** You're a freelancer managing three different client projects simultaneously.

**Solution:**
```bash
# Create sessions for each client
tmux new-session -s client-acme -d
tmux new-session -s client-globex -d
tmux new-session -s client-initech -d

# List all sessions to verify
tmux ls

# Attach to the one you want to work on
tmux attach -t client-acme

# When you want to switch to another client
# (from within tmux, use prefix key then type):
# :switch-client -t client-globex
```

**Expected Result:**
```
client-acme: 1 windows (created Sat Oct 4 11:45:23 2025)
client-globex: 1 windows (created Sat Oct 4 11:45:23 2025)
client-initech: 1 windows (created Sat Oct 4 11:45:23 2025)
```

**Explanation:**
Each session represents a completely isolated workspace. You can have different directories, different servers running, and different contexts for each client. Switch between them instantly without losing any state.

---

### Example 3: Code + Terminal Split Layout

**Scenario:** You want to edit code in vim while having a terminal available for running commands.

**Solution:**
```bash
# Start in a tmux session
tmux new-session -s coding

# Split the window horizontally (side by side)
tmux split-window -h

# Now you have two panes:
# Left pane: Start your editor
# (select left pane first)
tmux select-pane -L

# Right pane is already selected, ready for terminal commands
```

**Expected Result:**
```
,


   vim editor       terminal
   (Pane 0)         (Pane 1)

4
```

**Explanation:**
This is one of the most common development layouts. You can edit code on the left while running tests, git commands, or any other terminal operations on the right. Both are visible simultaneously.

---

### Example 4: Microservices Monitoring Dashboard

**Scenario:** You're running a microservices application with frontend, backend API, and database services that you need to monitor simultaneously.

**Solution:**
```bash
# Create session for the project
tmux new-session -s microservices

# Rename first window to "services"
tmux rename-window -t microservices:0 "services"

# Create three-pane layout
# First split horizontally
tmux split-window -h

# Then split the right pane vertically
tmux split-window -v

# Now start services in each pane
# Select top-left pane (frontend)
tmux select-pane -t 0
# Start frontend dev server here

# Select top-right pane (backend)
tmux select-pane -t 1
# Start backend API here

# Select bottom-right pane (database)
tmux select-pane -t 2
# Start database logs here
```

**Expected Result:**
```
,

   Frontend        Backend API
   localhost:      localhost:
   3000            8000

                $

                   Database
                   Logs

4
```

**Explanation:**
This layout lets you monitor all critical services at once. When something goes wrong, you can see immediately which service is having issues without switching contexts.

---

### Example 5: Full-Stack Development Workspace

**Scenario:** You need a complete development environment for a full-stack application with code editing, servers, testing, and git operations.

**Solution:**
```bash
# Create the main session
tmux new-session -s fullstack -n "code"

# Window 0: Code editing with split for quick terminal
tmux split-window -h -p 30  # 30% width for terminal

# Window 1: Frontend server
tmux new-window -n "frontend"

# Window 2: Backend server
tmux new-window -n "backend"

# Window 3: Database and logs
tmux new-window -n "database"
tmux split-window -v  # Split for logs

# Window 4: Testing
tmux new-window -n "tests"
tmux split-window -h  # Split for test output and coverage

# Window 5: Git operations
tmux new-window -n "git"

# Switch back to code window
tmux select-window -t fullstack:code
```

**Expected Result:**
A complete workspace with 6 windows:
- code: Editor (70%) + terminal (30%)
- frontend: Frontend dev server
- backend: Backend API server
- database: DB monitor + logs
- tests: Test runner + coverage
- git: Git operations

**Explanation:**
This is a production-ready development environment structure. Everything you need is organized logically and instantly accessible. You can work for hours without ever leaving tmux, and if you disconnect (SSH session drops, laptop sleeps), everything is preserved exactly as you left it.

---

### Example 6: Remote Server Management

**Scenario:** You SSH into a remote server and need to monitor logs, run commands, and edit configuration files simultaneously.

**Solution:**
```bash
# SSH into server
ssh user@server.com

# Once connected, create a tmux session
tmux new-session -s server-admin

# Create monitoring window
tmux rename-window -t 0 "monitor"

# Split into quadrants
tmux split-window -h
tmux split-window -v
tmux select-pane -t 0
tmux split-window -v

# Now you have 4 panes for different monitoring tasks
# Pane 0: top (system resources)
# Pane 1: tail -f /var/log/app.log (app logs)
# Pane 2: watch docker ps (container status)
# Pane 3: free command area
```

**Expected Result:**
```
,
   top          docker ps
   (CPU/RAM)    (watch)
<$
   app logs     terminal
   (tail -f)    (commands)
4
```

**Explanation:**
If your SSH connection drops, the tmux session keeps running on the server. When you reconnect, just run `tmux attach -t server-admin` and you're right back to where you were - logs still streaming, monitors still running.

---

## Hands-On Exercises

### Exercise 1: Create Your First Structured Session
**Difficulty:** Easy

**Task:**
Create a tmux session for a hypothetical project called "portfolio" with three windows: code, server, and git.

**Steps:**
1. Create a new session named "portfolio"
2. Rename the first window to "code"
3. Create a new window named "server"
4. Create a new window named "git"
5. List all windows to verify
6. Switch back to the "code" window

**Success Criteria:**
- [ ] Session "portfolio" exists
- [ ] Three windows exist with correct names
- [ ] You can navigate between all windows
- [ ] You're currently in the "code" window

**Solution:**
```bash
# Create session and set first window name
tmux new-session -s portfolio -n code

# Create additional windows
tmux new-window -n server
tmux new-window -n git

# List windows to verify
tmux list-windows

# Output should show:
# 0: code
# 1: server*
# 2: git

# Switch back to code window
tmux select-window -t code
```

---

### Exercise 2: Build a Split Pane Layout
**Difficulty:** Easy

**Task:**
Create a two-pane horizontal split layout, then add a third pane by splitting one of them vertically.

**Steps:**
1. Start in any tmux session or create a new one
2. Split the window horizontally (left/right)
3. Select the right pane
4. Split that pane vertically (top/bottom)
5. List all panes to verify you have 3 panes

**Success Criteria:**
- [ ] Window has 3 panes total
- [ ] One pane on the left takes up full height
- [ ] Two panes on the right stack vertically
- [ ] You can navigate between all panes

**Solution:**
```bash
# Create session if needed
tmux new-session -s practice

# Split horizontally (creates left and right panes)
tmux split-window -h

# The right pane is automatically selected
# Split it vertically (creates top-right and bottom-right)
tmux split-window -v

# List panes to verify
tmux list-panes

# Output should show:
# 0: [dimensions] [active]
# 1: [dimensions]
# 2: [dimensions]

# Navigate between panes
tmux select-pane -t 0  # Go to left pane
tmux select-pane -t 1  # Go to top-right pane
tmux select-pane -t 2  # Go to bottom-right pane
```

---

### Exercise 3: Multi-Project Organization
**Difficulty:** Medium

**Task:**
Set up three different project sessions, each with a basic two-window structure (code and terminal), then practice switching between them.

**Steps:**
1. Create three sessions: "project-a", "project-b", "project-c"
2. For each session, create two windows: "code" and "terminal"
3. All sessions should be created in detached mode
4. List all sessions
5. Attach to project-a
6. From within tmux, switch to project-b
7. From within tmux, switch to project-c

**Success Criteria:**
- [ ] Three sessions exist with correct names
- [ ] Each session has two windows named correctly
- [ ] You can switch between sessions from within tmux
- [ ] All sessions remain active when switching

**Solution:**
```bash
# Create first session with two windows
tmux new-session -s project-a -n code -d
tmux new-window -t project-a -n terminal

# Create second session with two windows
tmux new-session -s project-b -n code -d
tmux new-window -t project-b -n terminal

# Create third session with two windows
tmux new-session -s project-c -n code -d
tmux new-window -t project-c -n terminal

# List all sessions
tmux ls

# Output should show:
# project-a: 2 windows (created...)
# project-b: 2 windows (created...)
# project-c: 2 windows (created...)

# Attach to first session
tmux attach -t project-a

# From within tmux, switch sessions using prefix key (Ctrl+B) then type:
# :switch-client -t project-b
# Then:
# :switch-client -t project-c

# Or use the command line:
tmux switch-client -t project-b
tmux switch-client -t project-c
```

---

## Real-World Use Cases

### Use Case 1: Full-Stack Web Developer

**Scenario:** Sarah is a full-stack developer working on an e-commerce application. She needs to run React frontend, Node.js backend, MongoDB database, and monitor logs simultaneously.

**Tmux Hierarchy:**
```
Session: ecommerce-app
 Window: frontend (React dev server)
 Window: backend (Node.js API)
 Window: database (MongoDB shell)
 Window: logs
    Pane: Frontend logs
    Pane: Backend logs
 Window: git (version control)
```

**Implementation:**
```bash
tmux new-session -s ecommerce-app -n frontend
tmux send-keys "cd frontend && npm run dev" C-m
tmux new-window -n backend
tmux send-keys "cd backend && npm run dev" C-m
tmux new-window -n database
tmux send-keys "mongosh" C-m
tmux new-window -n logs
tmux split-window -h
tmux select-pane -t 0
tmux send-keys "cd frontend && npm run dev 2>&1 | grep ERROR" C-m
tmux select-pane -t 1
tmux send-keys "cd backend && tail -f logs/app.log" C-m
tmux new-window -n git
```

**Benefit:** Sarah can code in her external editor, monitor all services in tmux, and if she needs to step away or her computer sleeps, everything keeps running in the background.

---

### Use Case 2: DevOps Engineer - Production Monitoring

**Scenario:** James manages multiple production servers and needs to monitor logs, metrics, and system health across three different environments (dev, staging, prod).

**Tmux Hierarchy:**
```
Session: production-monitoring
 Window: dev-servers
    Pane: dev-web-01 (SSH + top)
    Pane: dev-web-02 (SSH + top)
    Pane: dev-db-01 (SSH + logs)
 Window: staging-servers
    Pane: staging-web-01
    Pane: staging-db-01
 Window: prod-servers
     Pane: prod-web-01
     Pane: prod-web-02
     Pane: prod-db-01
     Pane: prod-cache-01
```

**Implementation:**
```bash
tmux new-session -s production-monitoring -n dev-servers

# Dev environment - 3 panes
tmux split-window -h
tmux split-window -v
tmux select-pane -t 0
tmux send-keys "ssh dev-web-01" C-m
tmux select-pane -t 1
tmux send-keys "ssh dev-web-02" C-m
tmux select-pane -t 2
tmux send-keys "ssh dev-db-01" C-m

# Staging environment window
tmux new-window -n staging-servers
tmux split-window -h
tmux select-pane -t 0
tmux send-keys "ssh staging-web-01" C-m
tmux select-pane -t 1
tmux send-keys "ssh staging-db-01" C-m

# Production environment window
tmux new-window -n prod-servers
tmux split-window -h
tmux split-window -v
tmux select-pane -t 0
tmux split-window -v
# Continue setting up 4-pane layout...
```

**Benefit:** James can monitor all environments at a glance, quickly SSH into any server, and maintain persistent connections even when his local machine disconnects.

---

### Use Case 3: Data Scientist - ML Model Training

**Scenario:** Dr. Chen is training machine learning models and needs to monitor GPU usage, view training logs, run Jupyter notebooks, and keep a Python REPL handy for quick experiments.

**Tmux Hierarchy:**
```
Session: ml-training
 Window: training
    Pane: Training script output
    Pane: GPU monitor (nvidia-smi)
 Window: jupyter (Jupyter server)
 Window: python-repl (Interactive Python)
 Window: data-prep (Data preprocessing scripts)
```

**Implementation:**
```bash
tmux new-session -s ml-training -n training

# Split for training output and GPU monitoring
tmux split-window -h -p 30  # 30% for GPU monitor
tmux select-pane -t 0
tmux send-keys "python train_model.py" C-m
tmux select-pane -t 1
tmux send-keys "watch -n 1 nvidia-smi" C-m

# Jupyter window
tmux new-window -n jupyter
tmux send-keys "jupyter lab --no-browser" C-m

# Python REPL window
tmux new-window -n python-repl
tmux send-keys "ipython" C-m

# Data prep window
tmux new-window -n data-prep
```

**Benefit:** Dr. Chen can start a training job that runs for hours or days, detach from the session, and check progress anytime from anywhere. The training continues even if she closes her laptop or loses connection.

---

## P Pro Tips & Best Practices

### Tip 1: Use Descriptive Session Names

Instead of generic names like "dev" or "work", use specific project names like "webapp-frontend" or "client-acme-api". When you're managing multiple sessions, descriptive names save mental energy.

```bash
# Bad
tmux new-session -s dev

# Good
tmux new-session -s kollabor-agent-system
```

### Tip 2: Organize Windows by Function, Not Technology

Instead of organizing windows by technology (e.g., "react", "node", "mongo"), organize by function (e.g., "development", "testing", "monitoring").

```bash
# Less effective
tmux new-window -n react
tmux new-window -n node
tmux new-window -n postgres

# More effective
tmux new-window -n development
tmux new-window -n testing
tmux new-window -n database-admin
```

### Tip 3: Start with Fewer Panes, Add as Needed

Don't create complex pane layouts upfront. Start with one pane, and split as you realize you need to see multiple things at once. Over-splitting creates tiny, unusable panes.

### Tip 4: One Session Per Project Context

Create separate sessions for separate projects or work contexts. Don't try to manage your freelance work and personal projects in the same session.

```bash
# Separate contexts
tmux new-session -s work-clientA
tmux new-session -s work-clientB
tmux new-session -s personal-blog
tmux new-session -s personal-finance-app
```

### Tip 5: Use Detached Sessions for Long-Running Processes

When starting long-running processes (builds, deployments, training jobs), create a dedicated detached session so you can check on it without blocking your main workflow.

```bash
# Start long-running deployment in background session
tmux new-session -s deployment -d
tmux send-keys -t deployment "bash deploy-to-production.sh" C-m

# Continue working in your main session
# Check deployment status anytime with:
tmux attach -t deployment
```

**Best Practices:**

-  DO: Name sessions and windows descriptively
-  DO: Use one session per project or major context
-  DO: Create windows for different functional areas
-  DO: Use panes when you need to see things simultaneously
-  DO: Start simple and add complexity as needed

- L DON'T: Use generic session names like "dev" or "test"
- L DON'T: Create too many panes (keep them readable)
- L DON'T: Mix unrelated projects in the same session
- L DON'T: Create deeply nested or overly complex hierarchies
- L DON'T: Forget that sessions persist - clean up old ones

---

## Common Pitfalls & Troubleshooting

### Pitfall 1: Confusing Sessions and Windows

**Symptom:** You create multiple windows thinking you're creating sessions, then realize everything disappears when you close tmux.

**Cause:** Not understanding that windows belong to sessions. If you kill the session, all its windows die too.

**Solution:**
- Use `tmux ls` to see all sessions (top level)
- Use `tmux list-windows` to see windows in current session (second level)
- Always create sessions for separate projects, windows for contexts within a project

```bash
# Check what sessions exist
tmux ls

# Check what windows exist in current session
tmux list-windows

# Create a session (not just a window) for new project
tmux new-session -s myproject
```

---

### Pitfall 2: Too Many Tiny Panes

**Symptom:** You split your window into 6+ panes and now each one is so small you can't read anything.

**Cause:** Over-enthusiastic splitting without considering screen real estate.

**Solution:**
- Limit panes to 2-4 maximum per window
- Use windows for additional contexts instead
- Consider using tmux zoom (`tmux resize-pane -Z`) to temporarily expand a pane

```bash
# Instead of splitting into 6 panes, use 2 windows with 3 panes each
tmux new-window -n servers
tmux split-window -h
tmux split-window -v

tmux new-window -n logs
tmux split-window -h
tmux split-window -v
```

---

### Pitfall 3: Forgetting Which Session You're In

**Symptom:** You have multiple sessions but can't remember which one you're currently attached to.

**Cause:** No visual indication of current session in terminal.

**Solution:**
Look at the tmux status bar (bottom of terminal) - it shows your current session name in green. You can also run:

```bash
# Show current session name
tmux display-message -p '#S'

# Or list all sessions with attached status
tmux ls
# The attached session will show "(attached)"
```

---

### Pitfall 4: Accidentally Killing Sessions

**Symptom:** You exit tmux and your entire session disappears with all your running processes.

**Cause:** Typing `exit` in the last window/pane of a session kills the entire session.

**Solution:**
Use **detach** instead of exit:
- Prefix key (Ctrl+B) then `d` to detach
- Or run `tmux detach`

```bash
# DON'T (kills session):
exit  # When run in last window

# DO (preserves session):
tmux detach  # Or press Ctrl+B, then d
```

---

### Pitfall 5: Lost After Splitting Panes

**Symptom:** You've split panes but can't figure out which pane is which or how to navigate between them.

**Cause:** No clear mental model of pane layout.

**Solution:**
Use `tmux list-panes` to see all panes and their numbers, then use arrow keys or targeted selection:

```bash
# Show all panes with numbers
tmux list-panes

# Navigate with direction
tmux select-pane -U  # Up
tmux select-pane -D  # Down
tmux select-pane -L  # Left
tmux select-pane -R  # Right

# Or select by number
tmux select-pane -t 0
tmux select-pane -t 1
```

---

## Quick Reference

| Command | Description | Example |
|---------|-------------|---------|
| `tmux new-session -s name` | Create named session | `tmux new-session -s myproject` |
| `tmux ls` | List all sessions | `tmux ls` |
| `tmux attach -t name` | Attach to session | `tmux attach -t myproject` |
| `tmux switch-client -t name` | Switch to session | `tmux switch-client -t other` |
| `tmux detach` | Detach from session | `tmux detach` |
| `tmux new-window -n name` | Create named window | `tmux new-window -n editor` |
| `tmux select-window -t name` | Switch to window | `tmux select-window -t server` |
| `tmux list-windows` | List all windows | `tmux list-windows` |
| `tmux split-window -h` | Split pane horizontally | `tmux split-window -h` |
| `tmux split-window -v` | Split pane vertically | `tmux split-window -v` |
| `tmux select-pane -t num` | Select pane by number | `tmux select-pane -t 0` |
| `tmux select-pane -U/D/L/R` | Select pane by direction | `tmux select-pane -L` |
| `tmux list-panes` | List all panes | `tmux list-panes` |

---

## What's Next

In the next lesson, you'll learn:
- How to create, attach, and detach from sessions
- Advanced session management techniques
- How to name and rename sessions
- How to manage multiple sessions efficiently
- Persistent sessions and recovery after disconnection

**Recommended Practice:**

Before moving to the next lesson, practice these tasks:
1. Create 3 different sessions with meaningful names
2. In each session, create 3-4 windows
3. Practice switching between sessions
4. Create at least one 3-pane layout
5. Practice detaching and reattaching to sessions

**Additional Resources:**
- Official tmux documentation: https://github.com/tmux/tmux/wiki
- tmux man page: Run `man tmux` in your terminal

---

**You've completed Lesson 1! You now understand the fundamental hierarchy that makes tmux powerful. Everything else builds on this foundation.**
