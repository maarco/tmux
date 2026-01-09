# Lesson 11: Multi-User Sessions

**Module:** Module 3 - Session Sharing & Collaboration
**Lesson Duration:** 25-30 minutes
**Skill Level:** Advanced

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Set up tmux sessions for multiple users to access simultaneously
- Configure socket permissions for secure multi-user access
- Manage user identification and communication in shared sessions
- Handle conflicts and coordination between multiple users
- Implement proper security practices for collaborative sessions

---

## Overview

Multi-user sessions transform tmux from a personal productivity tool into a powerful collaboration platform. This capability allows multiple developers to work together in real-time, share terminal sessions for demonstrations, or provide remote assistance to team members.

**Why This Matters:**

In distributed teams, pair programming often involves sharing screens or passing control back and forth. tmux multi-user sessions enable true collaborative coding where both participants can type, navigate, and interact with the same terminal environment simultaneously. This is invaluable for remote pair programming, code reviews, technical interviews, live debugging sessions, and training new team members. The ability to have multiple users connected to the same session creates a shared workspace that feels natural and responsive, bridging the gap between local and remote collaboration.

---

## Core Concepts

### Socket-Based Session Sharing

Tmux uses Unix domain sockets for inter-process communication. When multiple users connect to the same socket, they can access the same sessions:

```
System Socket Directory: /tmp/tmux-1000/default

                 TMUX SERVER

  Socket: /tmp/tmux-1000/default
  ,,
   Client A     Client B     Client C
   (alice)      (bob)        (charlie)
   SSH'd in     SSH'd in     Local
  44

  Session: project-review
   Window 0: code-review
   Window 1: build-output
   Window 2: live-demo

```

### User Identification and Roles

When multiple users connect to a session, each maintains independent control:

- **Independent Navigation**: Each user can switch between windows/panes independently
- **Shared Input**: All users see the same output and can type commands
- **Visual Indicators**: Status bar shows active user and session information
- **No Hierarchy**: All connected users have equal capabilities by default

### Conflict Resolution

Multiple users typing simultaneously can create conflicts. Tmux handles this gracefully:

- **Character-level Input**: Commands execute in the order received
- **Visual Feedback**: All users see every keystroke and command result
- **Communication**: Built-in messaging system for coordination
- **Etiquette**: Social conventions for smooth collaboration

---

## Command Reference

### Socket Management

**Specify custom socket path:**
```bash
# Create session with custom socket
tmux -S /tmp/shared-session new-session -s collaborative

# Attach to session via custom socket
tmux -S /tmp/shared-session attach -t collaborative
```

**Change socket permissions:**
```bash
# Make socket readable/writable by group
chmod 770 /tmp/shared-session

# Change ownership to shared group
chown alice:devteam /tmp/shared-session
```

### User Management

**List connected clients:**
```bash
tmux list-clients
# Shows: /tmp/tmux-1000/default: alice@pts/0 0 [256x80 ...]

# Get detailed client information
tmux display-message -p '#{client_tty}: #{client_session}'
```

**Send messages to other users:**
```bash
# Display message to all users in session
tmux display-message "Hey everyone, I'm going to restart the server"

# Send message to specific client
tmux display-message -c -t client_name "Can you check the logs?"
```

### Session Control

**Force detach other users:**
```bash
# Detach specific client
tmux detach-client -t alice@pts/0

# Detach all other clients (except yourself)
tmux detach-client -a
```

**Lock session to prevent additional connections:**
```bash
# Set session to be read-only (Lesson 12 covers this in detail)
tmux set-option -w mode-mouse off
```

---

## Practical Examples

### Example 1: Basic Pair Programming Setup

**Scenario:** Alice and Bob want to pair program on a feature branch. Alice creates the session and Bob joins via SSH.

**Alice's Setup:**
```bash
# Alice creates the session
tmux new-session -s feature-auth

# Set up the development environment
tmux rename-window -t feature-auth:0 "code"
tmux send-keys "cd /project && git checkout feature/user-auth" C-m

# Create supporting windows
tmux new-window -n "server"
tmux send-keys "cd /project && npm run dev" C-m

tmux new-window -n "tests"
tmux send-keys "cd /project && npm run test:watch" C-m

# Alice checks socket permissions
ls -la /tmp/tmux-$(id -u)/default
# Output: srwxrwxr-x 1 alice alice 0 Oct 4 12:30 default
```

**Bob Joins:**
```bash
# Bob SSH's into Alice's machine
ssh alice@dev-server.com

# Once connected, Bob can list Alice's sessions
tmux ls
# Output: feature-auth: 3 windows

# Bob attaches to the session
tmux attach -t feature-auth

# Bob can now see everything Alice types and vice versa
```

**Expected Result:**
Both Alice and Bob are now in the same session. They can:
- Both type commands in any window
- Independently navigate between windows
- See each other's keystrokes in real-time
- Communicate via the shared terminal

**Explanation:**
This setup enables true collaborative programming. Both developers have full control and can work seamlessly together. The session persists even if one person disconnects.

---

### Example 2: Team Code Review Session

**Scenario:** A senior developer (Sarah) wants to conduct a live code review with two junior developers (Mike and Lisa).

**Sarah's Preparation:**
```bash
# Create dedicated session for code review
tmux new-session -s code-review -n "diff-view"

# Show the changes being reviewed
tmux send-keys "cd /project && git diff main..feature/api-refactor" C-m

# Create additional windows for context
tmux new-window -n "original-code"
tmux send-keys "cd /project && git show main:src/api.js" C-m

tmux new-window -n "proposed-code"
tmux send-keys "cd /project && git show feature/api-refactor:src/api.js" C-m

tmux new-window -n "tests"
tmux send-keys "cd /project && npm test -- --grep 'API'" C-m

# Make socket accessible to team members
sudo chown sarah:devteam /tmp/tmux-$(id -u)/default
sudo chmod 770 /tmp/tmux-$(id -u)/default
```

**Team Joins:**
```bash
# Mike and Lisa SSH in and attach
ssh sarah@dev-server.com
tmux attach -t code-review

# Sarah greets the team
tmux display-message "Welcome Mike and Lisa! Let's review the API refactoring"
```

**During the Review:**
```bash
# Sarah navigates to specific parts of the diff
tmux send-keys "less" C-m  # Enter less to scroll through diff

# Sarah can highlight specific lines
tmux send-keys "/TODO" C-m  # Search for TODO comments

# Team members can ask questions by typing in the terminal
# Sarah demonstrates fixes in real-time
tmux select-window -t proposed-code
tmux send-keys "vim +45 src/api.js" C-m  # Go to line 45
```

**Expected Result:**
A collaborative code review where:
- Sarah leads the review while Mike and Lisa follow along
- All participants can see code changes in real-time
- Questions and discussions happen in the shared terminal
- Live code demonstrations are possible

**Explanation:**
This format is more engaging than screen sharing because everyone can interact directly with the code. Junior developers learn by seeing the thought process and immediate application of feedback.

---

### Example 3: Remote Technical Support

**Scenario:** A DevOps engineer (Carlos) needs to help a remote developer (Diana) debug a deployment issue.

**Carlos's Setup:**
```bash
# Carlos creates a support session
tmux new-session -s support-diana -n "debug-env"

# Prepare debugging tools
tmux send-keys "cd /diana-project && pwd" C-m
tmux send-keys "echo 'Current environment setup:'" C-m
tmux send-keys "env | grep -E '(NODE|DATABASE|API)'" C-m

# Create windows for different debugging aspects
tmux new-window -n "logs"
tmux send-keys "cd /diana-project && tail -f logs/application.log" C-m

tmux new-window -n "services"
tmux send-keys "docker ps" C-m

tmux new-window -n "network"
tmux send-keys "netstat -tlnp | grep :3000" C-m

# Carlos makes the session accessible
chmod 755 /tmp/tmux-$(id -u)/default
```

**Diana Joins:**
```bash
# Diana SSH's to Carlos's machine
ssh carlos@support.company.com

# She joins the support session
tmux attach -t support-diana

# Carlos greets her
tmux display-message "Hi Diana! I'm here to help debug the deployment. What's the issue?"
```

**Collaborative Debugging:**
```bash
# Diana describes the issue by typing
# Carlos investigates while Diana watches

# Carlos checks the application logs
tmux select-window -t logs
tmux send-keys "grep -i error logs/application.log | tail -20" C-m

# Carlos tests the application
tmux select-window -t debug-env
tmux send-keys "curl -f http://localhost:3000/health" C-m

# Diana provides context while Carlos investigates
# They work together to identify and fix the issue
```

**Expected Result:**
A support session where:
- Carlos can see exactly what Diana sees
- Diana can explain issues while Carlos investigates
- Both can try solutions and see results immediately
- The session serves as documentation of the debugging process

**Explanation:**
This approach is far more effective than having Diana copy-paste error messages or try to describe what she's seeing. Carlos can work directly in Diana's environment while she provides context.

---

### Example 4: Training Session with Multiple Observers

**Scenario:** A tech lead (Emma) is training three new team members on the company's deployment process.

**Emma's Setup:**
```bash
# Create training session
tmux new-session -s deployment-training -n "overview"

# Emma prepares the training environment
tmux send-keys "cd /training-project && clear" C-m
tmux send-keys "echo '=== Deployment Process Training ==='" C-m

# Create structured training windows
tmux new-window -n "1-preparation"
tmux send-keys "cd /training-project && echo 'Step 1: Environment Preparation'" C-m
tmux send-keys "echo 'Checking current branch:'" C-m
tmux send-keys "git branch --show-current" C-m

tmux new-window -n "2-testing"
tmux send-keys "cd /training-project && echo 'Step 2: Running Tests'" C-m
tmux send-keys "echo 'Test suite will run here...'" C-m

tmux new-window -n "3-build"
tmux send-keys "cd /training-project && echo 'Step 3: Build Process'" C-m

tmux new-window -n "4-deployment"
tmux send-keys "cd /training-project && echo 'Step 4: Deployment'" C-m

tmux new-window -n "5-verification"
tmux send-keys "cd /training-project && echo 'Step 5: Post-Deployment Verification'" C-m

# Make session group-accessible
sudo chgrp trainees /tmp/tmux-$(id -u)/default
sudo chmod 770 /tmp/tmux-$(id -u)/default
```

**Trainees Join:**
```bash
# All three trainees SSH and join
ssh emma@company-server.com
tmux attach -t deployment-training

# Emma starts the training
tmux display-message "Welcome to Deployment Training! Please follow along as I demonstrate each step."
```

**Interactive Training:**
```bash
# Emma walks through each step
tmux select-window -t "1-preparation"
tmux send-keys "echo 'Always verify you\'re on the correct branch'" C-m
tmux send-keys "git status" C-m

# Emma asks questions and lets trainees respond
tmux display-message "What command do we use to see recent commits?"

# After discussion, Emma shows the answer
tmux send-keys "git log --oneline -5" C-m

# Trainees can ask questions by typing
# Emma can demonstrate and explain each step
```

**Expected Result:**
An interactive training session where:
- New team members learn by watching live demonstrations
- Questions can be asked and answered immediately
- The structured windows help organize the learning process
- Trainees can later reference the same session structure

**Explanation:**
This training method is more engaging than presentations because learners can see exactly how commands work and can ask questions in context.

---

### Example 5: Emergency Incident Response

**Scenario:** A production issue occurs, and the on-call engineer (Frank) needs to coordinate with two senior engineers (Grace and Henry) for immediate response.

**Frank's Initial Setup:**
```bash
# Frank creates incident response session
tmux new-session -s incident-p1-database -n "situation"

# Quick situation assessment
tmux send-keys "date" C-m
tmux send-keys "echo '=== P1 DATABASE INCIDENT ==='" C-m
tmux send-keys "echo 'Time: '$(date)" C-m

# Create focused response windows
tmux new-window -n "alerts"
tmux send-keys "tail -f /var/log/alerts.log" C-m

tmux new-window -n "database"
tmux send-keys "mysql -u root -p -e 'SHOW PROCESSLIST;'" C-m

tmux new-window -n "application"
tmux send-keys "cd /app && docker ps" C-m

tmux new-window -n "metrics"
tmux send-keys "htop" C-m

# Frank makes session immediately accessible
chmod 777 /tmp/tmux-$(id -u)/default
```

**Team Joins Emergency Session:**
```bash
# Grace and Henry SSH in immediately
ssh frank@prod-server.com
tmux attach -t incident-p1-database

# Frank updates the team
tmux display-message "GRACE/HENRY: P1 Database incident - high CPU on primary DB. Joining now."
```

**Coordinated Response:**
```bash
# Frank coordinates the response
tmux select-window -t database
tmux send-keys "SHOW FULL PROCESSLIST;" C-m

# Grace investigates from her angle
tmux send-keys "SELECT * FROM information_schema.processlist WHERE Time > 60;" C-m

# Henry checks application impact
tmux select-window -t application
tmux send-keys "curl -f http://localhost:3000/health" C-m

# Team communicates via terminal
tmux display-message "Frank: Found long-running query - Grace can you kill it?"
tmux display-message "Grace: Killing query ID 42 now"
tmux send-keys "KILL 42;" C-m

# They coordinate fixes and verify resolution together
```

**Expected Result:**
A rapid incident response where:
- All engineers see the same real-time data
- Coordination happens through the shared terminal
- Multiple team members can investigate different aspects simultaneously
- Resolution is faster due to direct collaboration

**Explanation:**
In critical incidents, this approach eliminates communication delays and ensures everyone has the same context. The shared session becomes a war room where all information is visible to all participants.

---

## Hands-On Exercises

### Exercise 1: Create Your First Collaborative Session
**Difficulty:** Medium

**Task:**
Set up a basic collaborative session and have a colleague (or second terminal) join it.

**Steps:**
1. Create a new tmux session with a descriptive name
2. Set up 3 windows with different purposes (code, logs, terminal)
3. Adjust socket permissions to allow another user to join
4. From a second terminal or SSH connection, attach to the session
5. Practice typing commands from both connections
6. Use display-message to communicate between users

**Success Criteria:**
- [ ] Session created with 3 windows
- [ ] Socket permissions allow external access
- [ ] Second user can successfully attach
- [ ] Both users can type commands and see results
- [ ] Communication via display-message works
- [ ] Both users can navigate independently

**Solution:**
```bash
# Terminal 1: Create the session
tmux new-session -s collab-practice -n "code"
tmux send-keys "echo 'Welcome to collaborative session!'" C-m

tmux new-window -n "logs"
tmux send-keys "echo 'Log monitoring window'" C-m

tmux new-window -n "terminal"
tmux send-keys "echo 'General terminal window'" C-m

# Make socket accessible (adjust permissions based on your setup)
chmod 755 /tmp/tmux-$(id -u)/default

# Terminal 2: Join the session
tmux attach -t collab-practice

# From either terminal, send a message
tmux display-message "Hello from the other side!"
```

---

### Exercise 2: Multi-User Debugging Simulation
**Difficulty:** Medium

**Task:**
Simulate a debugging session where one person is the "expert" and another is the "user" seeking help.

**Steps:**
1. Expert creates a debugging session with relevant windows
2. User joins and describes a "problem" (create a scenario)
3. Expert investigates while user watches and provides context
4. Both work together to identify and fix the issue
5. Practice switching between different investigation windows
6. Use display-message for coordination and questions

**Success Criteria:**
- [ ] Debugging session has purposeful window structure
- [ ] Both participants can interact meaningfully
- [ ] Problem investigation is collaborative
- [ ] Resolution demonstrates teamwork
- [ ] Communication is clear and effective
- [ ] Both users navigate windows independently

**Solution:**
```bash
# Expert Terminal: Setup debugging environment
tmux new-session -s debug-session -n "problem-description"
tmux send-keys "echo 'Problem: Application running slowly'" C-m

tmux new-window -n "system-metrics"
tmux send-keys "top" C-m

tmux new-window -n "application-logs"
tmux send-keys "echo 'Application logs would appear here'" C-m

tmux new-window -n "network-checks"
tmux send-keys "echo 'Network diagnostics'" C-m

# User joins and describes issue
tmux attach -t debug-session
# User types description of the problem

# Expert investigates while user provides context
# Both collaborate on finding and implementing solution
```

---

### Exercise 3: Team Training Session Structure
**Difficulty:** Hard

**Task:**
Design and implement a complete training session structure for teaching a specific technical concept.

**Steps:**
1. Plan a training curriculum with 5 distinct steps
2. Create a tmux session with windows for each training step
3. Prepare sample code, commands, or demonstrations in each window
4. Set up proper socket permissions for multiple trainees
5. Practice presenting the material while "trainees" (or you in another terminal) follow along
6. Include interactive elements and questions

**Success Criteria:**
- [ ] Training has clear, logical structure with 5 steps
- [ ] Each window contains relevant training material
- [ ] Session is accessible to multiple users
- [ ] Content flows logically from one step to the next
- [ ] Interactive elements are included
- [ ] Training demonstrates the concept effectively

**Solution:**
```bash
# Create comprehensive training session
tmux new-session -s git-workflow-training -n "overview"
tmux send-keys "echo '=== Git Workflow Training ==='" C-m
tmux send-keys "echo 'Today: Learning proper branch management'" C-m

tmux new-window -n "step1-branching"
tmux send-keys "echo 'Step 1: Creating Feature Branches'" C-m
tmux send-keys "git checkout -b feature/new-functionality" C-m

tmux new-window -n "step2-commits"
tmux send-keys "echo 'Step 2: Making Atomic Commits'" C-m
tmux send-keys "echo 'Add meaningful commit messages'" C-m

tmux new-window -n "step3-pushing"
tmux send-keys "echo 'Step 3: Pushing to Remote'" C-m
tmux send-keys "git push -u origin feature/new-functionality" C-m

tmux new-window -n "step4-pr"
tmux send-keys "echo 'Step 4: Creating Pull Requests'" C-m
tmux send-keys "echo 'Navigate to GitHub/GitLab to create PR'" C-m

tmux new-window -n "step5-cleanup"
tmux send-keys "echo 'Step 5: Cleanup After Merge'" C-m
tmux send-keys "git checkout main && git pull && git branch -d feature/new-functionality" C-m

# Make accessible and start training
chmod 755 /tmp/tmux-$(id -u)/default
tmux display-message "Training ready! Participants can join with: tmux attach -t git-workflow-training"
```

---

## Real-World Use Cases

### Use Case 1: Remote Pair Programming at Distributed Companies

**Scenario:** A startup with developers in San Francisco, London, and Tokyo practices daily pair programming across time zones.

**Implementation:**
```bash
# Morning pair: SF developer creates session
tmux new-session -s pair-sf-london -n "feature-work"

# Share socket access via company VPN
sudo chgrp developers /tmp/tmux-$(id -u)/default
sudo chmod 770 /tmp/tmux-$(id -u)/default

# London developer joins via VPN
ssh dev@vpn.company.com
tmux attach -t pair-sf-london

# They work together for 2 hours, then:
# London developer creates next session for Tokyo pair
tmux new-session -s pair-london-tokyo -n "feature-work"
```

**Benefit:** Enables seamless collaboration across continents while maintaining high code quality and knowledge sharing.

---

### Use Case 2: Technical Interview Pair Programming

**Scenario:** A company conducts technical interviews where candidates pair program with interviewers on real problems.

**Implementation:**
```bash
# Interviewer setup
tmux new-session -s interview-candidate-name -n "coding-challenge"

# Preload the problem description
tmux send-keys "cat challenge.md" C-m

# Create supporting windows
tmux new-window -n "tests"
tmux send-keys "echo 'Run tests with: npm test'" C-m

tmux new-window -n "hints"
tmux send-keys "echo 'Hints available if needed'" C-m

# Candidate joins via secure interview SSH
ssh candidate@interview.company.com
tmux attach -t interview-candidate-name
```

**Benefit:** Interviewers can observe candidates' problem-solving process in real-time while maintaining a collaborative environment.

---

### Use Case 3: Customer Support Escalation

**Scenario:** A technical support team uses shared sessions to escalate and resolve complex customer issues collaboratively.

**Implementation:**
```bash
# Level 1 support creates escalation session
tmux new-session -s escalation-ticket-12345 -n "customer-issue"

# Document the initial problem
tmux send-keys "echo 'Customer: Database connection errors'" C-m
tmux send-keys "echo 'Environment: Production AWS'" C-m

# Level 2 support joins investigation
tmux attach -t escalation-ticket-12345

# Senior engineer joins for complex issues
tmux attach -t escalation-ticket-12345

# All work together until resolution
```

**Benefit:** Reduces resolution time by enabling immediate collaboration between support levels while maintaining complete context.

---

## P Pro Tips & Best Practices

### Tip 1: Use Clear Session Naming Conventions

Establish naming conventions that make sessions immediately identifiable:
```bash
# Good naming patterns
tmux new-session -s pair-alice-bob-feature-auth
tmux new-session -s review-team-frontend-pr-234
tmux new-session -s support-customer-xyz-urgent
tmux new-session -s training-new-hires-onboarding
```

### Tip 2: Set Up Communication Protocols

Establish clear ways to communicate within shared sessions:
```bash
# Use display-message for important announcements
tmux display-message "ALICE: I'm restarting the database now"

# Create a dedicated "chat" window for discussion
tmux new-window -n "chat"
tmux send-keys "echo 'Use this window for discussion'" C-m
```

### Tip 3: Prepare Sessions Before Sharing

Set up the environment structure before inviting others:
```bash
# Create complete environment first
tmux new-session -s prepared-session -n "main"
# Set up all windows, navigate to correct directories
# Start necessary services
# Then make accessible for others to join
chmod 755 /tmp/tmux-$(id -u)/default
```

### Tip 4: Use Status Bar Customization for Multi-User Awareness

Customize the status bar to show who's connected:
```bash
# Add to .tmux.conf for multi-user sessions
set -g status-right "#{session_name} | #{client_tty} | %Y-%m-%d %H:%M"
```

### Tip 5: Practice Session Hygiene

Clean up sessions after collaboration:
```bash
# List all sessions to see what's active
tmux ls

# Clean up old collaborative sessions
tmux kill-session -t old-pair-session
tmux kill-session -t completed-review
```

**Best Practices:**

-  DO: Use descriptive session names that include purpose and participants
-  DO: Set up socket permissions properly before inviting others
-  DO: Prepare your session structure before sharing
-  DO: Use display-message for important communications
-  DO: Clean up sessions after collaboration is complete
-  DO: Practice good session hygiene and naming conventions

- L DON'T: Share sessions without proper permission setup
- L DON'T: Use generic session names like "session" or "tmux"
- L DON'T: Forget that all users have equal control by default
- L DON'T: Leave old collaborative sessions running indefinitely
- L DON'T: Share sensitive information in accessible sessions
- L DON'T: Assume other users know the session structure

---

## Common Pitfalls & Troubleshooting

### Pitfall 1: Permission Denied When Joining Session

**Symptom:** User gets "Permission denied" when trying to attach to session.

**Cause:** Socket permissions don't allow the user to access the tmux socket.

**Solution:**
```bash
# Check current socket permissions
ls -la /tmp/tmux-$(id -u)/default

# Fix permissions to allow group access
sudo chgrp shared-group /tmp/tmux-$(id -u)/default
sudo chmod 770 /tmp/tmux-$(id -u)/default

# Or make world-readable (less secure)
chmod 755 /tmp/tmux-$(id -u)/default

# For custom sockets, ensure both users can access the directory
mkdir -p /shared/tmux
chmod 777 /shared/tmux
tmux -S /shared/tmux/collab new-session -s shared-work
```

---

### Pitfall 2: Different Users Can't Access Same Socket

**Symptom:** Users with different user IDs can't share sessions even with correct permissions.

**Cause:** Tmux sockets are created with user-specific directories by default.

**Solution:**
```bash
# Create a shared socket directory
sudo mkdir -p /var/tmux-shared
sudo chmod 777 /var/tmux-shared

# All users use the same custom socket path
tmux -S /var/tmux-shared/team-session new-session -s collaborative

# Other users can join with the same socket path
tmux -S /var/tmux-shared/team-session attach -t collaborative
```

---

### Pitfall 3: Conflicting Keystrokes from Multiple Users

**Symptom:** Commands get garbled when multiple users type simultaneously.

**Cause:** No coordination mechanism for who should be typing.

**Solution:**
Establish clear communication protocols:
```bash
# Use a "typing" indicator system
tmux display-message "ALICE: I'm typing the git command now"

# Create a turn-taking system
tmux display-message "BOB: Your turn to try the fix"

# Use separate windows for simultaneous work
tmux new-window -n "alice-work"
tmux new-window -n "bob-work"
```

---

### Pitfall 4: Session Disappears When Creator Leaves

**Symptom:** Session ends when the user who created it detaches or disconnects.

**Cause:** The tmux server process terminates when the last client disconnects.

**Solution:**
```bash
# Always detach, don't exit
# Users should use: Ctrl+B, d (or tmux detach)
# NOT: exit command in the last pane

# Check if session still exists after disconnect
tmux ls

# Reattach if session is still running
tmux attach -t session-name
```

---

### Pitfall 5: Security Concerns with Shared Sessions

**Symptom:** Worried about sensitive information being accessible in shared sessions.

**Cause:** Socket permissions might be too permissive, exposing sessions to unauthorized users.

**Solution:**
```bash
# Use group permissions instead of world-readable
sudo chgrp development-team /tmp/tmux-$(id -u)/default
sudo chmod 750 /tmp/tmux-$(id -u)/default

# Create sessions in project-specific directories
mkdir -p ~/tmux-projects/project-alpha
chmod 750 ~/tmux-projects/project-alpha

# Use custom sockets for sensitive work
tmux -S ~/tmux-projects/project-alpha/secure new-session -s sensitive-work

# Clean up sensitive sessions immediately after use
tmux kill-session -t sensitive-work
```

---

## Quick Reference

| Command | Description | Example |
|---------|-------------|---------|
| `tmux -S path new-session` | Create session with custom socket | `tmux -S /tmp/collab new -s team` |
| `tmux -S path attach` | Attach via custom socket | `tmux -S /tmp/collab attach -t team` |
| `tmux list-clients` | Show connected users | `tmux list-clients` |
| `tmux display-message "text"` | Send message to all users | `tmux display-message "Restarting server"` |
| `tmux detach-client -t user` | Force disconnect specific user | `tmux detach-client -t bob@pts/2` |
| `chmod 770 socket-path` | Set socket permissions | `chmod 770 /tmp/tmux-1000/default` |
| `tmux kill-session -t name` | End collaborative session | `tmux kill-session -t review-session` |

---

## What's Next

In the next lesson, you'll learn:
- How to create read-only collaborative sessions
- Secure sharing configurations for demonstrations
- Controlling user access and permissions
- Setting up observer mode for training and presentations
- Advanced security practices for sensitive environments

**Recommended Practice:**

Before moving to the next lesson, practice these tasks:
1. Set up a collaborative session with at least one other person
2. Practice switching between independent navigation and shared typing
3. Experiment with different socket permission configurations
4. Create and use a structured collaborative workflow (code review, debugging, etc.)
5. Clean up sessions properly after collaboration

**Additional Resources:**
- tmux man page section on multi-user sessions: `man tmux | grep -A 10 "SHARED SOCKETS"`
- Unix domain socket permissions: `man 7 unix`
- SSH configuration for multi-user server access: `man sshd_config`

---

**You've completed Lesson 11! You now have the foundation for collaborative tmux sessions. Next, we'll explore how to control access levels for secure sharing scenarios.**
