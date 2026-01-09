# Lesson 23: Git Workflow Optimization

**Module:** Module 5 - Integration Patterns & Professional Workflows
**Lesson Duration:** 25-30 minutes
**Skill Level:** Advanced

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Create sophisticated Git workflow layouts in tmux
- Implement automated branch management and switching
- Set up powerful merge conflict resolution environments
- Build multi-repository management systems
- Integrate Git hooks and automation with tmux sessions

---

## Overview

Git workflow optimization with tmux transforms how you interact with version control. Instead of scattered terminal windows and lost context, you'll create a centralized Git command center that maintains awareness of your repository state, automates routine operations, and provides instant visual feedback on your workflow.

Professional Git workflows involve constant context switching: checking status, switching branches, reviewing changes, resolving conflicts, and managing multiple repositories. Each operation typically requires multiple commands and mental context shifts. By leveraging tmux's session management, window organization, and automation capabilities, you can create Git workflows that are faster, more reliable, and less error-prone.

**Why This Matters:**

In professional development, Git efficiency directly impacts team velocity and code quality. Studies show that developers spend up to 30% of their time on version control operations. A well-optimized Git workflow reduces cognitive load, prevents common mistakes (like committing to the wrong branch), and enables complex operations like managing multiple feature branches or resolving intricate merge conflicts with confidence.

This integration becomes particularly powerful in team environments where consistent workflows, code reviews, and branch management are critical for maintaining code quality and collaboration efficiency.

---

## Core Concepts

### Git Workflow Layouts

**Single Repository Layout:**
- Dedicated window for Git operations
- Panes for status, log viewing, and command execution
- Automated updates and real-time monitoring

**Multi-Repository Layout:**
- Multiple windows for different repositories
- Cross-repository operations and synchronization
- Consistent interface across all projects

**Feature Branch Layout:**
- Window per feature branch
- Automated branch switching and context management
- Visual indicators for branch status and relationships

### Automation Patterns

**Command Automation:**
- Automated Git status updates
- Scheduled branch synchronization
- Hook-driven session management

**Visual Feedback Systems:**
- Real-time branch status indicators
- Color-coded repository state
- Automated commit and push notifications

**Workflow Orchestration:**
- Complex multi-step Git operations
- Branch creation and cleanup automation
- Release management workflows

---

## Command Reference

### Git Window Management

**Create Git-focused session:**
```bash
# Create session with Git workspace
tmux new-session -s git-workspace -n git

# Create multiple Git windows
tmux new-window -n status
tmux new-window -n log
tmux new-window -n branches
tmux new-window -n remote
```

**Automated Git status monitoring:**
```bash
# Set up automatic status updates
tmux send-keys "watch -n 5 'git status --porcelain'" C-m

# Create status window with auto-refresh
tmux split-window -h -p 40
tmux send-keys -t 0 "watch -n 10 'git log --oneline -5'" C-m
tmux send-keys -t 1 "watch -n 5 'git status'" C-m
```

### Branch Management Commands

**Quick branch switching:**
```bash
# Create branch switching function
switch_branch() {
    local branch=$(git branch | fzf | sed 's/^[* ] //')
    if [ -n "$branch" ]; then
        tmux send-keys "git checkout $branch" C-m
    fi
}

# Integrate with tmux
tmux bind-key b run-shell "switch_branch"
```

**Multi-branch monitoring:**
```bash
# Monitor multiple branches
for branch in main develop feature/api; do
    tmux split-window -v
    tmux send-keys "git log $branch --oneline -3" C-m
done
```

### Advanced Git Operations

**Merge conflict resolution layout:**
```bash
# Create conflict resolution workspace
tmux new-window -n conflict-resolve
tmux split-window -h
tmux split-window -v -t 0

# Configure panes for conflict resolution
tmux send-keys -t 0 "git status" C-m                    # Status & files
tmux send-keys -t 1 "git diff --name-only --diff-filter=U" C-m  # Conflicted files
tmux send-keys -t 2 "echo 'Resolution commands ready'" C-m
```

**Interactive rebase setup:**
```bash
# Interactive rebase environment
tmux new-window -n rebase
tmux split-window -h

# Left pane: Git log for rebase planning
tmux send-keys -t 0 "git log --oneline -10" C-m

# Right pane: Rebase execution
tmux send-keys -t 1 "echo 'Ready for interactive rebase'" C-m
```

---

## Practical Examples

### Example 1: Complete Git Dashboard

**Scenario:** You want a comprehensive Git workspace that shows repository status, recent commits, branch information, and remote status at a glance.

**Solution:**
```bash
#!/bin/bash
# File: git-dashboard.sh

PROJECT_NAME=$(basename "$PWD")
SESSION_NAME="git-$PROJECT_NAME"

# Create Git dashboard session
tmux new-session -d -s "$SESSION_NAME" -n dashboard

# Main dashboard - 4 quadrant layout
tmux split-window -h
tmux split-window -v -t 0
tmux split-window -v -t 2

# Configure dashboard quadrants
# Top-left: Repository status
tmux send-keys -t "$SESSION_NAME:dashboard.0" "watch -n 2 'git status --short && echo && git branch --show-current'" C-m

# Top-right: Recent commits
tmux send-keys -t "$SESSION_NAME:dashboard.1" "watch -n 5 'git log --oneline -5 --graph --decorate'" C-m

# Bottom-left: Branch overview
tmux send-keys -t "$SESSION_NAME:dashboard.2" "watch -n 10 'git branch -a'" C-m

# Bottom-right: Remote status
tmux send-keys -t "$SESSION_NAME:dashboard.3" "watch -n 15 'git remote -v && echo && git log origin/main..HEAD --oneline'" C-m

# Create commit window
tmux new-window -t "$SESSION_NAME" -n commit
tmux split-window -h -p 30
tmux send-keys -t "$SESSION_NAME:commit.0" "git add -p && git commit" C-m
tmux send-keys -t "$SESSION_NAME:commit.1" "git diff --cached" C-m

# Create branch management window
tmux new-window -t "$SESSION_NAME" -n branches
tmux send-keys -t "$SESSION_NAME:branches" "echo 'Branch Management Commands:' && echo 'git branch -a' && git branch -a" C-m

# Create log analysis window
tmux new-window -t "$SESSION_NAME" -n log
tmux send-keys -t "$SESSION_NAME:log" "git log --graph --oneline --decorate --all -20" C-m

# Attach to dashboard
tmux attach -t "$SESSION_NAME:dashboard"

echo " Git dashboard ready for $PROJECT_NAME"
```

**Expected Result:**
A 4-quadrant dashboard showing:
- Repository status and current branch (auto-updates every 2 seconds)
- Recent commits with graph visualization (updates every 5 seconds)
- All branches (local and remote) (updates every 10 seconds)
- Remote information and unpushed commits (updates every 15 seconds)

Additional windows provide dedicated spaces for committing, branch management, and log analysis.

**Explanation:**
This dashboard creates a comprehensive Git command center that maintains constant awareness of your repository state. The auto-updating panes ensure you always have the latest information without manually running status commands.

---

### Example 2: Feature Branch Workflow Automation

**Scenario:** You're working on a feature that requires multiple branches (feature, feature-api, feature-ui) and need seamless switching between them.

**Solution:**
```bash
#!/bin/bash
# File: feature-workflow.sh

FEATURE_NAME=$1
if [ -z "$FEATURE_NAME" ]; then
    echo "Usage: $0 <feature-name>"
    exit 1
fi

SESSION_NAME="feature-$FEATURE_NAME"

# Create feature session
tmux new-session -d -s "$SESSION_NAME" -n main

# Create main branch
tmux send-keys -t "$SESSION_NAME:main" "git checkout main" C-m
tmux send-keys -t "$SESSION_NAME:main" "git pull origin main" C-m

# Create feature branch
tmux new-window -t "$SESSION_NAME" -n "feature-$FEATURE_NAME"
tmux send-keys -t "$SESSION_NAME:feature-$FEATURE_NAME" "git checkout -b feature/$FEATURE_NAME" C-m

# Create API sub-branch
tmux new-window -t "$SESSION_NAME" -n "feature-$FEATURE_NAME-api"
tmux send-keys -t "$SESSION_NAME:feature-$FEATURE_NAME-api" "git checkout -b feature/$FEATURE_NAME-api feature/$FEATURE_NAME" C-m

# Create UI sub-branch
tmux new-window -t "$SESSION_NAME" -n "feature-$FEATURE_NAME-ui"
tmux send-keys -t "$SESSION_NAME:feature-$FEATURE_NAME-ui" "git checkout -b feature/$FEATURE_NAME-ui feature/$FEATURE_NAME" C-m

# Create merge coordination window
tmux new-window -t "$SESSION_NAME" -n merge-coordination
tmux split-window -h
tmux send-keys -t "$SESSION_NAME:merge-coordination.0" "echo 'Merge Planning'" C-m
tmux send-keys -t "$SESSION_NAME:merge-coordination.1" "echo 'Conflict Resolution'" C-m

# Create status monitoring window
tmux new-window -t "$SESSION_NAME" -n status-monitor
tmux split-window -v

# Configure status monitoring
tmux send-keys -t "$SESSION_NAME:status-monitor.0" "watch -n 3 'git branch --show-current && echo && git status --short'" C-m
tmux send-keys -t "$SESSION_NAME:status-monitor.1" "watch -n 10 'git log --oneline -5 --graph'" C-m

# Create custom key bindings for this session
tmux bind-key -t "$SESSION_NAME" M-f run-shell "tmux select-window -t '$SESSION_NAME:feature-$FEATURE_NAME'"
tmux bind-key -t "$SESSION_NAME" M-a run-shell "tmux select-window -t '$SESSION_NAME:feature-$FEATURE_NAME-api'"
tmux bind-key -t "$SESSION_NAME" M-u run-shell "tmux select-window -t '$SESSION_NAME:feature-$FEATURE_NAME-ui'"
tmux bind-key -t "$SESSION_NAME" M-m run-shell "tmux select-window -t '$SESSION_NAME:merge-coordination'"

# Add branch comparison function
compare_branches() {
    local current=$(git branch --show-current)
    local base_branch="main"

    tmux new-window -t "$SESSION_NAME" -n "compare-$current"
    tmux send-keys -t "$SESSION_NAME:compare-$current" "echo 'Comparing $current with $base_branch' && echo" C-m
    tmux send-keys -t "$SESSION_NAME:compare-$current" "git log $base_branch..$current --oneline --graph" C-m
}

# Make function available in session
tmux send-keys -t "$SESSION_NAME:main" "compare_branches() { local current=\$(git branch --show-current); local base_branch='main'; tmux new-window -n \"compare-\$current\" -c \"echo 'Comparing \$current with \$base_branch' && echo && git log \$base_branch..\$current --oneline --graph\"; }" C-m

# Attach to main feature branch
tmux attach -t "$SESSION_NAME:feature-$FEATURE_NAME"

echo "=� Feature workflow ready: $FEATURE_NAME"
echo "=� Available branches:"
echo "  - main: Base branch (Ctrl+B M-m)"
echo "  - feature: Main feature branch (Ctrl+B M-f)"
echo "  - feature-api: API sub-branch (Ctrl+B M-a)"
echo "  - feature-ui: UI sub-branch (Ctrl+B M-u)"
```

**Expected Result:**
A complete feature development environment with:
- Main branch window for pulling updates
- Feature branch for main development
- API sub-branch for backend work
- UI sub-branch for frontend work
- Merge coordination window for planning integrations
- Status monitoring with auto-updates
- Custom key bindings for quick branch switching

**Explanation:**
This automation creates a sophisticated feature development workflow that keeps all related branches organized and accessible. The custom key bindings make switching between branches instantaneous, while the status monitoring ensures you always know which branch you're on and its current state.

---

### Example 3: Merge Conflict Resolution Workspace

**Scenario:** You encounter a complex merge conflict and need a dedicated workspace to resolve it systematically.

**Solution:**
```bash
#!/bin/bash
# File: conflict-resolver.sh

CONFLICT_BRANCH=$1
TARGET_BRANCH=${2:-main}

if [ -z "$CONFLICT_BRANCH" ]; then
    echo "Usage: $0 <conflict-branch> [target-branch]"
    exit 1
fi

SESSION_NAME="conflict-$(date +%s)"

# Create conflict resolution session
tmux new-session -d -s "$SESSION_NAME" -n overview

# Overview window - current state
tmux send-keys -t "$SESSION_NAME:overview" "echo '=== MERGE CONFLICT RESOLUTION ===' && echo" C-m
tmux send-keys -t "$SESSION_NAME:overview" "echo 'Target: $TARGET_BRANCH' && echo 'Source: $CONFLICT_BRANCH' && echo" C-m
tmux send-keys -t "$SESSION_NAME:overview" "git status" C-m

# File list window - conflicted files
tmux new-window -t "$SESSION_NAME" -n conflicted-files
tmux send-keys -t "$SESSION_NAME:conflicted-files" "echo '=== CONFLICTED FILES ===' && echo" C-m
tmux send-keys -t "$SESSION_NAME:conflicted-files" "git diff --name-only --diff-filter=U" C-m

# Resolution window - main work area
tmux new-window -t "$SESSION_NAME" -n resolution
tmux split-window -h
tmux split-window -v -t 0

# Configure resolution panes
# Top-left: File editor
tmux send-keys -t "$SESSION_NAME:resolution.0" "echo 'File Editor (Use your preferred editor)'" C-m

# Top-right: Conflict markers
tmux send-keys -t "$SESSION_NAME:resolution.1" "echo 'Conflict Markers:' && echo && grep -r '^<<<<<<' . --include='*.js' --include='*.py' --include='*.java' --include='*.go' --include='*.ts' --include='*.tsx' | head -10" C-m

# Bottom: Git status and commands
tmux send-keys -t "$SESSION_NAME:resolution.2" "git status" C-m

# Diff window - before/after comparison
tmux new-window -t "$SESSION_NAME" -n diff-view
tmux split-window -h

# Configure diff panes
# Left: Before resolution
tmux send-keys -t "$SESSION_NAME:diff-view.0" "echo 'BEFORE (conflicted state):' && echo && git diff HEAD" C-m

# Right: After resolution (will update as you resolve)
tmux send-keys -t "$SESSION_NAME:diff-view.1" "echo 'AFTER (resolved state):' && echo 'This will update as you resolve conflicts'" C-m

# Log window - commit history
tmux new-window -t "$SESSION_NAME" -n log-context
tmux split-window -v

# Configure log panes
# Top: Recent commits from current branch
tmux send-keys -t "$SESSION_NAME:log-context.0" "echo 'Recent commits from $CONFLICT_BRANCH:' && echo && git log $CONFLICT_BRANCH --oneline -10" C-m

# Bottom: Recent commits from target branch
tmux send-keys -t "$SESSION_NAME:log-context.1" "echo 'Recent commits from $TARGET_BRANCH:' && echo && git log $TARGET_BRANCH --oneline -10" C-m

# Commands window - quick reference
tmux new-window -t "$SESSION_NAME" -n commands
cat << 'EOF' | tmux load-buffer -b git-commands -
=== GIT CONFLICT RESOLUTION COMMANDS ===

1. List conflicted files:
   git diff --name-only --diff-filter=U

2. Start resolution for a file:
   # Edit the file to resolve conflicts
   git add path/to/resolved/file.js

3. Continue merge after resolving all conflicts:
   git merge --continue

4. Abort merge if needed:
   git merge --abort

5. Check resolution status:
   git status

6. See what changes you've made:
   git diff --cached

=== RESOLUTION WORKFLOW ===
1. Use "conflicted-files" window to see all conflicts
2. Edit files in "resolution" window
3. Use "diff-view" to compare before/after
4. Add resolved files with "git add <file>"
5. Continue with "git merge --continue"
EOF

tmux paste-buffer -b git-commands -t "$SESSION_NAME:commands"

# Auto-update functions
update_conflict_markers() {
    tmux send-keys -t "$SESSION_NAME:resolution.1" "clear" C-m
    tmux send-keys -t "$SESSION_NAME:resolution.1" "echo 'Conflict Markers:' && echo && grep -r '^<<<<<<' . --include='*.js' --include='*.py' --include='*.java' --include='*.go' --include='*.ts' --include='*.tsx' | head -10 || echo 'No conflict markers found!'" C-m
}

update_status() {
    tmux send-keys -t "$SESSION_NAME:overview" "clear && echo '=== MERGE CONFLICT RESOLUTION ===' && echo && git status" C-m
}

# Attach to resolution window
tmux select-window -t "$SESSION_NAME:resolution"
tmux attach -t "$SESSION_NAME"

echo "�  Conflict resolution workspace ready!"
echo "=� Session: $SESSION_NAME"
echo "=' Target: $TARGET_BRANCH"
echo "=' Source: $CONFLICT_BRANCH"
```

**Expected Result:**
A comprehensive conflict resolution environment with:
- Overview window showing current merge status
- Dedicated window listing all conflicted files
- 3-pane resolution workspace (editor, conflict markers, status)
- Before/after diff comparison
- Commit history context from both branches
- Quick reference commands
- Auto-updating status as you resolve conflicts

**Explanation:**
This workspace transforms merge conflict resolution from a stressful, error-prone process into a systematic, controlled workflow. Each window has a specific purpose, making it easy to track progress and ensure all conflicts are properly resolved before continuing.

---

### Example 4: Multi-Repository Management

**Scenario:** You manage multiple related repositories (frontend, backend, shared-library) and need to coordinate operations across all of them.

**Solution:**
```bash
#!/bin/bash
# File: multi-repo-manager.sh

REPOS_DIR="$HOME/projects/multi-repo"
REPOS=("frontend" "backend" "shared-library" "docs")
SESSION_NAME="multi-repo-workspace"

# Create multi-repo session
tmux new-session -d -s "$SESSION_NAME" -n overview

# Overview window - all repos status
tmux send-keys -t "$SESSION_NAME:overview" "echo '=== MULTI-REPOSITORY WORKSPACE ===' && echo" C-m

for repo in "${REPOS[@]}"; do
    if [ -d "$REPOS_DIR/$repo" ]; then
        tmux send-keys -t "$SESSION_NAME:overview" "echo 'Repository: $repo'" C-m
        tmux send-keys -t "$SESSION_NAME:overview" "cd $REPOS_DIR/$repo && git status --porcelain" C-m
        tmux send-keys -t "$SESSION_NAME:overview" "echo" C-m
    fi
done

# Create windows for each repository
for repo in "${REPOS[@]}"; do
    if [ -d "$REPOS_DIR/$repo" ]; then
        tmux new-window -t "$SESSION_NAME" -n "$repo"
        tmux send-keys -t "$SESSION_NAME:$repo" "cd $REPOS_DIR/$repo" C-m
        tmux send-keys -t "$SESSION_NAME:$repo" "echo '=== $repo Repository ===' && echo" C-m
        tmux send-keys -t "$SESSION_NAME:$repo" "git branch --show-current && git status --short" C-m
    fi
done

# Create synchronized operations window
tmux new-window -t "$SESSION_NAME" -n sync-ops
tmux split-window -h
tmux split-window -v -t 0
tmux split-window -v -t 2

# Configure sync operations
# Top-left: Pull all repos
tmux send-keys -t "$SESSION_NAME:sync-ops.0" "echo 'Pull All Repositories:' && echo" C-m
for repo in "${REPOS[@]}"; do
    tmux send-keys -t "$SESSION_NAME:sync-ops.0" "echo '� $repo:' && cd $REPOS_DIR/$repo && git pull --ff-only && echo" C-m
done

# Top-right: Status all repos
tmux send-keys -t "$SESSION_NAME:sync-ops.1" "echo 'Status All Repositories:' && echo" C-m
for repo in "${REPOS[@]}"; do
    tmux send-keys -t "$SESSION_NAME:sync-ops.1" "echo '� $repo:' && cd $REPOS_DIR/$repo && git status --porcelain && echo" C-m
done

# Bottom-left: Check for uncommitted changes
tmux send-keys -t "$SESSION_NAME:sync-ops.2" "echo 'Uncommitted Changes:' && echo" C-m
for repo in "${REPOS[@]}"; do
    tmux send-keys -t "$SESSION_NAME:sync-ops.2" "cd $REPOS_DIR/$repo && [ -n \"\$(git status --porcelain)\" ] && echo '�  $repo has uncommitted changes' || echo ' $repo is clean'" C-m
done

# Bottom-right: Branch synchronization
tmux send-keys -t "$SESSION_NAME:sync-ops.3" "echo 'Branch Synchronization:' && echo" C-m
for repo in "${REPOS[@]}"; do
    tmux send-keys -t "$SESSION_NAME:sync-ops.3" "echo '� $repo:' && cd $REPOS_DIR/$repo && echo '  Current: '$(git branch --show-current) && echo '  Remote: '$(git rev-parse --abbrev-ref origin/HEAD 2>/dev/null || echo 'None')" C-m
done

# Create commit coordination window
tmux new-window -t "$SESSION_NAME" -n commit-coord
tmux send-keys -t "$SESSION_NAME:commit-coord" "echo '=== COMMIT COORDINATION ===' && echo" C-m
tmux send-keys -t "$SESSION_NAME:commit-coord" "echo 'Use this window to coordinate commits across repositories'" C-m

# Add custom functions for multi-repo operations
cat << 'EOF' | tmux load-buffer -b multi-repo-functions -
# Multi-repo functions
pull_all() {
    for repo in frontend backend shared-library docs; do
        echo "Pulling $repo..."
        cd ~/projects/multi-repo/$repo && git pull --ff-only
    done
}

status_all() {
    echo "=== Multi-Repo Status ==="
    for repo in frontend backend shared-library docs; do
        echo "=� $repo:"
        cd ~/projects/multi-repo/$repo
        echo "  Branch: $(git branch --show-current)"
        if [ -n "$(git status --porcelain)" ]; then
            echo "  Status: �  Uncommitted changes"
        else
            echo "  Status:  Clean"
        fi
        echo
    done
}

commit_all() {
    local message="$1"
    if [ -z "$message" ]; then
        echo "Usage: commit_all \"commit message\""
        return 1
    fi

    for repo in frontend backend shared-library docs; do
        cd ~/projects/multi-repo/$repo
        if [ -n "$(git status --porcelain)" ]; then
            echo "Committing in $repo..."
            git add -A
            git commit -m "$message"
        fi
    done
}
EOF

tmux paste-buffer -b multi-repo-functions -t "$SESSION_NAME:commit-coord"
tmux send-keys -t "$SESSION_NAME:commit-coord" C-m

# Create custom key bindings
tmux bind-key -T prefix P run-shell "tmux send-keys -t '$SESSION_NAME:sync-ops.0' C-c C-m"
tmux bind-key -T prefix S run-shell "tmux send-keys -t '$SESSION_NAME:sync-ops.1' C-c C-m"
tmux bind-key -T prefix C run-shell "tmux select-window -t '$SESSION_NAME:commit-coord'"

# Attach to overview
tmux attach -t "$SESSION_NAME:overview"

echo "= Multi-repository workspace ready!"
echo "=� Managing: ${REPOS[*]}"
```

**Expected Result:**
A comprehensive multi-repository management environment with:
- Overview showing all repository statuses
- Individual windows for each repository
- Synchronized operations window for bulk actions
- Commit coordination workspace
- Custom functions for multi-repo operations
- Quick key bindings for common actions

**Explanation:**
This setup transforms managing multiple repositories from a chaotic experience into a coordinated workflow. You can see all repository states at a glance, perform synchronized operations, and maintain consistency across your entire project ecosystem.

---

### Example 5: Git Hooks Integration with tmux

**Scenario:** You want to create automated Git hooks that interact with tmux sessions to provide real-time feedback and automated workflows.

**Solution:**
```bash
#!/bin/bash
# File: setup-git-hooks.sh

REPO_ROOT=$(git rev-parse --show-toplevel)
HOOKS_DIR="$REPO_ROOT/.git/hooks"

# Create tmux-aware pre-commit hook
cat > "$HOOKS_DIR/pre-commit" << 'EOF'
#!/bin/bash

# Check if we're in a tmux session
if [ -n "$TMUX" ]; then
    SESSION_NAME=$(tmux display-message -p '#S')

    # Create pre-commit window if it doesn't exist
    if ! tmux has-session -t "$SESSION_NAME" 2>/dev/null || ! tmux list-windows -t "$SESSION_NAME" | grep -q "pre-commit"; then
        tmux new-window -t "$SESSION_NAME" -n "pre-commit"
    fi

    # Notify in tmux session
    tmux display-message "= Running pre-commit hooks..."
fi

echo "Running pre-commit checks..."

# Run linting
if command -v eslint &> /dev/null; then
    echo "Running ESLint..."
    eslint . --ext .js,.jsx,.ts,.tsx
    if [ $? -ne 0 ]; then
        if [ -n "$TMUX" ]; then
            tmux display-message "L ESLint failed!"
        fi
        exit 1
    fi
fi

# Run tests
if [ -f "package.json" ]; then
    echo "Running tests..."
    npm test
    if [ $? -ne 0 ]; then
        if [ -n "$TMUX" ]; then
            tmux display-message "L Tests failed!"
        fi
        exit 1
    fi
fi

if [ -n "$TMUX" ]; then
    tmux display-message " Pre-commit hooks passed!"
fi

exit 0
EOF

# Create post-commit hook for notifications
cat > "$HOOKS_DIR/post-commit" << 'EOF'
#!/bin/bash

COMMIT_HASH=$(git rev-parse --short HEAD)
BRANCH_NAME=$(git branch --show-current)

if [ -n "$TMUX" ]; then
    SESSION_NAME=$(tmux display-message -p '#S')

    # Create or update commit notification window
    if tmux list-windows -t "$SESSION_NAME" | grep -q "notifications"; then
        tmux select-window -t "$SESSION_NAME:notifications"
    else
        tmux new-window -t "$SESSION_NAME" -n "notifications"
    fi

    # Show commit information
    tmux send-keys "echo ' Commit successful!' && echo" C-m
    tmux send-keys "echo '= Hash: $COMMIT_HASH'" C-m
    tmux send-keys "echo '<? Branch: $BRANCH_NAME'" C-m
    tmux send-keys "echo '=� Message: $(git log -1 --pretty=%s)'" C-m
    tmux send-keys "echo '=d Author: $(git log -1 --pretty=%an)'" C-m
    tmux send-keys "echo '=� Date: $(git log -1 --pretty=%ad)'" C-m
    tmux send-keys "echo && echo 'Changed files:' && git diff-tree --no-commit-id --name-only -r HEAD" C-m

    # Auto-switch back to previous window after 5 seconds
    sleep 5
    tmux last-window
else
    echo " Committed $COMMIT_HASH to $BRANCH_NAME"
fi
EOF

# Create post-checkout hook for branch switching
cat > "$HOOKS_DIR/post-checkout" << 'EOF'
#!/bin/bash

PREV_HEAD=$1
NEW_HEAD=$2
BRANCH_CHECKOUT=$3

if [ -n "$TMUX" ]; then
    SESSION_NAME=$(tmux display-message -p '#S')

    if [ "$BRANCH_CHECKOUT" = "1" ]; then
        NEW_BRANCH=$(git branch --show-current)
        tmux display-message "<? Switched to branch: $NEW_BRANCH"

        # Update status window if it exists
        if tmux list-windows -t "$SESSION_NAME" | grep -q "status"; then
            tmux send-keys -t "$SESSION_NAME:status" C-c
            tmux send-keys -t "$SESSION_NAME:status" "git status" C-m
        fi
    fi
fi
EOF

# Make hooks executable
chmod +x "$HOOKS_DIR/pre-commit" "$HOOKS_DIR/post-commit" "$HOOKS_DIR/post-checkout"

echo " Git hooks with tmux integration installed!"
echo "=' Features:"
echo "  - Pre-commit hook: Runs linting/tests, shows notifications"
echo "  - Post-commit hook: Shows commit details in tmux"
echo "  - Post-checkout hook: Notifies branch switches"
echo ""
echo "=� The hooks will automatically create/update tmux windows when in a session"
```

**Expected Result:**
Git hooks that integrate with tmux sessions to provide:
- Real-time pre-commit feedback with notifications
- Post-commit summaries in dedicated tmux windows
- Automatic branch switching notifications
- Enhanced status updates across tmux windows

**Explanation:**
These hooks transform Git operations from invisible background tasks into visible, informative processes. When you're working in a tmux session, you'll see real-time feedback for every Git operation, making your workflow more transparent and reducing the chance of missed errors.

---

## Hands-On Exercises

### Exercise 1: Build Personal Git Dashboard
**Difficulty:** Medium

**Task:**
Create a personalized Git dashboard that shows repository status, recent commits, and quick actions for your daily workflow.

**Steps:**
1. Create a script that sets up a Git dashboard session
2. Configure 4-pane layout with different Git information
3. Add auto-refresh for status and commit information
4. Include quick action buttons/shortcuts
5. Test with an actual Git repository

**Success Criteria:**
- [ ] Dashboard shows current branch and status
- [ ] Recent commits update automatically
- [ ] Remote information is displayed
- [ ] Quick actions work (add, commit, push)
- [ ] Layout is readable and useful

**Solution:**
```bash
#!/bin/bash
# File: personal-git-dashboard.sh

REPO_PATH=$(pwd)
SESSION_NAME="git-dashboard-$(basename $REPO_PATH)"

tmux new-session -d -s "$SESSION_NAME" -n dashboard

# 4-pane dashboard layout
tmux split-window -h
tmux split-window -v -t 0
tmux split-window -v -t 2

# Configure panes
tmux send-keys -t "$SESSION_NAME:dashboard.0" "watch -n 2 'git status --short && echo && git branch --show-current'" C-m
tmux send-keys -t "$SESSION_NAME:dashboard.1" "watch -n 5 'git log --oneline -5 --graph'" C-m
tmux send-keys -t "$SESSION_NAME:dashboard.2" "watch -n 10 'git remote -v'" C-m
tmux send-keys -t "$SESSION_NAME:dashboard.3" "echo 'Quick Actions:' && echo 'git add .' && echo 'git commit -m \"message\"' && echo 'git push'" C-m

tmux attach -t "$SESSION_NAME"
```

---

### Exercise 2: Feature Branch Automation
**Difficulty:** Hard

**Task:**
Create an automated feature branch workflow that handles branch creation, development, and merge preparation.

**Steps:**
1. Write a script that creates a complete feature branch environment
2. Set up automated branch switching with custom key bindings
3. Create merge preparation workflows
4. Include conflict resolution setup
5. Add branch cleanup automation

**Success Criteria:**
- [ ] Script creates main, feature, and integration branches
- [ ] Custom key bindings switch between branches
- [ ] Merge preparation workspace is created automatically
- [ ] Conflict resolution environment is available
- [ ] Branch cleanup functions work correctly

**Solution:**
```bash
#!/bin/bash
# File: feature-branch-automation.sh

FEATURE_NAME=$1
SESSION_NAME="feature-$FEATURE_NAME"

# Create session with branches
tmux new-session -d -s "$SESSION_NAME" -n main
tmux send-keys -t "$SESSION_NAME:main" "git checkout main" C-m

tmux new-window -t "$SESSION_NAME" -n "feature-$FEATURE_NAME"
tmux send-keys -t "$SESSION_NAME:feature-$FEATURE_NAME" "git checkout -b feature/$FEATURE_NAME" C-m

tmux new-window -t "$SESSION_NAME" -n merge-prep
tmux split-window -h
tmux send-keys -t "$SESSION_NAME:merge-prep.0" "echo 'Merge preparation'" C-m
tmux send-keys -t "$SESSION_NAME:merge-prep.1" "echo 'Rebase planning'" C-m

# Custom key bindings
tmux bind-key -T prefix M-f run-shell "tmux select-window -t '$SESSION_NAME:feature-$FEATURE_NAME'"
tmux bind-key -T prefix M-m run-shell "tmux select-window -t '$SESSION_NAME:main'"

tmux attach -t "$SESSION_NAME:feature-$FEATURE_NAME"
```

---

### Exercise 3: Multi-Repository Synchronization
**Difficulty:** Hard

**Task:**
Build a multi-repository management system that can synchronize operations across multiple Git repositories.

**Steps:**
1. Create a script that manages multiple repositories
2. Implement synchronized status checking
3. Add bulk operations (pull, push, status)
4. Create cross-repository dependency checking
5. Set up automated workflows for common multi-repo operations

**Success Criteria:**
- [ ] Script manages 3+ repositories simultaneously
- [ ] Synchronized status checking works
- [ ] Bulk operations execute correctly on all repos
- [ ] Cross-repository dependencies are identified
- [ ] Common multi-repo workflows are automated

**Solution:**
```bash
#!/bin/bash
# File: multi-repo-sync.sh

REPOS=("repo1" "repo2" "repo3")
SESSION_NAME="multi-repo-sync"

tmux new-session -d -s "$SESSION_NAME" -n overview

# Create windows for each repo
for repo in "${REPOS[@]}"; do
    tmux new-window -t "$SESSION_NAME" -n "$repo"
    tmux send-keys -t "$SESSION_NAME:$repo" "cd ~/projects/$repo && git status" C-m
done

# Sync operations window
tmux new-window -t "$SESSION_NAME" -n sync
tmux send-keys -t "$SESSION_NAME:sync" "echo 'Sync operations ready'" C-m

tmux attach -t "$SESSION_NAME"
```

---

## Real-World Use Cases

### Use Case 1: Agency Multi-Client Development

**Scenario:** A digital agency manages 15 client repositories and needs to switch between projects while maintaining awareness of each repository's state.

**Implementation:**
```bash
#!/bin/bash
# File: agency-client-manager.sh

CLIENTS_DIR="/home/agency/clients"
CLIENTS=$(ls "$CLIENTS_DIR")

# Create agency workspace
tmux new-session -d -s "agency-workspace" -n overview

# Overview - all client statuses
tmux send-keys -t "agency-workspace:overview" "echo '=== AGENCY CLIENT REPOSITORIES ===' && echo" C-m

for client in $CLIENTS; do
    if [ -d "$CLIENTS_DIR/$client/.git" ]; then
        tmux send-keys -t "agency-workspace:overview" "echo '<� $client:'" C-m
        tmux send-keys -t "agency-workspace:overview" "cd $CLIENTS_DIR/$client && git status --porcelain && echo" C-m
    fi
done

# Create deployment tracking window
tmux new-window -t "agency-workspace" -n deployments
tmux send-keys -t "agency-workspace:deployments" "echo '=== DEPLOYMENT TRACKING ===' && echo" C-m

# Create client-specific windows for active projects
ACTIVE_CLIENTS=("client-a" "client-b" "client-c")
for client in $ACTIVE_CLIENTS; do
    tmux new-window -t "agency-workspace" -n "$client"
    tmux send-keys -t "agency-workspace:$client" "cd $CLIENTS_DIR/$client" C-m
    tmux send-keys -t "agency-workspace:$client" "echo 'Client: $client' && git status" C-m
done

echo "Agency workspace ready for $CLIENTS"
```

**Benefit:** Single interface to monitor all client repositories, quick switching between projects, consistent workflow across all client work.

---

### Use Case 2: Open Source Maintainer Workflow

**Scenario:** An open source maintainer needs to manage contributions, review pull requests, and coordinate releases across multiple branches.

**Implementation:**
```bash
#!/bin/bash
# File: maintainer-workflow.sh

REPO_NAME=$1
SESSION_NAME="maintain-$REPO_NAME"

# Create maintainer session
tmux new-session -d -s "$SESSION_NAME" -n contributions

# Contributions window - PR tracking
tmux split-window -h
tmux send-keys -t "$SESSION_NAME:contributions.0" "echo '=== PENDING PULL REQUESTS ===' && gh pr list --state open" C-m
tmux send-keys -t "$SESSION_NAME:contributions.1" "echo '=== RECENT ISSUES ===' && gh issue list --limit 10" C-m

# Release management window
tmux new-window -t "$SESSION_NAME" -n release
tmux split-window -v
tmux send-keys -t "$SESSION_NAME:release.0" "echo '=== RELEASE PREPARATION ===' && git tag -l | sort -V" C-m
tmux send-keys -t "$SESSION_NAME:release.1" "echo '=== CHANGELOG ===' && git log --oneline --since='1 month ago'" C-m

# Branch management window
tmux new-window -t "$SESSION_NAME" -n branches
tmux send-keys -t "$SESSION_NAME:branches" "echo '=== BRANCH STATUS ===' && git branch -a && echo" C-m
tmux send-keys -t "$SESSION_NAME:branches" "echo 'Stale branches:' && git branch --merged | grep -v 'main\\|master\\|develop'" C-m

echo "Maintainer workspace ready for $REPO_NAME"
```

**Benefit:** Streamlined maintainer workflow with integrated GitHub CLI, comprehensive PR tracking, and release preparation tools.

---

### Use Case 3: Enterprise Feature Flag Management

**Scenario:** A large enterprise uses feature flags extensively and needs to coordinate feature development, testing, and deployment across multiple environments.

**Implementation:**
```bash
#!/bin/bash
# File: feature-flag-manager.sh

PROJECT_NAME=$1
SESSION_NAME="flags-$PROJECT_NAME"

# Create feature flag management session
tmux new-session -d -s "$SESSION_NAME" -n flag-overview

# Flag overview - current status
tmux split-window -h
tmux send-keys -t "$SESSION_NAME:flag-overview.0" "echo '=== ACTIVE FEATURE FLAGS ===' && cat config/flags.json | jq '.features | to_entries[] | select(.value.enabled) | .key'" C-m
tmux send-keys -t "$SESSION_NAME:flag-overview.1" "echo '=== FEATURE BRANCHES ===' && git branch | grep feature/" C-m

# Environment coordination window
tmux new-window -t "$SESSION_NAME" -n environments
tmux split-window -v

# Configure environment windows
tmux send-keys -t "$SESSION_NAME:environments.0" "echo '=== DEVELOPMENT ===' && git checkout develop && git status" C-m
tmux send-keys -t "$SESSION_NAME:environments.1" "echo '=== STAGING ===' && git checkout staging && git status" C-m

# Flag testing window
tmux new-window -t "$SESSION_NAME" -n flag-testing
tmux split-window -h
tmux send-keys -t "$SESSION_NAME:flag-testing.0" "echo 'Run feature flag tests'" C-m
tmux send-keys -t "$SESSION_NAME:flag-testing.1" "echo 'Monitor flag performance'" C-m

echo "Feature flag workspace ready for $PROJECT_NAME"
```

**Benefit:** Centralized feature flag management with environment coordination, testing integration, and performance monitoring.

---

## P Pro Tips & Best Practices

### Tip 1: Use Git Aliases with tmux Integration

Create Git aliases that automatically interact with tmux sessions for enhanced visibility.

```bash
# Add to ~/.gitconfig
[alias]
    tmux-status = !"tmux new-window -n 'git-status' 'git status && git log --oneline -5'"
    tmux-log = !"tmux split-window -h 'git log --oneline -10 --graph'"
    tmux-diff = !"tmux new-window -n 'git-diff' 'git diff'"
```

### Tip 2: Implement Automatic Branch Detection

Use tmux status bar to show current Git branch and repository status.

```bash
# Add to ~/.tmux.conf
set -g status-right '#(cd #{pane_current_path}; git branch --show-current 2>/dev/null || echo "no-git") | #{pane_current_path}'

# Or more advanced with status
set -g status-right '#(cd #{pane_current_path}; \
    if [ -n \"$(git status --porcelain 2>/dev/null)\" ]; then \
        echo \"#[fg=red]$(git branch --show-current 2>/dev/null || echo no-git)#[default]\"; \
    else \
        echo \"#[fg=green]$(git branch --show-current 2>/dev/null || echo no-git)#[default]\"; \
    fi) | %H:%M'
```

### Tip 3: Create Repository-Specific Sessions

Automatically create tmux sessions named after repositories when entering them.

```bash
# Add to shell profile
cd() {
    builtin cd "$@"
    if [ -d ".git" ]; then
        local repo_name=$(basename $(git rev-parse --show-toplevel))
        local session_name="git-$repo_name"

        if ! tmux has-session -t "$session_name" 2>/dev/null; then
            tmux new-session -d -s "$session_name"
            echo "Created tmux session: $session_name"
        fi
    fi
}
```

### Tip 4: Integrate with GitHub CLI

Leverage GitHub CLI (gh) for enhanced Git operations within tmux sessions.

```bash
# GitHub CLI integration functions
gh_pr_review() {
    local pr_number=$1
    tmux new-window -n "pr-$pr_number"
    tmux send-keys "gh pr view $pr_number" C-m
    tmux split-window -h
    tmux send-keys "gh pr diff $pr_number" C-m
}

gh_issue_work() {
    local issue_number=$1
    tmux new-window -n "issue-$issue_number"
    tmux send-keys "gh issue view $issue_number" C-m
    tmux split-window -v
    tmux send-keys "echo 'Work on issue #$issue_number here'" C-m
}
```

### Tip 5: Use Git Worktrees with tmux

Manage multiple branches simultaneously using Git worktrees, each in its own tmux window.

```bash
# Git worktree + tmux integration
git_worktree_session() {
    local base_branch=${1:-main}
    local session_name="worktree-$(basename $PWD)"

    tmux new-session -d -s "$session_name" -n "$base_branch"

    # Create worktrees for main branches
    for branch in main develop staging; do
        if git show-ref --verify --quiet "refs/heads/$branch"; then
            git worktree add "../worktrees/$(basename $PWD)-$branch" "$branch"
            tmux new-window -t "$session_name" -n "$branch"
            tmux send-keys -t "$session_name:$branch" "cd ../worktrees/$(basename $PWD)-$branch" C-m
        fi
    done

    tmux attach -t "$session_name"
}
```

**Best Practices:**

-  DO: Use descriptive session names that include repository and branch information
-  DO: Implement automatic status updates to reduce manual commands
-  DO: Create dedicated windows for different Git operations
-  DO: Integrate with Git hooks for enhanced visibility
-  DO: Use tmux status bar to show current Git context

- L DON'T: Commit sensitive information that might be displayed in tmux sessions
- L DON'T: Run destructive Git operations (git reset --hard) in automated scripts
- L DON'T: Forget to handle network connectivity issues in remote operations
- L DON'T: Create overly complex Git workflows that team members can't understand
- L DON'T: Ignore branch protection rules when automating Git operations

---

## Common Pitfalls & Troubleshooting

### Pitfall 1: Repository Context Confusion

**Symptom:** Running Git commands in the wrong repository or on the wrong branch.

**Cause:** Multiple tmux windows with different repositories and no clear visual indicators.

**Solution:**
```bash
# Add repository context to tmux status bar
set -g status-left-length 50
set -g status-left '#[fg=blue]#(cd #{pane_current_path}; basename $(git rev-parse --show-toplevel 2>/dev/null || echo "no-git"))#[default] | #[fg=green]#(cd #{pane_current_path}; git branch --show-current 2>/dev/null || echo "no-git")#[default] | '

# Create window naming convention
git_window() {
    local repo=$(basename $(git rev-parse --show-toplevel 2>/dev/null))
    local branch=$(git branch --show-current 2>/dev/null)
    tmux rename-window "${repo:-shell}:${branch:-no-git}"
}

# Auto-update window name
set-hook -g after-new-window 'git_window'
```

---

### Pitfall 2: Merge Conflict Resolution Errors

**Symptom:** Losing work during merge conflicts or making incorrect resolutions.

**Cause:** Complex merge scenarios without proper workspace organization.

**Solution:**
```bash
# Safe merge conflict resolution
safe_merge() {
    local target_branch=$1

    # Create backup before merge
    local backup_branch="backup-before-merge-$(date +%s)"
    git branch "$backup_branch"

    # Create conflict resolution workspace
    tmux new-session -d -s "merge-$(date +%s)" -n conflict

    # Attempt merge
    if git merge "$target_branch"; then
        echo " Merge completed successfully"
        git branch -d "$backup_branch"
    else
        echo "�  Merge conflicts detected"
        echo "Backup branch: $backup_branch"
        tmux attach -t "merge-$(date +%s)"
    fi
}
```

---

### Pitfall 3: Remote Synchronization Issues

**Symptom:** Pushing to wrong remote or losing commits during synchronization.

**Cause:** Multiple remotes and inadequate visibility of remote states.

**Solution:**
```bash
# Remote verification before push
safe_push() {
    local branch=$(git branch --show-current)
    local remote=$(git config branch.$branch.remote || echo "origin")

    echo "Current branch: $branch"
    echo "Target remote: $remote"
    echo "Remote URL: $(git remote get-url $remote)"

    # Show what will be pushed
    echo "Commits to push:"
    git log --oneline "$remote/$branch..$branch"

    read -p "Continue with push? (y/n): " confirm
    if [[ $confirm =~ ^[Yy]$ ]]; then
        git push "$remote" "$branch"
    fi
}
```

---

### Pitfall 4: Large Repository Performance

**Symptom:** Git operations become slow in large repositories with many files.

**Cause:** Running heavy Git operations in tmux without optimization.

**Solution:**
```bash
# Optimize Git for large repositories
git_config_fast() {
    git config core.preloadindex true
    git config core.fscache true
    git config gc.auto 256
    git config status.showUntrackedFiles no
}

# Lightweight status command
git_status_fast() {
    git status --porcelain --branch | head -20
}

# Use fast status in tmux
tmux bind-key s run-shell 'git_status_fast'
```

---

### Pitfall 5: Hook Integration Failures

**Symptom:** Git hooks not working properly with tmux or causing session issues.

**Cause:** Hooks not accounting for tmux environment or permissions.

**Solution:**
```bash
# Tmux-aware Git hooks
safe_pre_commit() {
    # Check if in tmux session
    if [ -n "$TMUX" ]; then
        # Run in tmux-aware mode
        echo "Running pre-commit checks in tmux session: $TMUX"

        # Create temporary window for hook output
        tmux new-window -n "pre-commit-temp" "echo 'Pre-commit checks running...' && sleep 1"

        # Run actual checks
        npm test

        # Clean up temp window
        tmux kill-window -t "pre-commit-temp"
    else
        # Run normally
        npm test
    fi
}

# Ensure hooks are executable
chmod_hooks() {
    find .git/hooks -type f -exec chmod +x {} \;
}
```

---

## Quick Reference

| Command | Description | Example |
|---------|-------------|---------|
| `git status --porcelain` | Compact status output | `watch -n 2 'git status --porcelain'` |
| `git log --oneline -5` | Recent commits | `git log --oneline -5 --graph` |
| `git branch --show-current` | Current branch name | `git branch --show-current` |
| `git diff --name-only --diff-filter=U` | List conflicted files | `git diff --name-only --diff-filter=U` |
| `git log main..HEAD` | Unpushed commits | `git log main..HEAD --oneline` |
| `git worktree add` | Create linked worktree | `git worktree add ../feature-branch feature-branch` |
| `gh pr list` | List pull requests | `gh pr list --state open` |
| `git merge --no-ff` | Merge without fast-forward | `git merge --no-ff feature-branch` |
| `git rebase -i HEAD~5` | Interactive rebase | `git rebase -i HEAD~5` |
| `git reflog` | Reference log | `git reflog --oneline -10` |

---

## What's Next

In the next lesson, you'll learn:
- CI/CD pipeline monitoring with tmux
- Real-time build and deployment tracking
- Multi-environment deployment dashboards
- Integration with GitHub Actions, Jenkins, and GitLab CI
- Automated rollback and recovery workflows

**Recommended Practice:**

Before moving to the next lesson, practice these tasks:
1. Set up a personal Git dashboard for your main project
2. Create feature branch automation for your workflow
3. Implement Git hooks integration with tmux
4. Practice merge conflict resolution in dedicated workspaces
5. Set up multi-repository management for your projects

**Additional Resources:**
- Git documentation: https://git-scm.com/doc
- GitHub CLI documentation: https://cli.github.com/manual/
- Pro Git book: https://git-scm.com/book
- tmux git integration examples: https://github.com/tmux/tmux/wiki

---

**You've completed Lesson 23! You now have professional Git workflow optimization skills that will revolutionize how you manage version control.**
