# Lesson 3: Window Operations Mastery

**Module:** Module 1 - Tmux Fundamentals
**Lesson Duration:** 25-30 minutes
**Skill Level:** Beginner

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Create and name windows with specific purposes
- Navigate between windows efficiently using multiple methods
- Rename and reorder windows for better organization
- Move windows between sessions
- Use window linking for shared access
- Build professional window management workflows

---

## Overview

If sessions are your workspaces, windows are your contexts within those workspaces. Think of windows as browser tabs for your terminal - each one represents a different view or task within your project. Mastering window operations transforms your workflow from chaotic terminal chaos to organized, efficient productivity.

**Why This Matters:**

Professional developers constantly switch between different contexts: coding, running servers, checking logs, managing databases, handling git operations. Without proper window management, you're constantly losing your place, forgetting what you were doing, and wasting mental energy on context switching.

Window mastery means you can:
- Organize your work by function, not by technology
- Switch between contexts instantly without losing flow
- Maintain multiple simultaneous activities
- Share windows between sessions for common tasks
- Create consistent workflows that build muscle memory

This lesson teaches you to make windows work for you, not against you.

---

## Core Concepts

### Windows as Context Containers

**Mental Model:** A window is like a dedicated desk space for a specific task. Each window has its own purpose, its own set of tools, and its own place in your workflow.

**Key Principles:**
- Windows belong to sessions, not to the tmux server
- Each window maintains its own state and history
- Windows can have panes (multiple terminals in one window)
- Window names are your visual navigation system

### Window Navigation Methods

**Method 1: Index-based Navigation**
- Windows are numbered starting from 0
- Use `tmux select-window -t 0` for first window
- Fast for small numbers, confusing for many windows

**Method 2: Name-based Navigation**
- Windows can have descriptive names
- Use `tmux select-window -t editor` for named window
- More intuitive, requires good naming habits

**Method 3: Sequential Navigation**
- Navigate to next/previous window
- Use `tmux next-window` and `tmux previous-window`
- Good for quickly cycling through related tasks

### Window Lifecycle

**Creation:** Window is born with a single pane
**Population:** Add panes, run commands, set up environment
**Active Use:** Navigate to window when needed for its purpose
**Maintenance:** Rename, reorder, move as workflow evolves
**Retirement:** Kill window when no longer needed

---

## Command Reference

### Window Creation

**Basic Window Creation:**
```bash
# Create new window with auto-generated name
tmux new-window

# Create new window with specific name
tmux new-window -n editor

# Create new window with initial command
tmux new-window -n server "npm run dev"

# Create new window in specific session
tmux new-window -t session-name -n logs
```

**Advanced Window Creation:**
```bash
# Create window with specific directory
tmux new-window -c /path/to/project -n project

# Create window and immediately split it
tmux new-window -n "dev-environment"
tmux split-window -h

# Create window with multiple commands
tmux new-window -n setup "cd project && npm install"
```

### Window Navigation

**Select by Index:**
```bash
# Select first window (index 0)
tmux select-window -t 0

# Select specific window by index
tmux select-window -t 3

# Select window in specific session
tmux select-window -t session-name:2
```

**Select by Name:**
```bash
# Select window by name
tmux select-window -t editor

# Select window in specific session by name
tmux select-window -t session-name:server

# Use partial name matching
tmux select-window -t serv  # Matches "server", "service", etc.
```

**Sequential Navigation:**
```bash
# Go to next window
tmux next-window

# Go to previous window
tmux previous-window

# Go to last used window
tmux last-window
```

### Window Management

**Window Renaming:**
```bash
# Rename current window
tmux rename-window new-name

# Rename specific window by index
tmux rename-window -t 0 main

# Rename specific window by name
tmux rename-window -t old-name new-name
```

**Window Reordering:**
```bash
# Move window to specific index
tmux move-window -t 2

# Swap two windows
tmux swap-window -s 0 -t 1

# Move window to different session
tmux move-window -s current-name -t target-session:
```

**Window Killing:**
```bash
# Kill current window
tmux kill-window

# Kill specific window by index
tmux kill-window -t 2

# Kill specific window by name
tmux kill-window -t old-window

# Kill all windows except current
tmux kill-window -a
```

### Window Listing and Information

**Listing Windows:**
```bash
# List all windows in current session
tmux list-windows

# List windows with custom format
tmux list-windows -F "#{window_index}: #{window_name} (#{window_panes} panes)"

# List windows in specific session
tmux list-windows -t session-name

# Show current window name
tmux display-message -p '#W'
```

**Window Information:**
```bash
# Show window details
tmux display-message -p "Window: #W (#I), Panes: #P"

# Show window layout
tmux display-message -p '#F'

# Show current window flags
tmux display-message -p '#F'
```

---

## Practical Examples

### Example 1: Basic Development Workflow Setup

**Scenario:** You're starting a new web project and need windows for coding, server, and testing.

**Solution:**
```bash
# Start with a new session
tmux new-session -s web-project

# This creates Window 0 automatically. Rename it:
tmux rename-window "code"

# Create additional windows for different tasks
tmux new-window -n "server"
tmux new-window -n "database"
tmux new-window -n "testing"
tmux new-window -n "git"

# List all windows to verify
tmux list-windows
```

**Expected Result:**
```
0: code (1 panes) [active]
1: server (1 panes)
2: database (1 panes)
3: testing (1 panes)
4: git (1 panes)
```

**Explanation:**
You now have a complete development workspace organized by function. Each window has a clear purpose, making it easy to switch contexts without losing your place.

---

### Example 2: Window Navigation Practice

**Scenario:** You have 5 windows and need to practice different navigation methods to build muscle memory.

**Solution:**
```bash
# Setup multiple windows for practice
tmux new-session -s navigation-practice
tmux new-window -n editor
tmux new-window -n terminal
tmux new-window -n server
tmux new-window -n logs

# Practice different navigation methods:

# Method 1: By index
tmux select-window -t 0  # Go to first window
tmux select-window -t 3  # Go to fourth window

# Method 2: By name
tmux select-window -t editor
tmux select-window -t server

# Method 3: Sequential
tmux next-window      # Go to next window
tmux previous-window  # Go to previous window
tmux last-window      # Go to last used window

# Show which window you're currently in
tmux display-message -p '#W'
```

**Expected Result:**
You'll be able to quickly navigate between windows using different methods. The key is building muscle memory so navigation becomes automatic.

**Explanation:**
Professional developers use a combination of navigation methods. Index navigation is fastest for small numbers, name navigation is more intuitive, and sequential navigation is great for cycling through related tasks.

---

### Example 3: Dynamic Window Organization

**Scenario:** You're working on a feature and realize you need a new window for API testing. Later, you want to reorganize your workflow.

**Solution:**
```bash
# Start with basic setup
tmux new-session -s feature-work -n main

# As you work, add windows as needed
tmux new-window -n api-testing
tmux new-window -n debug

# Realize you want to reorder for better workflow
# Move api-testing to be after main
tmux move-window -s api-testing -t 1

# Move debug to the end
tmux move-window -s debug -t 99

# Rename windows for better clarity
tmux rename-window -t main "feature-branch"
tmux rename-window -t api-testing "api-debug"

# Verify the new organization
tmux list-windows
```

**Expected Result:**
```
0: feature-branch (1 panes) [active]
1: api-debug (1 panes)
2: server (1 panes)
3: debug (1 panes)
```

**Explanation:**
Your workflow should evolve as your work evolves. Don't be afraid to rename, reorder, and reorganize windows to match your current needs.

---

### Example 4: Shared Monitoring Window

**Scenario:** You're working on multiple projects but want to share a monitoring window between them for system resources.

**Solution:**
```bash
# Create main project session
tmux new-session -s project-a -n code

# Create monitoring window
tmux new-window -n "monitoring"
tmux send-keys "htop" C-m

# Create second project session
tmux new-session -s project-b -d

# Link the monitoring window to second session
tmux link-window -s project-a:monitoring -t project-b:monitoring

# Switch between sessions and verify monitoring is available
tmux switch-client -t project-a
tmux select-window -t monitoring

tmux switch-client -t project-b
tmux select-window -t monitoring
```

**Expected Result:**
Both sessions now have access to the same monitoring window. Changes in one session reflect in the other.

**Explanation:**
Window linking is powerful for shared resources like monitoring, logs, or reference materials that you need across multiple sessions.

---

### Example 5: Professional Window Cleanup

**Scenario:** After a week of work, you have 10 windows in your session and need to clean up and reorganize.

**Solution:**
```bash
# Check current state
tmux list-windows -F "#{window_index}: #{window_name} (#{window_panes} panes)"

# Expected output might show:
# 0: main (1 panes)
# 1: temp-test (1 panes)
# 2: server (1 panes)
# 3: old-feature (2 panes)
# 4: database (1 panes)
# 5: quick-test (1 panes)
# 6: api-testing (1 panes)
# 7: logs (1 panes)
# 8: backup-check (1 panes)
# 9: git (1 panes)

# Remove temporary/test windows
tmux kill-window -t temp-test
tmux kill-window -t quick-test
tmux kill-window -t backup-check

# Move completed work to end
tmux move-window -s old-feature -t 99

# Reorganize remaining windows logically
tmux move-window -s api-testing -t 1
tmux move-window -s logs -t 3

# Rename for clarity
tmux rename-window -t main "development"
tmux rename-window -t api-testing "api-work"

# Verify final organization
tmux list-windows
```

**Expected Result:**
```
0: development (1 panes) [active]
1: api-work (1 panes)
2: server (1 panes)
3: logs (1 panes)
4: database (1 panes)
5: git (1 panes)
9: old-feature (2 panes)
```

**Explanation:**
Regular window cleanup prevents clutter and makes navigation faster. Move completed work to the end, remove temporary windows, and keep your active workflow organized.

---

### Example 6: Multi-Window Development Workflow

**Scenario:** You're setting up a complete development environment for a full-stack application with multiple services.

**Solution:**
```bash
# Create main development session
tmux new-session -s fullstack-app -n "frontend"

# Frontend window with split for code preview
tmux split-window -h -p 40
tmux send-keys -t 0 "cd frontend && npm run dev" C-m
tmux send-keys -t 1 "cd frontend && npm run storybook" C-m

# Backend API window
tmux new-window -n "backend-api"
tmux split-window -h
tmux send-keys -t 0 "cd backend && npm run dev" C-m
tmux send-keys -t 1 "cd backend && python manage.py shell" C-m

# Database window
tmux new-window -n "database"
tmux send-keys "mongosh" C-m

# Testing window with multiple panes
tmux new-window -n "testing"
tmux split-window -h
tmux split-window -v
tmux send-keys -t 0 "cd frontend && npm test" C-m
tmux send-keys -t 1 "cd backend && npm test" C-m
tmux send-keys -t 2 "watch -n 5 ./test-coverage.sh" C-m

# Git operations window
tmux new-window -n "git"
tmux send-keys "lazygit" C-m

# Production monitoring window
tmux new-window -n "production"
tmux send-keys "ssh production 'tail -f /var/log/app.log'" C-m

# Organize workflow - start with development
tmux select-window -t frontend
```

**Expected Result:**
A complete development environment with 6 specialized windows, each optimized for a specific task. All services are running and accessible.

**Explanation:**
This is how professional developers organize complex workflows. Each window has a specific purpose, and you can instantly switch between contexts without losing your place.

---

## Hands-On Exercises

### Exercise 1: Create and Navigate Development Workspace
**Difficulty:** Easy

**Task:**
Create a development workspace with 5 named windows, then practice navigating between them using different methods.

**Steps:**
1. Create a new session called "dev-practice"
2. Create windows with these names: "code", "server", "database", "testing", "git"
3. Navigate to each window using index numbers (0-4)
4. Navigate to each window using names
5. Use sequential navigation (next/previous) to cycle through all windows
6. End up back in the "code" window
7. List all windows to verify your current position

**Success Criteria:**
- [ ] Session "dev-practice" exists with 5 windows
- [ ] All windows have correct names
- [ ] You can navigate using index numbers
- [ ] You can navigate using window names
- [ ] You can navigate sequentially
- [ ] You end up in the "code" window

**Solution:**
```bash
# Create the session and windows
tmux new-session -s dev-practice -n code
tmux new-window -n server
tmux new-window -n database
tmux new-window -n testing
tmux new-window -n git

# Practice navigation by index
tmux select-window -t 0  # code
tmux select-window -t 2  # database
tmux select-window -t 4  # git

# Practice navigation by name
tmux select-window -t server
tmux select-window -t testing
tmux select-window -t code

# Practice sequential navigation
tmux next-window      # testing
tmux next-window      # git
tmux previous-window  # testing
tmux previous-window  # server
tmux last-window      # code

# Verify final position
tmux list-windows
```

---

### Exercise 2: Window Reorganization Challenge
**Difficulty:** Medium

**Task:**
Create multiple windows, then reorganize them into a logical workflow order with meaningful names.

**Steps:**
1. Create a session with these windows in order: "temp1", "main", "temp2", "logs", "temp3", "api", "temp4"
2. Remove all "temp" windows
3. Reorder remaining windows: "main", "api", "logs"
4. Rename windows to: "development", "backend-api", "application-logs"
5. Move "application-logs" to the end
6. Create a new window called "database" and place it between "backend-api" and "application-logs"
7. Verify the final order and names

**Success Criteria:**
- [ ] All temporary windows removed
- [ ] Windows renamed with meaningful names
- [ ] Windows reordered in logical sequence
- [ ] New "database" window inserted in correct position
- [ ] Final workflow makes sense for a development project

**Solution:**
```bash
# Create initial setup
tmux new-session -s reorg-challenge -n temp1
tmux new-window -n main
tmux new-window -n temp2
tmux new-window -n logs
tmux new-window -n temp3
tmux new-window -n api
tmux new-window -n temp4

# Remove temporary windows
tmux kill-window -t temp1
tmux kill-window -t temp2
tmux kill-window -t temp3
tmux kill-window -t temp4

# Reorder remaining windows
tmux move-window -s api -t 1
tmux move-window -s logs -t 99  # Move to end

# Rename windows
tmux rename-window -t main development
tmux rename-window -t api backend-api
tmux rename-window -t logs application-logs

# Create and position database window
tmux new-window -n database
tmux move-window -s database -t 2

# Verify final organization
tmux list-windows
```

---

### Exercise 3: Multi-Session Window Sharing
**Difficulty:** Hard

**Task:**
Create two separate project sessions, then share a common monitoring window between them.

**Steps:**
1. Create session "project-alpha" with windows: "code", "testing", "build"
2. Create session "project-beta" with windows: "frontend", "backend", "deploy"
3. In "project-alpha", create a monitoring window running `htop`
4. Link this monitoring window to "project-beta"
5. Verify that changes in one session's monitoring window appear in the other
6. Create a shared "logs" window and link it to both sessions
7. Demonstrate switching between sessions and accessing shared windows

**Success Criteria:**
- [ ] Two separate project sessions exist
- [ ] Each session has its own project-specific windows
- [ ] Monitoring window is successfully shared between sessions
- [ ] Changes in shared windows are visible in both sessions
- [ ] Multiple shared windows work correctly
- [ ] You can navigate between sessions and shared windows

**Solution:**
```bash
# Create project-alpha session
tmux new-session -s project-alpha -n code
tmux new-window -n testing
tmux new-window -n build

# Create shared monitoring window
tmux new-window -n monitoring
tmux send-keys "htop" C-m

# Create project-beta session
tmux new-session -s project-beta -n frontend
tmux new-window -n backend
tmux new-window -n deploy

# Link monitoring window to project-beta
tmux switch-client -t project-beta
tmux link-window -s project-alpha:monitoring -t project-beta:monitoring

# Create and link shared logs window
tmux switch-client -t project-alpha
tmux new-window -n shared-logs
tmux send-keys "echo 'Shared logs window'" C-m

tmux switch-client -t project-beta
tmux link-window -s project-alpha:shared-logs -t project-beta:shared-logs

# Test sharing - make changes in one session
tmux switch-client -t project-alpha
tmux select-window -t monitoring
# Press 'q' to quit htop, then restart it

# Verify change appears in project-beta
tmux switch-client -t project-beta
tmux select-window -t monitoring
# Should see htop restarted

# List windows in both sessions to verify
tmux list-windows -t project-alpha
tmux list-windows -t project-beta
```

---

## Real-World Use Cases

### Use Case 1: Full-Stack Developer Workflow

**Scenario:** Maria is a full-stack developer working on a React/Node.js application. She needs to manage frontend development, backend API, database operations, testing, and deployment.

**Professional Window Strategy:**
```bash
# Main development session
tmux new-session -s react-node-app -n frontend

# Frontend development with live reload
tmux split-window -h -p 30
tmux send-keys -t 0 "cd frontend && npm run dev" C-m
tmux send-keys -t 1 "cd frontend && npm run test:watch" C-m

# Backend API development
tmux new-window -n backend-api
tmux split-window -h
tmux send-keys -t 0 "cd backend && npm run dev" C-m
tmux send-keys -t 1 "cd backend && npm run test:watch" C-m

# Database management
tmux new-window -n database
tmux send-keys "mongosh react-node-app" C-m

# Integration testing
tmux new-window -n integration
tmux send-keys "npm run test:integration" C-m

# Production monitoring
tmux new-window -n production
tmux send-keys "ssh production 'pm2 status'" C-m

# Git operations
tmux new-window -n git
tmux send-keys "lazygit" C-m

# Daily workflow: navigate between contexts as needed
tmux select-window -t frontend    # During frontend development
tmux select-window -t backend-api  # When working on API
tmux select-window -t database     # Database queries and management
```

**Benefit:** Maria has a complete development environment where each window serves a specific purpose. She can quickly switch between frontend, backend, database, and other contexts without losing her place or mental context.

---

### Use Case 2: DevOps Engineer Multi-Environment Management

**Scenario:** James is a DevOps engineer managing applications across development, staging, and production environments. He needs to monitor deployments, check logs, and manage infrastructure across all environments.

**Multi-Environment Window Strategy:**
```bash
# Main operations session
tmux new-session -s devops-ops -n dashboards

# Environment monitoring dashboards
tmux split-window -h
tmux split-window -v
tmux send-keys -t 0 "ssh dev 'watch -n 5 kubectl get pods'" C-m
tmux send-keys -t 1 "ssh staging 'watch -n 10 kubectl get pods'" C-m
tmux send-keys -t 2 "ssh prod 'watch -n 30 kubectl get pods'" C-m

# Deployment management
tmux new-window -n deployments
tmux split-window -h
tmux send-keys -t 0 "cd devops && ./deploy-dev.sh" C-m
tmux send-keys -t 1 "cd devops && ./deploy-staging.sh" C-m

# Log aggregation
tmux new-window -n logs
tmux split-window -h
tmux split-window -v
tmux send-keys -t 0 "ssh dev 'tail -f /var/log/app.log'" C-m
tmux send-keys -t 1 "ssh staging 'tail -f /var/log/app.log'" C-m
tmux send-keys -t 2 "ssh prod 'tail -f /var/log/app.log'" C-m

# Infrastructure monitoring
tmux new-window -n infrastructure
tmux send-keys "aws ec2 describe-instances --query 'Reservations[*].Instances[*].{PublicIP:PublicIpAddress,Type:InstanceType,State:State.Name}' --output table" C-m

# Security monitoring
tmux new-window -n security
tmux send-keys "ssh security 'fail2ban-client status'" C-m

# Backup operations
tmux new-window -n backups
tmux send-keys "rclone sync /backups s3:backups/$(date +%Y%m%d) --progress" C-m
```

**Benefit:** James can monitor and manage all environments simultaneously. Each window provides a specific view into the infrastructure, and he can quickly respond to issues across all environments.

---

### Use Case 3: Data Scientist Multi-Project Research

**Scenario:** Dr. Chen is a data scientist working on multiple research projects simultaneously. Each project has different data processing needs, model training, and visualization requirements.

**Research Workflow Strategy:**
```bash
# Main research session
tmux new-session -s research-lab -n current-project

# Current active research
tmux split-window -h -p 40
tmux send-keys -t 0 "jupyter notebook" C-m
tmux send-keys -t 1 "ipython" C-m

# Data processing pipeline
tmux new-window -n data-processing
tmux send-keys "python process_dataset.py --input raw_data.csv --output processed_data.csv" C-m

# Model training (long-running)
tmux new-window -n model-training
tmux send-keys "python train_model.py --dataset processed_data.csv --epochs 100" C-m

# Results visualization
tmux new-window -n visualization
tmux send-keys "python generate_plots.py --results results.json" C-m

# Previous project access (for comparison)
tmux new-window -n previous-research
tmux send-keys "cd ../project-2023 && jupyter notebook" C-m

# Literature review
tmux new-window -n literature
tmux send-keys "evince research-paper.pdf" C-m

# Conference preparation
tmux new-window -n conference
tmux send-keys "cd presentation && pdflatex conference_paper.tex" C-m

# Workflow: Switch between projects as needed
tmux select-window -t current-project    # Active research
tmux select-window -t model-training     # Check training progress
tmux select-window -t previous-research  # Compare with previous work
```

**Benefit:** Dr. Chen can manage multiple research projects simultaneously, with long-running model training continuing in the background while she works on other projects. Each window provides immediate access to different aspects of her research workflow.

---

## P Pro Tips & Best Practices

### Tip 1: Use Consistent Window Naming Conventions

Develop a naming system that makes sense for your workflow and stick to it.

```bash
# Bad - inconsistent names
tmux new-window -n stuff
tmux new-window -n terminal
tmux new-window -n server

# Good - functional naming
tmux new-window -n development
tmux new-window -n testing
tmux new-window -n production
tmux new-window -n monitoring

# Good - project-specific naming
tmux new-window -n frontend-react
tmux new-window -n backend-api
tmux new-window -n database-postgres
tmux new-window -n logs-aggregation
```

### Tip 2: Organize Windows by Workflow, Not Technology

Group windows by how you use them, not what technology they use.

```bash
# Less effective - organized by technology
tmux new-window -n react
tmux new-window -n node
tmux new-window -n postgres
tmux new-window -n redis

# More effective - organized by workflow
tmux new-window -n development
tmux new-window -n testing
tmux new-window -n deployment
tmux new-window -n monitoring
```

### Tip 3: Keep Your Most-Used Windows at the Beginning

Place windows you access frequently at lower index numbers for faster navigation.

```bash
# Optimal ordering for frequent access
tmux new-window -n main        # 0 - most frequent
tmux new-window -n server      # 1 - second most frequent
tmux new-window -n logs        # 2 - third most frequent
tmux new-window -n database    # 3 - less frequent
tmux new-window -n backup      # 4 - least frequent
```

### Tip 4: Use Window Prefix Patterns for Quick Access

Establish naming patterns that make it easy to type window names quickly.

```bash
# Good patterns for quick typing
tmux new-window -n dev     # Short and memorable
tmux new-window -n test    # Easy to type
tmux new-window -n prod    # Consistent abbreviation
tmux new-window -n mon     # Short for monitoring

# Use numbers for sequential access
tmux new-window -n 1-main
tmux new-window -n 2-server
tmux new-window -n 3-logs
```

### Tip 5: Create Window Templates for Common Workflows

Develop standard window setups that you can quickly create for new projects.

```bash
#!/bin/bash
# File: create-dev-workspace.sh
SESSION_NAME=$1

tmux new-session -s $SESSION_NAME -n main -d
tmux new-window -t $SESSION_NAME -n server
tmux new-window -t $SESSION_NAME -n database
tmux new-window -t $SESSION_NAME -n testing
tmux new-window -t $SESSION_NAME -n git

tmux attach -t $SESSION_NAME
```

**Best Practices:**

-  DO: Use descriptive, consistent window names
-  DO: Organize windows by workflow function
-  DO: Keep frequently used windows at lower indices
-  DO: Regularly clean up and reorganize windows
-  DO: Use window linking for shared resources

- L DON'T: Use generic or unclear window names
- L DON'T: Keep dozens of windows in one session
- L DON'T: Mix unrelated tasks in the same window
- L DON'T: Forget that window names are for navigation
- L DON'T: Leave dead or unused windows cluttering your workspace

---

## Common Pitfalls & Troubleshooting

### Pitfall 1: Window Name Conflicts and Confusion

**Symptom:** You have multiple windows with similar names and can't remember which is which, or you try to select a window but get the wrong one.

**Cause:** Poor naming conventions or using generic names that don't clearly distinguish between different purposes.

**Solution:**
Use more specific, descriptive names and establish naming conventions:

```bash
# Problem - generic names
tmux new-window -n server
tmux new-window -n server
tmux new-window -n test

# Solution - specific names
tmux new-window -n api-server
tmux new-window -n database-server
tmux new-window -n integration-test

# Add prefixes for organization
tmux new-window -n dev-api-server
tmux new-window -n prod-api-server
tmux new-window -n staging-api-server
```

**Pro Tip:** Use patterns that make sense for your workflow:
```bash
# Environment prefix
tmux new-window -n dev-main
tmux new-window -n staging-main
tmux new-window -n prod-main

# Technology prefix
tmux new-window -n react-frontend
tmux new-window -s node-backend
tmux new-window -n pg-database
```

---

### Pitfall 2: Too Many Windows, Navigation Hell

**Symptom:** You have 15+ windows in one session and spend more time navigating than working.

**Cause:** Treating windows like temporary terminals instead of organized workspaces.

**Solution:**
Use sessions for major separation and keep windows focused:

```bash
# Instead of one session with many windows:
# session: work
# windows: project1, project1-test, project1-db, project2, project2-test, project2-db...

# Use separate sessions:
tmux new-session -s project1
tmux new-window -n test
tmux new-window -n database

tmux new-session -s project2
tmux new-window -n test
tmux new-window -n database

# Or use session groups:
tmux new-session -s client-project1
tmux new-session -s client-project2
```

**Window Management Strategy:**
- Keep 3-7 windows per session maximum
- Use sessions for major project separation
- Kill windows when tasks are complete
- Regular cleanup of unused windows

---

### Pitfall 3: Lost Window After Navigation

**Symptom:** You navigate between windows and lose track of where you started or where you were going.

**Cause:** No clear navigation strategy or mental model of window organization.

**Solution:**
Use `tmux last-window` to toggle between two windows and establish navigation patterns:

```bash
# Toggle between two related windows
tmux select-window -t editor
# ... do some work ...
tmux last-window  # Go back to previous window
# ... do something else ...
tmux last-window  # Back to editor

# Use sequential navigation for workflows
tmux select-window -t build
tmux next-window      # Go to testing
tmux next-window      # Go to deployment
tmux previous-window  # Back to testing

# Create navigation aliases in your .bashrc:
alias tnext='tmux next-window'
alias tprev='tmux previous-window'
alias tlast='tmux last-window'
```

**Navigation Patterns:**
- Use `last-window` for quick toggles between two related windows
- Use sequential navigation for linear workflows
- Use name-based navigation for jumping to specific contexts
- Use index-based navigation for frequently accessed windows

---

### Pitfall 4: Accidentally Closing Wrong Window

**Symptom:** You mean to close one window but accidentally close a different one, losing important work or processes.

**Cause:** Not verifying which window you're in before taking destructive actions.

**Solution:**
Always check your current window before closing or killing:

```bash
# Check which window you're in
tmux display-message -p '#W'

# Or use the status bar (it shows current window name)
# Look at the bottom of your terminal

# Only then close if you're sure
tmux kill-window

# Better yet, be specific about which window to kill
tmux kill-window -t temp-window
tmux kill-window -t 3
```

**Safety Practices:**
- Always verify your current location before destructive actions
- Use specific window names/indices when killing
- Keep temporary windows clearly marked with "temp" prefix
- Use `tmux list-windows` to see all windows before cleanup

---

### Pitfall 5: Window Layout Disorganization

**Symptom:** Your windows have no logical order, making navigation counter-intuitive and inefficient.

**Cause:** Adding windows as needed without considering workflow organization.

**Solution:**
Regularly reorganize windows to match your actual workflow:

```bash
# Check current organization
tmux list-windows

# Reorder based on frequency of use
tmux move-window -s important-window -t 0
tmux move-window -s frequent-window -t 1

# Group related windows together
tmux move-window -s build -t 2
tmux move-window -s test -t 3
tmux move-window -s deploy -t 4

# Move less frequently used windows to the end
tmux move-window -s reference -t 99
tmux move-window -s documentation -t 99

# Verify new organization
tmux list-windows
```

**Organization Strategy:**
1. Most frequently used windows first (indices 0-2)
2. Related workflow windows grouped together
3. Reference/infrequently used windows at the end
4. Clear, logical flow from left to right

---

## Quick Reference

| Command | Description | Example |
|---------|-------------|---------|
| `tmux new-window -n name` | Create named window | `tmux new-window -n server` |
| `tmux select-window -t index` | Select window by index | `tmux select-window -t 0` |
| `tmux select-window -t name` | Select window by name | `tmux select-window -t editor` |
| `tmux next-window` | Go to next window | `tmux next-window` |
| `tmux previous-window` | Go to previous window | `tmux previous-window` |
| `tmux last-window` | Go to last used window | `tmux last-window` |
| `tmux rename-window new-name` | Rename current window | `tmux rename-window main` |
| `tmux move-window -t index` | Move window to position | `tmux move-window -t 2` |
| `tmux kill-window` | Kill current window | `tmux kill-window` |
| `tmux list-windows` | List all windows | `tmux list-windows` |
| `tmux link-window -s src -t dest` | Link window between sessions | `tmux link-window -s session1:logs -t session2:logs` |

---

## What's Next

In the next lesson, you'll learn:
- Advanced pane operations and splitting strategies
- Resizing, zooming, and managing panes
- Complex pane layouts and organizations
- Pane navigation and selection techniques
- Professional pane management workflows

**Recommended Practice:**

Before moving to the next lesson, master these essential skills:
1. Create sessions with 5-7 well-organized windows
2. Practice all three navigation methods (index, name, sequential)
3. Reorganize windows to optimize your workflow
4. Set up window linking between sessions
5. Create a window template script for your common workflow

**Additional Resources:**
- tmux window management man page: `man tmux | grep -A 15 "WINDOWS"`
- Advanced window patterns: https://github.com/tmux/tmux/wiki/Window-Management
- Practice different naming conventions to find what works for you

---

**You've completed Lesson 3! You now have professional-level window management skills. Your terminal workflow is becoming organized and efficient!** <�
