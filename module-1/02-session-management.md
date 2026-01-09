# Lesson 2: Session Management Mastery

**Module:** Module 1 - Tmux Fundamentals
**Lesson Duration:** 25-30 minutes
**Skill Level:** Beginner

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Create named sessions with specific purposes and contexts
- Attach to and detach from sessions without losing work
- Switch between multiple active sessions seamlessly
- List, manage, and clean up sessions efficiently
- Recover work after SSH disconnections or system reboots
- Use detached sessions for long-running background processes

---

## Overview

Session management is tmux's killer feature - it's what transforms your terminal from a temporary workspace into a persistent development environment. Think of sessions as virtual desktops that never die, preserving your work even when you disconnect from remote servers or close your laptop.

**Why This Matters:**

Imagine SSHing into a server, starting a 3-hour deployment, and having your internet connection drop. Without tmux, your deployment dies and you start over. With tmux session management, your deployment keeps running, and you can reconnect exactly where you left off. This isn't just convenient - it's essential for professional development workflows.

Session mastery means you can:
- Start long-running processes without worrying about disconnections
- Maintain multiple project contexts simultaneously
- Switch between client projects instantly
- Preserve complex development setups across reboots
- Work from anywhere without losing context

This lesson teaches you to make your terminal truly persistent and portable.

---

## Core Concepts

### Session Persistence

**Mental Model:** A tmux session is like a virtual computer that runs independently of your connection. When you attach, you're remote-desktopping into this virtual computer. When you detach, the virtual computer keeps running.

**Key Principles:**
- Sessions live on the tmux server, not your terminal
- Detaching doesn't stop processes running inside sessions
- Multiple clients can attach to the same session
- Sessions survive SSH disconnections, network drops, and even system reboots (with proper setup)

### Attachment vs Creation

**Mental Model:** Creating a session is like building a house; attaching is like walking into an existing house.

**Creation Commands:**
- `tmux new-session` - Builds a new empty session
- `tmux new-session -s name` - Builds a named session
- `tmux new-session -d` - Builds a session but doesn't enter it

**Attachment Commands:**
- `tmux attach-session` - Enters an existing session
- `tmux attach -t name` - Enters a specific named session
- `tmux switch-client` - Moves between sessions without leaving tmux

### Session States

**Active Session:** You're currently attached and interacting with it
**Detached Session:** Running in background, processes continue, you're not connected
**Dead Session:** All windows/panes closed, session no longer exists

---

## Command Reference

### Session Creation

**Basic Session Creation:**
```bash
# Create session with auto-generated name
tmux new-session

# Create session with specific name
tmux new-session -s project-name

# Create session but don't attach (run in background)
tmux new-session -s background-job -d
```

**Advanced Creation:**
```bash
# Create session with specific window name
tmux new-session -s myproject -n main-window

# Create session with initial command
tmux new-session -s monitoring "htop"

# Create session with specific size
tmux new-session -s dev -x 120 -y 30
```

### Session Attachment

**Attachment Commands:**
```bash
# Attach to most recent session
tmux attach-session
tmux attach  # shorthand

# Attach to specific session by name
tmux attach-session -t session-name
tmux attach -t session-name  # shorthand

# Attach to specific session in read-only mode
tmux attach -t session-name -r
```

### Session Switching

**While Inside tmux:**
```bash
# Switch to another session (command mode)
:switch-client -t other-session

# Switch using tmux command
tmux switch-client -t other-session
```

**While Outside tmux:**
```bash
# List sessions, then attach to one
tmux ls
tmux attach -t target-session
```

### Session Listing and Management

**Listing Commands:**
```bash
# List all sessions
tmux list-sessions
tmux ls  # shorthand

# Show current session name
tmux display-message -p '#S'

# List session details
tmux ls -F "#{session_name}: #{session_windows} windows (created #{session_created})"
```

**Session Killing:**
```bash
# Kill specific session
tmux kill-session -t session-name

# Kill current session (from within)
tmux kill-session

# Kill all sessions except current
tmux kill-session -a

# Kill all sessions
tmux kill-server
```

---

## Practical Examples

### Example 1: Basic Project Session Creation

**Scenario:** You're starting work on a new web application project and need a dedicated workspace.

