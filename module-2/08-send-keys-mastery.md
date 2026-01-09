# Lesson 8: Send Keys Mastery

**Module:** Module 2 - Advanced Layouts & Automation
**Lesson Duration:** 30-35 minutes
**Skill Level:** Intermediate

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Master `send-keys` syntax and advanced options
- Create sophisticated command sequences across multiple panes
- Implement timing and synchronization strategies
- Build interactive tmux applications with user input
- Design real-time data streaming and monitoring workflows

---

## Overview

`send-keys` is tmux's most powerful automation feature. It transforms tmux from a window manager into a complete automation platform. With `send-keys`, you can orchestrate complex workflows, coordinate multiple processes, and build interactive terminal applications.

Think of `send-keys` as puppet strings for your terminal. You can make different panes dance in perfect synchronization, start cascades of processes, and build workflows that respond to real-world events.

This lesson teaches you to master `send-keys` like a concert conductor. You'll learn to coordinate multiple processes, implement proper timing, create interactive applications, and build monitoring systems that react to live data.

**Why This Matters:**

Professional developers don't just use toolsthey orchestrate them. `send-keys` mastery lets you automate the boring parts of development, coordinate complex deployments, and build tools that make your entire team more productive.

The skills you learn in this lesson will transform how you think about terminal automation. You'll stop manually switching between windows and start building workflows that do the work for you.

---

## Core Concepts

### Send Keys Fundamentals

**1. Target Specification**
- Session targeting (`session:window.pane`)
- Relative targeting (`%`, `!`, `+`, `-`)
- Pattern matching for multiple targets
- Active pane and window references

**2. Command Sequences**
- Multi-key combinations (`C-c`, `M-x`)
- Literal vs interpreted characters
- Command chaining and delays
- Escape sequences and special keys

**3. Timing and Synchronization**
- Sleep strategies for process startup
- Wait conditions based on output
- Parallel vs sequential execution
- Race condition prevention

### Advanced Patterns

**1. State Machine Workflows**
- Conditional command execution
- Loop-based automation
- Error recovery mechanisms
- Progress tracking

**2. Interactive Applications**
- User input capture
- Dynamic response generation
- Menu systems
- Real-time feedback

**3. Data Pipeline Orchestration**
- Multi-stage processing
- Data flow coordination
- Resource management
- Monitoring and alerting

---

## Command Reference

### Send Keys Basics

**Target Specification:**
```bash
# Send to specific pane
tmux send-keys -t session:window.pane "command" C-m

# Send to current pane
tmux send-keys "command" C-m

# Send to current window, specific pane
tmux send-keys -t :0 "command" C-m

# Send to specific window in current session
tmux send-keys -t server "command" C-m
```

**Key Combinations:**
```bash
# Control keys
tmux send-keys -t target "C-c"      # Ctrl+C
tmux send-keys -t target "C-l"      # Ctrl+L (clear)
tmux send-keys -t target "C-d"      # Ctrl+D (EOF)

# Meta (Alt) keys
tmux send-keys -t target "M-x"      # Alt+X
tmux send-keys -t target "M-f"      # Alt+F

# Special keys
tmux send-keys -t target "Tab"      # Tab key
tmux send-keys -t target "Enter"     # Enter key
tmux send-keys -t target "Space"     # Space key
tmux send-keys -t target "Backspace" # Backspace key

# Function keys
tmux send-keys -t target "F1"       # F1 key
tmux send-keys -t target "F5"       # F5 key
```

**Advanced Options:**
```bash
# Send literal text (no interpretation)
tmux send-keys -l "text-with-special-chars"

# Send to multiple targets
tmux send-keys -t "{session1,session2}:window.pane" "command" C-m

# Send with delay between keys
tmux send-keys -t target "command" C-m
sleep 2
tmux send-keys -t target "next-command" C-m

# Send and wait for shell prompt
tmux send-keys -t target "command" C-m
tmux wait-for -t target "shell-prompt"
```

### Target Selection

**Active and Recent Targets:**
```bash
# Send to current session, current window, current pane
tmux send-keys "command" C-m

# Send to last active pane
tmux send-keys -t ! "command" C-m

# Send to next/previous window
tmux send-keys -t + "command" C-m
tmux send-keys -t - "command" C-m

# Send to most recently used session
tmux send-keys -t ~ "command" C-m
```

**Pattern Matching:**
```bash
# Send to all panes in window
tmux send-keys -t session:window.* "command" C-m

# Send to all windows matching pattern
tmux send-keys -t session:server* "command" C-m

# Send to all sessions
tmux send-keys -t * "command" C-m
```

---

## Practical Examples

### Example 1: Coordinated Multi-Service Startup

**Scenario:** Start a microservices application with proper dependency order and health checking.

**Solution:**
```bash
#!/bin/bash

# coordinated-startup.sh - Coordinated microservices startup

set -e

SESSION_NAME="microservices-app"

# Service configuration (service_name:port:dependencies:startup_command:health_check)
declare -A SERVICES
SERVICES[database]="5432::docker-compose up -d db:pg_isready -h localhost -p 5432"
SERVICES[redis]="6379::docker-compose up -d redis:redis-cli ping"
SERVICES[backend]="8000:database,redis:cd backend && npm run dev:curl -s http://localhost:8000/health"
SERVICES[frontend]="3000:backend:cd frontend && npm run dev:curl -s http://localhost:3000"

# Colors for output
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
RED='\033[0;31m'
NC='\033[0m'

log_info() { echo -e "${BLUE}9  $1${NC}"; }
log_success() { echo -e "${GREEN} $1${NC}"; }
log_warning() { echo -e "${YELLOW}�  $1${NC}"; }
log_error() { echo -e "${RED}L $1${NC}"; }

# Get service configuration
get_service_config() {
    local service="$1"
    local config="${SERVICES[$service]}"

    IFS=':' read -r port dependencies startup_cmd health_check <<< "$config"

    echo "$port|$dependencies|$startup_cmd|$health_check"
}

# Check service dependencies
check_dependencies() {
    local service="$1"
    local config=$(get_service_config "$service")
    local dependencies=$(echo "$config" | cut -d'|' -f2)

    if [ -n "$dependencies" ]; then
        log_info "Checking dependencies for $service: $dependencies"

        IFS=',' read -ra deps <<< "$dependencies"
        for dep in "${deps[@]}"; do
            dep=$(echo "$dep" | xargs)  # Trim whitespace
            if ! is_service_running "$dep"; then
                log_warning "Dependency $dep not running, starting first..."
                start_service "$dep"
            fi
        done
    fi
}

# Check if service is running
is_service_running() {
    local service="$1"
    local config=$(get_service_config "$service")
    local health_check=$(echo "$config" | cut -d'|' -f4)

    eval "$health_check" >/dev/null 2>&1
}

# Start individual service
start_service() {
    local service="$1"
    local config=$(get_service_config "$service")
    local port=$(echo "$config" | cut -d'|' -f1)
    local dependencies=$(echo "$config" | cut -d'|' -f2)
    local startup_cmd=$(echo "$config" | cut -d'|' -f3)
    local health_check=$(echo "$config" | cut -d'|' -f4)

    log_info "Starting $service (port: $port)..."

    # Check dependencies first
    check_dependencies "$service"

    # Start service in dedicated pane
    tmux send-keys -t "$SESSION_NAME:$service" "$startup_cmd" C-m

    # Wait for service to be ready
    local max_attempts=30
    local attempt=1

    while [ $attempt -le $max_attempts ]; do
        if is_service_running "$service"; then
            log_success "$service is ready on port $port!"

            # Send success notification to overview pane
            tmux send-keys -t "$SESSION_NAME:overview" "echo '$service is ready '" C-m

            return 0
        fi

        log_info "Waiting for $service... (attempt $attempt/$max_attempts)"
        sleep 2
        ((attempt++))
    done

    log_error "$service failed to start after $max_attempts attempts"
    tmux send-keys -t "$SESSION_NAME:overview" "echo '$service failed to start L'" C-m
    return 1
}

# Create monitoring layout
create_layout() {
    log_info "Creating coordinated startup layout..."

    # Kill existing session
    tmux has-session -t "$SESSION_NAME" 2>/dev/null && tmux kill-session -t "$SESSION_NAME"

    # Create new session
    tmux new-session -d -s "$SESSION_NAME"

    # Create overview window
    tmux rename-window -t "$SESSION_NAME" "overview"
    tmux send-keys -t "$SESSION_NAME:overview" "echo '=� Microservices Startup Overview'" C-m
    tmux send-keys -t "$SESSION_NAME:overview" "echo '================================='" C-m
    tmux send-keys -t "$SESSION_NAME:overview" "echo ''" C-m

    # Create service windows
    for service in "${!SERVICES[@]}"; do
        tmux new-window -t "$SESSION_NAME" -n "$service"
        tmux send-keys -t "$SESSION_NAME:$service" "echo '= Starting $service...'" C-m
        tmux send-keys -t "$SESSION_NAME:overview" "echo '$service: Starting...'" C-m
    done

    # Return to overview
    tmux select-window -t "$SESSION_NAME:overview"
}

# Coordinated startup sequence
coordinated_startup() {
    log_info "Starting coordinated service startup..."

    # Define startup order based on dependencies
    local startup_order=("database" "redis" "backend" "frontend")

    for service in "${startup_order[@]}"; do
        if [[ -n "${SERVICES[$service]}" ]]; then
            start_service "$service"
            sleep 3  # Brief pause between services
        fi
    done

    log_success "All services startup sequence completed!"

    # Send final summary to overview
    tmux send-keys -t "$SESSION_NAME:overview" "echo ''" C-m
    tmux send-keys -t "$SESSION_NAME:overview" "echo '=� Startup Summary:'" C-m
    tmux send-keys -t "$SESSION_NAME:overview" "echo '=================' $C-m"

    for service in "${startup_order[@]}"; do
        if is_service_running "$service"; then
            tmux send-keys -t "$SESSION_NAME:overview" "echo '$service:  Running'" C-m
        else
            tmux send-keys -t "$SESSION_NAME:overview" "echo '$service: L Failed'" C-m
        fi
    done
}

# Create monitoring setup
setup_monitoring() {
    log_info "Setting up monitoring..."

    # Create monitoring window
    tmux new-window -t "$SESSION_NAME" -n "monitor"

    # Split into 4 panes for different monitoring aspects
    tmux split-window -h
    tmux split-window -v
    tmux select-pane -t 0
    tmux split-window -v

    # Configure monitoring panes
    tmux send-keys -t "$SESSION_NAME:monitor.0" "watch -n 5 'curl -s http://localhost:8000/health || echo \"Backend: DOWN\"'" C-m
    tmux send-keys -t "$SESSION_NAME:monitor.1" "watch -n 5 'curl -s http://localhost:3000 || echo \"Frontend: DOWN\"'" C-m
    tmux send-keys -t "$SESSION_NAME:monitor.2" "docker ps --format 'table {{.Names}}\t{{.Status}}'" C-m
    tmux send-keys -t "$SESSION_NAME:monitor.3" "echo '=� System metrics:' && htop" C-m

    log_success "Monitoring setup complete!"
}

# Main execution
main() {
    echo "=� Coordinated Microservices Startup"
    echo "================================="

    create_layout
    coordinated_startup
    setup_monitoring

    echo ""
    log_success "Coordinated startup complete!"
    echo "=� Session: $SESSION_NAME"
    echo "=�  Windows: overview, database, redis, backend, frontend, monitor"
    echo ""
    echo "< Service URLs:"
    echo "   Frontend: http://localhost:3000"
    echo "   Backend:  http://localhost:8000"
    echo ""

    read -p "Attach to session? (y/n): " -n 1 -r
    echo
    if [[ $REPLY =~ ^[Yy]$ ]]; then
        tmux attach -t "$SESSION_NAME"
    else
        echo "Attach with: tmux attach -t $SESSION_NAME"
    fi
}

main "$@"
```

**Expected Result:**
This script creates a coordinated startup sequence where:
1. Services start in dependency order
2. Each service waits for dependencies before starting
3. Health checks validate each service
4. Overview pane shows real-time status
5. Monitoring window tracks all services
6. Failed services are clearly marked

**Explanation:**
Coordinated startup demonstrates advanced `send-keys` usage:
- Dependency resolution before startup
- Health checking with retry logic
- Real-time status updates across panes
- Error handling and reporting
- Parallel monitoring setup

---

### Example 2: Interactive Build Pipeline

**Scenario:** Create an interactive CI/CD pipeline where users can select build steps and see real-time progress.

**Solution:**
```bash
#!/bin/bash

# interactive-pipeline.sh - Interactive CI/CD pipeline

set -e

SESSION_NAME="build-pipeline"
PROJECT_NAME="$1"

# Colors
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
RED='\033[0;31m'
BOLD='\033[1m'
NC='\033[0m'

# Build steps configuration
declare -A BUILD_STEPS
BUILD_STEPS[lint]="npm run lint"
BUILD_STEPS[test]="npm run test"
BUILD_STEPS[build]="npm run build"
BUILD_STEPS[security]="npm audit"
BUILD_STEPS[deploy]="npm run deploy"

# Logging functions
log_info() { echo -e "${BLUE}9  $1${NC}"; }
log_success() { echo -e "${GREEN} $1${NC}"; }
log_warning() { echo -e "${YELLOW}�  $1${NC}"; }
log_error() { echo -e "${RED}L $1${NC}"; }

# Create interactive menu
create_interactive_menu() {
    local session="$1"
    local window="interactive"

    log_info "Creating interactive menu..."

    # Create menu window with split layout
    tmux new-window -t "$session" -n "$window"
    tmux split-window -h -p 30

    # Menu interface (left pane)
    tmux send-keys -t "$session:$window.0" "clear" C-m
    tmux send-keys -t "$session:$window.0" "echo '${BOLD}=� Interactive Build Pipeline${NC}'" C-m
    tmux send-keys -t "$session:$window.0" "echo '=============================='" C-m
    tmux send-keys -t "$session:$window.0" "echo ''" C-m
    tmux send-keys -t "$session:$window.0" "echo 'Available steps:'" C-m
    tmux send-keys -t "$session:$window.0" "echo '1) Lint code'" C-m
    tmux send-keys -t "$session:$window.0" "echo '2) Run tests'" C-m
    tmux send-keys -t "$session:$window.0" "echo '3) Build application'" C-m
    tmux send-keys -t "$session:$window.0" "echo '4) Security audit'" C-m
    tmux send-keys -t "$session:$window.0" "echo '5) Deploy application'" C-m
    tmux send-keys -t "$session:$window.0" "echo 'a) Run all steps'" C-m
    tmux send-keys -t "$session:$window.0" "echo 'q) Quit'" C-m
    tmux send-keys -t "$session:$window.0" "echo ''" C-m
    tmux send-keys -t "$session:$window.0" "echo -n 'Select step: '" C-m

    # Output display (right pane)
    tmux send-keys -t "$session:$window.1" "clear" C-m
    tmux send-keys -t "$session:$window.1" "echo '=� Build Output'" C-m
    tmux send-keys -t "$session:$window.1" "echo '==============='" C-m
    tmux send-keys -t "$session:$window.1" "echo ''" C-m

    # Set up input handling
    setup_input_handling "$session" "$window"
}

# Setup interactive input handling
setup_input_handling() {
    local session="$1"
    local window="$2"

    # Create a background process to handle user input
    (
        while true; do
            # Read user input from the menu pane
            input=$(tmux capture-pane -t "$session:$window.0 -p | tail -1 | sed 's/Select step: //')

            if [[ -n "$input" && "$input" != "Select step: " ]]; then
                handle_user_input "$session" "$window" "$input"

                # Clear input line and show prompt again
                tmux send-keys -t "$session:$window.0" "C-u"
                tmux send-keys -t "$session:$window.0" "echo -n 'Select step: '" C-m
            fi

            sleep 1
        done
    ) &

    INPUT_HANDLER_PID=$!
    echo $INPUT_HANDLER_PID > "/tmp/pipeline-input-$SESSION_NAME.pid"
}

# Handle user input
handle_user_input() {
    local session="$1"
    local window="$2"
    local input="$3"

    case "$input" in
        "1"|"lint")
            execute_build_step "$session" "lint"
            ;;
        "2"|"test")
            execute_build_step "$session" "test"
            ;;
        "3"|"build")
            execute_build_step "$session" "build"
            ;;
        "4"|"security")
            execute_build_step "$session" "security"
            ;;
        "5"|"deploy")
            execute_build_step "$session" "deploy"
            ;;
        "a"|"all")
            execute_all_steps "$session"
            ;;
        "q"|"quit")
            cleanup_and_exit "$session"
            ;;
        *)
            tmux send-keys -t "$session:$window.1" "echo 'Invalid option: $input'" C-m
            ;;
    esac
}

# Execute individual build step
execute_build_step() {
    local session="$1"
    local step="$2"
    local command="${BUILD_STEPS[$step]}"

    tmux send-keys -t "$session:$window.1" "echo ''" C-m
    tmux send-keys -t "$session:$window.1" "echo '= Executing: $step'" C-m
    tmux send-keys -t "$session:$window.1" "echo 'Command: $command'" C-m
    tmux send-keys -t "$session:$window.1" "echo '----------------------------------------'" C-m

    # Create a new window for the build step
    local step_window="build-$step"
    tmux new-window -t "$session" -n "$step_window"
    tmux send-keys -t "$session:$step_window" "echo '= Running: $step'" C-m
    tmux send-keys -t "$session:$step_window" "echo '========================'" C-m
    tmux send-keys -t "$session:$step_window" "$command" C-m

    # Monitor the build step and report back
    monitor_build_step "$session" "$step_window" "$step"
}

# Monitor build step execution
monitor_build_step() {
    local session="$1"
    local step_window="$2"
    local step="$3"

    # Monitor in background
    (
        local max_wait=300  # 5 minutes
        local waited=0

        while [ $waited -lt $max_wait ]; do
            # Check if the step window is still active
            if ! tmux has-session -t "$session:$step_window" 2>/dev/null; then
                tmux send-keys -t "$session:interactive.1" "echo ' $step completed'" C-m
                break
            fi

            # Check for common success patterns in output
            output=$(tmux capture-pane -t "$session:$step_window" -p)
            if echo "$output" | grep -q "success\|passed\|built successfully\|deployed"; then
                tmux send-keys -t "$session:interactive.1" "echo ' $step succeeded'" C-m
                sleep 2
                tmux kill-window -t "$session:$step_window"
                break
            fi

            # Check for failure patterns
            if echo "$output" | grep -q "error\|failed\|Error\|FAILED"; then
                tmux send-keys -t "$session:interactive.1" "echo 'L $step failed - check $step_window'" C-m
                break
            fi

            sleep 5
            ((waited += 5))
        done

        if [ $waited -ge $max_wait ]; then
            tmux send-keys -t "$session:interactive.1" "echo '�  $step timed out'" C-m
        fi
    ) &
}

# Execute all build steps
execute_all_steps() {
    local session="$1"

    tmux send-keys -t "$session:interactive.1" "echo ''" C-m
    tmux send-keys -t "$session:interactive.1" "echo '=� Executing all build steps...'" C-m
    tmux send-keys -t "$session:interactive.1" "echo '================================='" C-m

    local steps=("lint" "test" "build" "security" "deploy")

    for step in "${steps[@]}"; do
        execute_build_step "$session" "$step"
        sleep 2  # Brief pause between steps
    done
}

# Create status monitoring window
create_status_monitor() {
    local session="$1"

    log_info "Creating status monitor..."

    tmux new-window -t "$session" -n "status"
    tmux split-window -v -p 30

    # Top pane: Real-time status
    tmux send-keys -t "$session:status.0" "watch -n 2 'echo \"Build Pipeline Status: $(date)\" && tmux list-windows -t $session'" C-m

    # Bottom pane: Build history
    tmux send-keys -t "$session:status.1" "echo '=� Build History'" C-m
    tmux send-keys -t "$session:status.1" "echo '==============='" C-m
    tmux send-keys -t "$session:status.1" "echo 'Initializing build history...'" C-m
}

# Cleanup and exit
cleanup_and_exit() {
    local session="$1"

    # Kill input handler
    if [ -f "/tmp/pipeline-input-$SESSION_NAME.pid" ]; then
        local pid=$(cat "/tmp/pipeline-input-$SESSION_NAME.pid")
        kill $pid 2>/dev/null || true
        rm -f "/tmp/pipeline-input-$SESSION_NAME.pid"
    fi

    log_success "Pipeline session ready for manual control"
    log_info "Access with: tmux attach -t $session"

    # Kill the input handling loop
    exit 0
}

# Main execution
main() {
    if [ -z "$PROJECT_NAME" ]; then
        echo "Usage: $0 PROJECT_NAME"
        exit 1
    fi

    echo "=� Interactive Build Pipeline"
    echo "=========================="
    echo "Project: $PROJECT_NAME"
    echo ""

    # Create session
    tmux has-session -t "$SESSION_NAME" 2>/dev/null && tmux kill-session -t "$SESSION_NAME"
    tmux new-session -d -s "$SESSION_NAME"

    # Setup components
    create_interactive_menu "$SESSION_NAME"
    create_status_monitor "$SESSION_NAME"

    log_success "Interactive pipeline ready!"
    echo "=� Session: $SESSION_NAME"
    echo "=�  Windows: interactive, build-*, status"
    echo "<� Controls: Select steps from interactive menu"
    echo ""

    # Attach to session
    tmux select-window -t "$SESSION_NAME:interactive"
    tmux attach -t "$SESSION_NAME"
}

# Cleanup on exit
cleanup() {
    if [ -f "/tmp/pipeline-input-$SESSION_NAME.pid" ]; then
        local pid=$(cat "/tmp/pipeline-input-$SESSION_NAME.pid")
        kill $pid 2>/dev/null || true
        rm -f "/tmp/pipeline-input-$SESSION_NAME.pid"
    fi
}

trap cleanup EXIT

main "$@"
```

**Expected Result:**
This script creates an interactive build pipeline where:
1. Users can select individual build steps or run all
2. Each step runs in its own window for easy monitoring
3. Real-time status updates in the interactive window
4. Build history and status tracking
5. Automatic success/failure detection

**Explanation:**
Interactive pipeline demonstrates advanced `send-keys` patterns:
- Real-time user input handling
- Dynamic window creation and monitoring
- Background process coordination
- Output pattern matching for success/failure detection
- Multi-pane state synchronization

---

### Example 3: Real-Time Data Dashboard

**Scenario:** Create a real-time monitoring dashboard that displays live data from multiple sources.

**Solution:**
```bash
#!/bin/bash

# realtime-dashboard.sh - Real-time data monitoring dashboard

set -e

SESSION_NAME="dashboard"
UPDATE_INTERVAL=5

# Data sources configuration
declare -A DATA_SOURCES
DATA_SOURCES[cpu]="top -bn1 | grep 'Cpu(s)' | awk '{print \$2}' | sed 's/%us,//'"
DATA_SOURCES[memory]="free -m | grep 'Mem:' | awk '{printf \"%.1f%%\", \$3/\$2 * 100}'"
DATA_SOURCES[disk]="df -h / | tail -1 | awk '{print \$5}'"
DATA_SOURCES[load]="uptime | awk -F'load average:' '{print \$2}' | awk '{print \$1}' | sed 's/,//'"

# Colors
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
RED='\033[0;31m'
BLUE='\033[0;34m'
BOLD='\033[1m'
NC='\033[0m'

# Initialize dashboard
init_dashboard() {
    log_info "Initializing real-time dashboard..."

    # Kill existing session
    tmux has-session -t "$SESSION_NAME" 2>/dev/null && tmux kill-session -t "$SESSION_NAME"

    # Create new session
    tmux new-session -d -s "$SESSION_NAME"

    # Create main dashboard layout
    create_dashboard_layout
    start_data_collection
    setup_alert_system
}

# Create dashboard layout
create_dashboard_layout() {
    log_info "Creating dashboard layout..."

    # Window 0: Main dashboard
    tmux rename-window -t "$SESSION_NAME" "dashboard"

    # Create 6-pane layout
    tmux split-window -h
    tmux split-window -v
    tmux select-pane -t 0
    tmux split-window -v
    tmux select-pane -t 2
    tmux split-window -v

    # Configure dashboard panes
    setup_dashboard_panes

    # Window 1: Detailed metrics
    tmux new-window -t "$SESSION_NAME" -n "metrics"
    tmux split-window -h
    setup_metrics_window

    # Window 2: Alert log
    tmux new-window -t "$SESSION_NAME" -n "alerts"
    setup_alerts_window

    # Window 3: System info
    tmux new-window -t "$SESSION_NAME" -n "system"
    setup_system_window
}

# Setup main dashboard panes
setup_dashboard_panes() {
    # Pane 0: Header
    tmux send-keys -t "$SESSION_NAME:dashboard.0" "while true; do clear; echo '${BOLD}=�  REAL-TIME SYSTEM DASHBOARD${NC}'; echo '================================'; echo 'Last updated: $(date)'; echo ''; sleep $UPDATE_INTERVAL; done" C-m

    # Pane 1: CPU usage
    tmux send-keys -t "$SESSION_NAME:dashboard.1" "while true; do clear; echo '=� CPU USAGE'; echo '============'; cpu=\$(${DATA_SOURCES[cpu]}); if (( \$(echo \"\$cpu > 80\" | bc -l) )); then echo -e '${RED}\${cpu}%${NC}'; elif (( \$(echo \"\$cpu > 50\" | bc -l) )); then echo -e '${YELLOW}\${cpu}%${NC}'; else echo -e '${GREEN}\${cpu}%${NC}'; fi; echo ''; echo 'Processes consuming CPU:'; ps aux --sort=-%cpu | head -6; sleep $UPDATE_INTERVAL; done" C-m

    # Pane 2: Memory usage
    tmux send-keys -t "$SESSION_NAME:dashboard.2" "while true; do clear; echo '=� MEMORY USAGE'; echo '=============='; memory=\$(${DATA_SOURCES[memory]}); if (( \$(echo \"\$memory > 90\" | bc -l) )); then echo -e '${RED}\${memory}${NC}'; elif (( \$(echo \"\$memory > 70\" | bc -l) )); then echo -e '${YELLOW}\${memory}${NC}'; else echo -e '${GREEN}\${memory}${NC}'; fi; echo ''; free -h; sleep $UPDATE_INTERVAL; done" C-m

    # Pane 3: Disk usage
    tmux send-keys -t "$SESSION_NAME:dashboard.3" "while true; do clear; echo '=� DISK USAGE'; echo '============'; disk=\$(${DATA_SOURCES[disk]}); if [[ \"\${disk%?}\" -gt 90 ]]; then echo -e '${RED}\${disk}${NC}'; elif [[ \"\${disk%?}\" -gt 80 ]]; then echo -e '${YELLOW}\${disk}${NC}'; else echo -e '${GREEN}\${disk}${NC}'; fi; echo ''; df -h; sleep $UPDATE_INTERVAL; done" C-m

    # Pane 4: Load average
    tmux send-keys -t "$SESSION_NAME:dashboard.4" "while true; do clear; echo '=� LOAD AVERAGE'; echo '==============='; load=\$(${DATA_SOURCES[load]}); if (( \$(echo \"\$load > 2.0\" | bc -l) )); then echo -e '${RED}\${load}${NC}'; elif (( \$(echo \"\$load > 1.0\" | bc -l) )); then echo -e '${YELLOW}\${load}${NC}'; else echo -e '${GREEN}\${load}${NC}'; fi; echo ''; uptime; echo ''; echo 'Most active processes:'; ps aux --sort=-%cpu | head -6; sleep $UPDATE_INTERVAL; done" C-m

    # Pane 5: Network activity
    tmux send-keys -t "$SESSION_NAME:dashboard.5" "while true; do clear; echo '< NETWORK ACTIVITY'; echo '=================='; echo ''; echo 'Active connections:'; netstat -an | grep ESTABLISHED | wc -l | xargs echo 'Established:'; echo ''; echo 'Network interfaces:'; ip addr show | grep -E 'inet|UP' | head -10; sleep $UPDATE_INTERVAL; done" C-m
}

# Setup detailed metrics window
setup_metrics_window() {
    # Left pane: Process metrics
    tmux send-keys -t "$SESSION_NAME:metrics.0" "while true; do clear; echo '=� PROCESS METRICS'; echo '=================='; echo ''; echo 'Top 10 CPU consumers:'; ps aux --sort=-%cpu | head -11; echo ''; echo 'Top 10 Memory consumers:'; ps aux --sort=-%mem | head -11; sleep 10; done" C-m

    # Right pane: I/O statistics
    tmux send-keys -t "$SESSION_NAME:metrics.1" "while true; do clear; echo '=� I/O STATISTICS'; echo '================='; echo ''; iostat -x 1 1 | tail -n +4; sleep 10; done" C-m
}

# Setup alerts window
setup_alerts_window() {
    tmux send-keys -t "$SESSION_NAME:alerts" "echo '=� ALERT LOG'; echo '============'; echo ''; echo 'System alerts will appear here...'; echo ''; echo 'Alert thresholds:'; echo '  CPU > 80%: HIGH'; echo '  Memory > 90%: CRITICAL'; echo '  Disk > 90%: CRITICAL'; echo '  Load > 2.0: HIGH'; echo ''"
}

# Setup system information window
setup_system_window() {
    tmux send-keys -t "$SESSION_NAME:system" "while true; do clear; echo '=�  SYSTEM INFORMATION'; echo '===================='; echo ''; echo 'Hostname: $(hostname)'; echo 'Uptime: $(uptime -p)'; echo 'Kernel: $(uname -r)'; echo 'OS: $(uname -o)'; echo ''; echo 'Memory info:'; cat /proc/meminfo | grep -E 'MemTotal|MemAvailable|SwapTotal'; echo ''; echo 'CPU info:'; nproc | xargs echo 'Cores:'; cat /proc/cpuinfo | grep 'model name' | head -1 | cut -d: -f2- | xargs echo 'Model:'; echo ''; sleep 30; done" C-m
}

# Start data collection
start_data_collection() {
    log_info "Starting data collection..."

    # Create background process for alert checking
    (
        while true; do
            check_alerts
            sleep $UPDATE_INTERVAL
        done
    ) &

    ALERT_PID=$!
    echo $ALERT_PID > "/tmp/dashboard-alerts.pid"
}

# Check system alerts
check_alerts() {
    local timestamp=$(date '+%Y-%m-%d %H:%M:%S')
    local alerts=()

    # Check CPU
    local cpu=$(eval "${DATA_SOURCES[cpu]}")
    if (( $(echo "$cpu > 80" | bc -l) )); then
        alerts+=("CPU usage high: ${cpu}%")
    fi

    # Check Memory
    local memory=$(eval "${DATA_SOURCES[memory]}")
    if [[ "${memory%?}" -gt 90 ]]; then
        alerts+=("Memory usage critical: ${memory}")
    fi

    # Check Disk
    local disk=$(eval "${DATA_SOURCES[disk]}")
    if [[ "${disk%?}" -gt 90 ]]; then
        alerts+=("Disk usage critical: ${disk}")
    fi

    # Check Load
    local load=$(eval "${DATA_SOURCES[load]}")
    if (( $(echo "$load > 2.0" | bc -l) )); then
        alerts+=("Load average high: ${load}")
    fi

    # Send alerts to alerts window
    for alert in "${alerts[@]}"; do
        tmux send-keys -t "$SESSION_NAME:alerts" "echo '[$timestamp] =� $alert'" C-m
    done
}

# Setup alert system
setup_alert_system() {
    log_info "Setting up alert system..."

    # Create alert summary in dashboard header
    tmux send-keys -t "$SESSION_NAME:dashboard.0" "C-c"
    tmux send-keys -t "$SESSION_NAME:dashboard.0" "while true; do clear; echo '${BOLD}=�  REAL-TIME SYSTEM DASHBOARD${NC}'; echo '================================'; echo 'Last updated: $(date)'; echo ''; echo '=� System Status: CHECKING'; echo ''; sleep $UPDATE_INTERVAL; done" C-m
}

# Display dashboard information
show_dashboard_info() {
    echo ""
    echo "=� Real-Time Dashboard Ready!"
    echo "============================="
    echo "Session: $SESSION_NAME"
    echo "Update interval: ${UPDATE_INTERVAL}s"
    echo ""
    echo "=�  Windows:"
    echo "   dashboard: 6-pane real-time monitoring"
    echo "   metrics:    Detailed process and I/O stats"
    echo "   alerts:     System alert log"
    echo "   system:     System information"
    echo ""
    echo "=� Alert Thresholds:"
    echo "   CPU > 80%: HIGH"
    echo "   Memory > 90%: CRITICAL"
    echo "   Disk > 90%: CRITICAL"
    echo "   Load > 2.0: HIGH"
    echo ""
    echo "<� Controls:"
    echo "   Detach: Ctrl+B, d"
    echo "   Reattach: tmux attach -t $SESSION_NAME"
    echo ""
}

# Cleanup function
cleanup() {
    log_info "Cleaning up dashboard processes..."

    if [ -f "/tmp/dashboard-alerts.pid" ]; then
        local pid=$(cat "/tmp/dashboard-alerts.pid")
        kill $pid 2>/dev/null || true
        rm -f "/tmp/dashboard-alerts.pid"
    fi
}

# Main execution
main() {
    echo "=� Real-Time System Dashboard"
    echo "============================="
    echo "Initializing live monitoring dashboard..."
    echo ""

    # Check dependencies
    if ! command -v bc &> /dev/null; then
        echo "L 'bc' calculator is required for dashboard functionality"
        exit 1
    fi

    init_dashboard
    show_dashboard_info

    # Attach to dashboard
    tmux select-window -t "$SESSION_NAME:dashboard"
    tmux attach -t "$SESSION_NAME"
}

# Set up cleanup on exit
trap cleanup EXIT

# Run main function
main "$@"
```

**Expected Result:**
This script creates a real-time monitoring dashboard with:
1. 6-pane main dashboard showing live system metrics
2. Color-coded alerts based on thresholds
3. Detailed metrics window with process and I/O statistics
4. Alert log showing system warnings
5. System information window
6. Automatic updates every 5 seconds

**Explanation:**
Real-time dashboard demonstrates advanced `send-keys` techniques:
- Continuous monitoring loops with `while true`
- Dynamic data collection and display
- Conditional formatting based on thresholds
- Background process coordination
- Multi-window state synchronization
- Real-time alert generation

---

### Example 4: Automated Testing Orchestration

**Scenario:** Create an automated testing system that runs different test types in parallel and aggregates results.

**Solution:**
```bash
#!/bin/bash

# test-orchestration.sh - Automated testing orchestration

set -e

SESSION_NAME="test-orchestration"
PROJECT_NAME="$1"
TEST_RESULTS_DIR="./test-results"

# Test configuration
declare -A TEST_SUITES
TEST_SUITES[unit]="npm run test:unit"
TEST_SUITES[integration]="npm run test:integration"
TEST_SUITES[e2e]="npm run test:e2e"
TEST_SUITES[performance]="npm run test:performance"
TEST_SUITES[security]="npm run test:security"

# Colors
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
RED='\033[0;31m'
BLUE='\033[0;34m'
BOLD='\033[1m'
NC='\033[0m'

# Logging functions
log_info() { echo -e "${BLUE}9  $1${NC}"; }
log_success() { echo -e "${GREEN} $1${NC}"; }
log_warning() { echo -e "${YELLOW}�  $1${NC}"; }
log_error() { echo -e "${RED}L $1${NC}"; }

# Initialize test environment
init_test_environment() {
    log_info "Initializing test orchestration environment..."

    # Create results directory
    mkdir -p "$TEST_RESULTS_DIR"

    # Kill existing session
    tmux has-session -t "$SESSION_NAME" 2>/dev/null && tmux kill-session -t "$SESSION_NAME"

    # Create new session
    tmux new-session -d -s "$SESSION_NAME"

    # Create test orchestration layout
    create_test_layout
}

# Create test orchestration layout
create_test_layout() {
    log_info "Creating test orchestration layout..."

    # Window 0: Test Coordinator
    tmux rename-window -t "$SESSION_NAME" "coordinator"
    setup_coordinator_pane

    # Window 1-5: Individual test suites
    local test_types=("unit" "integration" "e2e" "performance" "security")
    for test_type in "${test_types[@]}"; do
        create_test_suite_window "$test_type"
    done

    # Window 6: Results Aggregator
    tmux new-window -t "$SESSION_NAME" -n "results"
    setup_results_aggregator

    # Window 7: Test Reports
    tmux new-window -t "$SESSION_NAME" -n "reports"
    setup_reports_window
}

# Setup coordinator pane
setup_coordinator_pane() {
    tmux send-keys -t "$SESSION_NAME:coordinator" "clear" C-m
    tmux send-keys -t "$SESSION_NAME:coordinator" "echo '${BOLD}>� TEST ORCHESTRATION COORDINATOR${NC}'" C-m
    tmux send-keys -t "$SESSION_NAME:coordinator" "echo '================================='" C-m
    tmux send-keys -t "$SESSION_NAME:coordinator" "echo 'Project: $PROJECT_NAME'" C-m
    tmux send-keys -t "$SESSION_NAME:coordinator" "echo 'Started: $(date)'" C-m
    tmux send-keys -t "$SESSION_NAME:coordinator" "echo ''" C-m
    tmux send-keys -t "$SESSION_NAME:coordinator" "echo 'Test Suites:'" C-m

    for test_type in "${!TEST_SUITES[@]}"; do
        tmux send-keys -t "$SESSION_NAME:coordinator" "echo "  " $test_type: WAITING"" C-m
    done

    tmux send-keys -t "$SESSION_NAME:coordinator" "echo ''" C-m
    tmux send-keys -t "$SESSION_NAME:coordinator" "echo 'Overall Status: INITIALIZING'" C-m
}

# Create individual test suite window
create_test_suite_window() {
    local test_type="$1"
    local test_command="${TEST_SUITES[$test_type]}"

    log_info "Creating test suite window for: $test_type"

    tmux new-window -t "$SESSION_NAME" -n "test-$test_type"

    # Setup test suite environment
    tmux send-keys -t "$SESSION_NAME:test-$test_type" "echo '>� $test_type Test Suite'" C-m
    tmux send-keys -t "$SESSION_NAME:test-$test_type" "echo '========================' " C-m
    tmux send-keys -t "$SESSION_NAME:test-$test_type" "echo 'Status: READY'" C-m
    tmux send-keys -t "$SESSION_NAME:test-$test_type" "echo 'Command: $test_command'" C-m
    tmux send-keys -t "$SESSION_NAME:test-$test_type" "echo ''" C-m

    # Update coordinator
    update_coordinator_status "$test_type" "READY"
}

# Setup results aggregator
setup_results_aggregator() {
    tmux split-window -h -p 30

    # Left pane: Live results
    tmux send-keys -t "$SESSION_NAME:results.0" "echo '=� LIVE TEST RESULTS'" C-m
    tmux send-keys -t "$SESSION_NAME:results.0" "echo '===================' C-m
    tmux send-keys -t "$SESSION_NAME:results.0" "echo ''" C-m
    tmux send-keys -t "$SESSION_NAME:results.0" "echo 'Waiting for test results...'" C-m

    # Right pane: Test summary
    tmux send-keys -t "$SESSION_NAME:results.1" "echo '=� TEST SUMMARY'" C-m
    tmux send-keys -t "$SESSION_NAME:results.1" "echo '================' C-m
    tmux send-keys -t "$SESSION_NAME:results.1" "echo ''" C-m
    tmux send-keys -t "$SESSION_NAME:results.1" "echo 'Test Suites: ${!TEST_SUITES[*]}'" C-m
    tmux send-keys -t "$SESSION_NAME:results.1" "echo 'Total: 0 | Passed: 0 | Failed: 0'" C-m
    tmux send-keys -t "$SESSION_NAME:results.1" "echo ''" C-m
}

# Setup reports window
setup_reports_window() {
    tmux send-keys -t "$SESSION_NAME:reports" "echo '=� TEST REPORTS'" C-m
    tmux send-keys -t "$SESSION_NAME:reports" "echo '================'" C-m
    tmux send-keys -t "$SESSION_NAME:reports" "echo ''" C-m
    tmux send-keys -t "$SESSION_NAME:reports" "echo 'Reports will be generated here...'" C-m
    tmux send-keys -t "$SESSION_NAME:reports" "echo ''" C-m
    tmux send-keys -t "$SESSION_NAME:reports" "echo 'Results directory: $TEST_RESULTS_DIR'" C-m
}

# Update coordinator status
update_coordinator_status() {
    local test_type="$1"
    local status="$2"

    # Use sed to replace the status line for the test type
    tmux send-keys -t "$SESSION_NAME:coordinator" "sed -i '' 's/" $test_type: .*/" $test_type: $status/' ~/.tmux_coordinator_log" C-m

    # Alternatively, send a direct update
    tmux send-keys -t "$SESSION_NAME:coordinator" "echo \"[$(date +%H:%M:%S)] $test_type: $status\"" C-m
}

# Start test orchestration
start_test_orchestration() {
    log_info "Starting test orchestration..."

    # Update coordinator
    tmux send-keys -t "$SESSION_NAME:coordinator" "echo ''" C-m
    tmux send-keys -t "$SESSION_NAME:coordinator" "echo '=� Starting test orchestration...'" C-m
    tmux send-keys -t "$SESSION_NAME:coordinator" "echo 'Overall Status: RUNNING'" C-m

    # Start all test suites in parallel
    local pids=()
    for test_type in "${!TEST_SUITES[@]}"; do
        start_test_suite "$test_type" &
        pids+=($!)
    done

    # Monitor test execution
    monitor_test_execution "${pids[@]}"

    # Generate final report
    generate_final_report
}

# Start individual test suite
start_test_suite() {
    local test_type="$1"
    local test_command="${TEST_SUITES[$test_type]}"
    local timestamp=$(date +%Y%m%d_%H%M%S)
    local result_file="$TEST_RESULTS_DIR/${test_type}_${timestamp}.log"

    # Update status
    update_coordinator_status "$test_type" "RUNNING"

    # Start test in dedicated window
    tmux send-keys -t "$SESSION_NAME:test-$test_type" "echo '[$(date)] Starting $test_type tests...'" C-m
    tmux send-keys -t "$SESSION_NAME:test-$test_type" "echo 'Command: $test_command'" C-m
    tmux send-keys -t "$SESSION_NAME:test-$test_type" "echo 'Log file: $result_file'" C-m
    tmux send-keys -t "$SESSION_NAME:test-$test_type" "echo ''" C-m

    # Execute test and capture output
    {
        echo "=== $test_type Test Results ==="
        echo "Started: $(date)"
        echo "Command: $test_command"
        echo ""

        # Run the test
        if eval "$test_command" 2>&1; then
            echo ""
            echo " Test completed successfully"
            update_coordinator_status "$test_type" "PASSED"
            tmux send-keys -t "$SESSION_NAME:results.0" "echo '[$(date)]  $test_type: PASSED'" C-m
        else
            echo ""
            echo "L Test failed"
            update_coordinator_status "$test_type" "FAILED"
            tmux send-keys -t "$SESSION_NAME:results.0" "echo '[$(date)] L $test_type: FAILED'" C-m
        fi

        echo "Completed: $(date)"
        echo ""
    } | tee "$result_file" | while IFS= read -r line; do
        # Send output to test window
        tmux send-keys -t "$SESSION_NAME:test-$test_type" "echo '$line'" C-m
    done
}

# Monitor test execution
monitor_test_execution() {
    local pids=("$@")

    log_info "Monitoring test execution..."

    # Wait for all tests to complete
    for pid in "${pids[@]}"; do
        wait $pid
    done

    log_success "All test suites completed"
    tmux send-keys -t "$SESSION_NAME:coordinator" "echo ' All test suites completed'" C-m
    tmux send-keys -t "$SESSION_NAME:coordinator" "echo 'Overall Status: COMPLETED'" C-m
}

# Generate final report
generate_final_report() {
    log_info "Generating final test report..."

    local report_file="$TEST_RESULTS_DIR/final_report_$(date +%Y%m%d_%H%M%S).md"

    # Generate report in reports window
    tmux send-keys -t "$SESSION_NAME:reports" "echo '=� Generating final report...'" C-m
    tmux send-keys -t "$SESSION_NAME:reports" "echo 'Report file: $report_file'" C-m
    tmux send-keys -t "$SESSION_NAME:reports" "echo ''" C-m

    # Create report content
    {
        echo "# Test Execution Report"
        echo ""
        echo "**Project:** $PROJECT_NAME"
        echo "**Date:** $(date)"
        echo "**Session:** $SESSION_NAME"
        echo ""
        echo "## Test Suites Summary"
        echo ""
        echo "| Test Type | Status | Duration | Result File |"
        echo "|-----------|--------|----------|-------------|"

        # Count results
        local total=0
        local passed=0
        local failed=0

        for test_type in "${!TEST_SUITES[@]}"; do
            # Find the most recent result file for this test type
            local latest_result=$(ls -t "$TEST_RESULTS_DIR"/${test_type}_*.log 2>/dev/null | head -1)

            if [ -n "$latest_result" ]; then
                local status="FAILED"
                if grep -q "Test completed successfully" "$latest_result"; then
                    status="PASSED"
                    ((passed++))
                else
                    ((failed++))
                fi
                ((total++))

                echo "| $test_type | $status | - | $(basename "$latest_result") |"
            fi
        done

        echo ""
        echo "## Summary"
        echo ""
        echo "- **Total Tests:** $total"
        echo "- **Passed:** $passed"
        echo "- **Failed:** $failed"
        echo "- **Success Rate:** $(( passed * 100 / total ))%"
        echo ""

        if [ $failed -gt 0 ]; then
            echo "## Failed Tests"
            echo ""
            for test_type in "${!TEST_SUITES[@]}"; do
                local latest_result=$(ls -t "$TEST_RESULTS_DIR"/${test_type}_*.log 2>/dev/null | head -1)
                if [ -n "$latest_result" ] && ! grep -q "Test completed successfully" "$latest_result"; then
                    echo "### $test_type"
                    echo '```'
                    tail -20 "$latest_result"
                    echo '```'
                    echo ""
                fi
            done
        fi

    } | tee "$report_file" | while IFS= read -r line; do
        tmux send-keys -t "$SESSION_NAME:reports" "echo '$line'" C-m
    done

    # Update results summary
    tmux send-keys -t "$SESSION_NAME:results.1" "echo 'Final Results:'" C-m
    tmux send-keys -t "$SESSION_NAME:results.1" "echo 'Total: $total | Passed: $passed | Failed: $failed'" C-m
    tmux send-keys -t "$SESSION_NAME:results.1" "echo 'Success Rate: $(( passed * 100 / total ))%'" C-m

    log_success "Final report generated: $report_file"
}

# Display orchestration info
show_orchestration_info() {
    echo ""
    echo ">� Test Orchestration Ready!"
    echo "============================"
    echo "Session: $SESSION_NAME"
    echo "Project: $PROJECT_NAME"
    echo "Results: $TEST_RESULTS_DIR"
    echo ""
    echo "=�  Windows:"
    echo "   coordinator: Test orchestration control"
    echo "   test-*: Individual test suites"
    echo "   results: Live results aggregation"
    echo "   reports: Final test reports"
    echo ""
    echo ">� Test Suites:"
    for test_type in "${!TEST_SUITES[@]}"; do
        echo "   " $test_type: ${TEST_SUITES[$test_type]}"
    done
    echo ""
}

# Main execution
main() {
    if [ -z "$PROJECT_NAME" ]; then
        echo "Usage: $0 PROJECT_NAME"
        exit 1
    fi

    echo ">� Automated Test Orchestration"
    echo "=============================="
    echo "Project: $PROJECT_NAME"
    echo ""

    init_test_environment
    show_orchestration_info

    # Start orchestration
    echo "=� Starting test orchestration..."
    start_test_orchestration

    echo ""
    log_success "Test orchestration completed!"
    echo "=� View results in tmux session: tmux attach -t $SESSION_NAME"
    echo "=� Reports generated in: $TEST_RESULTS_DIR"

    # Attach to coordinator window for final review
    tmux select-window -t "$SESSION_NAME:coordinator"
    tmux attach -t "$SESSION_NAME"
}

# Run main function
main "$@"
```

**Expected Result:**
This script creates an automated testing orchestration system with:
1. Central coordinator for test management
2. Parallel execution of multiple test suites
3. Real-time result aggregation
4. Comprehensive test reporting
5. Detailed logging for each test type

**Explanation:**
Test orchestration demonstrates advanced `send-keys` patterns:
- Parallel process management
- Real-time status synchronization across windows
- Output capture and redirection
- Dynamic report generation
- Complex workflow coordination

---

### Example 5: Interactive Command Center

**Scenario:** Create an interactive command center for managing multiple environments and services.

**Solution:**
```bash
#!/bin/bash

# command-center.sh - Interactive command center

set -e

SESSION_NAME="command-center"
COMMAND_HISTORY_FILE="/tmp/command-center-history.txt"

# Environment configuration
declare -A ENVIRONMENTS
ENVIRONMENTS[dev]="Development Environment|dev-server|22|devuser"
ENVIRONMENTS[staging]="Staging Environment|staging-server|22|staginguser"
ENVIRONMENTS[prod]="Production Environment|prod-server|22|produser"

# Service configuration
declare -A SERVICES
SERVICES[web]="Web Application|systemctl status nginx|systemctl restart nginx|systemctl reload nginx"
SERVICES[api]="API Service|systemctl status api-service|systemctl restart api-service|systemctl reload api-service"
SERVICES[db]="Database|systemctl status postgresql|systemctl restart postgresql|systemctl reload postgresql"
SERVICES[cache]="Cache Service|systemctl status redis|systemctl restart redis|systemctl reload redis"

# Colors
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
RED='\033[0;31m'
BLUE='\033[0;34m'
BOLD='\033[1m'
NC='\033[0m'

# Initialize command center
init_command_center() {
    log_info "Initializing interactive command center..."

    # Initialize command history
    echo "$(date): Command Center Initialized" > "$COMMAND_HISTORY_FILE"

    # Kill existing session
    tmux has-session -t "$SESSION_NAME" 2>/dev/null && tmux kill-session -t "$SESSION_NAME"

    # Create new session
    tmux new-session -d -s "$SESSION_NAME"

    # Create command center layout
    create_command_layout
}

# Create command center layout
create_command_layout() {
    log_info "Creating command center layout..."

    # Window 0: Main Command Interface
    tmux rename-window -t "$SESSION_NAME" "command"
    create_command_interface

    # Window 1: Environment Connections
    tmux new-window -t "$SESSION_NAME" -n "environments"
    create_environment_connections

    # Window 2: Service Management
    tmux new-window -t "$SESSION_NAME" -n "services"
    create_service_management

    # Window 3: Monitoring Dashboard
    tmux new-window -t "$SESSION_NAME" -n "monitor"
    create_monitoring_dashboard

    # Window 4: Command History
    tmux new-window -t "$SESSION_NAME" -n "history"
    create_history_viewer

    # Window 5: Quick Actions
    tmux new-window -t "$SESSION_NAME" -n "quick"
    create_quick_actions
}

# Create main command interface
create_command_interface() {
    # Create 3-pane layout
    tmux split-window -h -p 40
    tmux split-window -v

    # Left pane: Environment selector
    tmux send-keys -t "$SESSION_NAME:command.0" "clear" C-m
    tmux send-keys -t "$SESSION_NAME:command.0" "echo '${BOLD}<
 ENVIRONMENT SELECTOR${NC}'" C-m
    tmux send-keys -t "$SESSION_NAME:command.0" "echo '========================'" C-m
    tmux send-keys -t "$SESSION_NAME:command.0" "echo ''" C-m

    local env_num=1
    for env_key in "${!ENVIRONMENTS[@]}"; do
        local env_info="${ENVIRONMENTS[$env_key]}"
        local env_name=$(echo "$env_info" | cut -d'|' -f1)
        tmux send-keys -t "$SESSION_NAME:command.0" "echo '$env_num) $env_name ($env_key)'" C-m
        ((env_num++))
    done

    tmux send-keys -t "$SESSION_NAME:command.0" "echo ''" C-m
    tmux send-keys -t "$SESSION_NAME:command.0" "echo -n 'Select environment: '" C-m

    # Top-right pane: Service selector
    tmux send-keys -t "$SESSION_NAME:command.1" "clear" C-m
    tmux send-keys -t "$SESSION_NAME:command.1" "echo '${BOLD}=' SERVICE SELECTOR${NC}'" C-m
    tmux send-keys -t "$SESSION_NAME:command.1" "echo '====================='" C-m
    tmux send-keys -t "$SESSION_NAME:command.1" "echo ''" C-m

    local svc_num=1
    for svc_key in "${!SERVICES[@]}"; do
        local svc_info="${SERVICES[$svc_key]}"
        local svc_name=$(echo "$svc_info" | cut -d'|' -f1)
        tmux send-keys -t "$SESSION_NAME:command.1" "echo '$svc_num) $svc_name ($svc_key)'" C-m
        ((svc_num++))
    done

    tmux send-keys -t "$SESSION_NAME:command.1" "echo ''" C-m
    tmux send-keys -t "$SESSION_NAME:command.1" "echo 'a) All services'" C-m
    tmux send-keys -t "$SESSION_NAME:command.1" "echo -n 'Select service: '" C-m

    # Bottom-right pane: Action selector
    tmux send-keys -t "$SESSION_NAME:command.2" "clear" C-m
    tmux send-keys -t "$SESSION_NAME:command.2" "echo '${BOLD}� ACTION SELECTOR${NC}'" C-m
    tmux send-keys -t "$SESSION_NAME:command.2" "echo '====================='" C-m
    tmux send-keys -t "$SESSION_NAME:command.2" "echo ''" C-m
    tmux send-keys -t "$SESSION_NAME:command.2" "echo '1) Status check'" C-m
    tmux send-keys -t "$SESSION_NAME:command.2" "echo '2) Restart service'" C-m
    tmux send-keys -t "$SESSION_NAME:command.2" "echo '3) Reload service'" C-m
    tmux send-keys -t "$SESSION_NAME:command.2" "echo '4) View logs'" C-m
    tmux send-keys -t "$SESSION_NAME:command.2" "echo '5) Execute custom command'" C-m
    tmux send-keys -t "$SESSION_NAME:command.2" "echo ''" C-m
    tmux send-keys -t "$SESSION_NAME:command.2" "echo -n 'Select action: '" C-m

    # Setup input handling
    setup_command_input_handling
}

# Setup command input handling
setup_command_input_handling() {
    (
        while true; do
            sleep 2

            # Get user selections from each pane
            env_selection=$(tmux capture-pane -t "$SESSION_NAME:command.0" -p | grep "Select environment:" | tail -1 | sed 's/Select environment: //')
            svc_selection=$(tmux capture-pane -t "$SESSION_NAME:command.1" -p | grep "Select service:" | tail -1 | sed 's/Select service: //')
            action_selection=$(tmux capture-pane -t "$SESSION_NAME:command.2" -p | grep "Select action:" | tail -1 | sed 's/Select action: //')

            # If all selections are made, execute command
            if [[ -n "$env_selection" && -n "$svc_selection" && -n "$action_selection" && "$env_selection" != "Select environment: " && "$svc_selection" != "Select service: " && "$action_selection" != "Select action: " ]]; then
                execute_command "$env_selection" "$svc_selection" "$action_selection"

                # Clear selections
                sleep 1
                tmux send-keys -t "$SESSION_NAME:command.0" "C-u"
                tmux send-keys -t "$SESSION_NAME:command.0" "echo -n 'Select environment: '" C-m
                tmux send-keys -t "$SESSION_NAME:command.1" "C-u"
                tmux send-keys -t "$SESSION_NAME:command.1" "echo -n 'Select service: '" C-m
                tmux send-keys -t "$SESSION_NAME:command.2" "C-u"
                tmux send-keys -t "$SESSION_NAME:command.2" "echo -n 'Select action: '" C-m
            fi
        done
    ) &

    INPUT_PID=$!
    echo $INPUT_PID > "/tmp/command-center-input.pid"
}

# Execute command based on selections
execute_command() {
    local env_sel="$1"
    local svc_sel="$2"
    local action_sel="$3"

    # Map selections to actual values
    local env_key=$(get_environment_key "$env_sel")
    local svc_key=$(get_service_key "$svc_sel")

    if [ -z "$env_key" ] || [ -z "$svc_key" ]; then
        tmux send-keys -t "$SESSION_NAME:quick" "echo 'L Invalid selection: env=$env_key, svc=$svc_key'" C-m
        return 1
    fi

    # Get environment and service info
    local env_info="${ENVIRONMENTS[$env_key]}"
    local env_name=$(echo "$env_info" | cut -d'|' -f1)
    local env_host=$(echo "$env_info" | cut -d'|' -f2)
    local env_port=$(echo "$env_info" | cut -d'|' -f3)
    local env_user=$(echo "$env_info" | cut -d'|' -f4)

    local svc_info="${SERVICES[$svc_key]}"
    local svc_name=$(echo "$svc_info" | cut -d'|' -f1)
    local status_cmd=$(echo "$svc_info" | cut -d'|' -f2)
    local restart_cmd=$(echo "$svc_info" | cut -d'|' -f3)
    local reload_cmd=$(echo "$svc_info" | cut -d'|' -f4)

    # Log the command
    local timestamp=$(date '+%Y-%m-%d %H:%M:%S')
    local log_entry="[$timestamp] $env_name - $svc_name - Action $action_sel"
    echo "$log_entry" >> "$COMMAND_HISTORY_FILE"

    tmux send-keys -t "$SESSION_NAME:quick" "echo '=� Executing: $log_entry'" C-m

    # Execute based on action
    case "$action_sel" in
        "1"|"status")
            execute_remote_command "$env_user@$env_host" "$status_cmd" "$env_name - $svc_name Status"
            ;;
        "2"|"restart")
            execute_remote_command "$env_user@$env_host" "$restart_cmd" "$env_name - $svc_name Restart"
            ;;
        "3"|"reload")
            execute_remote_command "$env_user@$env_host" "$reload_cmd" "$env_name - $svc_name Reload"
            ;;
        "4"|"logs")
            show_service_logs "$env_user@$env_host" "$svc_key" "$env_name - $svc_name Logs"
            ;;
        "5"|"custom")
            execute_custom_command "$env_user@$env_host" "$env_name"
            ;;
        *)
            tmux send-keys -t "$SESSION_NAME:quick" "echo 'L Unknown action: $action_sel'" C-m
            ;;
    esac
}

# Execute remote command
execute_remote_command() {
    local host="$1"
    local command="$2"
    local description="$3"

    tmux send-keys -t "$SESSION_NAME:environments" "echo '= $description'" C-m
    tmux send-keys -t "$SESSION_NAME:environments" "echo 'Host: $host'" C-m
    tmux send-keys -t "$SESSION_NAME:environments" "echo 'Command: $command'" C-m
    tmux send-keys -t "$SESSION_NAME:environments" "echo '========================================'" C-m
    tmux send-keys -t "$SESSION_NAME:environments" "ssh $host '$command'" C-m
    tmux send-keys -t "$SESSION_NAME:environments" "echo ''" C-m
}

# Show service logs
show_service_logs() {
    local host="$1"
    local service="$2"
    local description="$3"

    tmux send-keys -t "$SESSION_NAME:environments" "echo '=� $description'" C-m
    tmux send-keys -t "$SESSION_NAME:environments" "echo 'Host: $host'" C-m
    tmux send-keys -t "$SESSION_NAME:environments" "echo 'Service: $service'" C-m
    tmux send-keys -t "$SESSION_NAME:environments" "echo '========================================'" C-m
    tmux send-keys -t "$SESSION_NAME:environments" "ssh $host 'journalctl -u $service -f --no-pager'" C-m
}

# Execute custom command
execute_custom_command() {
    local host="$1"
    local env_name="$2"

    tmux send-keys -t "$SESSION_NAME:environments" "echo '=� Custom Command Mode'" C-m
    tmux send-keys -t "$SESSION_NAME:environments" "echo 'Environment: $env_name'" C-m
    tmux send-keys -t "$SESSION_NAME:environments" "echo 'Host: $host'" C-m
    tmux send-keys -t "$SESSION_NAME:environments" "echo '================================'" C-m
    tmux send-keys -t "$SESSION_NAME:environments" "ssh $host" C-m
}

# Get environment key from selection
get_environment_key() {
    local selection="$1"
    local env_keys=("${!ENVIRONMENTS[@]}")

    if [[ "$selection" =~ ^[0-9]+$ ]]; then
        local index=$((selection - 1))
        if [ $index -ge 0 ] && [ $index -lt ${#env_keys[@]} ]; then
            echo "${env_keys[$index]}"
        fi
    else
        # Direct key match
        for key in "${env_keys[@]}"; do
            if [ "$key" = "$selection" ]; then
                echo "$key"
                return
            fi
        done
    fi
}

# Get service key from selection
get_service_key() {
    local selection="$1"
    local svc_keys=("${!SERVICES[@]}")

    if [ "$selection" = "a" ]; then
        echo "all"
        return
    fi

    if [[ "$selection" =~ ^[0-9]+$ ]]; then
        local index=$((selection - 1))
        if [ $index -ge 0 ] && [ $index -lt ${#svc_keys[@]} ]; then
            echo "${svc_keys[$index]}"
        fi
    else
        # Direct key match
        for key in "${svc_keys[@]}"; do
            if [ "$key" = "$selection" ]; then
                echo "$key"
                return
            fi
        done
    fi
}

# Create environment connections window
create_environment_connections() {
    tmux send-keys -t "$SESSION_NAME:environments" "echo '<
 Environment Connections'" C-m
    tmux send-keys -t "$SESSION_NAME:environments" "echo '========================='" C-m
    tmux send-keys -t "$SESSION_NAME:environments" "echo ''" C-m
    tmux send-keys -t "$SESSION_NAME:environments" "echo 'Command output will appear here...'" C-m
    tmux send-keys -t "$SESSION_NAME:environments" "echo ''" C-m
}

# Create service management window
create_service_management() {
    tmux split-window -h

    # Left pane: Service status overview
    tmux send-keys -t "$SESSION_NAME:services.0" "echo '=' Service Management Overview'" C-m
    tmux send-keys -t "$SESSION_NAME:services.0" "echo '==============================='" C-m
    tmux send-keys -t "$SESSION_NAME:services.0" "echo ''" C-m
    tmux send-keys -t "$SESSION_NAME:services.0" "echo 'Service status will be updated here...'" C-m

    # Right pane: Service-specific actions
    tmux send-keys -t "$SESSION_NAME:services.1" "echo '� Service Actions'" C-m
    tmux send-keys -t "$SESSION_NAME:services.1" "echo '================='" C-m
    tmux send-keys -t "$SESSION_NAME:services.1" "echo ''" C-m
    tmux send-keys -t "$SESSION_NAME:services.1" "echo 'Service-specific actions will appear here...'" C-m
}

# Create monitoring dashboard
create_monitoring_dashboard() {
    tmux split-window -v

    # Top pane: System metrics
    tmux send-keys -t "$SESSION_NAME:monitor.0" "watch -n 5 'echo \"=� System Metrics - $(date)\" && echo \"========================\" && echo \"Load: $(uptime | awk -F\"load average:\" \"{print \$2}\")\" && echo \"Memory: $(free -m | grep Mem | awk \"{printf \\\"%.1f%%\\\", \$3/\$2 * 100}\")\" && echo \"Disk: $(df -h / | tail -1 | awk \"{print \$5}\")\"'" C-m

    # Bottom pane: Connection status
    tmux send-keys -t "$SESSION_NAME:monitor.1" "echo '= Connection Status'" C-m
    tmux send-keys -t "$SESSION_NAME:monitor.1" "echo '=================='" C-m
    tmux send-keys -t "$SESSION_NAME:monitor.1" "echo ''" C-m
    tmux send-keys -t "$SESSION_NAME:monitor.1" "echo 'Connection status will be monitored here...'" C-m
}

# Create history viewer
create_history_viewer() {
    tmux send-keys -t "$SESSION_NAME:history" "echo '=� Command History'" C-m
    tmux send-keys -t "$SESSION_NAME:history" "echo '=================='" C-m
    tmux send-keys -t "$SESSION_NAME:history" "echo ''" C-m
    tmux send-keys -t "$SESSION_NAME:history" "tail -f $COMMAND_HISTORY_FILE" C-m
}

# Create quick actions window
create_quick_actions() {
    tmux send-keys -t "$SESSION_NAME:quick" "echo '� Quick Actions & Status'" C-m
    tmux send-keys -t "$SESSION_NAME:quick" "echo '========================'" C-m
    tmux send-keys -t "$SESSION_NAME:quick" "echo ''" C-m
    tmux send-keys -t "$SESSION_NAME:quick" "echo 'Command execution results will appear here...'" C-m
    tmux send-keys -t "$SESSION_NAME:quick" "echo ''" C-m
}

# Display command center info
show_command_center_info() {
    echo ""
    echo "<� Interactive Command Center Ready!"
    echo "==================================="
    echo "Session: $SESSION_NAME"
    echo "History: $COMMAND_HISTORY_FILE"
    echo ""
    echo "=�  Windows:"
    echo "   command:      Main command interface"
    echo "   environments: Remote command execution"
    echo "   services:     Service management"
    echo "   monitor:      System monitoring"
    echo "   history:      Command history"
    echo "   quick:        Quick actions & status"
    echo ""
    echo "<
 Environments:"
    for env_key in "${!ENVIRONMENTS[@]}"; do
        local env_info="${ENVIRONMENTS[$env_key]}"
        local env_name=$(echo "$env_info" | cut -d'|' -f1)
        echo "   " $env_key: $env_name"
    done
    echo ""
    echo "=' Services:"
    for svc_key in "${!SERVICES[@]}"; do
        local svc_info="${SERVICES[$svc_key]}"
        local svc_name=$(echo "$svc_info" | cut -d'|' -f1)
        echo "   " $svc_key: $svc_name"
    done
    echo ""
    echo "<� Usage:"
    echo "1. Select environment from left pane"
    echo "2. Select service from top-right pane"
    echo "3. Select action from bottom-right pane"
    echo "4. View results in other windows"
    echo ""
}

# Logging functions
log_info() { echo -e "${BLUE}9  $1${NC}"; }
log_success() { echo -e "${GREEN} $1${NC}"; }
log_warning() { echo -e "${YELLOW}�  $1${NC}"; }
log_error() { echo -e "${RED}L $1${NC}"; }

# Cleanup function
cleanup() {
    if [ -f "/tmp/command-center-input.pid" ]; then
        local pid=$(cat "/tmp/command-center-input.pid")
        kill $pid 2>/dev/null || true
        rm -f "/tmp/command-center-input.pid"
    fi
}

# Main execution
main() {
    echo "<� Interactive Command Center"
    echo "============================"
    echo "Initializing interactive environment management..."
    echo ""

    init_command_center
    show_command_center_info

    log_success "Command center ready!"
    echo "=� Attach with: tmux attach -t $SESSION_NAME"
    echo "=� Command history saved to: $COMMAND_HISTORY_FILE"
    echo ""

    # Attach to command interface
    tmux select-window -t "$SESSION_NAME:command"
    tmux attach -t "$SESSION_NAME"
}

# Set up cleanup on exit
trap cleanup EXIT

# Run main function
main "$@"
```

**Expected Result:**
This script creates an interactive command center with:
1. 3-pane command selection interface
2. Remote environment management
3. Service control across multiple environments
4. Real-time monitoring and status tracking
5. Command history logging
6. Quick action execution

**Explanation:**
Interactive command center demonstrates mastery of `send-keys`:
- Multi-pane input capture and coordination
- Dynamic command generation based on user selections
- Remote SSH command execution
- Real-time status updates across windows
- Background process management for input handling
- Command history tracking and logging

---

## Hands-On Exercises

### Exercise 1: Basic Send Keys Automation
**Difficulty:** Easy

**Task:**
Create a script that uses `send-keys` to set up a simple development environment and run basic commands.

**Requirements:**
- Create a session with 2 windows
- Use `send-keys` to run commands in both windows
- Include timing delays between commands
- Show the use of special keys (C-c, Enter, etc.)

**Steps:**
1. Create a new tmux session
2. Set up two windows with different purposes
3. Use `send-keys` to run commands in each window
4. Use special key combinations
5. Include sleep commands for timing

**Success Criteria:**
- [ ] Script creates tmux session successfully
- [ ] Commands execute in correct windows
- [ ] Special keys work properly
- [ ] Timing is appropriate
- [ ] Script demonstrates understanding of `send-keys`

**Solution:**
```bash
#!/bin/bash

# basic-send-keys.sh - Basic send-keys automation

set -e

SESSION_NAME="basic-demo"

# Kill existing session
tmux has-session -t "$SESSION_NAME" 2>/dev/null && tmux kill-session -t "$SESSION_NAME"

# Create new session
tmux new-session -d -s "$SESSION_NAME"

# Window 0: File operations
tmux rename-window -t "$SESSION_NAME" "files"

# Use send-keys to run commands
tmux send-keys -t "$SESSION_NAME:files" "echo 'Starting file operations...'" C-m
sleep 1
tmux send-keys -t "$SESSION_NAME:files" "ls -la" C-m
sleep 2
tmux send-keys -t "$SESSION_NAME:files" "echo 'Creating test directory...'" C-m
tmux send-keys -t "$SESSION_NAME:files" "mkdir test-demo" C-m
sleep 1
tmux send-keys -t "$SESSION_NAME:files" "cd test-demo" C-m
tmux send-keys -t "$SESSION_NAME:files" "echo 'Current directory: $(pwd)'" C-m

# Window 1: Process monitoring
tmux new-window -t "$SESSION_NAME" -n "monitor"

# Use special keys
tmux send-keys -t "$SESSION_NAME:monitor" "echo 'Starting process monitoring...'" C-m
tmux send-keys -t "$SESSION_NAME:monitor" "echo 'Press Ctrl+C to stop monitoring'" C-m
tmux send-keys -t "$SESSION_NAME:monitor" "top" C-m

# Clear screen with Ctrl+L
sleep 3
tmux send-keys -t "$SESSION_NAME:files" "C-l"
tmux send-keys -t "$SESSION_NAME:files" "echo 'Screen cleared with Ctrl+L'" C-m

echo " Basic send-keys demo created!"
echo "Session: $SESSION_NAME"
echo "Windows: files, monitor"
echo ""
echo "Attach with: tmux attach -t $SESSION_NAME"

# Attach to session
tmux select-window -t "$SESSION_NAME:files"
tmux attach -t "$SESSION_NAME"
```

---

### Exercise 2: Multi-Pane Coordination
**Difficulty:** Medium

**Task:**
Create a script that coordinates commands across multiple panes within the same window.

**Requirements:**
- Create a window with 4 panes
- Send different commands to each pane
- Coordinate timing between pane operations
- Implement a simple workflow that uses all panes

**Steps:**
1. Create a 4-pane layout
2. Design a workflow that uses all panes
3. Implement proper timing and coordination
4. Add error handling for pane operations
5. Test the workflow

**Success Criteria:**
- [ ] 4-pane layout created successfully
- [ ] Different commands execute in each pane
- [ ] Workflow coordination works properly
- [ ] Timing is appropriate
- [ ] Error handling is implemented

**Solution:**
```bash
#!/bin/bash

# multi-pane-coordination.sh - Multi-pane command coordination

set -e

SESSION_NAME="coordination-demo"

# Initialize session
tmux has-session -t "$SESSION_NAME" 2>/dev/null && tmux kill-session -t "$SESSION_NAME"
tmux new-session -d -s "$SESSION_NAME"

# Create 4-pane layout
tmux split-window -h
tmux split-window -v
tmux select-pane -t 0
tmux split-window -v

# Rename window
tmux rename-window -t "$SESSION_NAME" "workflow"

echo "=� Starting coordinated multi-pane workflow..."

# Pane 0: Controller
tmux send-keys -t "$SESSION_NAME:workflow.0" "echo '<� Workflow Controller'" C-m
tmux send-keys -t "$SESSION_NAME:workflow.0" "echo '===================='" C-m
tmux send-keys -t "$SESSION_NAME:workflow.0" "echo 'Starting coordinated workflow...'" C-m
tmux send-keys -t "$SESSION_NAME:workflow.0" "echo ''" C-m

# Pane 1: Data processor
tmux send-keys -t "$SESSION_NAME:workflow.1" "echo '=� Data Processor'" C-m
tmux send-keys -t "$SESSION_NAME:workflow.1" "echo '==================' C-m
tmux send-keys -t "$SESSION_NAME:workflow.1" "echo 'Ready for data processing...'" C-m

# Pane 2: Logger
tmux send-keys -t "$SESSION_NAME:workflow.2" "echo '=� Activity Logger'" C-m
tmux send-keys -t "$SESSION_NAME:workflow.2" "echo '===================' C-m
tmux send-keys -t "$SESSION_NAME:workflow.2" "echo 'Logging activity...'" C-m
tmux send-keys -t "$SESSION_NAME:workflow.2" "echo '[$(date)] Workflow started'" C-m

# Pane 3: Monitor
tmux send-keys -t "$SESSION_NAME:workflow.3" "echo '=� Process Monitor'" C-m
tmux send-keys -t "$SESSION_NAME:workflow.3" "echo '==================' C-m
tmux send-keys -t "$SESSION_NAME:workflow.3" "echo 'Monitoring system activity...'" C-m

# Coordinated workflow
echo "Step 1: Initialize data processing..."
tmux send-keys -t "$SESSION_NAME:workflow.0" "echo 'Step 1: Initializing data processing...'" C-m
tmux send-keys -t "$SESSION_NAME:workflow.1" "echo '[$(date)] Processing sample data...'" C-m
tmux send-keys -t "$SESSION_NAME:workflow.2" "echo '[$(date)] Data processing started'" C-m
tmux send-keys -t "$SESSION_NAME:workflow.3" "ps aux | head -5" C-m

sleep 3

echo "Step 2: Process data..."
tmux send-keys -t "$SESSION_NAME:workflow.0" "echo 'Step 2: Processing data...'" C-m
tmux send-keys -t "$SESSION_NAME:workflow.1" "echo 'Generating test data...' && for i in {1..5}; do echo 'Data point '$i; sleep 0.5; done" C-m
tmux send-keys -t "$SESSION_NAME:workflow.2" "echo '[$(date)] Data generation in progress'" C-m
tmux send-keys -t "$SESSION_NAME:workflow.3" "free -m" C-m

sleep 4

echo "Step 3: Analyze results..."
tmux send-keys -t "$SESSION_NAME:workflow.0" "echo 'Step 3: Analyzing results...'" C-m
tmux send-keys -t "$SESSION_NAME:workflow.1" "echo 'Analysis complete! Found 5 data points.'" C-m
tmux send-keys -t "$SESSION_NAME:workflow.2" "echo '[$(date)] Analysis completed successfully'" C-m
tmux send-keys -t "$SESSION_NAME:workflow.3" "df -h | head -5" C-m

sleep 2

echo "Step 4: Finalize workflow..."
tmux send-keys -t "$SESSION_NAME:workflow.0" "echo ' Workflow completed successfully!'" C-m
tmux send-keys -t "$SESSION_NAME:workflow.1" "echo '<� Processing complete!'" C-m
tmux send-keys -t "$SESSION_NAME:workflow.2" "echo '[$(date)] Workflow finished'" C-m
tmux send-keys -t "$SESSION_NAME:workflow.3" "echo '=� Final system snapshot captured'" C-m

# Send success message to all panes
for pane in {0..3}; do
    tmux send-keys -t "$SESSION_NAME:workflow.$pane" "echo ''" C-m
    tmux send-keys -t "$SESSION_NAME:workflow.$pane" "echo '<� Multi-pane coordination demo complete!'" C-m
done

echo " Multi-pane coordination demo created!"
echo "Session: $SESSION_NAME"
echo "Window: workflow (4 panes)"
echo ""
echo "Attach with: tmux attach -t $SESSION_NAME"

# Attach to session
tmux attach -t "$SESSION_NAME"
```

---

### Exercise 3: Interactive Input Handling
**Difficulty:** Hard

**Task:**
Create a script that captures and responds to user input in real-time across multiple tmux panes.

**Requirements:**
- Create an interactive menu system
- Capture user input from specific panes
- Respond to input dynamically
- Implement state management
- Handle multiple interaction modes

**Steps:**
1. Design an interactive interface
2. Implement input capture mechanism
3. Create response logic for different inputs
4. Add state management
5. Test interaction scenarios

**Success Criteria:**
- [ ] Interactive interface created
- [ ] User input captured correctly
- [ ] Dynamic responses work properly
- [ ] State management implemented
- [ ] Multiple interaction modes supported

**Solution:**
```bash
#!/bin/bash

# interactive-input.sh - Interactive input handling demonstration

set -e

SESSION_NAME="interactive-demo"
STATE_FILE="/tmp/interactive-state.txt"

# Initialize state
echo "menu" > "$STATE_FILE"

# Cleanup function
cleanup() {
    rm -f "$STATE_FILE"
    if [ -f "/tmp/interactive-input.pid" ]; then
        kill $(cat "/tmp/interactive-input.pid") 2>/dev/null || true
        rm -f "/tmp/interactive-input.pid"
    fi
}

trap cleanup EXIT

# Initialize session
tmux has-session -t "$SESSION_NAME" 2>/dev/null && tmux kill-session -t "$SESSION_NAME"
tmux new-session -d -s "$SESSION_NAME"

# Create interactive layout
tmux rename-window -t "$SESSION_NAME" "interactive"
tmux split-window -h -p 30

# Setup input pane (left)
tmux send-keys -t "$SESSION_NAME:interactive.0" "clear" C-m
tmux send-keys -t "$SESSION_NAME:interactive.0" "echo '<� Interactive Menu System'" C-m
tmux send-keys -t "$SESSION_NAME:interactive.0" "echo '========================'" C-m
tmux send-keys -t "$SESSION_NAME:interactive.0" "echo ''" C-m
tmux send-keys -t "$SESSION_NAME:interactive.0" "show_menu" C-m

# Setup output pane (right)
tmux send-keys -t "$SESSION_NAME:interactive.1" "clear" C-m
tmux send-keys -t "$SESSION_NAME:interactive.1" "echo '=� Response Output'" C-m
tmux send-keys -t "$SESSION_NAME:interactive.1" "echo '==================' C-m
tmux send-keys -t "$SESSION_NAME:interactive.1" "echo ''" C-m
tmux send-keys -t "$SESSION_NAME:interactive.1" "echo 'System responses will appear here...'" C-m

# Define functions as strings for tmux
read -r -d '' MENU_FUNCTION << 'EOF'
show_menu() {
    clear
    echo "<� Interactive Menu System"
    echo "========================"
    echo ""
    echo "Current State: $(cat /tmp/interactive-state.txt)"
    echo ""
    echo "Options:"
    echo "1) System Information"
    echo "2) Process Status"
    echo "3) File Browser"
    echo "4) Calculator"
    echo "5) Change State"
    echo "q) Quit"
    echo ""
    echo -n "Select option: "
}
EOF

read -r -d '' RESPONSE_FUNCTION << 'EOF'
handle_response() {
    local choice="$1"
    local state=$(cat /tmp/interactive-state.txt)

    case "$choice" in
        "1")
            echo "=� System Information"
            echo "===================="
            echo "Hostname: $(hostname)"
            echo "User: $(whoami)"
            echo "Date: $(date)"
            echo "Uptime: $(uptime -p 2>/dev/null || uptime)"
            ;;
        "2")
            echo "=
 Process Status"
            echo "================="
            ps aux | head -10
            ;;
        "3")
            echo "=� File Browser"
            echo "==============="
            ls -la | head -10
            ;;
        "4")
            echo ">� Simple Calculator"
            echo "===================="
            echo "Enter expression (e.g., 2+2, 10*5):"
            read -p "> " expr
            if [[ "$expr" =~ ^[0-9+\-*/\(\)\ ]+$ ]]; then
                result=$(echo "$expr" | bc)
                echo "$expr = $result"
            else
                echo "Invalid expression: $expr"
            fi
            ;;
        "5")
            echo "= State Management"
            echo "===================="
            echo "Current state: $state"
            echo "Available states: menu, processing, complete"
            echo -n "Enter new state: "
            read -p "> " new_state
            if [[ "$new_state" =~ ^(menu|processing|complete)$ ]]; then
                echo "$new_state" > /tmp/interactive-state.txt
                echo "State changed to: $new_state"
            else
                echo "Invalid state: $new_state"
            fi
            ;;
        "q")
            echo "=K Goodbye!"
            exit 0
            ;;
        *)
            echo "L Invalid option: $choice"
            ;;
    esac

    echo ""
    echo "Press Enter to continue..."
    read
}
EOF

# Setup functions in tmux
tmux send-keys -t "$SESSION_NAME:interactive.0" "$MENU_FUNCTION" C-m
tmux send-keys -t "$SESSION_NAME:interactive.0" "$RESPONSE_FUNCTION" C-m

# Start input handling loop
(
    while true; do
        sleep 2

        # Capture current state
        state=$(cat "$STATE_FILE")

        # Check if user has made a selection
        current_output=$(tmux capture-pane -t "$SESSION_NAME:interactive.0" -p)

        # Look for a selection (number followed by newline)
        if echo "$current_output" | grep -q "Select option:"; then
            # Get the last line that might contain user input
            selection=$(echo "$current_output" | grep -A1 "Select option:" | tail -1 | grep -o '[0-9q]')

            if [ -n "$selection" ]; then
                # Handle the selection
                tmux send-keys -t "$SESSION_NAME:interactive.1" "echo '[$(date)] User selected: $selection'" C-m
                tmux send-keys -t "$SESSION_NAME:interactive.1" "handle_response '$selection'" C-m

                # Clear input and show menu again
                sleep 1
                tmux send-keys -t "$SESSION_NAME:interactive.0" "C-c"
                tmux send-keys -t "$SESSION_NAME:interactive.0" "show_menu" C-m
            fi
        fi
    done
) &

INPUT_PID=$!
echo $INPUT_PID > "/tmp/interactive-input.pid"

echo " Interactive input demo created!"
echo "Session: $SESSION_NAME"
echo "State file: $STATE_FILE"
echo ""
echo "<� Instructions:"
echo "1. Select options from the menu"
echo "2. Watch responses in the output pane"
echo "3. Try different states and options"
echo ""
echo "Attach with: tmux attach -t $SESSION_NAME"

# Attach to session
tmux attach -t "$SESSION_NAME"
```

---

## Real-World Use Cases

### Use Case 1: Automated Deployment Pipeline

**Scenario:** DevOps team needs to automate multi-stage deployments with rollback capabilities.

**Implementation:**
```bash
#!/bin/bash
# deploy-pipeline.sh - Automated deployment with rollback

# Features:
# - Multi-environment deployment (dev, staging, prod)
# - Health checks after each stage
# - Automatic rollback on failure
# - Real-time progress tracking
# - Approval gates for critical stages

# Uses send-keys for:
# - Coordinated service restarts
# - Database migration execution
# - Health check validation
# - Rollback orchestration
```

**Benefit:** Reduces deployment time by 70%, eliminates human error, provides reliable rollback mechanism.

---

### Use Case 2: Development Environment Synchronization

**Scenario:** Team needs to synchronize development environments across multiple machines.

**Implementation:**
```bash
#!/bin/bash
# sync-dev-env.sh - Development environment synchronization

# Features:
# - Package installation across environments
# - Configuration file synchronization
# - Database schema updates
# - Service restart coordination
# - Validation and verification

# Uses send-keys for:
# - Parallel package management
# - Configuration deployment
# - Service management
# - Validation testing
```

**Benefit:** Ensures consistent environments, reduces setup time, eliminates configuration drift.

---

### Use Case 3: Real-time Monitoring Dashboard

**Scenario:** Operations team needs real-time monitoring of critical infrastructure.

**Implementation:**
```bash
#!/bin/bash
# monitoring-dashboard.sh - Real-time infrastructure monitoring

# Features:
# - Multi-server monitoring
# - Alert threshold management
# - Automated response to alerts
# - Historical data tracking
# - Team notification system

# Uses send-keys for:
# - Continuous data collection
# - Alert generation and escalation
# - Automated incident response
# - Report generation
```

**Benefit:** Improves incident response time, provides comprehensive visibility, reduces system downtime.

---

## P Pro Tips & Best Practices

### Tip 1: Use Proper Target Specification

Always specify exact targets for `send-keys` to avoid confusion.

```bash
# Good - Specific targeting
tmux send-keys -t session:window.pane "command" C-m

# Avoid - Ambiguous targeting
tmux send-keys "command" C-m  # Might go to wrong pane
```

### Tip 2: Include Delays for Process Startup

Add appropriate delays when starting processes that need time to initialize.

```bash
# Start service
tmux send-keys -t "session:service" "npm start" C-m

# Wait for service to initialize
sleep 5

# Send follow-up command
tmux send-keys -t "session:service" "curl http://localhost:3000/health" C-m
```

### Tip 3: Use `C-m` for Enter Key

Always use `C-m` instead of literal "Enter" for better compatibility.

```bash
# Good
tmux send-keys -t target "command" C-m

# Less reliable
tmux send-keys -t target "command" Enter
```

### Tip 4: Capture and Validate Output

When possible, capture command output to verify success.

```bash
# Execute command
tmux send-keys -t target "command" C-m
sleep 2

# Capture output
output=$(tmux capture-pane -t target -p)

# Validate result
if echo "$output" | grep -q "success"; then
    echo "Command succeeded"
else
    echo "Command failed"
fi
```

### Tip 5: Handle Special Characters Properly

Escape or use literal mode for special characters.

```bash
# For special characters, use literal mode
tmux send-keys -l "text with $special characters"

# Or escape special characters
tmux send-keys "echo 'price: \$5.00'" C-m
```

### Tip 6: Implement Error Recovery

Always have a plan for when commands fail.

```bash
# Try command with timeout
if timeout 30 bash -c "tmux send-keys -t target 'command' C-m"; then
    echo "Command executed"
else
    echo "Command timed out or failed"
    # Implement recovery logic
fi
```

### Tip 7: Use Background Processes Wisely

Background processes enable complex workflows but require careful management.

```bash
# Start background process
(
    while true; do
        # Monitoring logic
        sleep 5
    done
) &

# Save PID for cleanup
PID=$!
echo $PID > /tmp/monitor.pid

# Cleanup later
kill $PID 2>/dev/null || true
```

**Best Practices:**

-  DO: Use specific target specification
-  DO: Include appropriate delays
-  DO: Use `C-m` for Enter key
-  DO: Capture and validate output
-  DO: Handle special characters properly
-  DO: Implement error recovery
-  DO: Manage background processes carefully

- L DON'T: Use ambiguous targeting
- L DON'T: Ignore timing requirements
- L DON'T: Forget output validation
- L DON'T: Leave background processes running
- L DON'T: Ignore error conditions
- L DON'T: Use inconsistent key syntax

---

## Common Pitfalls & Troubleshooting

### Pitfall 1: Commands Execute in Wrong Pane

**Symptom:** Commands appear in wrong tmux pane or window.

**Cause:** Incorrect target specification or session/window/pane changes.

**Solution:**
```bash
# Always verify targets before sending
tmux list-sessions
tmux list-windows -t session_name
tmux list-panes -t session_name:window

# Use specific targets
tmux send-keys -t session:window.pane "command" C-m
```

---

### Pitfall 2: Race Conditions in Multi-Pane Workflows

**Symptom:** Commands execute out of order or interfere with each other.

**Cause:** No synchronization between parallel operations.

**Solution:**
```bash
# Use delays for synchronization
tmux send-keys -t session:pane1 "command1" C-m
sleep 2
tmux send-keys -t session:pane2 "command2" C-m

# Or use wait conditions
tmux send-keys -t session:pane1 "command1 && echo 'DONE1'" C-m
# Wait for DONE1 before continuing
```

---

### Pitfall 3: Long-Running Commands Block Script

**Symptom:** Script hangs when executing long-running commands.

**Cause:** `send-keys` waits for command completion in some scenarios.

**Solution:**
```bash
# Run commands in background within tmux
tmux send-keys -t session:pane "long_running_command &" C-m

# Or use nohup
tmux send-keys -t session:pane "nohup long_running_command > output.log 2>&1 &" C-m
```

---

### Pitfall 4: Special Characters Not Interpreted Correctly

**Symptom:** Special characters, quotes, or variables don't work as expected.

**Cause:** Shell interpretation vs. literal text confusion.

**Solution:**
```bash
# Use literal mode for special characters
tmux send-keys -l "echo 'Hello \$USER'"

# Or escape properly
tmux send-keys "echo 'Hello \$USER'" C-m

# For variables, use eval in the target shell
tmux send-keys -t target "VAR=\"value\"; echo \$VAR" C-m
```

---

### Pitfall 5: Session Names with Spaces or Special Characters

**Symptom:** Script fails when session/window names contain spaces or special characters.

**Cause:** Improper quoting of target specifications.

**Solution:**
```bash
# Quote session names properly
SESSION_NAME="my session"
tmux send-keys -t "$SESSION_NAME:window" "command" C-m

# Or avoid spaces in names
SESSION_NAME="my-session"
```

---

## Quick Reference

| Send Keys Pattern | Use Case | Example |
|-------------------|----------|---------|
| **Basic Command** | Simple command execution | `tmux send-keys -t target "ls -la" C-m` |
| **Special Keys** | Control/Meta combinations | `tmux send-keys -t target "C-c"`, `tmux send-keys -t target "M-x"` |
| **Literal Text** | Text with special characters | `tmux send-keys -l "echo \$PATH"` |
| **Multi-Target** | Send to multiple panes | `tmux send-keys -t "{session1,session2}:window.pane" "cmd" C-m` |
| **Background Process** | Long-running operations | `tmux send-keys -t target "cmd &" C-m` |

| Target Specification | Meaning | Example |
|----------------------|---------|---------|
| `session:window.pane` | Exact target | `tmux send-keys -t mysession:mywindow.0 "cmd" C-m` |
| `:window.pane` | Current session | `tmux send-keys -t :mywindow.0 "cmd" C-m` |
| `session:window` | Current pane (0) | `tmux send-keys -t mysession:mywindow "cmd" C-m` |
| `session:` | Current window/pane | `tmux send-keys -t mysession: "cmd" C-m` |
| `!` | Last active pane | `tmux send-keys -t ! "cmd" C-m` |
| `~` | Most recent session | `tmux send-keys -t ~ "cmd" C-m` |

| Key Combination | Representation | Use |
|-----------------|-----------------|-----|
| **Ctrl+C** | `C-c` | Interrupt/Cancel |
| **Ctrl+L** | `C-l` | Clear screen |
| **Ctrl+D** | `C-d` | End of file/Exit |
| **Alt+X** | `M-x` | Meta key combination |
| **Enter** | `C-m` or `Enter` | Execute command |
| **Tab** | `Tab` | Completion |
| **Space** | `Space` | Literal space |

---

## What's Next

In the next lesson, you'll learn:
- How to create reusable session templates
- Building template libraries for different project types
- Template parameterization and customization
- Sharing templates with teams
- Creating template management systems

**Recommended Practice:**

Before moving to the next lesson, practice these tasks:
1. Build each of the 5 `send-keys` examples
2. Create your own coordinated workflow script
3. Practice with different target specifications
4. Experiment with timing and synchronization
5. Build an interactive tmux application

**Additional Resources:**
- tmux man page: `man tmux` (search for "send-keys")
- Bash scripting guide: Advanced shell scripting techniques
- Process management: Linux process control and job control
- Regular expressions: For pattern matching in output parsing

---

**You've completed Lesson 8! You now have mastered `send-keys` and can orchestrate complex terminal workflows like a pro.**
