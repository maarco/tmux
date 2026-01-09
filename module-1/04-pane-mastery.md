# Lesson 4: Pane Mastery - Split-Screen Superpowers

**Module:** Module 1 - Tmux Fundamentals
**Lesson Duration:** 30-35 minutes
**Skill Level:** Beginner

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Split windows into multiple panes using horizontal and vertical splits
- Navigate between panes efficiently using multiple methods
- Resize panes to create perfect layouts for your workflow
- Use zoom mode to focus on a single pane temporarily
- Swap, rotate, and break apart panes for flexible layouts
- Build professional multi-pane development environments

---

## Overview

If sessions are your workspaces and windows are your contexts, then panes are your multitasking superpowers. Panes let you see multiple terminals simultaneously, transforming your single-screen workflow into a powerful multi-monitor experience. Think of panes as having multiple computer screens within one terminal window.

**Why This Matters:**

Professional developers constantly need to see multiple things at once: code and output, server and logs, tests and coverage reports. Without panes, you're constantly alt-tabbing between terminals, losing context and breaking your flow. With pane mastery, you can create custom layouts that show exactly what you need, exactly when you need it.

Pane mastery means you can:
- See code and terminal output side-by-side
- Monitor multiple services simultaneously
- Run tests while watching live coverage updates
- Create custom layouts for any development scenario
- Focus on one pane while keeping others accessible

This lesson teaches you to bend space and time in your terminal, creating layouts that make you incredibly productive.

---

## Core Concepts

### Pane Hierarchy

**Mental Model:** If windows are browser tabs, panes are split-screen views within each tab. Each pane is an independent terminal that can run its own programs, but they're all visible together.

**Key Principles:**
- Panes belong to windows, not sessions
- Each pane runs its own shell/process independently
- Panes can be arranged in any layout pattern
- Pane numbers are unique within each window (0, 1, 2, etc.)

### Splitting Directions

**Horizontal Splits** (`-h`)
- Creates left/right panes
- Divides window width between panes
- Perfect for code + terminal side-by-side

**Vertical Splits** (`-v`)
- Creates top/bottom panes
- Divides window height between panes
- Great for editor above, logs below

**Smart Splitting**
- Split in the direction that makes most sense
- Consider your workflow and what you need to see simultaneously
- Build complex layouts from simple splits

### Pane Navigation Methods

**Method 1: Directional Navigation**
- Use arrow keys: Up, Down, Left, Right
- Most intuitive for visual navigation
- Works like moving between visible regions

**Method 2: Index Navigation**
- Use pane numbers: 0, 1, 2, 3, etc.
- Fast once you know the layout
- Requires remembering pane positions

**Method 3: Sequential Navigation**
- Cycle through panes in order
- Good for quick checks of all panes
- Less precise than other methods

---

## Command Reference

### Pane Creation and Splitting

**Basic Splitting:**
```bash
# Split horizontally (left/right)
tmux split-window -h

# Split vertically (top/bottom)
tmux split-window -v

# Split with percentage control
tmux split-window -h -p 30  # New pane gets 30% of space

# Split from command mode (while inside tmux)
# Press Ctrl+B, then type:
# :split-window -h
# :split-window -v
```

**Advanced Splitting:**
```bash
# Split with specific directory
tmux split-window -h -c /path/to/project

# Split and run command immediately
tmux split-window -v -p 40 "htop"

# Split from specific pane
tmux split-window -t 1 -h  # Split pane 1 horizontally
```

### Pane Navigation

**Directional Navigation:**
```bash
# Navigate by direction
tmux select-pane -U  # Up
tmux select-pane -D  # Down
tmux select-pane -L  # Left
tmux select-pane -R  # Right

# Navigate to last active pane
tmux last-pane
```

**Index Navigation:**
```bash
# Select pane by number
tmux select-pane -t 0
tmux select-pane -t 1
tmux select-pane -t 2

# Select pane in specific window
tmux select-pane -t session:window.pane
tmux select-pane -t mysession:2.1
```

### Pane Management