**Solution:**
```bash
# Create a named session for your project
tmux new-session -s webapp-dev

# You're now in the session. Let's see what we have:
tmux display-message -p '#S'  # Shows: webapp-dev

# Create additional windows for different tasks
tmux new-window -n server
tmux new-window -n database
tmux new-window -n testing

# List all windows in this session
tmux list-windows
```

**Expected Result:**
```
webapp-dev: 4 windows (created Sat Oct 4 14:23:15 2025)
[0] main-window (1 panes)
[1] server* (1 panes)
[2] database (1 panes)
[3] testing (1 panes)
```

**Explanation:**
You now have a persistent workspace named "webapp-dev" with 4 organized windows. This session will survive even if you close your terminal or lose connection.

---

### Example 2: Remote Server Long-Running Process

**Scenario:** You need to run a database migration that will take 2 hours on a remote server, but you can't maintain your SSH connection that long.

**Solution:**
```bash
# SSH into your remote server
ssh user@production-server.com

# Create a detached session for the migration
tmux new-session -s db-migration -d

# Send the migration command to the session
tmux send-keys -t db-migration "cd /var/www/app" C-m
tmux send-keys -t db-migration "php artisan migrate --force" C-m

# You can now logout or do other work
# Check on the migration anytime:
tmux attach -t db-migration

# Or just peek at the output without attaching:
tmux capture-pane -t db-migration -p
```

**Expected Result:**
The migration runs in the background regardless of your SSH connection status. You can disconnect, go home, reconnect later, and the migration will still be running.

**Explanation:**
This pattern is invaluable for production work. Detached sessions act like background processes that you can check on anytime, anywhere.

---

### Example 3: Multi-Client Freelancer Setup

**Scenario:** You're a freelancer working for three clients (Acme Corp, Globex Inc, Initech) and need to keep their work completely separate.

**Solution:**
```bash
# Create sessions for each client, all detached
tmux new-session -s acme-corp -d
tmux new-window -t acme-corp -n development
tmux new-window -t acme-corp -n staging

tmux new-session -s globex-inc -d
tmux new-window -t globex-inc -n api-server
tmux new-window -t globex-inc -n frontend

tmux new-session -s initech -d
tmux new-window -t initech -n legacy-system
tmux new-window -t initech -n bug-fixes

# List all sessions to verify setup
tmux ls

# Start working on Acme Corp project
tmux attach -t acme-corp
```

**Expected Result:**
```
acme-corp: 2 windows (created Sat Oct 4 14:30:12 2025)
globex-inc: 2 windows (created Sat Oct 4 14:30:15 2025)
initech: 2 windows (created Sat Oct 4 14:30:18 2025)
```

**Explanation:**
Each client has a completely isolated workspace. You can switch between clients instantly without mixing up files, terminals, or contexts. This is professional-grade organization.

---

### Example 4: Development Environment Recovery

**Scenario:** Your laptop died while you were working on a complex development setup. You need to recover your exact workspace.

**Solution:**
```bash
# From new machine or after reboot, SSH into your server
ssh user@dev-server.com

# List all existing sessions
tmux ls

# Expected output shows your previous session:
# webapp-dev: 4 windows (created Sat Oct 4 14:23:15 2025)

# Reattach to your exact previous workspace
tmux attach -t webapp-dev

# You're back exactly where you left off!
# All windows, panes, and running processes are preserved
```

**Expected Result:**
You're immediately back to your previous workspace with all windows, panes, and running processes exactly as they were. If you had a server running, it's still running.

**Explanation:**
This is why tmux is essential for remote development. Your entire development environment becomes independent of your physical machine.

---

### Example 5: Background Process Monitoring

**Scenario:** You're running several background processes (API server, database, job queue) and need to monitor them without dedicating your terminal to them.

**Solution:**
```bash
# Create detached monitoring session
tmux new-session -s monitoring -d

# Set up monitoring windows
tmux new-window -t monitoring -n api-server
tmux send-keys -t monitoring:api-server "cd /var/www/api && npm run dev" C-m

tmux new-window -t monitoring -n database
tmux send-keys -t monitoring:database "tail -f /var/log/postgresql/postgresql.log" C-m

tmux new-window -t monitoring -n job-queue
tmux send-keys -t monitoring:job-queue "python manage.py runworker" C-m

# Continue with your regular work
# Later, check on all services:
tmux attach -t monitoring

# Or quickly check one service:
tmux capture-pane -t monitoring:api-server -p | tail -10
```

**Expected Result:**
All your critical services are running in background, organized in their own session. You can check on them anytime without stopping your main workflow.

**Explanation:**
This pattern creates a mini-dashboard for your services. The monitoring session acts like a service control panel that's always available.

---

### Example 6: Session Cleanup and Organization

**Scenario:** After weeks of work, you have 15 old sessions and need to clean up your workspace.

**Solution:**
```bash
# List all sessions with details
tmux ls -F "#{session_name}: #{?session_attached,attached,detached} - #{session_windows} windows"

# Expected output:
# old-project-1: detached - 1 windows
# old-project-2: detached - 2 windows
# current-project: attached - 5 windows
# testing-env: detached - 1 windows
# backup-session: detached - 3 windows

# Kill specific old sessions
tmux kill-session -t old-project-1
tmux kill-session -t old-project-2

# Kill all sessions except current one
tmux kill-session -a

# List again to confirm cleanup
tmux ls
```

**Expected Result:**
```
current-project: 1 windows (created Sat Oct 4 14:45:22 2025) [attached]
```

**Explanation:**
Regular session cleanup prevents workspace clutter and makes it easier to find active projects. The `-a` flag is powerful for bulk cleanup while preserving your current work.

---

## Hands-On Exercises

### Exercise 1: Create and Manage Project Sessions
**Difficulty:** Easy

**Task:**
Create three different project sessions, each with 2 windows, then practice switching between them.

**Steps:**
1. Create session "frontend-project" with windows "code" and "terminal"
2. Create session "backend-project" with windows "api" and "database"
3. Create session "documentation" with windows "readme" and "api-docs"
4. List all sessions to verify setup
5. Attach to "frontend-project"
6. Switch to "backend-project" from within tmux
7. Switch to "documentation" from within tmux
8. List all sessions again to see current attachment

**Success Criteria:**
- [ ] Three sessions exist with correct names
- [ ] Each session has exactly 2 windows with correct names
- [ ] You can switch between sessions while in tmux
- [ ] Current session shows as "attached" in list

**Solution:**
```bash
# Create frontend-project session
tmux new-session -s frontend-project -n code -d
tmux new-window -t frontend-project -n terminal

# Create backend-project session
tmux new-session -s backend-project -n api -d
tmux new-window -t backend-project -n database

# Create documentation session
tmux new-session -s documentation -n readme -d
tmux new-window -t documentation -n api-docs

# Verify all sessions exist
tmux ls

# Attach to frontend-project
tmux attach -t frontend-project

# From within tmux, switch sessions:
# (Press Ctrl+B, then type :)
:switch-client -t backend-project

# Switch again:
:switch-client -t documentation

# Verify current state:
# (Press Ctrl+B, then type :)
:display-message -p '#S'
```

---

### Exercise 2: Background Process Management
**Difficulty:** Medium

**Task:**
Set up a background monitoring session with long-running processes, then practice checking on them.

**Steps:**
1. Create a detached session called "system-monitor"
2. In this session, create 3 windows: "cpu", "memory", "disk"
3. In each window, start an appropriate monitoring command
4. Detach and return to your regular terminal
5. Check on each monitoring window without fully attaching
6. Reattach to the monitoring session and verify all processes are running

**Success Criteria:**
- [ ] Session "system-monitor" exists and is detached
- [ ] Three windows exist with appropriate monitoring commands running
- [ ] You can check individual windows without full attachment
- [ ] All processes continue running when you're not attached

**Solution:**
```bash
# Create detached monitoring session
tmux new-session -s system-monitor -d

# Create and setup CPU monitoring window
tmux new-window -t system-monitor -n cpu
tmux send-keys -t system-monitor:cpu "top" C-m

# Create and setup memory monitoring window
tmux new-window -t system-monitor -n memory
tmux send-keys -t system-monitor:memory "watch -n 2 free -h" C-m

# Create and setup disk monitoring window
tmux new-window -t system-monitor -n disk
tmux send-keys -t system-monitor:disk "watch -n 5 df -h" C-m

# Verify session is running detached
tmux ls

# Check individual windows without full attachment
tmux capture-pane -t system-monitor:cpu -p | head -5
tmux capture-pane -t system-monitor:memory -p
tmux capture-pane -t system-monitor:disk -p

# Reattach to see everything running
tmux attach -t system-monitor
```

---

### Exercise 3: Session Recovery Simulation
**Difficulty:** Medium

**Task:**
Simulate losing your connection and recovering your exact workspace.

**Steps:**
1. Create a complex session with multiple windows and panes
2. Start a long-running process in one pane
3. "Lose connection" by detaching (simulating network drop)
4. List sessions to verify your work is preserved
5. Reattach and verify everything is exactly as you left it
6. Clean up the session when done

**Success Criteria:**
- [ ] Complex session with multiple windows/panes created
- [ ] Long-running process continues after detachment
- [ ] Reattachment restores exact workspace state
- [ ] All windows, panes, and processes preserved

**Solution:**
```bash
# Create complex development session
tmux new-session -s recovery-test -n main

# Create a complex layout
tmux split-window -h
tmux split-window -v
tmux select-pane -t 0
tmux split-window -v

# Start a long-running process
tmux select-pane -t 0
tmux send-keys "while true; do date; sleep 1; done" C-m

# Setup other panes
tmux select-pane -t 1
tmux send-keys "echo 'Editor pane'" C-m

tmux select-pane -t 2
tmux send-keys "echo 'Terminal pane'" C-m

tmux select-pane -t 3
tmux send-keys "echo 'Logs pane'" C-m

# Create additional windows
tmux new-window -n server
tmux send-keys "echo 'Server window'" C-m

# "Lose connection" - detach from session
tmux detach

# Verify work is preserved
tmux ls

# Reattach to exact same workspace
tmux attach -t recovery-test

# Verify the long-running process is still going
# You should see the date updating every second in pane 0

# Clean up when done
tmux kill-session -t recovery-test
```

---

## Real-World Use Cases

### Use Case 1: Remote Production Deployment

**Scenario:** Alex is a DevOps engineer deploying a critical update to production. The deployment script takes 45 minutes, but Alex needs to be able to monitor progress and handle any issues that arise, even if working from different locations.

**Tmux Session Strategy:**
```bash
# Create deployment session
tmux new-session -s production-deploy -n deploy-script

# Start the deployment
tmux send-keys "cd /opt/production && ./deploy-v2.1.sh" C-m

# Create monitoring window
tmux new-window -n monitoring
tmux split-window -h
tmux send-keys -t 0 "tail -f /var/log/nginx/error.log" C-m
tmux send-keys -t 1 "tail -f /var/log/app/application.log" C-m

# Create rollback window (ready for emergency)
tmux new-window -n rollback
tmux send-keys "cd /opt/production && ./rollback.sh" C-m

# Detach and check periodically
tmux detach

# From phone/home/cafe - check progress
tmux attach -t production-deploy
```

**Benefit:** Alex can start the deployment, go to a meeting, and monitor progress from anywhere. If something goes wrong, the rollback window is ready for immediate action.

---

### Use Case 2: Multi-Environment Development

**Scenario:** Sarah is a full-stack developer working on an application that has local development, staging, and production environments. She needs to keep terminals open to all three environments for testing and debugging.

**Tmux Session Strategy:**
```bash
# Local development session
tmux new-session -s local-dev -n app-server -d
tmux send-keys -t local-dev "cd ~/project && npm run dev" C-m

# Staging environment session
tmux new-session -s staging-env -n ssh-staging -d
tmux send-keys -t staging-env "ssh user@staging.example.com" C-m

# Production monitoring session
tmux new-session -s prod-monitor -n ssh-prod -d
tmux send-keys -t prod-monitor "ssh user@prod.example.com" C-m

# Switch between contexts throughout the day
tmux attach -t local-dev     # During development
tmux attach -t staging-env   # When testing on staging
tmux attach -t prod-monitor  # When checking production health
```

**Benefit:** Sarah maintains separate contexts for each environment, reducing the risk of accidentally running a development command in production.

---

### Use Case 3: Training and Pair Programming

**Scenario:** Mike is training a junior developer, Lisa, on setting up a development environment. Mike wants to create a session that Lisa can observe and later take control of.

**Tmux Session Strategy:**
```bash
# Mike creates the training session
tmux new-session -s training-lisa -n setup

# Mike shares the session with Lisa (read-only)
tmux attach -t training-lisa -r

# Later, Lisa attaches in read-write mode to practice
tmux attach -t training-lisa

# Mike can observe Lisa's progress
tmux attach -t training-lisa -r
```

**Benefit:** Mike can create a complete development environment once, then share it with multiple team members. The session persists for future reference and practice.

---

## P Pro Tips & Best Practices

### Tip 1: Use Meaningful Session Names

Your session names should tell you exactly what you're working on. Include project names, environments, or purposes.

```bash
# Bad - generic names
tmux new-session -s dev
tmux new-session -s work

# Good - specific and descriptive
tmux new-session -s kollabor-api-development
tmux new-session -s client-acme-production-fix
tmux new-session -s personal-blog-redesign
```

### Tip 2: Standardize Your Session Structure

Create consistent window patterns across sessions. This builds muscle memory and makes switching contexts seamless.

```bash
# Your standard session template
tmux new-session -s project-name -n main
tmux new-window -n server
tmux new-window -n database
tmux new-window -n testing
tmux new-window -n git
```

### Tip 3: Use Detached Sessions for One-Off Tasks

For quick tasks that don't need your full attention, create detached sessions you can check on later.

```bash
# Start a long-running test in background
tmux new-session -s integration-tests -d
tmux send-keys -t integration-tests "npm run test:integration" C-m

# Continue with your main work
# Check results later
tmux attach -t integration-tests
```

### Tip 4: Create Session Startup Scripts

Automate your common session setups with shell scripts for instant workspace creation.

```bash
#!/bin/bash
# File: setup-workspace.sh
SESSION_NAME="daily-work"

tmux new-session -s $SESSION_NAME -n inbox -d
tmux send-keys -t $SESSION_NAME "mutt" C-m

tmux new-window -t $SESSION_NAME -n calendar
tmux send-keys -t $SESSION_NAME "calcurse" C-m

tmux new-window -t $SESSION_NAME -n main
tmux attach -t $SESSION_NAME
```

### Tip 5: Use Session Groups for Related Work

Use naming conventions to group related sessions together.

```bash
# Group by client
tmux new-session -s client-acme-frontend
tmux new-session -s client-acme-backend
tmux new-session -s client-acme-ops

# Group by environment
tmux new-session -s myapp-local
tmux new-session -s myapp-staging
tmux new-session -s myapp-prod
```

**Best Practices:**

-  DO: Always name sessions with clear, descriptive names
-  DO: Create detached sessions for background processes
-  DO: Use consistent window structures across sessions
-  DO: Clean up old sessions regularly to avoid clutter
-  DO: Create startup scripts for common workspace patterns

- L DON'T: Use generic session names like "dev" or "test"
- L DON'T: Leave dozens of old sessions running indefinitely
- L DON'T: Mix unrelated work in the same session
- L DON'T: Use `exit` instead of `detach` when you want to preserve work
- L DON'T: Forget that sessions persist across system reboots (on servers)

---

## Common Pitfalls & Troubleshooting

### Pitfall 1: Accidentally Killing Sessions with `exit`

**Symptom:** You type `exit` in your last window and your entire session disappears, along with all your running processes.

**Cause:** The `exit` command closes the current shell/pane. When you exit the last pane in the last window of a session, tmux kills the entire session.

**Solution:**
Always use **detach** instead of exit when you want to preserve your session:

```bash
# WRONG - kills the session
exit

# RIGHT - preserves the session
tmux detach
# Or use the keybinding: Ctrl+B, then d
```

**Recovery:** If you accidentally killed a session with important processes, check if those processes are still running as orphaned processes with `ps aux | grep process-name`.

---

### Pitfall 2: Too Many Sessions, Can't Find Anything

**Symptom:** You run `tmux ls` and see 20+ sessions, but can't remember which ones are important or current.

**Cause:** Creating sessions without a cleanup strategy or naming convention.

**Solution:**
Implement regular session cleanup and use descriptive names:

```bash
# List sessions with details to identify old ones
tmux ls -F "#{session_name}: created #{session_created_string}, #{session_windows} windows"

# Kill old sessions you don't need
tmux kill-session -t old-project-name

# Kill all sessions except your current one
tmux kill-session -a

# Create a cleanup alias in your .bashrc:
alias tmux-cleanup='tmux kill-session -a && echo "Cleaned up old sessions"'
```

---

### Pitfall 3: Can't Attach to Session After SSH Reconnect

**Symptom:** After reconnecting to a server, you run `tmux attach` and get "session not found" error.

**Cause:** The tmux server restarted or you're connecting to a different user/environment.

**Solution:**
Check if tmux server is running and list available sessions:

```bash
# Check if tmux server is running
tmux list-sessions 2>/dev/null || echo "No tmux server running"

# If no server, start your sessions again
# If server exists, list all sessions
tmux ls

# You might need to specify the full path if using different tmux versions
/usr/bin/tmux ls
```

**Prevention:** Use the same user and environment each time you connect. Consider adding tmux status bar customization to show server info.

---

### Pitfall 4: Session Name Conflicts

**Symptom:** You try to create a session with a name that already exists and get an error.

**Cause:** Trying to create duplicate session names.

**Solution:**
Check for existing names first, or use automatic naming:

```bash
# Check if session exists first
if tmux has-session -t myproject 2>/dev/null; then
    echo "Session already exists, attaching..."
    tmux attach -t myproject
else
    echo "Creating new session..."
    tmux new-session -s myproject
fi

# Or add timestamp to avoid conflicts
tmux new-session -s myproject-$(date +%H%M%S)
```

---

### Pitfall 5: Lost Track of Which Session is Which

**Symptom:** You have multiple sessions with similar names and can't remember which one contains your current work.

**Cause:** Poor naming conventions or too many similar sessions.

**Solution:**
Use more descriptive names and add context:

```bash
# Instead of this:
tmux new-session -s webapp
tmux new-session -s webapp

# Use this:
tmux new-session -s webapp-feature-auth
tmux new-session -s webapp-bugfix-login

# Or add timestamps for temporary sessions:
tmux new-session -s webapp-testing-$(date +%H%M)
```

**Pro Tip:** Use session options to add custom status information:
```bash
# Set a custom title for the current session
tmux set-option -g set-titles on
tmux set-option -g set-titles-string '#S: #W'
```

---

## Quick Reference

| Command | Description | Example |
|---------|-------------|---------|
| `tmux new-session -s name` | Create named session | `tmux new-session -s myproject` |
| `tmux new-session -s name -d` | Create detached session | `tmux new-session -s background -d` |
| `tmux attach -t name` | Attach to session | `tmux attach -t myproject` |
| `tmux attach` | Attach to most recent | `tmux attach` |
| `tmux detach` | Detach from current session | `tmux detach` |
| `tmux switch-client -t name` | Switch between sessions | `tmux switch-client -t other` |
| `tmux ls` | List all sessions | `tmux ls` |
| `tmux kill-session -t name` | Kill specific session | `tmux kill-session -t old` |
| `tmux kill-session -a` | Kill all except current | `tmux kill-session -a` |
| `tmux has-session -t name` | Check if session exists | `tmux has-session -t test` |
| `tmux display-message -p '#S'` | Show current session name | `tmux display-message -p '#S'` |

---

## What's Next

In the next lesson, you'll learn:
- Advanced window operations and navigation
- Creating, renaming, and organizing windows
- Moving windows between sessions
- Window linking and sharing
- Professional window management workflows

**Recommended Practice:**

Before moving to the next lesson, practice these essential skills:
1. Create at least 5 different sessions with meaningful names
2. Practice detaching and reattaching to sessions
3. Set up a background monitoring session with multiple windows
4. Clean up old sessions using the techniques learned
5. Create a simple session startup script for your common workflow

**Additional Resources:**
- tmux session management man page: `man tmux | grep -A 10 "SESSIONS"`
- Advanced session patterns: https://github.com/tmux/tmux/wiki/Session-Management
- Practice on a remote server to truly understand session persistence

---

**You've completed Lesson 2! You now have the superpower of persistent terminal sessions. Your work will never disappear again!** <�
