# Lesson 6: Common Development Layouts

**Module:** Module 2 - Advanced Layouts & Automation
**Lesson Duration:** 25-30 minutes
**Skill Level:** Intermediate

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Recognize and implement 8 professional development layout patterns
- Choose the right layout for different development scenarios
- Create efficient pane arrangements for maximum productivity
- Understand when to use multiple windows vs complex pane layouts
- Build layouts that scale from simple projects to complex microservices

---

## Overview

As developers, we spend hours staring at our terminal setup. A well-organized layout isn't just about looking professional - it's about cognitive efficiency, context switching, and maintaining flow state.

In this lesson, you'll discover time-tested layout patterns used by professional developers across different domains. These layouts solve real problems: monitoring multiple services, maintaining context while debugging, and reducing the mental overhead of constant window switching.

**Why This Matters:**

A poorly organized layout costs you mental energy with every task switch. A great layout becomes invisible - it works so well you forget about it and focus completely on your code. Whether you're building a React app, managing Kubernetes clusters, or debugging distributed systems, the right layout transforms your productivity.

After this lesson, you'll never start a project wondering "how should I organize this?" again. You'll have a toolbox of proven patterns ready to deploy instantly.

---

## Core Concepts

### Layout Design Principles

**1. Minimize Context Switching**
- Arrange related tools side-by-side
- Keep frequently used information visible
- Reduce the need to switch windows or tabs

**2. Screen Real Estate Optimization**
- Larger panes for primary focus areas
- Smaller panes for secondary monitoring
- Reserve vertical space for status/feedback information

**3. Flow State Maintenance**
- Layout should support your natural workflow
- Critical information always visible
- Minimal disruption during deep work sessions

### Layout Categories

**Development Layouts:**
- Code-centric layouts for feature development
- Testing layouts for TDD and debugging
- Review layouts for code analysis

**Monitoring Layouts:**
- Service monitoring for microservices
- Log aggregation layouts
- System resource monitoring

**Specialized Layouts:**
- Data science workflows
- DevOps operations
- Database administration

---

## Command Reference

### Layout Management Commands

**Main Layout Options:**
```bash
# Even horizontal split (50/50)
tmux split-window -h

# Even vertical split (50/50)
tmux split-window -v

# Split with percentage
tmux split-window -h -p 30  # Left pane 30%, right pane 70%
tmux split-window -v -p 70  # Top pane 70%, bottom pane 30%

# Create new window
tmux new-window -n window-name
```

**Pane Navigation:**
```bash
# Navigate by direction
tmux select-pane -U  # Up
tmux select-pane -D  # Down
tmux select-pane -L  # Left
tmux select-pane -R  # Right

# Navigate by index
tmux select-pane -t 0
tmux select-pane -t 1

# Show all panes
tmux list-panes
```

**Pane Resizing:**
```bash
# Resize by 5 cells
tmux resize-pane -L 5  # Move left border left
tmux resize-pane -R 5  # Move left border right
tmux resize-pane -U 5  # Move top border up
tmux resize-pane -D 5  # Move top border down

# Zoom/unzoom pane (temporarily fullscreen)
tmux resize-pane -Z
```

**Layout Templates:**
```bash
# Apply predefined layout
tmux select-layout even-horizontal
tmux select-layout even-vertical
tmux select-layout main-horizontal
tmux select-layout main-vertical
tmux select-layout tiled
```

---

## Practical Examples

### Example 1: Full-Stack Web Development Layout

**Scenario:** Building a React + Node.js + PostgreSQL application with hot reloading and real-time log monitoring.

**Solution:**
```bash
# Create main development session
tmux new-session -s webapp -n editor

# Window 0: Editor + Terminal (70/30 split)
tmux split-window -h -p 30
tmux select-pane -t 0  # Focus back to editor pane

# Window 1: Development Servers
tmux new-window -n servers
tmux split-window -h
tmux select-pane -t 0
tmux send-keys "cd frontend && npm run dev" C-m
tmux select-pane -t 1
tmux send-keys "cd backend && npm run dev" C-m

# Window 2: Database + Logs
tmux new-window -n db
tmux split-window -v -p 30
tmux select-pane -t 0
tmux send-keys "pg_isready -h localhost" C-m
tmux select-pane -t 1
tmux send-keys "cd backend && tail -f logs/app.log" C-m

# Window 3: Git Operations
tmux new-window -n git
tmux send-keys "git status" C-m

# Return to editor window
tmux select-window -t editor
```

**Expected Result:**
```
Session: webapp
 Window 0: editor
    Pane 0: [70%] Vim/VSCode
    Pane 1: [30%] Terminal commands
 Window 1: servers
    Pane 0: [50%] React dev server (localhost:3000)
    Pane 1: [50%] Node.js API (localhost:8000)
 Window 2: db
    Pane 0: [70%] PostgreSQL shell
    Pane 1: [30%] Application logs
 Window 3: git
     Pane 0: Git operations
```

**Explanation:**
This layout keeps your primary workflow (coding) in Window 0 with instant terminal access. Development servers run in the background in Window 1. Database access and logs are available in Window 2 for quick debugging. Git operations have their own focused window to avoid context switching.

---

### Example 2: Microservices Monitoring Dashboard

**Scenario:** Managing a microservices architecture with 5 services: API Gateway, User Service, Order Service, Payment Service, and Notification Service.

**Solution:**
```bash
# Create monitoring session
tmux new-session -s microservices -n overview

# Window 0: Service Overview (4-quadrant layout)
tmux split-window -h
tmux split-window -v
tmux select-pane -t 0
tmux split-window -v

# Configure each quadrant
tmux select-pane -t 0
tmux send-keys "watch -n 5 'curl -s http://api-gateway:3000/health'" C-m

tmux select-pane -t 1
tmux send-keys "watch -n 5 'curl -s http://user-service:3001/health'" C-m

tmux select-pane -t 2
tmux send-keys "watch -n 5 'curl -s http://order-service:3002/health'" C-m

tmux select-pane -t 3
tmux send-keys "watch -n 5 'curl -s http://payment-service:3003/health'" C-m

# Window 1: Service Logs
tmux new-window -n logs
tmux split-window -h -p 20  # 20% for service selector

# Service selector pane
tmux select-pane -t 0
tmux send-keys "echo 'Select service to monitor:' && ls -1 services/" C-m

# Main log viewing pane
tmux select-pane -t 1
tmux send-keys "echo 'Ready to display logs...'" C-m

# Window 2: Database and Cache
tmux new-window -n data
tmux split-window -v
tmux select-pane -t 0
tmux send-keys "redis-cli monitor" C-m
tmux select-pane -t 1
tmux send-keys "watch -n 10 'pg_isready -h postgres'" C-m

# Window 3: System Resources
tmux new-window -n system
tmux split-window -h
tmux select-pane -t 0
tmux send-keys "htop" C-m
tmux select-pane -t 1
tmux send-keys "docker ps" C-m
```

**Expected Result:**
```
Session: microservices
 Window 0: overview (4-quadrant health check)
    Pane 0: API Gateway health
    Pane 1: User Service health
    Pane 2: Order Service health
    Pane 3: Payment Service health
 Window 1: logs
    Pane 0: [20%] Service selector
    Pane 1: [80%] Log output
 Window 2: data
    Pane 0: Redis monitor
    Pane 1: PostgreSQL status
 Window 3: system
     Pane 0: htop (system resources)
     Pane 1: Docker container status
```

**Explanation:**
The 4-quadrant overview gives you instant visibility into all critical services. Logs window uses a narrow selector pane to switch between different service logs quickly. Data window monitors your persistence layers. System window tracks overall infrastructure health.

---

### Example 3: Data Science Workflow Layout

**Scenario:** Machine learning development requiring Jupyter notebooks, GPU monitoring, data preprocessing, and experiment tracking.

**Solution:**
```bash
# Create ML development session
tmux new-session -s ml-project -n notebook

# Window 0: Jupyter + Terminal
tmux split-window -h -p 25  # 25% for terminal
tmux select-pane -t 0
tmux send-keys "jupyter lab --no-browser --port=8888" C-m
tmux select-pane -t 1
tmux send-keys "echo 'Terminal ready for experiments'" C-m

# Window 1: GPU Monitoring + Training
tmux new-window -n training
tmux split-window -v -p 30  # 30% for GPU monitor
tmux select-pane -t 0
tmux send-keys "watch -n 2 nvidia-smi" C-m
tmux select-pane -t 1
tmux send-keys "echo 'Ready to start training...'" C-m

# Window 2: Data Processing
tmux new-window -n data
tmux split-window -h
tmux select-pane -t 0
tmux send-keys "python -c 'import pandas as pd; print(\"Pandas ready\")'" C-m
tmux select-pane -t 1
tmux send-keys "python -c 'import numpy as np; print(\"NumPy ready\")'" C-m

# Window 3: Experiment Tracking
tmux new-window -n experiments
tmux split-window -v
tmux select-pane -t 0
tmux send-keys "mlflow ui" C-m
tmux select-pane -t 1
tmux send-keys "tensorboard --logdir=logs" C-m

# Return to notebook window
tmux select-window -t notebook
```

**Expected Result:**
```
Session: ml-project
 Window 0: notebook
    Pane 0: [75%] Jupyter Lab server
    Pane 1: [25%] Terminal for quick commands
 Window 1: training
    Pane 0: [30%] GPU monitoring (nvidia-smi)
    Pane 1: [70%] Model training execution
 Window 2: data
    Pane 0: [50%] Data preprocessing (pandas)
    Pane 1: [50%] Numerical computing (numpy)
 Window 3: experiments
     Pane 0: MLflow tracking UI
     Pane 1: TensorBoard visualization
```

**Explanation:**
This layout keeps Jupyter accessible while providing terminal access for quick tests. GPU monitoring prevents expensive GPU time waste during training. Separate data processing window avoids cluttering the main workspace. Experiment tracking tools run in dedicated window for monitoring model performance.

---

### Example 4: DevOps Deployment Layout

**Scenario:** Managing a multi-environment deployment pipeline with CI/CD monitoring, server access, and rollback capabilities.

**Solution:**
```bash
# Create DevOps session
tmux new-session -s deployment -n pipeline

# Window 0: CI/CD Pipeline Monitoring
tmux split-window -v -p 20  # 20% for command input
tmux select-pane -t 1
tmux send-keys "watch -n 10 'gh run list --limit 5'" C-m
tmux select-pane -t 0
tmux send-keys "echo 'Deployment commands ready...'" C-m

# Window 1: Environment Servers (3-pane split)
tmux new-window -n environments
tmux split-window -h
tmux split-window -v
tmux select-pane -t 0
tmux split-window -v

# Configure environment panes
tmux select-pane -t 0
tmux send-keys "ssh dev-server 'tail -f /var/log/app.log'" C-m

tmux select-pane -t 1
tmux send-keys "ssh staging-server 'tail -f /var/log/app.log'" C-m

tmux select-pane -t 2
tmux send-keys "ssh prod-server 'tail -f /var/log/app.log'" C-m

# Window 2: Database Operations
tmux new-window -n database
tmux split-window -h
tmux select-pane -t 0
tmux send-keys "echo 'Database connection ready'" C-m
tmux select-pane -t 1
tmux send-keys "echo 'Migration scripts ready'" C-m

# Window 3: Monitoring & Alerts
tmux new-window -n monitoring
tmux split-window -v
tmux select-pane -t 0
tmux send-keys "kubectl top pods" C-m
tmux select-pane -t 1
tmux send-keys "kubectl get events --sort-by=.metadata.creationTimestamp" C-m

# Window 4: Rollback Procedures
tmux new-window -n rollback
tmux send-keys "echo 'Rollback commands loaded:'" C-m
tmux send-keys "echo '  - git revert HEAD'" C-m
tmux send-keys "echo '  - kubectl rollout undo deployment/app'" C-m
```

**Expected Result:**
```
Session: deployment
 Window 0: pipeline
    Pane 0: [20%] Deployment commands
    Pane 1: [80%] GitHub Actions monitoring
 Window 1: environments (3-pane)
    Pane 0: Dev server logs
    Pane 1: Staging server logs
    Pane 2: Production server logs
 Window 2: database
    Pane 0: Database connection
    Pane 1: Migration scripts
 Window 3: monitoring
    Pane 0: Kubernetes pod metrics
    Pane 1: Cluster events
 Window 4: rollback
     Pane 0: Rollback procedures
```

**Explanation:**
CI/CD monitoring in Window 0 provides visibility into deployment status. Environment logs window enables quick comparison across dev/staging/prod. Database window provides access for data migrations and queries. Monitoring window tracks infrastructure health. Dedicated rollback window ensures quick recovery from failed deployments.

---

### Example 5: Debugging Layout for Complex Issues

**Scenario:** Debugging a production issue across multiple services, requiring log analysis, database queries, API testing, and system monitoring.

**Solution:**
```bash
# Create debugging session
tmux new-session -s debug-production -n investigation

# Window 0: Primary Investigation (4-pane layout)
tmux split-window -h
tmux split-window -v
tmux select-pane -t 0
tmux split-window -v

# Configure investigation panes
tmux select-pane -t 0
tmux send-keys "ssh prod-server 'journalctl -u app.service -f'" C-m

tmux select-pane -t 1
tmux send-keys "ssh prod-server 'tail -f /var/log/nginx/error.log'" C-m

tmux select-pane -t 2
tmux send-keys "ssh db-server 'tail -f /var/log/postgresql/postgresql.log'" C-m

tmux select-pane -t 3
tmux send-keys "echo 'Test commands ready...'" C-m

# Window 1: API Testing
tmux new-window -n api-test
tmux split-window -v -p 30
tmux select-pane -t 0
tmux send-keys "echo 'API Testing Environment'" C-m
tmux select-pane -t 1
tmux send-keys "curl -v https://api.example.com/health" C-m

# Window 2: Database Investigation
tmux new-window -n db-debug
tmux send-keys "psql -h prod-db -U admin -d production" C-m

# Window 3: System Metrics
tmux new-window -n metrics
tmux split-window -h
tmux select-pane -t 0
tmux send-keys "ssh prod-server 'top -p $(pgrep app)'" C-m
tmux select-pane -t 1
tmux send-keys "ssh prod-server 'iostat -x 1'" C-m

# Window 4: Communication Log
tmux new-window -n notes
tmux send-keys "echo '=== DEBUG SESSION: $(date) ==='" C-m
tmux send-keys "echo 'Issue: [Describe issue here]'" C-m
tmux send-keys "echo 'Steps taken:'" C-m
```

**Expected Result:**
```
Session: debug-production
 Window 0: investigation (4-pane analysis)
    Pane 0: Application logs
    Pane 1: Nginx error logs
    Pane 2: Database logs
    Pane 3: Command testing
 Window 1: api-test
    Pane 0: [30%] Test commands
    Pane 1: [70%] API response output
 Window 2: db-debug
    Pane 0: PostgreSQL shell
 Window 3: metrics
    Pane 0: Application process monitoring
    Pane 1: System I/O statistics
 Window 4: notes
     Pane 0: Investigation notes and commands
```

**Explanation:**
This layout provides comprehensive visibility into all potential failure points. The 4-pane investigation window shows logs from different services simultaneously. API testing window enables rapid endpoint verification. Database window allows direct data investigation. Metrics window tracks system resource usage. Notes window documents findings and commands for post-mortem analysis.

---

### Example 6: Code Review Layout

**Scenario:** Performing thorough code review requiring multiple file comparison, test execution, and git operations.

**Solution:**
```bash
# Create code review session
tmux new-session -s review -n files

# Window 0: File Comparison (3-pane layout)
tmux split-window -h -p 20  # 20% for file list
tmux select-pane -t 1
tmux split-window -v -p 50  # Split remaining evenly

# Configure review panes
tmux select-pane -t 0
tmux send-keys "git diff --name-only HEAD~1" C-m

tmux select-pane -t 1
tmux send-keys "git diff HEAD~1 HEAD -- src/components/Button.jsx" C-m

tmux select-pane -t 2
tmux send-keys "git show HEAD~1:src/components/Button.jsx" C-m

# Window 1: Test Execution
tmux new-window -n tests
tmux split-window -h
tmux select-pane -t 0
tmux send-keys "npm test -- --watch --coverage" C-m
tmux select-pane -t 1
tmux send-keys "npm run test:integration" C-m

# Window 2: Git Operations
tmux new-window -n git
tmux split-window -v
tmux select-pane -t 0
tmux send-keys "git log --oneline -10" C-m
tmux select-pane -t 1
tmux send-keys "git status" C-m

# Window 3: Documentation Review
tmux new-window -n docs
tmux send-keys "vim README.md" C-m

# Window 4: Build Verification
tmux new-window -n build
tmux send-keys "npm run build" C-m
```

**Expected Result:**
```
Session: review
 Window 0: files (3-pane comparison)
    Pane 0: [20%] Changed files list
    Pane 1: [40%] Current version diff
    Pane 2: [40%] Previous version
 Window 1: tests
    Pane 0: [50%] Unit tests with coverage
    Pane 1: [50%] Integration tests
 Window 2: git
    Pane 0: Git log
    Pane 1: Git status
 Window 3: docs
    Pane 0: Documentation review
 Window 4: build
     Pane 0: Build process
```

**Explanation:**
File comparison window shows changed files list, current version diff, and previous version side-by-side for efficient review. Test windows run unit and integration tests simultaneously. Git window provides commit history and status information. Documentation window allows review of updated documentation. Build window verifies changes don't break the build process.

---

### Example 7: Mobile Development Layout

**Scenario:** React Native development requiring simulator/emulator management, Metro bundler, and platform-specific debugging.

**Solution:**
```bash
# Create mobile development session
tmux new-session -s mobile-app -n code

# Window 0: Code + Terminal (70/30 split)
tmux split-window -h -p 30
tmux select-pane -t 0

# Window 1: Development Servers
tmux new-window -n servers
tmux split-window -v
tmux select-pane -t 0
tmux send-keys "npx react-native start" C-m
tmux select-pane -t 1
tmux send-keys "echo 'Metro bundler running...'" C-m

# Window 2: iOS Development
tmux new-window -n ios
tmux split-window -h
tmux select-pane -t 0
tmux send-keys "npx react-native run-ios" C-m
tmux select-pane -t 1
tmux send-keys "echo 'iOS simulator ready...'" C-m

# Window 3: Android Development
tmux new-window -n android
tmux split-window -h
tmux select-pane -t 0
tmux send-keys "npx react-native run-android" C-m
tmux select-pane -t 1
tmux send-keys "adb logcat *:S ReactNative:V ReactNativeJS:V" C-m

# Window 4: Debugging
tmux new-window -n debug
tmux split-window -v
tmux select-pane -t 0
tmux send-keys "echo 'React DevTools: http://localhost:8097'" C-m
tmux select-pane -t 1
tmux send-keys "echo 'Flipper: http://localhost:8091'" C-m

# Return to code window
tmux select-window -t code
```

**Expected Result:**
```
Session: mobile-app
 Window 0: code
    Pane 0: [70%] Code editor
    Pane 1: [30%] Terminal commands
 Window 1: servers
    Pane 0: Metro bundler
    Pane 1: Server status
 Window 2: ios
    Pane 0: iOS build/run
    Pane 1: iOS simulator info
 Window 3: android
    Pane 0: Android build/run
    Pane 1: Android logcat
 Window 4: debug
     Pane 0: React DevTools
     Pane 1: Flipper debugger
```

**Explanation:**
Mobile development requires managing platform-specific tools. Code window provides standard development environment. Servers window runs Metro bundler. Platform-specific windows (iOS/Android) handle building and running on simulators/emulators. Debug window provides access to platform debugging tools.

---

### Example 8: Game Development Layout

**Scenario:** Unity game development requiring editor, build processes, asset management, and performance profiling.

**Solution:**
```bash
# Create game development session
tmux new-session -s game-dev -n project

# Window 0: Terminal Operations
tmux split-window -h -p 25
tmux select-pane -t 1
tmux send-keys "echo 'Unity project management terminal'" C-m
tmux select-pane -t 0
tmux send-keys "echo 'Build commands ready...'" C-m

# Window 1: Build Pipeline
tmux new-window -n build
tmux split-window -v
tmux select-pane -t 0
tmux send-keys "watch -n 5 'find Assets -name \"*.meta\" | wc -l && echo \"meta files\"'" C-m
tmux select-pane -t 1
tmux send-keys "echo 'Build system ready...'" C-m

# Window 2: Version Control
tmux new-window -n git
tmux split-window -h
tmux select-pane -t 0
tmux send-keys "git status --porcelain" C-m
tmux select-pane -t 1
tmux send-keys "git lfs track" C-m

# Window 3: Testing
tmux new-window -n testing
tmux split-window -v
tmux select-pane -t 0
tmux send-keys "echo 'Unity Test Runner ready...'" C-m
tmux select-pane -t 1
tmux send-keys "echo 'Performance profiling...'" C-m

# Window 4: Documentation
tmux new-window -n docs
tmux send-keys "vim DESIGN.md" C-m
```

**Expected Result:**
```
Session: game-dev
 Window 0: project
    Pane 0: [25%] Build commands
    Pane 1: [75%] General terminal
 Window 1: build
    Pane 0: Asset monitoring
    Pane 1: Build processes
 Window 2: git
    Pane 0: Git status
    Pane 1: Git LFS tracking
 Window 3: testing
    Pane 0: Unity Test Runner
    Pane 1: Performance profiling
 Window 4: docs
     Pane 0: Documentation
```

**Explanation:**
Game development often involves heavy IDE usage (Unity Editor) with terminal support for build processes, version control, and testing. This layout keeps terminal operations organized while leaving most screen space for the Unity Editor itself.

---

## Hands-On Exercises

### Exercise 1: Build Your First Development Layout
**Difficulty:** Easy

**Task:**
Create a basic web development layout with code editing, server monitoring, and git operations.

**Steps:**
1. Create a new session named "practice-webapp"
2. Set up Window 0 with a 70/30 horizontal split (editor + terminal)
3. Create Window 1 for development servers
4. Create Window 2 for git operations
5. Navigate between all windows and panes to verify setup

**Success Criteria:**
- [ ] Session "practice-webapp" exists with 3 windows
- [ ] Window 0 has 70/30 horizontal split
- [ ] All windows are named appropriately
- [ ] You can navigate to any window/pane efficiently

**Solution:**
```bash
# Create session with first window
tmux new-session -s practice-webapp -n code

# Create 70/30 split in code window
tmux split-window -h -p 30

# Create server window
tmux new-window -n servers

# Create git window
tmux new-window -n git

# Return to code window
tmux select-window -t code

# Verify setup
tmux list-windows
tmux list-panes
```

---

### Exercise 2: Microservices Monitoring Layout
**Difficulty:** Medium

**Task:**
Build a 4-quadrant monitoring layout for 4 different microservices with health checks.

**Steps:**
1. Create session "microservices-monitor"
2. Create a 4-quadrant layout using split commands
3. In each pane, set up a simulated health check command
4. Create a second window for log aggregation
5. Test the layout by running the health checks

**Success Criteria:**
- [ ] 4-quadrant layout created successfully
- [ ] Each quadrant contains a health check command
- [ ] Log aggregation window created
- [ ] All panes show expected output

**Solution:**
```bash
# Create monitoring session
tmux new-session -s microservices-monitor -n overview

# Create 4-quadrant layout
tmux split-window -h
tmux split-window -v
tmux select-pane -t 0
tmux split-window -v

# Set up health checks in each quadrant
tmux select-pane -t 0
tmux send-keys "watch -n 3 'echo \"Service 1: OK\"'" C-m

tmux select-pane -t 1
tmux send-keys "watch -n 3 'echo \"Service 2: OK\"'" C-m

tmux select-pane -t 2
tmux send-keys "watch -n 3 'echo \"Service 3: OK\"'" C-m

tmux select-pane -t 3
tmux send-keys "watch -n 3 'echo \"Service 4: OK\"'" C-m

# Create log window
tmux new-window -n logs
tmux send-keys "echo 'Log aggregation ready...'" C-m

# Verify layout
tmux select-window -t overview
tmux list-panes
```

---

### Exercise 3: Custom Layout for Your Project
**Difficulty:** Hard

**Task:**
Design and build a custom layout for your actual development workflow based on your current project.

**Steps:**
1. Analyze your current development needs
2. Plan the optimal session/window/pane structure
3. Implement the layout with appropriate names and splits
4. Add simulated services or commands relevant to your workflow
5. Document why you chose this layout structure

**Success Criteria:**
- [ ] Layout addresses your specific development needs
- [ ] Logical organization of windows and panes
- [ ] Appropriate naming convention used
- [ ] Layout can be sustained for long-term use
- [ ] Documentation explains design decisions

**Solution:**
```bash
# Example solution (customize based on your needs)
# This is a template - modify for your specific project

tmux new-session -s my-project -n development

# Main development window - code + terminal
tmux split-window -h -p 30

# Testing window
tmux new-window -n testing
tmux split-window -h

# Services window
tmux new-window -n services
tmux split-window -v

# Database window
tmux new-window -n database

# Git operations window
tmux new-window -n git

# Return to main development window
tmux select-window -t development

# Add your project-specific commands in each pane
```

---

## Real-World Use Cases

### Use Case 1: Startup CTO Managing Multiple Products

**Scenario:** Sarah is CTO at a startup running 3 different products: SaaS platform, mobile app, and API service. She needs to monitor all products while managing development.

**Layout Strategy:**
```bash
# Create master session for all products
tmux new-session -s startup-master -n overview

# Window 0: Product Health Dashboard (6-pane layout)
tmux split-window -h
tmux split-window -v
tmux select-pane -t 0
tmux split-window -v
tmux select-pane -t 2
tmux split-window -v

# Configure product monitoring
tmux send-keys -t 0 "curl -s https://api.saasapp.com/health" C-m
tmux send-keys -t 1 "curl -s https://api.mobileapp.com/health" C-m
tmux send-keys -t 2 "curl -s https://api.public-api.com/health" C-m
tmux send-keys -t 3 "echo 'Database Cluster Status'" C-m
tmux send-keys -t 4 "echo 'CD Pipeline Status'" C-m
tmux send-keys -t 5 "echo 'System Alerts'" C-m

# Individual product sessions
tmux new-session -s saas-platform -d
tmux new-session -s mobile-backend -d
tmux new-session -s public-api -d
```

**Benefit:** Sarah can monitor all critical systems in one window while switching between detailed product sessions as needed.

---

### Use Case 2: Freelancer Managing Client Projects

**Scenario:** Alex is a freelancer working on 4 different client projects with different tech stacks. He needs to maintain context switching while keeping projects isolated.

**Layout Strategy:**
```bash
# Create isolated sessions for each client
tmux new-session -s client-acme -d -n development
tmux send-keys -t client-acme "cd ~/clients/acme && rails s" C-m

tmux new-session -s client-techcorp -d -n development
tmux send-keys -t client-techcorp "cd ~/clients/techcorp && npm run dev" C-m

tmux new-session -s client-startup -d -n development
tmux send-keys -t client-startup "cd ~/clients/startup && docker-compose up" C-m

tmux new-session -s client-enterprise -d -n development
tmux send-keys -t client-enterprise "cd ~/clients/enterprise && python manage.py runserver" C-m

# Create coordination session
tmux new-session -s freelancer-coordination
tmux new-window -n project-status
tmux send-keys "echo 'Project Overview:' && tmux ls" C-m
tmux new-window -n communications
tmux send-keys "echo 'Email/Slack ready'" C-m
```

**Benefit:** Complete isolation between client projects while maintaining bird's-eye view of all work.

---

### Use Case 3: DevOps Team On-Call Rotation

**Scenario:** DevOps team needs standardized layouts for on-call engineers to monitor production systems across multiple regions.

**Standardized Layout:**
```bash
# Template for on-call monitoring
tmux new-session -s oncall-$(date +%Y%m%d) -n critical-alerts

# Window 0: Critical Services (4-quadrant)
tmux split-window -h
tmux split-window -v
tmux select-pane -t 0
tmux split-window -v

# Monitor critical services
tmux send-keys -t 0 "ssh us-east-1 'kubectl get pods --all-namespaces'" C-m
tmux send-keys -t 1 "ssh us-west-2 'kubectl get pods --all-namespaces'" C-m
tmux send-keys -t 2 "ssh eu-west-1 'kubectl get pods --all-namespaces'" C-m
tmux send-keys -t 3 "ssh ap-southeast-1 'kubectl get pods --all-namespaces'" C-m

# Window 1: Application Logs
tmux new-window -n app-logs
tmux split-window -h
tmux send-keys -t 0 "tail -f /var/log/app.log" C-m
tmux send-keys -t 1 "tail -f /var/log/error.log" C-m

# Window 2: System Metrics
tmux new-window -n metrics
tmux send-keys "htop" C-m

# Window 3: Incident Response
tmux new-window -n incident
tmux send-keys "echo 'Incident Response Procedures Loaded'" C-m
```

**Benefit:** Standardized layout ensures any on-call engineer can quickly understand system status and respond to incidents.

---

## P Pro Tips & Best Practices

### Tip 1: Layout Templates Save Mental Energy

Create layout templates for common project types and store them as shell scripts. This eliminates the mental overhead of setting up environments.

```bash
#!/bin/bash
# webapp-layout.sh
tmux new-session -s $1 -n code
tmux split-window -h -p 30
tmux new-window -n servers
tmux new-window -n git
tmux select-window -t code
```

### Tip 2: Use Percentage-Based Splits

Absolute splits (50/50) rarely work well across different screen sizes. Use percentage-based splits for consistent layouts.

```bash
# Good - adapts to screen size
tmux split-window -h -p 30  # Always 30% for terminal

# Less consistent across screens
tmux split-window -h  # Exactly 50/50, might be too small on small screens
```

### Tip 3: Reserve Space for Status Information

Always include a pane or window for status monitoring - it prevents context switching to check if services are running.

```bash
# Include a small monitoring pane
tmux split-window -h -p 20
tmux send-keys "watch -n 5 'pm2 list'" C-m
```

### Tip 4: Layout Should Match Your Mental Model

Organize windows by how you think about your project, not by technology. Function over technology.

```bash
# Think in terms of workflow stages, not tools
tmux new-window -n development    # Instead of "vim" or "vscode"
tmux new-window -n testing        # Instead of "jest" or "pytest"
tmux new-window -n deployment     # Instead of "docker" or "kubectl"
```

### Tip 5: Test Layouts Before Committing

Spend 15 minutes working in a new layout before making it your standard. If you find yourself fighting the layout, adjust it.

### Tip 6: Keep Primary Workflow in Window 0

Your main development work should stay in Window 0. Additional windows are for supporting tasks, not primary work.

### Tip 7: Consider Screen Size Differences

Test layouts on different screen sizes. A layout that works on your 34" monitor might be unusable on your laptop.

**Best Practices:**

-  DO: Create layout templates for repeatable setups
-  DO: Use percentage-based splits for consistency
-  DO: Include monitoring/status panes
-  DO: Keep primary workflow in Window 0
-  DO: Test layouts before standardizing

- L DON'T: Use absolute splits without considering screen size
- L DON'T: Create overly complex pane layouts
- L DON'T: Mix unrelated services in the same window
- L DON'T: Forget to include error/log monitoring
- L DON'T: Ignore accessibility needs (small fonts, contrast)

---

## Common Pitfalls & Troubleshooting

### Pitfall 1: Too Many Tiny Panes

**Symptom:** You've created 6+ panes and each is so small you can't read output effectively.

**Cause:** Over-optimizing for information density without considering usability.

**Solution:**
- Limit to 2-4 panes per window maximum
- Use additional windows for extra contexts
- Consider tmux zoom (`prefix + z`) to temporarily expand panes
- Focus on most important information being visible

```bash
# Instead of 6 tiny panes, use 2 windows with 3 panes each
tmux new-window -n services
tmux split-window -h
tmux split-window -v

tmux new-window -n logs
tmux split-window -h
tmux split-window -v
```

---

### Pitfall 2: Layout Doesn't Scale to Laptop

**Symptom:** Layout works perfectly on your external monitor but becomes unusable on your laptop.

**Cause:** Designing for a specific screen size without considering portability.

**Solution:**
- Use percentage-based splits that adapt to screen size
- Create alternative layouts for different screen sizes
- Test layouts on your smallest common screen
- Consider collapsible sections using tmux zoom

```bash
# Adaptable layout using percentages
tmux split-window -h -p 25  # 25% sidebar - works on most screens
tmux split-window -v -p 40  # 40% for main content
```

---

### Pitfall 3: Information Overload

**Symptom:** Constant context switching because too much information is displayed simultaneously.

**Cause:** Trying to monitor everything instead of focusing on what matters.

**Solution:**
- Prioritize information by importance and frequency of use
- Hide rarely needed information in separate windows
- Use automated alerts instead of constant monitoring
- Focus on actionable information

```bash
# Focus on critical alerts, not all logs
tmux send-keys "tail -f /var/log/app.log | grep ERROR" C-m
# Instead of all logs
# tmux send-keys "tail -f /var/log/app.log" C-m
```

---

### Pitfall 4: Inconsistent Naming Conventions

**Symptom:** Can't remember which window contains what because names are inconsistent or unclear.

**Cause:** Not establishing naming standards upfront.

**Solution:**
- Use consistent naming patterns (function-based, not tool-based)
- Keep names short but descriptive
- Use numbers or prefixes for ordering
- Document your naming convention

```bash
# Consistent naming by function
tmux new-window -n development    # Primary coding work
tmux new-window -n testing        # Test execution
tmux new-window -n deployment     # Deploy operations
tmux new-window -n monitoring     # System monitoring

# Less consistent tool-based naming
tmux new-window -n vim
tmux new-window -n npm
tmux new-window -n docker
tmux new-window -n kubectl
```

---

### Pitfall 5: Layout Hinders Instead of Helps

**Symptom:** You find yourself fighting your layout - constantly resizing, switching, or rearranging.

**Cause:** Layout doesn't match your actual workflow patterns.

**Solution:**
- Observe your natural workflow for a day
- Identify pain points in current setup
- Redesign based on actual usage patterns, not theoretical ones
- Iterate and refine over time

```bash
# After observing workflow, you might discover:
tmux new-window -n code-review    # You do this frequently
tmux new-window -n research       # You need this more than expected
tmux new-window -n quick-test     # You do this all the time
```

---

## Quick Reference

| Layout Pattern | When to Use | Key Commands | Typical Structure |
|----------------|-------------|--------------|------------------|
| **Full-Stack Web** | React/Node/PostgreSQL apps | `split-window -h -p 30` | 4 windows: code, servers, db, git |
| **Microservices** | 3+ services monitoring | `split-window -h && split-window -v` | 4-quadrant health checks + logs |
| **Data Science** | ML/DS workflows | `split-window -v -p 30` | Jupyter + terminal, GPU monitoring, data processing |
| **DevOps** | CI/CD and deployment | `split-window -v -p 20` | Pipeline monitoring, environments, database |
| **Debugging** | Production issues | Multiple splits | Investigation 4-pane, API test, DB, metrics |
| **Code Review** | PR evaluation | `split-window -h -p 20` | File comparison, tests, git, docs, build |

| Command | Description | Common Use |
|---------|-------------|-------------|
| `tmux split-window -h -p X` | Horizontal split with X% left pane | Editor + terminal |
| `tmux split-window -v -p X` | Vertical split with X% top pane | Servers + monitoring |
| `tmux select-layout even-horizontal` | Even horizontal layout | Equal panes side-by-side |
| `tmux resize-pane -Z` | Zoom/unzoom current pane | Focus on single pane |
| `tmux new-window -n name` | Create named window | Organize by function |

---

## What's Next

In the next lesson, you'll learn:
- How to automate layout creation with Bash scripts
- Building reusable session templates
- Advanced send-keys techniques for automatic command execution
- Error handling in automation scripts
- Creating one-command project startup workflows

**Recommended Practice:**

Before moving to the next lesson, practice these tasks:
1. Build each of the 8 layout patterns from memory
2. Create a custom layout for your current project
3. Test layouts on different screen sizes
4. Practice rapid navigation between complex layouts
5. Document your preferred layout patterns

**Additional Resources:**
- tmux layout documentation: `man tmux` and search for "layout"
- Community layouts on GitHub: Search for "tmux layouts"
- Screen size considerations: Review responsive design principles

---

**You've completed Lesson 6! You now have a professional toolbox of layout patterns that will transform how you organize development environments.**