**Pane Resizing:**
```bash
# Resize by direction
tmux resize-pane -U 5    # Move border up 5 lines
tmux resize-pane -D 10   # Move border down 10 lines
tmux resize-pane -L 15   # Move border left 15 characters
tmux resize-pane -R 20   # Move border right 20 characters

# Resize with target size
tmux resize-pane -x 50   # Set width to 50 characters
tmux resize-pane -y 20   # Set height to 20 lines
```

**Pane Zoom and Focus:**
```bash
# Zoom current pane (toggle)
tmux resize-pane -Z

# Zoom specific pane
tmux resize-pane -Z -t 1

# Exit zoom (same command toggles back)
tmux resize-pane -Z
```

**Pane Operations:**
```bash
# Swap current pane with another
tmux swap-pane -t 1

# Swap two specific panes
tmux swap-pane -s 0 -t 1

# Rotate panes clockwise
tmux rotate-window -U

# Rotate panes counter-clockwise
tmux rotate-window -D

# Break pane into new window
tmux break-pane

# Break specific pane to new window
tmux break-pane -t 1

# Join pane from another window
tmux join-pane -s other-window:0
```

### Pane Information and Listing

**Pane Information:**
```bash
# List all panes in current window
tmux list-panes

# List panes with details
tmux list-panes -F "#{pane_index}: #{pane_current_command} (#{pane_width}x#{pane_height})"

# Show current pane number
tmux display-message -p '#P'

# Show pane details
tmux display-message -p "Pane: #P, Command: #{pane_current_command}"
```

**Pane Killing:**
```bash
# Kill current pane
tmux kill-pane

# Kill specific pane
tmux kill-pane -t 1

# Kill all panes except current
tmux kill-pane -a
```

---

## Practical Examples

### Example 1: Basic Code + Terminal Layout

**Scenario:** You want to edit code in vim while having a terminal available for running commands.

**Solution:**
```bash
# Start in a new session
tmux new-session -s coding

# Split horizontally (side by side)
tmux split-window -h -p 30  # Terminal gets 30% width

# Now you have two panes:
# Left pane (larger): Start your editor
tmux select-pane -t 0
tmux send-keys "vim" C-m

# Right pane (smaller): Ready for terminal commands
tmux select-pane -t 1
tmux send-keys "echo 'Terminal ready'" C-m

# Navigate between panes
tmux select-pane -L  # Go to editor
tmux select-pane -R  # Go to terminal
```

**Expected Result:**
```
,

      vim editor              Terminal
      (Pane 0)                (Pane 1)


4
```

**Explanation:**
This is the most common development layout. You can edit code on the left while running tests, git commands, or any other terminal operations on the right. Both are visible simultaneously.

---

### Example 2: Three-Way Development Layout

**Scenario:** You need to see code, run a server, and watch logs all at once.

**Solution:**
```bash
# Start new session
tmux new-session -s dev-env

# First split: create right side for server/logs
tmux split-window -h -p 40

# Left pane: code editor
tmux select-pane -t 0
tmux send-keys "vim src/app.js" C-m

# Right pane: split vertically for server and logs
tmux select-pane -t 1
tmux split-window -v -p 50

# Top-right pane: development server
tmux select-pane -t 1
tmux send-keys "npm run dev" C-m

# Bottom-right pane: logs
tmux select-pane -t 2
tmux send-keys "tail -f logs/app.log" C-m

# Return to editor
tmux select-pane -t 0

# List all panes to verify
tmux list-panes
```

**Expected Result:**
```
,
                              npm run dev
      vim editor             (Pane 1)
      (Pane 0)
                         $
                            tail -f logs
                            (Pane 2)
4
```

**Explanation:**
This layout gives you complete visibility of your development workflow. Code changes in vim, server status in the top-right, and live logs in the bottom-right.

---

### Example 3: Four-Quadrant Monitoring Dashboard

**Scenario:** You're a DevOps engineer monitoring four different services simultaneously.

**Solution:**
```bash
# Create monitoring session
tmux new-session -s monitoring

# First split: create left/right halves
tmux split-window -h -p 50

# Left pane: split into top/bottom
tmux select-pane -t 0
tmux split-window -v -p 50

# Right pane: split into top/bottom
tmux select-pane -t 1
tmux split-window -v -p 50

# Now set up each quadrant:
# Top-left: System resources
tmux select-pane -t 0
tmux send-keys "htop" C-m

# Bottom-left: Application logs
tmux select-pane -t 1
tmux send-keys "tail -f /var/log/app.log" C-m

# Top-right: Database status
tmux select-pane -t 2
tmux send-keys "watch -n 5 'pg_isready && echo Database OK'" C-m

# Bottom-right: Network connections
tmux select-pane -t 3
tmux send-keys "watch -n 2 'netstat -an | grep ESTABLISHED | wc -l'" C-m

# Return to top-left for primary monitoring
tmux select-pane -t 0
```

**Expected Result:**
```
,
        htop                pg_isready
     (Pane 0)                (Pane 2)

<$
    tail -f logs           netstat count
     (Pane 1)                (Pane 3)

4
```

**Explanation:**
This dashboard provides complete visibility of your system. You can monitor CPU/memory, application logs, database health, and network activity all at once.

---

### Example 4: Testing and Coverage Layout

**Scenario:** You're running tests and want to see test output and live coverage updates simultaneously.

**Solution:**
```bash
# Create testing session
tmux new-session -s test-session

# Split horizontally for code editor and test runner
tmux split-window -h -p 50

# Left pane: code editor
tmux select-pane -t 0
tmux send-keys "vim test_file.js" C-m

# Right pane: split vertically for tests and coverage
tmux select-pane -t 1
tmux split-window -v -p 60

# Top-right: test runner
tmux select-pane -t 1
tmux send-keys "npm test -- --watch" C-m

# Bottom-right: coverage report
tmux select-pane -t 2
tmux send-keys "watch -n 2 'npm run coverage:report && cat coverage/coverage.txt'" C-m

# Return to editor
tmux select-pane -t 0

# Practice navigation between all panes
tmux select-pane -R  # To test runner
tmux select-pane -D  # To coverage
tmux select-pane -L  # To editor
```

**Expected Result:**
```
,
                            npm test
      vim editor            --watch
      (Pane 0)              (Pane 1)

<$
                           Coverage Report
                            (Pane 2)
4
```

**Explanation:**
This layout creates an efficient testing workflow. Edit code in the left pane, see test results update automatically in the top-right, and view coverage changes in the bottom-right.

---

### Example 5: Dynamic Pane Resizing

**Scenario:** You have a three-pane layout but need to temporarily focus on one pane, then return to the balanced layout.

**Solution:**
```bash
# Create initial three-pane layout
tmux new-session -s dynamic-layout
tmux split-window -h -p 40
tmux split-window -v

# Start some processes in each pane
tmux select-pane -t 0
tmux send-keys "echo 'Editor pane'" C-m

tmux select-pane -t 1
tmux send-keys "echo 'Terminal pane'" C-m

tmux select-pane -t 2
tmux send-keys "echo 'Logs pane'" C-m

# Practice resizing
tmux select-pane -t 1  # Select middle pane
tmux resize-pane -L 10  # Expand left
tmux resize-pane -R 5   # Then adjust right

# Zoom in on logs pane for detailed review
tmux select-pane -t 2
tmux resize-pane -Z  # Zoom to full window

# Work in zoomed mode, then:
tmux resize-pane -Z  # Exit zoom, return to layout

# Reset to even layout
tmux select-layout even-horizontal

# Or reset to main vertical layout
tmux select-layout main-vertical
```

**Expected Result:**
You'll see the panes resize dynamically, with the zoom temporarily giving you full-screen focus on one pane, then returning to your custom layout.

**Explanation:**
Dynamic resizing lets you adapt your workspace to your immediate needs. Focus on what's important, then return to your balanced layout.

---

### Example 6: Professional Multi-Service Development

**Scenario:** You're developing a microservices application with frontend, backend API, database, and Redis cache.

**Solution:**
```bash
# Create microservices development session
tmux new-session -s microservices -n "development"

# Create complex layout for multiple services
# First split: left side for code, right for services
tmux split-window -h -p 60

# Left side: split for code editor and terminal
tmux select-pane -t 0
tmux split-window -v -p 80

# Right side: split into three service panes
tmux select-pane -t 1
tmux split-window -v -p 60
tmux select-pane -t 2
tmux split-window -v -p 50

# Now set up each service:
# Top-left: Code editor
tmux select-pane -t 0
tmux send-keys "vim src/index.js" C-m

# Bottom-left: Development terminal
tmux select-pane -t 1
tmux send-keys "echo 'Ready for commands'" C-m

# Top-right: Backend API server
tmux select-pane -t 2
tmux send-keys "cd backend && npm run dev" C-m

# Middle-right: Database
tmux select-pane -t 3
tmux send-keys "mongosh" C-m

# Bottom-right: Redis cache
tmux select-pane -t 4
tmux send-keys "redis-cli monitor" C-m

# Return to code editor
tmux select-pane -t 0

# Verify the setup
tmux list-panes -F "#{pane_index}: #{pane_current_command} (#{pane_width}x#{pane_height})"
```

**Expected Result:**
```
,
                            npm run dev
      vim editor            (Backend API)
      (Pane 0)               (Pane 2)

<$
     Terminal                mongosh
     (Pane 1)                (Database)
                         $
                            redis monitor
                             (Pane 4)
4
```

**Explanation:**
This is a professional-grade development environment. You can code while monitoring all your services, and instantly switch between any service for debugging or management.

---

## Hands-On Exercises

### Exercise 1: Create Basic Two-Pane Layout
**Difficulty:** Easy

**Task:**
Create a side-by-side layout with code editor on the left and terminal on the right, then practice navigation.

**Steps:**
1. Create a new session called "basic-layout"
2. Split the window horizontally (left/right)
3. In the left pane, start vim
4. In the right pane, run a simple command like `ls -la`
5. Navigate between panes using directional commands
6. Navigate between panes using index numbers
7. Resize the right pane to be narrower
8. Return to the left pane

**Success Criteria:**
- [ ] Session has exactly 2 panes
- [ ] Left pane has vim running
- [ ] Right pane shows directory listing
- [ ] You can navigate using both directional and index methods
- [ ] Pane has been resized
- [ ] You end up back in the left pane

**Solution:**
```bash
# Create session and split
tmux new-session -s basic-layout
tmux split-window -h -p 30

# Setup left pane
tmux select-pane -t 0
tmux send-keys "vim" C-m

# Setup right pane
tmux select-pane -t 1
tmux send-keys "ls -la" C-m

# Practice navigation
tmux select-pane -L  # To editor
tmux select-pane -R  # To terminal
tmux select-pane -t 0  # To editor by index
tmux select-pane -t 1  # To terminal by index

# Resize right pane
tmux select-pane -t 1
tmux resize-pane -R 5

# Return to editor
tmux select-pane -t 0
```

---

### Exercise 2: Build Three-Pane Development Layout
**Difficulty:** Medium

**Task:**
Create a three-pane layout suitable for web development: code editor, development server, and terminal.

**Steps:**
1. Create a session called "dev-layout"
2. Create a layout with a large left pane and right side split into two panes
3. Left pane: Start vim (simulating code editor)
4. Top-right: Start a simple server (`python -m http.server 8000`)
5. Bottom-right: Run `watch -n 5 date` (simulating logs/monitoring)
6. Practice navigating to each pane
7. Resize the terminal pane to be smaller
8. Zoom in on the code editor, then exit zoom

**Success Criteria:**
- [ ] Layout has exactly 3 panes in correct arrangement
- [ ] Each pane has appropriate process running
- [ ] You can navigate to all panes efficiently
- [ ] Terminal pane has been resized
- [ ] Zoom mode works correctly

**Solution:**
```bash
# Create session and initial split
tmux new-session -s dev-layout
tmux split-window -h -p 40

# Split right pane vertically
tmux select-pane -t 1
tmux split-window -v

# Setup each pane
tmux select-pane -t 0
tmux send-keys "vim" C-m

tmux select-pane -t 1
tmux send-keys "python -m http.server 8000" C-m

tmux select-pane -t 2
tmux send-keys "watch -n 5 date" C-m

# Practice navigation
tmux select-pane -t 0  # Editor
tmux select-pane -t 1  # Server
tmux select-pane -t 2  # Logs

# Resize terminal pane
tmux resize-pane -D 5

# Zoom editor
tmux select-pane -t 0
tmux resize-pane -Z
# Exit zoom
tmux resize-pane -Z
```

---

### Exercise 3: Create Four-Pane Monitoring Dashboard
**Difficulty:** Hard

**Task:**
Build a four-quadrant monitoring dashboard with different system monitoring tools in each pane.

**Steps:**
1. Create a session called "dashboard"
2. Create four equal panes (2x2 grid)
3. Top-left: Run `htop` (system monitor)
4. Top-right: Run `watch -n 2 'df -h'` (disk usage)
5. Bottom-left: Run `watch -n 3 'free -h'` (memory usage)
6. Bottom-right: Run `watch -n 5 'date'" (current time)
7. Practice rotating panes clockwise
8. Swap the top-left and bottom-right panes
9. Kill the time pane and break the disk pane into a new window
10. List remaining panes to verify final state

**Success Criteria:**
- [ ] Four equal panes created successfully
- [ ] Each pane runs correct monitoring command
- [ ] Pane rotation works
- [ ] Panes can be swapped
- [ ] Pane can be broken into new window
- [ ] Final state has correct number of panes

**Solution:**
```bash
# Create session and split into four panes
tmux new-session -s dashboard
tmux split-window -h -p 50
tmux select-pane -t 0
tmux split-window -v -p 50
tmux select-pane -t 2
tmux split-window -v -p 50

# Setup monitoring tools
tmux select-pane -t 0
tmux send-keys "htop" C-m

tmux select-pane -t 1
tmux send-keys "watch -n 2 'df -h'" C-m

tmux select-pane -t 2
tmux send-keys "watch -n 3 'free -h'" C-m

tmux select-pane -t 3
tmux send-keys "watch -n 5 'date'" C-m

# Practice pane rotation
tmux rotate-window -U

# Swap panes
tmux swap-pane -s 0 -t 3

# Kill time pane and break disk pane
tmux select-pane -t 3  # Time pane after rotation
tmux kill-pane

tmux select-pane -t 1  # Disk pane
tmux break-pane

# Verify final state
tmux list-panes
tmux list-windows
```

---

## Real-World Use Cases

### Use Case 1: Full-Stack Web Development

**Scenario:** Sarah is a full-stack developer working on a React/Node.js application. She needs to edit code, run the development server, monitor database queries, and run tests simultaneously.

**Professional Development Layout:**
```bash
# Create full-stack development session
tmux new-session -s web-dev -n main

# Create complex layout
tmux split-window -h -p 60  # Left: code, Right: services
tmux select-pane -t 0
tmux split-window -v -p 85  # Left split: editor, terminal
tmux select-pane -t 1
tmux split-window -v -p 60  # Right split: server, database

# Setup each pane
tmux select-pane -t 0
tmux send-keys "cd frontend && vim src/App.js" C-m

tmux select-pane -t 1
tmux send-keys "cd frontend && npm run dev" C-m

tmux select-pane -t 2
tmux send-keys "cd backend && npm run dev" C-m

tmux select-pane -t 3
tmux send-keys "mongosh app-dev" C-m

# Create separate window for testing
tmux new-window -n testing
tmux split-window -h
tmux send-keys -t 0 "cd frontend && npm test" C-m
tmux send-keys -t 1 "cd backend && npm test" C-m

# Return to main development window
tmux select-window -t main
tmux select-pane -t 0
```

**Benefit:** Sarah can edit code while instantly seeing frontend hot-reload updates, backend API responses, and database queries. She can switch to the testing window to run tests without losing her development context.

---

### Use Case 2: DevOps Production Monitoring

**Scenario:** James is a DevOps engineer who needs to monitor production services during a deployment. He needs to see server metrics, application logs, database performance, and deployment progress.

**Production Monitoring Layout:**
```bash
# Create production monitoring session
tmux new-session -s prod-monitor -n deployment

# Four-quadrant monitoring layout
tmux split-window -h -p 50
tmux select-pane -t 0
tmux split-window -v -p 50
tmux select-pane -t 2
tmux split-window -v -p 50

# Setup monitoring tools
tmux select-pane -t 0
tmux send-keys "ssh production 'htop'" C-m

tmux select-pane -t 1
tmux send-keys "ssh production 'tail -f /var/log/app/application.log'" C-m

tmux select-pane -t 2
tmux send-keys "ssh production 'tail -f /var/log/nginx/error.log'" C-m

tmux select-pane -t 3
tmux send-keys "watch -n 10 'curl -s http://production/health'" C-m

# Create additional window for deployment control
tmux new-window -n deploy-control
tmux send-keys "ssh production 'cd /opt/app && ./deploy.sh'" C-m
```

**Benefit:** James has complete visibility of production health during deployment. If anything goes wrong, he can see exactly which service is having issues and respond immediately.

---

### Use Case 3: Data Science Analysis Workflow

**Scenario:** Dr. Chen is analyzing data and needs to view code, data processing output, visualization plots, and interactive Python REPL simultaneously.

**Data Science Layout:**
```bash
# Create data analysis session
tmux new-session -s data-analysis -n main-analysis

# Create layout for data science workflow
tmux split-window -h -p 70  # Left: code, Right: outputs
tmux select-pane -t 0
tmux split-window -v -p 75  # Left split: editor, REPL
tmux select-pane -t 1
tmux split-window -v -p 60  # Right split: processing, plots

# Setup each pane
tmux select-pane -t 0
tmux send-keys "vim analysis.py" C-m

tmux select-pane -t 1
tmux send-keys "ipython" C-m

tmux select-pane -t 2
tmux send-keys "tail -f processing.log" C-m

tmux select-pane -t 3
tmux send-keys "eiris plot.png" C-m

# Create separate window for large data processing
tmux new-window -n batch-processing
tmux send-keys "python process_large_dataset.py" C-m
```

**Benefit:** Dr. Chen can write analysis code while immediately seeing results, interact with data in the REPL, and view visualizations without losing context. Long-running processing jobs can run in separate windows.

---

## P Pro Tips & Best Practices

### Tip 1: Start Simple, Add Complexity as Needed

Don't create complex pane layouts upfront. Start with one pane, and split only when you need to see multiple things simultaneously.

```bash
# Good approach - start simple
tmux new-session -s project

# Split when you need a second view
tmux split-window -h

# Split again when you need a third view
tmux split-window -v

# Avoid this - overly complex from start
# tmux new-session && split-window -h && split-window -v && split-window -h && ...
```

### Tip 2: Use Percentage Splits for Consistent Layouts

Use `-p` flag to create predictable layouts instead of manually resizing later.

```bash
# Good - predictable 70/30 split
tmux split-window -h -p 30

# Good - predictable 60/20/20 split
tmux split-window -h -p 40
tmux select-pane -t 1
tmux split-window -v -p 50

# Avoid - manual resizing is tedious
tmux split-window -h
tmux resize-pane -R 10
tmux resize-pane -L 5
```

### Tip 3: Master One Navigation Method First

Pick one navigation method (directional is most intuitive) and master it before learning others.

```bash
# Start with directional navigation
tmux select-pane -U  # Up
tmux select-pane -D  # Down
tmux select-pane -L  # Left
tmux select-pane -R  # Right

# Once comfortable, add index navigation
tmux select-pane -t 0
tmux select-pane -t 1

# Finally, add advanced navigation
tmux last-pane
tmux rotate-window -U
```

### Tip 4: Use Zoom Mode for Temporary Focus

Use zoom (`tmux resize-pane -Z`) when you need to focus on one pane temporarily, then return to your layout.

```bash
# Working in your normal layout
# ... need to focus on one pane ...
tmux resize-pane -Z  # Zoom to full window
# Do focused work ...
tmux resize-pane -Z  # Return to layout
```

### Tip 5: Create Layout Templates for Common Workflows

Develop standard pane layouts for your common development patterns.

```bash
#!/bin/bash
# File: setup-web-dev-layout.sh
SESSION_NAME=$1

tmux new-session -s $SESSION_NAME -n dev -d
tmux split-window -h -p 60
tmux select-pane -t 0
tmux split-window -v -p 85
tmux select-pane -t 1
tmux split-window -v -p 60

tmux send-keys -t 0 "vim" C-m
tmux send-keys -t 1 "npm run dev" C-m
tmux send-keys -t 2 "mongosh" C-m
tmux send-keys -t 3 "npm run test:watch" C-m

tmux attach -t $SESSION_NAME
```

**Best Practices:**

-  DO: Start with simple layouts and add complexity as needed
-  DO: Use percentage splits for predictable layouts
-  DO: Master one navigation method before learning others
-  DO: Use zoom mode for temporary focus
-  DO: Create layout templates for common workflows

- L DON'T: Create overly complex layouts with many tiny panes
- L DON'T: use manual resizing when percentage splits work better
- L DON'T: forget which pane you're in before taking actions
- L DON'T: leave panes running processes you no longer need
- L DON'T: create layouts that don't fit your screen resolution

---

## Common Pitfalls & Troubleshooting

### Pitfall 1: Lost in Pane Navigation Hell

**Symptom:** You have multiple panes and can't figure out which pane is which or how to get to the one you want.

**Cause:** No clear mental model of pane layout or using the wrong navigation method for your layout.

**Solution:**
Use `tmux list-panes` to see all panes and their positions, then establish navigation patterns:

```bash
# See all panes with their positions
tmux list-panes -F "#{pane_index}: #{pane_current_command} (#{pane_width}x#{pane_height}) at #{pane_top},#{pane_left}"

# Expected output:
# 0: vim (120x40) at 0,0
# 1: npm run dev (60x20) at 0,120
# 2: mongosh (60x20) at 20,120

# Use directional navigation for visual layouts
tmux select-pane -U  # Go up
tmux select-pane -D  # Go down
tmux select-pane -L  # Go left
tmux select-pane -R  # Go right

# Use index navigation for specific jumps
tmux select-pane -t 0  # Go to vim
tmux select-pane -t 2  # Go to mongosh
```

**Navigation Strategy:**
- Use `tmux list-panes` when disoriented
- Directional navigation for visual layouts
- Index navigation for known pane positions
- Create a mental map of your layout

---

### Pitfall 2: Pane Size Chaos

**Symptom:** Your panes are either too small to be useful or one pane dominates the entire window.

**Cause:** Using manual resizing without clear ratios or not planning layout before splitting.

**Solution:**
Plan your layout with percentages and use consistent patterns:

```bash
# Problem - inconsistent sizing
tmux split-window -h
tmux resize-pane -R 10
tmux resize-pane -L 5
tmux split-window -v
tmux resize-pane -D 8

# Solution - planned percentage layout
tmux split-window -h -p 70  # 70% left, 30% right
tmux select-pane -t 1
tmux split-window -v -p 50  # Split right side evenly

# Reset to known layouts if needed
tmux select-layout even-horizontal
tmux select-layout even-vertical
tmux select-layout main-horizontal
tmux select-layout main-vertical
```

**Layout Planning:**
1. Decide primary vs secondary panes
2. Use percentage splits for consistent ratios
3. Start with large panes, split secondary areas
4. Reset to standard layouts if chaos occurs

---

### Pitfall 3: Too Many Tiny Panes

**Symptom:** You've split your window into 6+ panes and each one is so small you can't read anything or work effectively.

**Cause:** Over-splitting without considering screen real estate or workflow needs.

**Solution:**
Use windows for additional contexts instead of endless splitting:

```bash
# Problem - too many panes in one window
tmux new-session
tmux split-window -h
tmux split-window -v
tmux split-window -h
tmux split-window -v
# Now you have 6 tiny, unusable panes

# Solution - use windows for different contexts
tmux new-session -s project
tmux new-window -n development
tmux split-window -h -p 70  # Code + terminal

tmux new-window -n monitoring
tmux split-window -v        # Logs + system monitor

tmux new-window -n testing
tmux split-window -h        # Tests + coverage
```

**Pane Management Strategy:**
- Maximum 4 panes per window for usability
- Use windows for major context switches
- Kill panes when their purpose is complete
- Zoom panes temporarily for focused work

---

### Pitfall 4: Pane Process Confusion

**Symptom:** You forget which process is running in which pane, or accidentally kill the wrong pane.

**Cause:** Not keeping track of what each pane is doing or having similar processes in multiple panes.

**Solution:**
Use descriptive commands and check pane contents before acting:

```bash
# Always check what's in a pane before killing
tmux list-panes -F "#{pane_index}: #{pane_current_command}"

# Or use tmux capture-pane to see pane content
tmux capture-pane -t 1 -p | head -5

# Use clear, descriptive commands
tmux send-keys -t 0 "echo '=== FRONTEND SERVER ===' && npm run dev" C-m
tmux send-keys -t 1 "echo '=== BACKEND API ===' && npm run api" C-m
tmux send-keys -t 2 "echo '=== DATABASE LOGS ===' && tail -f db.log" C-m

# Be specific when killing panes
tmux kill-pane -t 2  # Kill pane 2 specifically
# Instead of:
tmux kill-pane      # Kills current pane (might be wrong one)
```

**Safety Practices:**
- List panes before taking destructive actions
- Use descriptive commands to identify pane purposes
- Be specific with pane targeting
- Use different commands in each pane when possible

---

### Pitfall 5: Zoom Mode Disorientation

**Symptom:** You zoom a pane and forget how to exit zoom, or can't find your other panes after zooming.

**Cause:** Not understanding that zoom is a toggle, or losing track of layout after zooming.

**Solution:**
Remember that zoom is always a toggle and build muscle memory:

```bash
# Zoom in on current pane
tmux resize-pane -Z

# Work in zoomed mode...
# ...do focused work...

# Exit zoom (same command)
tmux resize-pane -Z

# You're back to your original layout

# Or use the keybinding: Ctrl+B, then z
# Press once to zoom, press again to exit zoom

# If you're really lost, reset to a known layout
tmux select-layout even-horizontal
```

**Zoom Best Practices:**
- Always remember zoom is a toggle (same command enters/exits)
- Use zoom for temporary focus, not permanent layout changes
- If lost, reset to a standard layout
- Practice zoom/zoom-out until it becomes muscle memory

---

## Quick Reference

| Command | Description | Example |
|---------|-------------|---------|
| `tmux split-window -h` | Split horizontally (left/right) | `tmux split-window -h` |
| `tmux split-window -v` | Split vertically (top/bottom) | `tmux split-window -v` |
| `tmux select-pane -U/D/L/R` | Navigate by direction | `tmux select-pane -U` |
| `tmux select-pane -t num` | Select pane by number | `tmux select-pane -t 0` |
| `tmux resize-pane -U/D/L/R n` | Resize by direction | `tmux resize-pane -R 10` |
| `tmux resize-pane -Z` | Zoom/unzoom current pane | `tmux resize-pane -Z` |
| `tmux swap-pane -t num` | Swap with another pane | `tmux swap-pane -t 1` |
| `tmux rotate-window -U/D` | Rotate panes | `tmux rotate-window -U` |
| `tmux break-pane` | Break pane to new window | `tmux break-pane` |
| `tmux join-pane -s src` | Join pane from other window | `tmux join-pane -s other:0` |
| `tmux list-panes` | List all panes | `tmux list-panes` |
| `tmux kill-pane` | Kill current pane | `tmux kill-pane` |

---

## What's Next

In the next lesson, you'll put everything together with comprehensive hands-on exercises that combine sessions, windows, and panes into professional workflows.

**Recommended Practice:**

Before moving to the next lesson, master these essential skills:
1. Create at least 3 different pane layouts (2-pane, 3-pane, 4-pane)
2. Practice all navigation methods until they're automatic
3. Master zoom mode for focused work
4. Create a pane layout template for your primary workflow
5. Practice resizing and swapping panes efficiently

**Additional Resources:**
- tmux pane management man page: `man tmux | grep -A 20 "PANES"`
- Visual tmux cheat sheet: https://tmuxcheatsheet.com/
- Practice building layouts that match your actual development workflow

---

**You've completed Lesson 4! You now have split-screen superpowers and can create custom layouts for any development scenario!** <�
