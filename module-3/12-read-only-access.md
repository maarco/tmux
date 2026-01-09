# Lesson 12: Read-Only Access

**Module:** Module 3 - Session Sharing & Collaboration
**Lesson Duration:** 20-25 minutes
**Skill Level:** Advanced

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Create read-only tmux sessions for secure demonstrations
- Configure socket permissions for observer access
- Implement different levels of user access control
- Set up presentation mode for client demonstrations
- Apply security best practices for read-only sharing

---

## Overview

Read-only access transforms tmux into a powerful presentation and demonstration tool while maintaining security. This capability allows you to share your terminal session with observers who can see everything you do but cannot interfere with your work. It's perfect for client demonstrations, training sessions, code reviews, and any scenario where you want to showcase your work without risking accidental interference.

**Why This Matters:**

In professional environments, you often need to demonstrate technical work to stakeholders who may not be technically proficient. Read-only sessions provide a safe way to share your screen without worrying about observers accidentally typing commands, closing windows, or interrupting your workflow. This is particularly valuable for client demos, executive presentations, training sessions with junior developers, and security-sensitive environments where maintaining control is critical. The ability to share your work safely demonstrates professionalism and technical maturity.

---

## Core Concepts

### Access Control Levels

Tmux provides several levels of access control for shared sessions:

```
Access Level Pyramid:

             FULL CONTROL
      (Session Owner + Trusted Users)
    $
             READ-WRITE
         (Collaborative Pairing)
    $
             READ-ONLY
       (Observers, Audience Members)
    $
             NO ACCESS
         (Unauthorized Users)

```

### Socket Permission Strategies

Different permission strategies for different security needs:

- **Group-based access**: Specific team members can connect
- **World-readable**: Anyone on the system can observe (use carefully)
- **Custom socket paths**: Isolated sessions for specific purposes
- **Time-limited access**: Temporary access for demonstrations

### Read-Only Implementation Methods

There are several ways to implement read-only access:

1. **File system permissions** - Control who can access the socket
2. **Tmux configuration** - Limit session capabilities
3. **External tools** - Use screen sharing or recording tools
4. **Hybrid approaches** - Combine multiple methods for security

---

## Command Reference

### Socket Permission Management

**Create group-accessible session:**
```bash
# Create session with group-readable socket
tmux -S /tmp/team-session new-session -s demo
chgrp devteam /tmp/team-session
chmod 660 /tmp/team-session
```

**Create world-readable session (use with caution):**
```bash
# Create session with world-readable socket
tmux -S /tmp/public-demo new-session -s presentation
chmod 644 /tmp/public-demo
```

**Custom socket with specific permissions:**
```bash
# Create secure session in project directory
mkdir -p ~/secure-sessions
tmux -S ~/secure-sessions/client-demo new-session -s client-presentation
chmod 640 ~/secure-sessions/client-demo
```

### User Access Control

**List current socket permissions:**
```bash
# Check default socket permissions
ls -la /tmp/tmux-$(id -u)/default

# Check custom socket permissions
ls -la /tmp/team-session
```

**Modify permissions for existing sessions:**
```bash
# Add group access to existing session
sudo chgrp audience /tmp/tmux-$(id -u)/default
sudo chmod 750 /tmp/tmux-$(id -u)/default
```

**Create read-only copy of session:**
```bash
# Create a new session that mirrors an existing one
tmux new-session -s presentation -d "tmux attach -t work-session"
```

### Session Configuration for Read-Only

**Disable user input for observers:**
```bash
# Set session to read-only mode
tmux set-option -w mode-mouse off
tmux set-option -w status off
```

**Create observer-friendly status bar:**
```bash
# Configure status bar for presentations
tmux set-option -g status-right "Presentation Mode | %Y-%m-%d %H:%M"
tmux set-option -g status-left "Demo: #{session_name}"
```

---

## Practical Examples

### Example 1: Client Product Demonstration

**Scenario:** You need to demonstrate your web application to a potential client without letting them interfere with the system.

**Setup Phase:**
```bash
# Create a dedicated demonstration session
tmux new-session -s client-demo-alpha -n "app-overview"

# Prepare the demonstration environment
tmux send-keys "cd /project/alpha && clear" C-m
tmux send-keys "echo '=== Alpha Corp - Product Demo ==='" C-m
tmux send-keys "echo 'Client: ACME Corporation'" C-m
tmux send-keys "echo 'Date: '$(date)" C-m

# Create demonstration windows
tmux new-window -n "1-features"
tmux send-keys "cd /project/alpha && echo 'Key Features Overview'" C-m
tmux send-keys "echo '1. Real-time collaboration'" C-m
tmux send-keys "echo '2. Advanced analytics'" C-m
tmux send-keys "echo '3. Enterprise security'" C-m

tmux new-window -n "2-live-demo"
tmux send-keys "cd /project/alpha && npm run dev" C-m

tmux new-window -n "3-analytics"
tmux send-keys "cd /project/alpha && npm run analytics-dashboard" C-m

tmux new-window -n "4-security"
tmux send-keys "cd /project/alpha && echo 'Security Features:'" C-m
tmux send-keys "echo '" SOC 2 Type II certified'" C-m
tmux send-keys "echo '" End-to-end encryption'" C-m
tmux send-keys "echo '" Role-based access control'" C-m

# Create read-only access socket
tmux -S /tmp/client-demo-alpha-ro new-session -s client-demo-alpha-view -d "tmux attach -t client-demo-alpha"
chmod 644 /tmp/client-demo-alpha-ro

# Set up presentation mode
tmux set-option -g status-right "ACME Demo | $(date) | Presenter: $(whoami)"
tmux set-option -g status-bg colour4
tmux set-option -g status-fg colour15
```

**Client Access Instructions:**
```bash
# Instructions provided to client:
# "Please join our demonstration using this command:"
# ssh client@demo.yourcompany.com
# tmux -S /tmp/client-demo-alpha-ro attach -t client-demo-alpha-view

# Greeting message when they join
tmux display-message "Welcome ACME team! The demo will begin shortly. This is a view-only session."
```

**During the Demonstration:**
```bash
# Start with overview
tmux select-window -t "1-features"
tmux display-message "Starting with our key features..."

# Move to live demo
tmux select-window -t "2-live-demo"
tmux display-message "Now let me show you the live application..."

# Highlight specific features
tmux send-keys "echo 'Notice the real-time collaboration in action...'" C-m

# Show analytics
tmux select-window -t "3-analytics"
tmux display-message "Here's our analytics dashboard in action..."

# Address security concerns
tmux select-window -t "4-security"
tmux display-message "Security is our top priority..."
```

**Expected Result:**
A professional, controlled demonstration where:
- Clients can see everything you do
- They cannot interfere with the system
- The presentation flows smoothly
- Security concerns are addressed proactively

**Explanation:**
This approach gives clients an inside look at your product while maintaining complete control. The read-only nature prevents accidental interference while the structured presentation ensures all key points are covered professionally.

---

### Example 2: Training Session for New Hires

**Scenario:** You're conducting a training session for 5 new developers on your company's development workflow.

**Preparation:**
```bash
# Create training session with comprehensive structure
tmux new-session -s training-onboarding-2025 -n "welcome"

# Set up welcome message
tmux send-keys "clear" C-m
tmux send-keys "echo '===================================='" C-m
tmux send-keys "echo '  WELCOME TO THE DEVELOPMENT TEAM!'" C-m
tmux send-keys "echo '===================================='" C-m
tmux send-keys "echo 'Instructor: '$(whoami)" C-m
tmux send-keys "echo 'Date: '$(date)" C-m
tmux send-keys "echo 'New Hires: 5 developers'" C-m

# Create structured training modules
tmux new-window -n "1-git-workflow"
tmux send-keys "cd ~/training-materials && echo '=== Module 1: Git Workflow ==='" C-m
tmux send-keys "echo 'Our branching strategy and best practices'" C-m

tmux new-window -n "2-development-setup"
tmux send-keys "echo '=== Module 2: Development Environment ==='" C-m
tmux send-keys "echo 'Setting up your local development environment'" C-m

tmux new-window -n "3-coding-standards"
tmux send-keys "echo '=== Module 3: Coding Standards ==='" C-m
tmux send-keys "echo 'Code style, testing requirements, and review process'" C-m

tmux new-window -n "4-deployment-process"
tmux send-keys "echo '=== Module 4: Deployment Pipeline ==='" C-m
tmux send-keys "echo 'From local development to production'" C-m

tmux new-window -n "5-monitoring-support"
tmux send-keys "echo '=== Module 5: Monitoring & Support ==='" C-m
tmux send-keys "echo 'Production monitoring and issue resolution'" C-m

# Create observer-accessible session
tmux -S /tmp/training-observers new-session -s training-view -d "tmux attach -t training-onboarding-2025"
chgrp newhires /tmp/training-observers
chmod 660 /tmp/training-observers

# Configure training-friendly status bar
tmux set-option -g status-right "Training Day $(date +%d) | Module: #{window_name} | Questions? Type in chat window"
tmux set-option -g status-bg colour2
tmux set-option -g status-fg colour0

# Create a Q&A window
tmux new-window -n "qa-chat"
tmux send-keys "echo '=== Q&A Chat ==='" C-m
tmux send-keys "echo 'Type your questions here!'" C-m
```

**Trainee Access:**
```bash
# Instructions sent to new hires:
echo "Join the training session:"
echo "1. SSH: ssh newhire@training.company.com"
echo "2. Attach: tmux -S /tmp/training-observers attach -t training-view"
echo "3. Use qa-chat window for questions"

# Welcome message when trainees join
tmux display-message "Welcome new developers! Training starts in 2 minutes. Please introduce yourselves in the qa-chat window."
```

**Training Delivery:**
```bash
# Start with welcome
tmux select-window -t welcome
tmux display-message "Let's get started with your onboarding training!"

# Module 1: Git Workflow
tmux select-window -t "1-git-workflow"
tmux send-keys "echo 'Let me show you our Git branching strategy...'" C-m
tmux send-keys "git branch -a" C-m
tmux send-keys "echo 'We use GitFlow with feature branches...'" C-m

# Check for questions
tmux select-window -t "qa-chat"
tmux display-message "Any questions about Git workflow before we continue?"

# Continue with next modules
tmux select-window -t "2-development-setup"
tmux display-message "Now let's set up your development environment..."
```

**Expected Result:**
An interactive training session where:
- New hires can follow along with live demonstrations
- They can ask questions in real-time
- The structured format ensures comprehensive coverage
- Training materials are presented professionally

**Explanation:**
This format allows you to demonstrate real workflows while new developers observe and ask questions. The read-only nature prevents them from accidentally running commands while still allowing interaction through the Q&A window.

---

### Example 3: Code Review for Senior Management

**Scenario:** You need to present a critical security fix to senior management who need to understand the changes without technical interference.

**Secure Setup:**
```bash
# Create high-security presentation session
mkdir -p ~/secure-presentations
tmux -S ~/secure-presentations/security-review new-session -s management-briefing

# Set up secure environment
tmux send-keys "cd /security-project && clear" C-m
tmux send-keys "echo '================================='" C-m
tmux send-keys "echo '  SECURITY FIX BRIEFING'" C-m
tmux send-keys "echo '================================='" C-m
tmux send-keys "echo 'Classification: CONFIDENTIAL'" C-m
tmux send-keys "echo 'Date: '$(date)" C-m
tmux send-keys "echo 'Presenter: '$(whoami)" C-m

# Create briefing windows
tmux new-window -n "issue-overview"
tmux send-keys "echo '=== Security Issue Overview ==='" C-m
tmux send-keys "echo 'Vulnerability: SQL Injection in user authentication'" C-m
tmux send-keys "echo 'Risk Level: HIGH'" C-m
tmux send-keys "echo 'Affected Systems: Production auth service'" C-m

tmux new-window -n "vulnerability-demo"
tmux send-keys "echo '=== Vulnerability Demonstration ==='" C-m
tmux send-keys "echo 'This is a READ-ONLY demonstration of the issue'" C-m
tmux send-keys "echo 'The vulnerable code would be here...'" C-m

tmux new-window -n "fix-implementation"
tmux send-keys "echo '=== Security Fix Implementation ==='" C-m
tmux send-keys "echo 'Implemented parameterized queries'" C-m
tmux send-keys "echo 'Added input validation middleware'" C-m
tmux send-keys "echo 'Enhanced logging and monitoring'" C-m

tmux new-window -n "testing-validation"
tmux send-keys "echo '=== Testing & Validation ==='" C-m
tmux send-keys "echo 'Security penetration testing: PASSED'" C-m
tmux send-keys "echo 'Automated security scans: PASSED'" C-m
tmux send-keys "echo 'Manual code review: COMPLETED'" C-m

# Set up secure access for executives
tmux -S ~/secure-presentations/exec-view new-session -s exec-briefing -d "tmux attach -t management-briefing"
sudo chgrp executives ~/secure-presentations/exec-view
sudo chmod 640 ~/secure-presentations/exec-view

# Configure high-security status bar
tmux set-option -g status-right "CONFIDENTIAL | Security Briefing | $(date +%Y-%m-%d)"
tmux set-option -g status-bg colour1
tmux set-option -g status-fg colour15
tmux set-option -g status-left "SECURITY LEVEL: HIGH"
```

**Executive Access:**
```bash
# Secure access instructions sent to executives:
echo "CONFIDENTIAL BRIEFING ACCESS:"
echo "1. Connect via corporate VPN"
echo "2. SSH to: secure-briefing.company.com"
echo "3. Join with: tmux -S ~/secure-presentations/exec-view attach -t exec-briefing"
echo "4. This session is READ-ONLY and monitored"

# Security notice when they join
tmux display-message "SECURITY NOTICE: This briefing is confidential. This session is read-only and being logged."
```

**Briefing Execution:**
```bash
# Start with issue overview
tmux select-window -t issue-overview
tmux display-message "Good morning. I'll brief you on the critical security fix we've implemented."

# Explain the vulnerability
tmux send-keys "echo 'Let me walk you through the issue we identified...'" C-m
tmux display-message "The vulnerability was discovered during our routine security audit."

# Show the fix
tmux select-window -t fix-implementation
tmux send-keys "echo 'Our development team implemented a comprehensive fix...'" C-m

# Present validation results
tmux select-window -t testing-validation
tmux display-message "The fix has undergone thorough testing and validation."
```

**Expected Result:**
A secure, professional briefing where:
- Management sees exactly what they need to understand
- No risk of accidental interference with critical systems
- Security concerns are addressed appropriately
- The presentation maintains appropriate confidentiality

**Explanation:**
This high-security approach ensures that sensitive information is shared responsibly while still providing full transparency to stakeholders who need to understand the technical details.

---

### Example 4: Live Coding Demonstration for Conference

**Scenario:** You're presenting a live coding session at a tech conference and want attendees to follow along without being able to interfere.

**Conference Setup:**
```bash
# Create conference presentation session
tmux new-session -s conf-2025-live-coding -n "welcome"

# Conference presentation setup
tmux send-keys "clear" C-m
tmux send-keys "echo '==============================='" C-m
tmux send-keys "echo '  LIVE CODING: Advanced Tmux'" C-m
tmux send-keys "echo '  TechConf 2025 - Terminal Mastery'" C-m
tmux send-keys "echo '==============================='" C-m
tmux send-keys "echo 'Speaker: '$(whoami)" C-m
tmux send-keys "echo 'Room: Terminal Workshop Hall'" C-m
tmux send-keys "echo 'Attendees: 150 developers'" C-m

# Create presentation structure
tmux new-window -n "1-basics-recap"
tmux send-keys "echo '=== Quick Recap: Tmux Basics ==='" C-m
tmux send-keys "echo 'Sessions, Windows, and Panes review'" C-m

tmux new-window -n "2-advanced-layouts"
tmux send-keys "echo '=== Advanced Layout Management ==='" C-m
tmux send-keys "echo 'Creating custom layouts for complex workflows'" C-m

tmux new-window -n "3-live-coding"
tmux send-keys "echo '=== Live Coding: Custom Status Bar ==='" C-m
tmux send-keys "echo 'Building a professional status bar from scratch'" C-m

tmux new-window -n "4-q-and-a"
tmux send-keys "echo '=== Questions & Answers ==='" C-m
tmux send-keys "echo 'Type your questions in the chat!'" C-m

# Set up conference-wide access
tmux -S /tmp/conference-demo new-session -s conf-audience -d "tmux attach -t conf-2025-live-coding"
chmod 644 /tmp/conference-demo

# Configure conference-friendly status bar
tmux set-option -g status-right "TechConf 2025 | #{window_name} | #$(tmux display -p '#{session_windows}') windows"
tmux set-option -g status-bg colour5
tmux set-option -g status-fg colour15
tmux set-option -g status-left "<� LIVE: Advanced Tmux Workshop"
```

**Audience Access:**
```bash
# Conference organizers provide these instructions:
echo "Join the live coding session:"
echo "WiFi: TechConf2025"
echo "SSH: ssh attendee@live.techconf2025.com"
echo "Attach: tmux -S /tmp/conference-demo attach -t conf-audience"
echo "Session will start at 2:00 PM sharp!"

# Welcome message for early arrivals
tmux display-message "Welcome to TechConf 2025! Workshop starting soon. Please ensure you can see this message."
```

**Workshop Delivery:**
```bash
# Welcome attendees
tmux select-window -t welcome
tmux display-message "Welcome everyone! I'm excited to show you advanced tmux techniques."

# Start with basics recap
tmux select-window -t "1-basics-recap"
tmux send-keys "echo 'Before we dive deep, let's quickly recap the fundamentals...'" C-m
tmux send-keys "tmux ls" C-m
tmux display-message "As you can see, I have several sessions running for this workshop."

# Move to advanced content
tmux select-window -t "2-advanced-layouts"
tmux display-message "Now let's explore some advanced layout techniques..."

# Live coding segment
tmux select-window -t "3-live-coding"
tmux send-keys "echo 'Let me build a custom status bar live...'" C-m
tmux send-keys "cat > ~/.tmux.conf.status << 'EOF'" C-m
tmux send-keys "# Custom status bar for conference demo" C-m
tmux send-keys "set -g status-right 'TechConf 2025 | %H:%M | #S'" C-m
tmux send-keys "EOF" C-m

# Check for questions
tmux select-window -t "4-q-and-a"
tmux display-message "Great! Now I'll take some questions. Type them in this window!"
```

**Expected Result:**
An engaging conference presentation where:
- 150+ attendees can follow along in real-time
- The presentation flows smoothly without interruption
- Live coding demonstrations are clear and visible
- Audience interaction is managed effectively

**Explanation:**
This conference format allows you to present to a large audience while maintaining complete control over the presentation. The read-only nature prevents any accidental interference while still allowing the audience to see exactly what you're doing.

---

### Example 5: Technical Interview Process Demonstration

**Scenario:** You're training HR managers and technical interviewers on your company's technical interview process.

**Training Setup:**
```bash
# Create interview training session
tmux new-session -s interviewer-training -n "introduction"

# Set up training environment
tmux send-keys "clear" C-m
tmux send-keys "echo '================================='" C-m
tmux send-keys "echo '  TECHNICAL INTERVIEW TRAINING'" C-m
tmux send-keys "echo '================================='" C-m
tmux send-keys "echo 'For: HR Managers & Interviewers'" C-m
tmux send-keys "echo 'Date: '$(date)" C-m
tmux send-keys "echo 'Trainer: '$(whoami)" C-m

# Create training modules
tmux new-window -n "1-interview-structure"
tmux send-keys "echo '=== Interview Structure & Timeline ==='" C-m
tmux send-keys "echo '" Introduction (5 min)'" C-m
tmux send-keys "echo '" Technical discussion (15 min)'" C-m
tmux send-keys "echo '" Coding challenge (30 min)'" C-m
tmux send-keys "echo '" Questions from candidate (10 min)'" C-m

tmux new-window -n "2-evaluation-criteria"
tmux send-keys "echo '=== Evaluation Criteria ==='" C-m
tmux send-keys "echo 'Technical Skills (40%)'" C-m
tmux send-keys "echo 'Problem Solving (30%)'" C-m
tmux send-keys "echo 'Communication (20%)'" C-m
tmux send-keys "echo 'Cultural Fit (10%)'" C-m

tmux new-window -n "3-live-demo"
tmux send-keys "echo '=== Live Interview Demonstration ==='" C-m
tmux send-keys "echo 'Simulated interview with volunteer...'" C-m

tmux new-window -n "4-common-pitfalls"
tmux send-keys "echo '=== Common Interview Pitfalls ==='" C-m
tmux send-keys "echo '" Talking too much'" C-m
tmux send-keys "echo '" Not giving enough time'" C-m
tmux send-keys "echo '" Unclear expectations'" C-m

# Set up trainer and observer access
tmux -S /tmp/interview-training-observers new-session -s interview-view -d "tmux attach -t interviewer-training"
chgrp interviewers /tmp/interview-training-observers
chmod 660 /tmp/interview-training-observers

# Configure training status bar
tmux set-option -g status-right "Interview Training | Module: #{window_name} | $(date +%H:%M)"
tmux set-option -g status-bg colour6
tmux set-option -g status-fg colour0
```

**Trainee Access:**
```bash
# Access instructions for interviewers:
echo "Join the interviewer training session:"
echo "SSH: ssh interviewer@training.company.com"
echo "Attach: tmux -S /tmp/interview-training-observers attach -t interview-view"
echo "This is a read-only observation session"

# Welcome message
tmux display-message "Welcome interviewers! Training will begin shortly. Please have your notebooks ready."
```

**Training Delivery:**
```bash
# Start with introduction
tmux select-window -t introduction
tmux display-message "Good morning! Today we'll cover our technical interview process."

# Explain interview structure
tmux select-window -t "1-interview-structure"
tmux send-keys "echo 'Our interviews follow a structured 60-minute format...'" C-m
tmux display-message "This structure ensures consistency across all interviews."

# Cover evaluation criteria
tmux select-window -t "2-evaluation-criteria"
tmux send-keys "echo 'We evaluate candidates on four key areas...'" C-m

# Conduct live demonstration
tmux select-window -t "3-live-demo"
tmux display-message "Now I'll demonstrate a typical interview with one of our senior developers..."
```

**Expected Result:**
A comprehensive training session where:
- Interviewers learn the process through observation
- Live demonstrations show best practices in action
- The structured format ensures consistent training
- Read-only access prevents interference with the demonstration

**Explanation:**
This training method allows interviewers to see exactly how technical interviews should be conducted, providing a clear model for them to follow in their own interviews.

---

## Hands-On Exercises

### Exercise 1: Create a Secure Read-Only Session
**Difficulty:** Medium

**Task:**
Create a read-only tmux session suitable for a client demonstration with proper security controls.

**Steps:**
1. Create a new tmux session with a professional naming convention
2. Set up 3-4 windows for different aspects of your demonstration
3. Create a read-only copy using a custom socket path
4. Configure appropriate file permissions for the socket
5. Set up a professional status bar for the presentation
6. Test the read-only access from a second terminal

**Success Criteria:**
- [ ] Main session has professional structure and naming
- [ ] Read-only socket is created with appropriate permissions
- [ ] Second terminal can attach in read-only mode
- [ ] Status bar is configured for presentation
- [ ] Session content is appropriate for demonstration
- [ ] Security permissions are properly configured

**Solution:**
```bash
# Create the main demonstration session
tmux new-session -s client-demo-webapp -n "overview"
tmux send-keys "echo '=== Web Application Demo ==='" C-m
tmux send-keys "echo 'Client: Demo Corp'" C-m
tmux send-keys "echo 'Date: '$(date)" C-m

# Create demo windows
tmux new-window -n "features"
tmux send-keys "echo 'Key Features:'" C-m
tmux send-keys "echo '" Real-time collaboration'" C-m
tmux send-keys "echo '" Advanced analytics'" C-m

tmux new-window -n "live-app"
tmux send-keys "echo 'Starting application...'" C-m

tmux new-window -n "analytics"
tmux send-keys "echo 'Analytics Dashboard'" C-m

# Create read-only access
tmux -S /tmp/demo-read-only new-session -s demo-view -d "tmux attach -t client-demo-webapp"
chmod 644 /tmp/demo-read-only

# Configure presentation status bar
tmux set-option -g status-right "Demo Corp Presentation | $(date +%Y-%m-%d)"
tmux set-option -g status-bg colour4
tmux set-option -g status-fg colour15

# Test read-only access from second terminal
# tmux -S /tmp/demo-read-only attach -t demo-view
```

---

### Exercise 2: Multi-Observer Training Session
**Difficulty:** Hard

**Task:**
Design and implement a training session that can accommodate multiple observers with different access levels.

**Steps:**
1. Create a comprehensive training session with 5 modules
2. Set up different access levels for different observer groups
3. Create separate sockets for different permission levels
4. Implement a Q&A mechanism for observer interaction
5. Configure status bars appropriate for each audience
6. Test access from different user perspectives

**Success Criteria:**
- [ ] Training content is structured and comprehensive
- [ ] Multiple access levels are properly configured
- [ ] Different observer groups have appropriate permissions
- [ ] Q&A mechanism allows controlled interaction
- [ ] Status bars are customized for each audience
- [ ] Security permissions are correctly implemented

**Solution:**
```bash
# Create main training session
tmux new-session -s advanced-training -n "welcome"
tmux send-keys "echo '=== Advanced Development Training ==='" C-m

# Create training modules
tmux new-window -n "module1-basics"
tmux new-window -n "module2-intermediate"
tmux new-window -n "module3-advanced"
tmux new-window -n "module4-expert"
tmux new-window -n "qa-session"

# Create different access levels
# Full access for instructors
tmux -S /tmp/training-instructors new-session -s training-full -d "tmux attach -t advanced-training"
chgrp instructors /tmp/training-instructors
chmod 660 /tmp/training-instructors

# Read-only for general participants
tmux -S /tmp/training-participants new-session -s training-readonly -d "tmux attach -t advanced-training"
chmod 644 /tmp/training-participants

# Configure status bars
tmux set-option -g status-right "Training | Module: #{window_name} | $(date +%H:%M)"
tmux set-option -g status-bg colour2

# Test different access levels
# Instructors: tmux -S /tmp/training-instructors attach -t training-full
# Participants: tmux -S /tmp/training-participants attach -t training-readonly
```

---

### Exercise 3: Security-Conscious Briefing Setup
**Difficulty:** Hard

**Task:**
Create a high-security briefing session with appropriate access controls and monitoring.

**Steps:**
1. Create a secure session in a protected directory
2. Implement multiple layers of access control
3. Set up logging for the briefing session
4. Create time-limited access for attendees
5. Configure appropriate security notifications
6. Test all security measures

**Success Criteria:**
- [ ] Session is created in secure location
- [ ] Multiple security layers are implemented
- [ ] Access logging is configured and working
- [ ] Time-limited access is properly set up
- [ ] Security notifications are displayed
- [ ] All security measures are tested and functional

**Solution:**
```bash
# Create secure directory structure
mkdir -p ~/secure-briefings/$(date +%Y%m%d)
cd ~/secure-briefings/$(date +%Y%m%d)

# Create secure session
tmux -S ./secure-briefing new-session -s executive-briefing

# Configure security measures
tmux send-keys "echo '=== SECURE BRIEFING ==='" C-m
tmux send-keys "echo 'Security Level: CONFIDENTIAL'" C-m
tmux send-keys "echo 'Session ID: '$(date +%s)" C-m

# Set up access logging
tmux send-keys "script -a briefing.log" C-m

# Configure time-limited access (create a script to clean up)
echo "#!/bin/bash
sleep 3600  # 1 hour
tmux kill-session -t executive-briefing
rm -f ~/secure-briefings/$(date +%Y%m%d)/secure-briefing
" > cleanup.sh && chmod +x cleanup.sh
./cleanup.sh &

# Set permissions
chgrp executives ./secure-briefing
chmod 640 ./secure-briefing

# Security notifications
tmux display-message "SECURITY BRIEFING STARTED - This session is logged and monitored."
```

---

## Real-World Use Cases

### Use Case 1: SaaS Product Demonstrations

**Scenario:** A SaaS company provides live product demonstrations to enterprise prospects worldwide.

**Implementation:**
```bash
# Create demo environment that showcases product features
tmux new-session -s saas-demo-enterprise -n "dashboard"
tmux send-keys "cd /saas-app && ./start-demo-mode.sh" C-m

# Create read-only access for prospects
tmux -S /tmp/saas-demo-prospect new-session -s prospect-view -d "tmux attach -t saas-demo-enterprise"
chmod 644 /tmp/saas-demo-prospect

# Automated cleanup after demo
echo "tmux kill-session -t saas-demo-enterprise" | at now + 1 hour
```

**Benefit:** Enables sales team to conduct professional demonstrations while maintaining control over the presentation and preventing prospects from accessing sensitive system information.

---

### Use Case 2: Technical Support Screen Sharing

**Scenario:** A technical support team uses read-only sessions to show customers solutions without giving them system access.

**Implementation:**
```bash
# Support engineer creates session for customer
tmux new-session -s support-cust-12345 -n "issue-resolution"
tmux send-keys "cd /customer-tickets/12345 && cat issue-summary.txt" C-m

# Customer gets read-only access
tmux -S /tmp/support-customer-12345 new-session -s customer-view -d "tmux attach -t support-cust-12345"
chmod 640 /tmp/support-customer-12345
chgrp customers /tmp/support-customer-12345

# Session automatically ends after support is complete
```

**Benefit:** Allows support teams to demonstrate solutions visually while maintaining security and preventing customers from accessing other customers' data or system settings.

---

### Use Case 3: Educational Institutions

**Scenario:** A university computer science department uses tmux for live coding lectures and student labs.

**Implementation:**
```bash
# Professor creates lecture session
tmux new-session -s cs101-lecture-datastructures -n "introduction"

# Students get read-only access to follow along
tmux -S /tmp/cs101-students new-session -s student-view -d "tmux attach -t cs101-lecture-datastructures"
chmod 644 /tmp/cs101-students

# After lecture, students get access to lab exercises
tmux new-session -s cs101-lab -n "exercises"
```

**Benefit:** Enables large classes to follow along with live coding demonstrations while ensuring students can't accidentally disrupt the lecture or access inappropriate content.

---

## P Pro Tips & Best Practices

### Tip 1: Always Use Custom Sockets for Read-Only Sessions

Never use the default socket for read-only access as it may inadvertently grant write access:
```bash
# Good: Use custom socket for read-only access
tmux -S /tmp/presentation-ro new-session -s pres-view -d "tmux attach -t main-session"

# Bad: Using default socket may allow interference
tmux attach -t main-session  # This gives full access!
```

### Tip 2: Set Up Automatic Cleanup

Always implement automatic cleanup for temporary read-only sessions:
```bash
# Create session that auto-destructs after demo
tmux new-session -s temp-demo
echo "tmux kill-session -t temp-demo; rm -f /tmp/temp-demo-socket" | at now + 2 hours
```

### Tip 3: Use Clear Visual Indicators

Make it obvious when users are in a read-only session:
```bash
# Configure status bar to show read-only mode
tmux set-option -g status-left "= READ-ONLY DEMO | #{session_name}"
tmux set-option -g status-bg colour3
tmux set-option -g status-fg colour0
```

### Tip 4: Prepare Content Before Sharing

Set up your entire presentation before granting access:
```bash
# Prepare all windows and content first
tmux new-session -s prepared-demo
# Set up all windows, navigate to directories, prepare files
# Then create read-only access
tmux -S /tmp/demo-view new-session -s demo-ro -d "tmux attach -t prepared-demo"
```

### Tip 5: Log Important Presentations

For compliance and quality assurance, log important presentations:
```bash
# Start logging before presentation
script -a presentation-$(date +%Y%m%d).log

# Create session
tmux new-session -s important-briefing

# Presentation happens here...

# Stop logging after
exit
```

**Best Practices:**

-  DO: Always use custom sockets for read-only access
-  DO: Set appropriate file permissions for your security needs
-  DO: Configure visual indicators for read-only mode
-  DO: Prepare content before granting access to observers
-  DO: Implement automatic cleanup for temporary sessions
-  DO: Use clear naming conventions for presentation sessions
-  DO: Test access from observer perspective before presentation

- L DON'T: Use default sockets for read-only sharing
- L DON'T: Forget to set appropriate file permissions
- L DON'T: Leave read-only sessions running indefinitely
- L DON'T Share sensitive information in insecure sessions
- L DON'T: Assume observers understand they're read-only
- L DON'T: Forget to configure presentation-friendly status bars
- L DON'T: Skip testing access before important presentations

---

## Common Pitfalls & Troubleshooting

### Pitfall 1: Read-Only Session Allows Input

**Symptom:** Observers can still type commands in supposedly read-only sessions.

**Cause:** Using the default socket or incorrect attachment method.

**Solution:**
```bash
# Check if you're using the correct socket
tmux list-sessions

# Ensure read-only session uses custom socket
tmux -S /tmp/readonly-socket attach -t view-session

# Verify socket permissions
ls -la /tmp/readonly-socket
# Should be 644 (rw-r--r--) or more restrictive
```

---

### Pitfall 2: Permission Denied for Observers

**Symptom:** Observers get "Permission denied" when trying to join read-only sessions.

**Cause:** File system permissions are too restrictive or socket ownership is incorrect.

**Solution:**
```bash
# Check current permissions
ls -la /tmp/session-socket

# Fix permissions for group access
sudo chgrp observers /tmp/session-socket
sudo chmod 660 /tmp/session-socket

# Fix permissions for world access
chmod 644 /tmp/session-socket

# Ensure directory is accessible
chmod 755 /tmp
```

---

### Pitfall 3: Session Performance Issues

**Symptom:** Session becomes slow or unresponsive with multiple observers.

**Cause:** Too many simultaneous connections or heavy output in session.

**Solution:**
```bash
# Limit the number of simultaneous connections
# Use different sockets for different observer groups
tmux -S /tmp/observers-group1 new-session -s view1 -d "tmux attach -t main"
tmux -S /tmp/observers-group2 new-session -s view2 -d "tmux attach -t main"

# Reduce output volume in main session
tmux set-option -g status off  # Temporarily disable status bar

# Use logging instead of live output for heavy processes
command > output.log 2>&1 &
```

---

### Pitfall 4: Sensitive Information Exposure

**Symptom:** Confidential information becomes visible to unauthorized observers.

**Cause:** Socket permissions are too permissive or session naming reveals sensitive information.

**Solution:**
```bash
# Use generic session names
tmux new-session -s presentation  # Good
tmux new-session -s client-x-secret-project  # Bad

# Use group permissions instead of world-readable
chgrp authorized-users /tmp/session-socket
chmod 660 /tmp/session-socket  # Good
chmod 644 /tmp/session-socket  # Potentially bad

# Create sessions in secure directories
tmux -S ~/secure/session-name new-session -s secure-work
```

---

### Pitfall 5: Session Cleanup Issues

**Symptom:** Read-only sessions remain active after presentation, creating security risks.

**Cause:** Forgetting to clean up sessions or socket files.

**Solution:**
```bash
# Create cleanup script
cat > cleanup-session.sh << 'EOF'
#!/bin/bash
SESSION_NAME="$1"
SOCKET_PATH="$2"

tmux kill-session -t "$SESSION_NAME" 2>/dev/null
rm -f "$SOCKET_PATH" 2>/dev/null
echo "Cleaned up session: $SESSION_NAME"
EOF

chmod +x cleanup-session.sh

# Use automatic cleanup
./cleanup-session.sh presentation /tmp/presentation-socket

# Or use at for scheduled cleanup
echo "tmux kill-session -t temp-presentation; rm -f /tmp/temp-socket" | at now + 1 hour
```

---

## Quick Reference

| Command | Description | Example |
|---------|-------------|---------|
| `tmux -S path new-session` | Create session with custom socket | `tmux -S /tmp/demo new -s presentation` |
| `chmod 644 socket-path` | Make socket world-readable | `chmod 644 /tmp/demo-socket` |
| `chmod 660 socket-path` | Make socket group-readable | `chmod 660 /tmp/team-socket` |
| `chgrp group socket-path` | Change socket group ownership | `chgrp devteam /tmp/team-socket` |
| `tmux set-option -g status-right "text"` | Set status bar text | `tmux set -g status-right "Demo Mode"` |
| `tmux kill-session -t name` | End session completely | `tmux kill-session -t presentation` |
| `script -a file.log` | Start logging session output | `script -a demo.log` |

---

## What's Next

In the next lesson, you'll learn:
- How to broadcast commands to multiple panes and sessions simultaneously
- Synchronized command execution patterns
- Advanced synchronization techniques for team workflows
- Managing synchronized environments for complex deployments
- Performance optimization for multi-session operations

**Recommended Practice:**

Before moving to the next lesson, practice these tasks:
1. Create a read-only session and test access from another user/account
2. Set up different permission levels for different user groups
3. Configure presentation-friendly status bars and visual indicators
4. Practice automatic cleanup of temporary demonstration sessions
5. Create and test a security-conscious briefing setup

**Additional Resources:**
- Linux file permissions guide: `man chmod`
- Unix domain socket documentation: `man unix`
- tmux session management: `man tmux | grep -A 5 "SESSIONS"`
- SSH configuration for secure access: `man sshd_config`

---

**You've completed Lesson 12! You now understand how to create secure read-only sessions for demonstrations and presentations. Next, we'll explore advanced broadcasting techniques for synchronized command execution.**
