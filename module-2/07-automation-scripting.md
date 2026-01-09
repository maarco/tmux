# Lesson 7: Automation & Scripting

**Module:** Module 2 - Advanced Layouts & Automation
**Lesson Duration:** 30-35 minutes
**Skill Level:** Intermediate

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Write complete Bash scripts for tmux session automation
- Create multi-window layouts with automatic command execution
- Implement error handling and validation in tmux scripts
- Build parameterized scripts for different project types
- Design one-command project startup workflows

---

## Overview

You've learned to create layouts manually. Now it's time to level up: automate everything. Automation transforms tmux from a useful tool into an indispensable part of your development workflow.

Think about your daily routine: starting development servers, opening databases, running tests, monitoring logs. What if you could do all of that with a single command? What if new team members could spin up the exact same development environment in seconds?

This lesson teaches you to build production-ready automation scripts that eliminate repetitive setup tasks. You'll learn to create scripts that not only build layouts but also start services, run initial commands, and handle errors gracefully.

**Why This Matters:**

Professional developers don't waste time on repetitive tasks. They automate everything. The time you invest in building automation scripts pays dividends every single day. Plus, automated setups ensure consistency across team members and environments - no more "it works on my machine" problems.

By the end of this lesson, you'll have the skills to create powerful automation scripts that make your entire development workflow effortless.

---

## Core Concepts

### Script Structure Best Practices

**1. Script Header and Validation**
- Always include shebang and error handling
- Validate required dependencies
- Check for existing sessions to avoid conflicts
- Provide clear usage instructions

**2. Session Management Patterns**
- Check if session exists before creating
- Handle session naming conflicts gracefully
- Support both attached and detached modes
- Clean up on script failure

**3. Command Execution Flow**
- Use `send-keys` for running commands in panes
- Implement timing delays for service startup
- Validate critical services started successfully
- Provide feedback on script progress

### Error Handling Strategies

**Pre-flight Checks:**
- Verify required tools are installed
- Check if ports are available
- Validate project structure exists
- Ensure permissions are correct

**Runtime Validation:**
- Check if services started successfully
- Verify panes were created correctly
- Test critical functionality
- Rollback on failure

**Graceful Degradation:**
- Continue despite non-critical failures
- Provide clear error messages
- Offer manual recovery steps
- Log failures for debugging

---

## Command Reference

### Scripting Essentials

**Basic Session Creation:**
```bash
#!/bin/bash

# Create new session (fail if exists)
tmux new-session -s mysession -d

# Create session or attach if exists
tmux has-session -t mysession 2>/dev/null
if [ $? != 0 ]; then
    tmux new-session -s mysession -d
fi
```

**Window and Pane Management:**
```bash
# Create new window in specific session
tmux new-window -t mysession -n windowname

# Split window with percentage
tmux split-window -t mysession:windowname -h -p 30

# Select specific pane
tmux select-pane -t mysession:windowname.0
```

**Command Execution:**
```bash
# Send command to specific pane
tmux send-keys -t mysession:windowname.0 "command" C-m

# Send multiple commands
tmux send-keys -t mysession:windowname.0 "cd /path/to/project" C-m
tmux send-keys -t mysession:windowname.0 "npm install" C-m

# Send keys with sleep for timing
tmux send-keys -t mysession:windowname.0 "npm run dev" C-m
sleep 5
tmux send-keys -t mysession:windowname.1 "npm run test" C-m
```

**Session Status Checks:**
```bash
# Check if session exists
tmux has-session -t mysession

# List all sessions
tmux list-sessions

# Count sessions
SESSION_COUNT=$(tmux list-sessions | wc -l)

# Get current session name
CURRENT_SESSION=$(tmux display-message -p '#S')
```

---

## Practical Examples

### Example 1: Basic Web Application Startup Script

**Scenario:** Create a script that automatically sets up a complete development environment for a React + Node.js application.

**Solution:**
```bash
#!/bin/bash

# webapp-start.sh - Complete web application development environment

set -e  # Exit on any error

PROJECT_NAME="my-webapp"
SESSION_NAME="${PROJECT_NAME}-dev"
FRONTEND_DIR="frontend"
BACKEND_DIR="backend"

echo "=� Starting ${PROJECT_NAME} development environment..."

# Function to check if session exists
session_exists() {
    tmux has-session -t "$1" 2>/dev/null
}

# Function to create session if it doesn't exist
create_session() {
    if ! session_exists "$SESSION_NAME"; then
        echo "=� Creating new tmux session: $SESSION_NAME"
        tmux new-session -d -s "$SESSION_NAME"
    else
        echo "�  Session $SESSION_NAME already exists. Attaching to existing session."
        return 1
    fi
}

# Function to setup development environment
setup_dev_environment() {
    echo "�  Setting up development environment..."

    # Create main development window
    tmux rename-window -t "$SESSION_NAME" "dev"
    tmux split-window -h -p 30

    # Setup frontend pane (left)
    tmux send-keys -t "$SESSION_NAME:dev.0" "cd $FRONTEND_DIR" C-m
    tmux send-keys -t "$SESSION_NAME:dev.0" "echo '<� Frontend ready'" C-m

    # Setup terminal pane (right)
    tmux send-keys -t "$SESSION_NAME:dev.1" "echo '=� Terminal ready'" C-m

    # Create servers window
    tmux new-window -t "$SESSION_NAME" -n "servers"
    tmux split-window -h

    # Setup frontend server
    tmux send-keys -t "$SESSION_NAME:servers.0" "cd $FRONTEND_DIR" C-m
    tmux send-keys -t "$SESSION_NAME:servers.0" "npm run dev" C-m

    # Setup backend server
    tmux send-keys -t "$SESSION_NAME:servers.1" "cd $BACKEND_DIR" C-m
    tmux send-keys -t "$SESSION_NAME:servers.1" "npm run dev" C-m

    # Create git window
    tmux new-window -t "$SESSION_NAME" -n "git"
    tmux send-keys -t "$SESSION_NAME:git" "git status" C-m

    # Create testing window
    tmux new-window -t "$SESSION_NAME" -n "tests"
    tmux send-keys -t "$SESSION_NAME:tests" "echo '>� Test environment ready'" C-m

    # Select the main development window
    tmux select-window -t "$SESSION_NAME:dev"
    tmux select-pane -t "$SESSION_NAME:dev.0"
}

# Function to validate setup
validate_setup() {
    echo " Validating setup..."

    # Check if directories exist
    if [ ! -d "$FRONTEND_DIR" ]; then
        echo "L Frontend directory '$FRONTEND_DIR' not found!"
        exit 1
    fi

    if [ ! -d "$BACKEND_DIR" ]; then
        echo "L Backend directory '$BACKEND_DIR' not found!"
        exit 1
    fi

    # Check if package.json exists in both directories
    if [ ! -f "$FRONTEND_DIR/package.json" ]; then
        echo "�  Warning: package.json not found in $FRONTEND_DIR"
    fi

    if [ ! -f "$BACKEND_DIR/package.json" ]; then
        echo "�  Warning: package.json not found in $BACKEND_DIR"
    fi

    echo " Environment validation complete!"
}

# Function to attach to session
attach_to_session() {
    echo "= Attaching to session: $SESSION_NAME"
    tmux attach-session -t "$SESSION_NAME"
}

# Main execution flow
main() {
    echo "<� Starting web application development setup..."

    # Validate project structure
    validate_setup

    # Create session
    if create_session; then
        # Setup environment
        setup_dev_environment

        echo " Development environment ready!"
        echo "=� Session structure:"
        echo "   dev: Editor (left) + Terminal (right)"
        echo "   servers: Frontend dev server + Backend API server"
        echo "   git: Git operations"
        echo "   tests: Testing environment"
        echo ""
        echo "<� Controls:"
        echo "   Ctrl+B, then d: Detach from session"
        echo "   tmux attach -t $SESSION_NAME: Reattach later"
        echo ""

        # Ask user if they want to attach now
        read -p "Attach to session now? (y/n): " -n 1 -r
        echo
        if [[ $REPLY =~ ^[Yy]$ ]]; then
            attach_to_session
        else
            echo "=� Session created. Attach later with: tmux attach -t $SESSION_NAME"
        fi
    else
        echo "9  Existing session found. Use: tmux attach -t $SESSION_NAME"
    fi
}

# Run main function
main "$@"
```

**Expected Result:**
When you run `./webapp-start.sh`, it will:
1. Validate the project structure
2. Create a complete tmux session with 4 windows
3. Start development servers automatically
4. Provide clear feedback and instructions
5. Optionally attach to the session

**Explanation:**
This script demonstrates professional automation practices:
- Error handling with `set -e`
- Session existence checking
- Directory validation
- Modular functions for maintainability
- Clear user feedback
- Optional session attachment

---

### Example 2: Microservices Environment Script

**Scenario:** Automate the setup of a complex microservices development environment with Docker, multiple services, and monitoring.

**Solution:**
```bash
#!/bin/bash

# microservices-dev.sh - Complete microservices development environment

set -e

# Configuration
PROJECT_NAME="microservices-app"
SESSION_NAME="${PROJECT_NAME}-dev"
SERVICES=("user-service" "order-service" "payment-service" "notification-service")
PORTS=(3001 3002 3003 3004)
DOCKER_COMPOSE_FILE="docker-compose.dev.yml"

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m' # No Color

# Logging functions
log_info() {
    echo -e "${BLUE}9  $1${NC}"
}

log_success() {
    echo -e "${GREEN} $1${NC}"
}

log_warning() {
    echo -e "${YELLOW}�  $1${NC}"
}

log_error() {
    echo -e "${RED}L $1${NC}"
}

# Check dependencies
check_dependencies() {
    log_info "Checking dependencies..."

    # Check for tmux
    if ! command -v tmux &> /dev/null; then
        log_error "tmux is not installed!"
        exit 1
    fi

    # Check for docker
    if ! command -v docker &> /dev/null; then
        log_error "Docker is not installed!"
        exit 1
    fi

    # Check for docker-compose
    if ! command -v docker-compose &> /dev/null; then
        log_error "Docker Compose is not installed!"
        exit 1
    fi

    log_success "All dependencies found!"
}

# Validate project structure
validate_project() {
    log_info "Validating project structure..."

    if [ ! -f "$DOCKER_COMPOSE_FILE" ]; then
        log_error "Docker Compose file not found: $DOCKER_COMPOSE_FILE"
        exit 1
    fi

    for service in "${SERVICES[@]}"; do
        if [ ! -d "$service" ]; then
            log_error "Service directory not found: $service"
            exit 1
        fi
    done

    log_success "Project structure validated!"
}

# Check if ports are available
check_ports() {
    log_info "Checking port availability..."

    for port in "${PORTS[@]}"; do
        if lsof -Pi :$port -sTCP:LISTEN -t >/dev/null 2>&1; then
            log_warning "Port $port is already in use!"
            read -p "Continue anyway? (y/n): " -n 1 -r
            echo
            if [[ ! $REPLY =~ ^[Yy]$ ]]; then
                exit 1
            fi
        fi
    done

    log_success "Ports are available!"
}

# Create microservices monitoring layout
create_monitoring_layout() {
    log_info "Creating microservices monitoring layout..."

    # Create session
    tmux new-session -d -s "$SESSION_NAME"

    # Window 0: Services Overview (4-pane layout)
    tmux rename-window -t "$SESSION_NAME" "services"
    tmux split-window -h
    tmux split-window -v
    tmux select-pane -t 0
    tmux split-window -v

    # Setup service health checks
    for i in "${!SERVICES[@]}"; do
        service="${SERVICES[$i]}"
        port="${PORTS[$i]}"
        pane_num=$i

        tmux send-keys -t "$SESSION_NAME:services.$pane_num" "watch -n 5 'curl -s http://localhost:$port/health || echo \"Service $service: DOWN\"'" C-m
    done

    # Window 1: Docker Containers
    tmux new-window -t "$SESSION_NAME" -n "docker"
    tmux split-window -v -p 30

    tmux send-keys -t "$SESSION_NAME:docker.0" "docker-compose -f $DOCKER_COMPOSE_FILE ps" C-m
    tmux send-keys -t "$SESSION_NAME:docker.1" "echo 'Docker commands ready...'" C-m

    # Window 2: Logs
    tmux new-window -t "$SESSION_NAME" -n "logs"
    tmux split-window -h -p 20

    # Service selector in left pane
    service_list=$(printf "%s\n" "${SERVICES[@]}")
    tmux send-keys -t "$SESSION_NAME:logs.0" "echo 'Select service to monitor:'" C-m
    tmux send-keys -t "$SESSION_NAME:logs.0" "echo '$service_list'" C-m

    # Log viewing in right pane
    tmux send-keys -t "$SESSION_NAME:logs.1" "echo 'Log viewer ready...'" C-m

    # Window 3: Database
    tmux new-window -t "$SESSION_NAME" -n "database"
    tmux split-window -h

    tmux send-keys -t "$SESSION_NAME:database.0" "docker-compose -f $DOCKER_COMPOSE_FILE exec db psql -U postgres" C-m
    tmux send-keys -t "$SESSION_NAME:database.1" "echo 'Database queries ready...'" C-m

    # Window 4: API Testing
    tmux new-window -t "$SESSION_NAME" -n "api-test"
    tmux send-keys -t "$SESSION_NAME:api-test" "echo '>� API Testing Environment'" C-m
    tmux send-keys -t "$SESSION_NAME:api-test" "echo 'Available services:'" C-m
    for i in "${!SERVICES[@]}"; do
        service="${SERVICES[$i]}"
        port="${PORTS[$i]}"
        tmux send-keys -t "$SESSION_NAME:api-test" "echo \"  $service: http://localhost:$port\"" C-m
    done

    # Select services window
    tmux select-window -t "$SESSION_NAME:services"
}

# Start microservices
start_services() {
    log_info "Starting microservices..."

    # Start Docker services
    tmux send-keys -t "$SESSION_NAME:docker.1" "docker-compose -f $DOCKER_COMPOSE_FILE up -d" C-m

    # Wait for services to start
    log_info "Waiting for services to start..."
    sleep 10

    # Check if services are responding
    for i in "${!SERVICES[@]}"; do
        service="${SERVICES[$i]}"
        port="${PORTS[$i]}"

        log_info "Checking $service on port $port..."

        # Try up to 30 seconds for each service
        for attempt in {1..6}; do
            if curl -s "http://localhost:$port/health" >/dev/null 2>&1; then
                log_success "$service is ready!"
                break
            elif [ $attempt -eq 6 ]; then
                log_warning "$service may not be fully started yet"
            else
                sleep 5
            fi
        done
    done
}

# Main execution
main() {
    echo "=� Starting Microservices Development Environment"
    echo "=============================================="

    # Check if session already exists
    if tmux has-session -t "$SESSION_NAME" 2>/dev/null; then
        log_warning "Session $SESSION_NAME already exists!"
        read -p "Kill existing session and recreate? (y/n): " -n 1 -r
        echo
        if [[ $REPLY =~ ^[Yy]$ ]]; then
            tmux kill-session -t "$SESSION_NAME"
            log_info "Existing session killed."
        else
            log_info "Attach to existing session with: tmux attach -t $SESSION_NAME"
            exit 0
        fi
    fi

    # Run setup steps
    check_dependencies
    validate_project
    check_ports
    create_monitoring_layout
    start_services

    log_success "Microservices environment is ready!"
    echo ""
    echo "=� Environment Overview:"
    echo "   services: 4-pane service health monitoring"
    echo "   docker: Docker container management"
    echo "   logs: Service log aggregation"
    echo "   database: Database access and queries"
    echo "   api-test: API testing environment"
    echo ""
    echo "< Service URLs:"
    for i in "${!SERVICES[@]}"; do
        service="${SERVICES[$i]}"
        port="${PORTS[$i]}"
        echo "   $service: http://localhost:$port"
    done
    echo ""

    # Ask to attach
    read -p "Attach to session now? (y/n): " -n 1 -r
    echo
    if [[ $REPLY =~ ^[Yy]$ ]]; then
        tmux attach-session -t "$SESSION_NAME"
    else
        log_info "Session created. Attach later with: tmux attach -t $SESSION_NAME"
    fi
}

# Run main function
main "$@"
```

**Expected Result:**
This script creates a comprehensive microservices development environment with:
- 4-pane service health monitoring
- Docker container management
- Centralized log viewing
- Database access
- API testing environment
- Automatic service startup and validation

**Explanation:**
Professional microservices automation includes:
- Dependency checking (tmux, docker, docker-compose)
- Port availability validation
- Colored logging for better visibility
- Service health checking with retries
- Comprehensive error handling
- User interaction for conflict resolution

---

### Example 3: Parameterized Project Template Script

**Scenario:** Create a reusable script that can set up different types of projects based on parameters.

**Solution:**
```bash
#!/bin/bash

# project-template.sh - Parameterized project setup script

set -e

# Usage information
usage() {
    echo "Usage: $0 [OPTIONS] PROJECT_NAME PROJECT_TYPE"
    echo ""
    echo "PROJECT_TYPE options:"
    echo "  webapp      - React + Node.js + PostgreSQL web application"
    echo "  ml         - Machine learning with Jupyter + GPU monitoring"
    echo "  api        - REST API with database"
    echo "  mobile     - React Native development"
    echo "  devops     - DevOps monitoring and deployment"
    echo ""
    echo "OPTIONS:"
    echo "  -d, --detached    Create session but don't attach"
    echo "  -h, --help        Show this help message"
    echo "  -v, --verbose     Verbose output"
    echo ""
    echo "Examples:"
    echo "  $0 myapp webapp"
    echo "  $0 --detached myproject ml"
    echo "  $0 -v myapi api"
    exit 1
}

# Default values
DETACHED=false
VERBOSE=false

# Parse command line arguments
while [[ $# -gt 0 ]]; do
    case $1 in
        -d|--detached)
            DETACHED=true
            shift
            ;;
        -h|--help)
            usage
            ;;
        -v|--verbose)
            VERBOSE=true
            shift
            ;;
        -*)
            echo "Unknown option: $1"
            usage
            ;;
        *)
            break
            ;;
    esac
done

# Check if required arguments are provided
if [ $# -lt 2 ]; then
    usage
fi

PROJECT_NAME="$1"
PROJECT_TYPE="$2"
SESSION_NAME="${PROJECT_NAME}-${PROJECT_TYPE}"

# Logging functions
log() {
    if [ "$VERBOSE" = true ] || [ "$1" = "ERROR" ]; then
        echo "[$1] $2"
    fi
}

log_info() {
    log "INFO" "$1"
}

log_success() {
    log "SUCCESS" "$1"
}

log_error() {
    log "ERROR" "$1"
}

# Validate project type
validate_project_type() {
    case $PROJECT_TYPE in
        webapp|ml|api|mobile|devops)
            log_info "Project type '$PROJECT_TYPE' is valid"
            ;;
        *)
            log_error "Invalid project type: $PROJECT_TYPE"
            usage
            ;;
    esac
}

# Create web application layout
create_webapp_layout() {
    log_info "Creating web application layout..."

    tmux new-session -d -s "$SESSION_NAME"

    # Development window
    tmux rename-window -t "$SESSION_NAME" "dev"
    tmux split-window -h -p 30
    tmux send-keys -t "$SESSION_NAME:dev.0" "echo '<� Frontend development'" C-m
    tmux send-keys -t "$SESSION_NAME:dev.1" "echo '=� Terminal ready'" C-m

    # Servers window
    tmux new-window -t "$SESSION_NAME" -n "servers"
    tmux split-window -h
    tmux send-keys -t "$SESSION_NAME:servers.0" "echo '�  React dev server (port 3000)'" C-m
    tmux send-keys -t "$SESSION_NAME:servers.1" "echo '=� Node.js API (port 8000)'" C-m

    # Database window
    tmux new-window -t "$SESSION_NAME" -n "database"
    tmux send-keys -t "$SESSION_NAME:database" "echo '= PostgreSQL ready'" C-m

    # Git window
    tmux new-window -t "$SESSION_NAME" -n "git"
    tmux send-keys -t "$SESSION_NAME:git" "git status" C-m

    tmux select-window -t "$SESSION_NAME:dev"
}

# Create ML project layout
create_ml_layout() {
    log_info "Creating ML project layout..."

    tmux new-session -d -s "$SESSION_NAME"

    # Jupyter window
    tmux rename-window -t "$SESSION_NAME" "jupyter"
    tmux split-window -h -p 25
    tmux send-keys -t "$SESSION_NAME:jupyter.0" "echo '=� Jupyter Lab starting...'" C-m
    tmux send-keys -t "$SESSION_NAME:jupyter.1" "echo '=� Terminal ready'" C-m

    # Training window
    tmux new-window -t "$SESSION_NAME" -n "training"
    tmux split-window -v -p 30
    tmux send-keys -t "$SESSION_NAME:training.0" "echo '=% GPU monitoring (nvidia-smi)'" C-m
    tmux send-keys -t "$SESSION_NAME:training.1" "echo '>� Model training'" C-m

    # Data window
    tmux new-window -t "$SESSION_NAME" -n "data"
    tmux split-window -h
    tmux send-keys -t "$SESSION_NAME:data.0" "echo '=� Data preprocessing'" C-m
    tmux send-keys -t "$SESSION_NAME:data.1" "echo '=� Data analysis'" C-m

    # Experiments window
    tmux new-window -t "$SESSION_NAME" -n "experiments"
    tmux split-window -v
    tmux send-keys -t "$SESSION_NAME:experiments.0" "echo '=� MLflow UI'" C-m
    tmux send-keys -t "$SESSION_NAME:experiments.1" "echo '=� TensorBoard'" C-m

    tmux select-window -t "$SESSION_NAME:jupyter"
}

# Create API project layout
create_api_layout() {
    log_info "Creating API project layout..."

    tmux new-session -d -s "$SESSION_NAME"

    # Development window
    tmux rename-window -t "$SESSION_NAME" "dev"
    tmux split-window -h -p 40
    tmux send-keys -t "$SESSION_NAME:dev.0" "echo '=� API development'" C-m
    tmux send-keys -t "$SESSION_NAME:dev.1" "echo '=� Terminal ready'" C-m

    # Server window
    tmux new-window -t "$SESSION_NAME" -n "server"
    tmux send-keys -t "$SESSION_NAME:server" "echo '=� API server starting...'" C-m

    # Database window
    tmux new-window -t "$SESSION_NAME" -n "database"
    tmux send-keys -t "$SESSION_NAME:database" "echo '=�  Database ready'" C-m

    # Testing window
    tmux new-window -t "$SESSION_NAME" -n "tests"
    tmux split-window -h
    tmux send-keys -t "$SESSION_NAME:tests.0" "echo '>� Unit tests'" C-m
    tmux send-keys -t "$SESSION_NAME:tests.1" "echo '= Integration tests'" C-m

    # API docs window
    tmux new-window -t "$SESSION_NAME" -n "docs"
    tmux send-keys -t "$SESSION_NAME:docs" "echo '=� API documentation'" C-m

    tmux select-window -t "$SESSION_NAME:dev"
}

# Create mobile development layout
create_mobile_layout() {
    log_info "Creating mobile development layout..."

    tmux new-session -d -s "$SESSION_NAME"

    # Development window
    tmux rename-window -t "$SESSION_NAME" "dev"
    tmux split-window -h -p 30
    tmux send-keys -t "$SESSION_NAME:dev.0" "echo '=� React Native development'" C-m
    tmux send-keys -t "$SESSION_NAME:dev.1" "echo '=� Terminal ready'" C-m

    # Metro window
    tmux new-window -t "$SESSION_NAME" -n "metro"
    tmux send-keys -t "$SESSION_NAME:metro" "echo '� Metro bundler starting...'" C-m

    # iOS window
    tmux new-window -t "$SESSION_NAME" -n "ios"
    tmux split-window -h
    tmux send-keys -t "$SESSION_NAME:ios.0" "echo '<N iOS simulator'" C-m
    tmux send-keys -t "$SESSION_NAME:ios.1" "echo '=� iOS logs'" C-m

    # Android window
    tmux new-window -t "$SESSION_NAME" -n "android"
    tmux split-window -h
    tmux send-keys -t "$SESSION_NAME:android.0" "echo '> Android emulator'" C-m
    tmux send-keys -t "$SESSION_NAME:android.1" "echo '=� Android logs'" C-m

    tmux select-window -t "$SESSION_NAME:dev"
}

# Create DevOps layout
create_devops_layout() {
    log_info "Creating DevOps layout..."

    tmux new-session -d -s "$SESSION_NAME"

    # Pipeline window
    tmux rename-window -t "$SESSION_NAME" "pipeline"
    tmux split-window -v -p 20
    tmux send-keys -t "$SESSION_NAME:pipeline.0" "echo '=� Deployment commands'" C-m
    tmux send-keys -t "$SESSION_NAME:pipeline.1" "echo '=� CI/CD monitoring'" C-m

    # Infrastructure window
    tmux new-window -t "$SESSION_NAME" -n "infra"
    tmux split-window -v
    tmux send-keys -t "$SESSION_NAME:infra.0" "echo '8  Kubernetes clusters'" C-m
    tmux send-keys -t "$SESSION_NAME:infra.1" "echo '=3 Docker containers'" C-m

    # Monitoring window
    tmux new-window -t "$SESSION_NAME" -n "monitor"
    tmux split-window -h
    tmux send-keys -t "$SESSION_NAME:monitor.0" "echo '=� Metrics dashboard'" C-m
    tmux send-keys -t "$SESSION_NAME:monitor.1" "echo "=� Alert monitoring"" C-m

    # Logs window
    tmux new-window -t "$SESSION_NAME" -n "logs"
    tmux split-window -h -p 20
    tmux send-keys -t "$SESSION_NAME:logs.0" "echo '=� Log selector'" C-m
    tmux send-keys -t "$SESSION_NAME:logs.1" "echo '=� Log viewer'" C-m

    tmux select-window -t "$SESSION_NAME:pipeline"
}

# Setup project based on type
setup_project() {
    log_info "Setting up $PROJECT_TYPE project: $PROJECT_NAME"

    # Check if session already exists
    if tmux has-session -t "$SESSION_NAME" 2>/dev/null; then
        log_error "Session $SESSION_NAME already exists!"
        echo "Kill existing session with: tmux kill-session -t $SESSION_NAME"
        exit 1
    fi

    # Create layout based on project type
    case $PROJECT_TYPE in
        webapp)
            create_webapp_layout
            ;;
        ml)
            create_ml_layout
            ;;
        api)
            create_api_layout
            ;;
        mobile)
            create_mobile_layout
            ;;
        devops)
            create_devops_layout
            ;;
    esac

    log_success "Project '$PROJECT_NAME' ($PROJECT_TYPE) setup complete!"
}

# Display project information
show_project_info() {
    echo ""
    echo "( Project Setup Complete!"
    echo "========================"
    echo "Project Name: $PROJECT_NAME"
    echo "Project Type: $PROJECT_TYPE"
    echo "Session Name: $SESSION_NAME"
    echo ""

    case $PROJECT_TYPE in
        webapp)
            echo "=� Windows created:"
            echo "   dev: Frontend + Terminal"
            echo "   servers: React dev server + Node.js API"
            echo "   database: PostgreSQL"
            echo "   git: Git operations"
            ;;
        ml)
            echo "=� Windows created:"
            echo "   jupyter: Jupyter Lab + Terminal"
            echo "   training: GPU monitoring + Model training"
            echo "   data: Data preprocessing + analysis"
            echo "   experiments: MLflow + TensorBoard"
            ;;
        api)
            echo "=� Windows created:"
            echo "   dev: API development + Terminal"
            echo "   server: API server"
            echo "   database: Database access"
            echo "   tests: Unit + Integration tests"
            echo "   docs: API documentation"
            ;;
        mobile)
            echo "=� Windows created:"
            echo "   dev: React Native + Terminal"
            echo "   metro: Metro bundler"
            echo "   ios: iOS simulator + logs"
            echo "   android: Android emulator + logs"
            ;;
        devops)
            echo "=� Windows created:"
            echo "   pipeline: Deployment + CI/CD"
            echo "   infra: Kubernetes + Docker"
            echo "   monitor: Metrics + Alerts"
            echo "   logs: Log management"
            ;;
    esac

    echo ""
    echo "<� To attach: tmux attach -t $SESSION_NAME"
    echo "=� To detach: Ctrl+B, then d"
    echo "=� To list sessions: tmux ls"
}

# Main execution
main() {
    # Validate inputs
    validate_project_type

    # Setup project
    setup_project

    # Show information
    show_project_info

    # Attach to session if not detached
    if [ "$DETACHED" = false ]; then
        echo ""
        read -p "Attach to session now? (y/n): " -n 1 -r
        echo
        if [[ $REPLY =~ ^[Yy]$ ]]; then
            tmux attach-session -t "$SESSION_NAME"
        else
            echo "=� Session created. Attach later with: tmux attach -t $SESSION_NAME"
        fi
    else
        echo "=� Session created in detached mode. Attach with: tmux attach -t $SESSION_NAME"
    fi
}

# Run main function
main "$@"
```

**Expected Result:**
This script can create different project types:
```bash
# Create web application project
./project-template.sh myapp webapp

# Create ML project in detached mode
./project-template.sh --detached mlproject ml

# Create API project with verbose output
./project-template.sh -v myapi api
```

**Explanation:**
Professional parameterized scripts include:
- Command-line argument parsing
- Usage information and help
- Multiple project type support
- Verbose logging options
- Consistent error handling
- Modular layout creation functions

---

### Example 4: Team Collaboration Script

**Scenario:** Create a script that sets up a standardized development environment for team collaboration.

**Solution:**
```bash
#!/bin/bash

# team-dev-env.sh - Standardized team development environment

set -e

# Configuration
TEAM_NAME="devteam"
PROJECT_NAME="$1"
SESSION_NAME="${TEAM_NAME}-${PROJECT_NAME}"
TEAM_LEADER=false

# Colors for output
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
RED='\033[0;31m'
NC='\033[0m'

print_header() {
    echo -e "${BLUE}"
    echo "TPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPW"
    echo "Q              Team Development Environment Setup              Q"
    echo "ZPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPP]"
    echo -e "${NC}"
}

print_usage() {
    echo "Usage: $0 PROJECT_NAME [--leader]"
    echo ""
    echo "Options:"
    echo "  --leader    Setup as team leader (creates shared session)"
    echo ""
    echo "Examples:"
    echo "  $0 feature-auth --leader    # Team leader setup"
    echo "  $0 feature-auth             # Team member setup"
    exit 1
}

# Check arguments
if [ $# -lt 1 ]; then
    print_usage
fi

if [ "$2" = "--leader" ]; then
    TEAM_LEADER=true
fi

# Logging functions
log_info() {
    echo -e "${BLUE}9  $1${NC}"
}

log_success() {
    echo -e "${GREEN} $1${NC}"
}

log_warning() {
    echo -e "${YELLOW}�  $1${NC}"
}

log_error() {
    echo -e "${RED}L $1${NC}"
}

# Check if user is team leader
is_team_leader() {
    [ "$TEAM_LEADER" = true ]
}

# Create team leader session
create_leader_session() {
    log_info "Creating team leader session..."

    # Check if session already exists
    if tmux has-session -t "$SESSION_NAME" 2>/dev/null; then
        log_warning "Session $SESSION_NAME already exists!"
        read -p "Kill existing session? (y/n): " -n 1 -r
        echo
        if [[ $REPLY =~ ^[Yy]$ ]]; then
            tmux kill-session -t "$SESSION_NAME"
        else
            log_info "Attach to existing session with: tmux attach -t $SESSION_NAME"
            exit 0
        fi
    fi

    # Create new session
    tmux new-session -d -s "$SESSION_NAME"

    # Window 0: Main Development
    tmux rename-window -t "$SESSION_NAME" "dev"
    tmux split-window -h -p 30

    # Setup main development area
    tmux send-keys -t "$SESSION_NAME:dev.0" "echo '=Q Team Leader - Main Development'" C-m
    tmux send-keys -t "$SESSION_NAME:dev.1" "echo '=� Terminal ready'" C-m

    # Window 1: Feature Branch Management
    tmux new-window -t "$SESSION_NAME" -n "branches"
    tmux split-window -v

    tmux send-keys -t "$SESSION_NAME:branches.0" "echo '<? Feature branch management'" C-m
    tmux send-keys -t "$SESSION_NAME:branches.0" "git branch -a" C-m
    tmux send-keys -t "$SESSION_NAME:branches.1" "echo '=� Pull request status'" C-m

    # Window 2: Code Review
    tmux new-window -t "$SESSION_NAME" -n "review"
    tmux split-window -h -p 20

    tmux send-keys -t "$SESSION_NAME:review.0" "echo '=� Files to review'" C-m
    tmux send-keys -t "$SESSION_NAME:review.1" "echo '=
 Code review in progress'" C-m
    tmux send-keys -t "$SESSION_NAME:review.2" "echo '=� Review comments'" C-m

    # Window 3: Testing
    tmux new-window -t "$SESSION_NAME" -n "testing"
    tmux split-window -h

    tmux send-keys -t "$SESSION_NAME:testing.0" "echo '>� Unit tests'" C-m
    tmux send-keys -t "$SESSION_NAME:testing.1" "echo '= Integration tests'" C-m

    # Window 4: Team Communication
    tmux new-window -t "$SESSION_NAME" -n "team"
    tmux split-window -v -p 20

    tmux send-keys -t "$SESSION_NAME:team.0" "echo '=� Team chat (Slack/Discord)'" C-m
    tmux send-keys -t "$SESSION_NAME:team.1" "echo '=� Meeting notes'" C-m
    tmux send-keys -t "$SESSION_NAME:team.2" "echo '=� Sprint planning'" C-m

    # Window 5: Deployment
    tmux new-window -t "$SESSION_NAME" -n "deploy"
    tmux send-keys -t "$SESSION_NAME:deploy" "echo '=� Deployment pipeline'" C-m

    # Select main development window
    tmux select-window -t "$SESSION_NAME:dev"

    log_success "Team leader session created!"
}

# Setup team member access
setup_member_access() {
    log_info "Setting up team member access..."

    # Check if team session exists
    if ! tmux has-session -t "$SESSION_NAME" 2>/dev/null; then
        log_error "Team session '$SESSION_NAME' not found!"
        log_info "Team leader must create session first with: $0 $PROJECT_NAME --leader"
        exit 1
    fi

    log_success "Team session found: $SESSION_NAME"

    # Create personal session for team member
    MEMBER_SESSION="${SESSION_NAME}-$(whoami)"

    if tmux has-session -t "$MEMBER_SESSION" 2>/dev/null; then
        log_warning "Personal session already exists!"
        read -p "Kill existing session? (y/n): " -n 1 -r
        echo
        if [[ $REPLY =~ ^[Yy]$ ]]; then
            tmux kill-session -t "$MEMBER_SESSION"
        else
            log_info "Attach to existing session with: tmux attach -t $MEMBER_SESSION"
            exit 0
        fi
    fi

    # Create personal session
    tmux new-session -d -s "$MEMBER_SESSION"

    # Window 0: Personal Development
    tmux rename-window -t "$MEMBER_SESSION" "dev"
    tmux split-window -h -p 30

    tmux send-keys -t "$MEMBER_SESSION:dev.0" "echo '=h
=� Personal Development'" C-m
    tmux send-keys -t "$MEMBER_SESSION:dev.1" "echo '=� Terminal ready'" C-m

    # Window 1: Link to Team Session
    tmux new-window -t "$MEMBER_SESSION" -n "team"
    tmux send-keys -t "$MEMBER_SESSION:team" "echo '= Link to team session: $SESSION_NAME'" C-m
    tmux send-keys -t "$MEMBER_SESSION:team" "echo 'Attach with: tmux attach -t $SESSION_NAME'" C-m

    # Window 2: Personal Tasks
    tmux new-window -t "$MEMBER_SESSION" -n "tasks"
    tmux send-keys -t "$MEMBER_SESSION:tasks" "echo '=� Personal task list'" C-m
    tmux send-keys -t "$MEMBER_SESSION:tasks" "echo ' Tasks completed today'" C-m

    log_success "Personal session created: $MEMBER_SESSION"
}

# Show team collaboration info
show_team_info() {
    echo ""
    echo "> Team Collaboration Setup Complete!"
    echo "===================================="

    if is_team_leader; then
        echo "=Q Role: Team Leader"
        echo "=� Team Session: $SESSION_NAME"
        echo ""
        echo "=� Team Windows:"
        echo "   dev: Main development area"
        echo "   branches: Feature branch management"
        echo "   review: Code review workspace"
        echo "   testing: Testing environment"
        echo "   team: Team communication"
        echo "   deploy: Deployment pipeline"
        echo ""
        echo "=e Team members can join with:"
        echo "   $0 $PROJECT_NAME"
        echo ""
        echo "= Share session info with team:"
        echo "   Session name: $SESSION_NAME"
        echo "   Connect command: tmux attach -t $SESSION_NAME"
    else
        echo "=h
=� Role: Team Member"
        echo "=� Personal Session: ${SESSION_NAME}-$(whoami)"
        echo "= Team Session: $SESSION_NAME"
        echo ""
        echo "=� Personal Windows:"
        echo "   dev: Personal development area"
        echo "   team: Link to team session"
        echo "   tasks: Personal task tracking"
        echo ""
        echo "= Connect to team session:"
        echo "   tmux attach -t $SESSION_NAME"
    fi

    echo ""
    echo "<� Navigation:"
    echo "   Ctrl+B, then c: Create new window"
    echo "   Ctrl+B, then w: List windows"
    echo "   Ctrl+B, then d: Detach from session"
    echo "   Ctrl+B, then s: List sessions"
    echo ""
}

# Show team best practices
show_best_practices() {
    echo "=� Team Collaboration Best Practices:"
    echo "===================================="
    echo ""
    echo "=Q Team Leader:"
    echo "   " Create session before team members join"
    echo "   " Use descriptive window names"
    echo "   " Keep main development window clean"
    echo "   " Review code in dedicated review window"
    echo ""
    echo "=e Team Members:"
    echo "   " Join existing team session for collaboration"
    echo "   " Use personal session for individual work"
    echo "   " Coordinate window usage with team"
    echo "   " Clean up personal sessions when done"
    echo ""
    echo "> General Guidelines:"
    echo "   " Communicate before major layout changes"
    echo "   " Use consistent naming conventions"
    echo "   " Detach (Ctrl+B, d) instead of exiting"
    echo "   " Respect others' work in shared panes"
    echo ""
}

# Main execution
main() {
    print_header

    if is_team_leader; then
        log_info "Setting up team leader environment for project: $PROJECT_NAME"
        create_leader_session
    else
        log_info "Setting up team member environment for project: $PROJECT_NAME"
        setup_member_access
    fi

    show_team_info
    show_best_practices

    # Attach to appropriate session
    if is_team_leader; then
        read -p "Attach to team leader session? (y/n): " -n 1 -r
        echo
        if [[ $REPLY =~ ^[Yy]$ ]]; then
            tmux attach-session -t "$SESSION_NAME"
        else
            echo "=� Team session ready. Attach with: tmux attach -t $SESSION_NAME"
        fi
    else
        read -p "Attach to personal session? (y/n): " -n 1 -r
        echo
        if [[ $REPLY =~ ^[Yy]$ ]]; then
            tmux attach-session -t "${SESSION_NAME}-$(whoami)"
        else
            echo "=� Personal session ready. Attach with: tmux attach -t ${SESSION_NAME}-$(whoami)"
        fi
    fi
}

# Run main function
main "$@"
```

**Expected Result:**
Team collaboration setup:
```bash
# Team leader creates shared session
./team-dev-env.sh feature-auth --leader

# Team members join
./team-dev-env.sh feature-auth
```

**Explanation:**
Professional team collaboration scripts include:
- Role-based session creation (leader vs member)
- Session conflict management
- Clear team communication guidelines
- Best practices documentation
- Personal workspace isolation
- Shared session coordination

---

### Example 5: Production Emergency Response Script

**Scenario:** Create a script for rapid deployment of emergency debugging and monitoring layouts for production incidents.

**Solution:**
```bash
#!/bin/bash

# incident-response.sh - Emergency production incident response

set -e

# Configuration
INCIDENT_ID="$1"
SESSION_NAME="incident-$(date +%Y%m%d)-${INCIDENT_ID}"
LOG_DIR="/var/log"
ALERT_THRESHOLD=5
ESCALATION_TIMEOUT=300  # 5 minutes

# Colors for emergency output
RED='\033[0;31m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
GREEN='\033[0;32m'
BOLD='\033[1m'
NC='\033[0m'

# Emergency header
print_emergency_header() {
    echo -e "${RED}${BOLD}"
    echo "=� PRODUCTION INCIDENT RESPONSE =�"
    echo "================================="
    echo -e "${NC}"
}

print_usage() {
    echo "Usage: $0 INCIDENT_ID"
    echo ""
    echo "Examples:"
    echo "  $0 API-503      # API outage incident"
    echo "  $0 DB-CONN-ERR  # Database connection issue"
    echo "  $0 HIGH-CPU     # High CPU usage incident"
    exit 1
}

# Incident logging
log_incident() {
    local level="$1"
    local message="$2"
    local timestamp=$(date '+%Y-%m-%d %H:%M:%S')

    echo -e "${level}[$timestamp] $message${NC}"

    # Also log to file if possible
    if [ -w "/tmp" ]; then
        echo "[$timestamp] $message" >> "/tmp/incident-${INCIDENT_ID}.log"
    fi
}

log_critical() {
    log_incident "${RED}${BOLD}CRITICAL: " "$1"
}

log_warning() {
    log_incident "${YELLOW}WARNING: " "$1"
}

log_info() {
    log_incident "${BLUE}INFO: " "$1"
}

log_success() {
    log_incident "${GREEN}SUCCESS: " "$1"
}

# Validate incident input
validate_incident() {
    if [ -z "$INCIDENT_ID" ]; then
        print_usage
    fi

    log_info "Initializing incident response for: $INCIDENT_ID"
    log_warning "This is a PRODUCTION incident response session"
    log_warning "All actions will be logged for post-mortem analysis"
}

# Check system dependencies
check_emergency_tools() {
    log_info "Checking emergency response tools..."

    local missing_tools=()

    # Check essential tools
    for tool in tmux curl lsof; do
        if ! command -v "$tool" &> /dev/null; then
            missing_tools+=("$tool")
        fi
    done

    # Check optional but recommended tools
    local optional_tools=()
    for tool in htop iotop nethogs; do
        if ! command -v "$tool" &> /dev/null; then
            optional_tools+=("$tool")
        fi
    done

    if [ ${#missing_tools[@]} -gt 0 ]; then
        log_critical "Missing essential tools: ${missing_tools[*]}"
        log_critical "Install missing tools before proceeding"
        exit 1
    fi

    if [ ${#optional_tools[@]} -gt 0 ]; then
        log_warning "Missing optional tools: ${optional_tools[*]}"
        log_warning "Consider installing for better monitoring"
    fi

    log_success "Emergency tools validated"
}

# Create incident response session
create_incident_session() {
    log_info "Creating incident response session: $SESSION_NAME"

    # Kill existing session if it exists
    if tmux has-session -t "$SESSION_NAME" 2>/dev/null; then
        log_warning "Incident session already exists, replacing..."
        tmux kill-session -t "$SESSION_NAME"
    fi

    # Create new session
    tmux new-session -d -s "$SESSION_NAME"

    # Window 0: Incident Command Center (4-pane layout)
    tmux rename-window -t "$SESSION_NAME" "command"
    tmux split-window -h
    tmux split-window -v
    tmux select-pane -t 0
    tmux split-window -v

    # Configure command center panes
    tmux send-keys -t "$SESSION_NAME:command.0" "echo '=� INCIDENT COMMAND CENTER'" C-m
    tmux send-keys -t "$SESSION_NAME:command.0" "echo 'Incident: $INCIDENT_ID'" C-m
    tmux send-keys -t "$SESSION_NAME:command.0" "echo 'Started: $(date)'" C-m

    tmux send-keys -t "$SESSION_NAME:command.1" "echo '=� System Overview'" C-m
    tmux send-keys -t "$SESSION_NAME:command.1" "uptime && echo '' && df -h" C-m

    tmux send-keys -t "$SESSION_NAME:command.2" "echo '=% Critical Processes'" C-m
    tmux send-keys -t "$SESSION_NAME:command.2" "ps aux --sort=-%cpu | head -10" C-m

    tmux send-keys -t "$SESSION_NAME:command.3" "echo '=� Incident Timeline'" C-m
    tmux send-keys -t "$SESSION_NAME:command.3" "echo '$(date): Incident $INCIDENT_ID declared'" C-m

    # Window 1: Application Logs
    tmux new-window -t "$SESSION_NAME" -n "app-logs"
    tmux split-window -h -p 20

    tmux send-keys -t "$SESSION_NAME:app-logs.0" "echo '=� Log Files:'" C-m
    tmux send-keys -t "$SESSION_NAME:app-logs.0" "ls -la $LOG_DIR/ | grep -E '\.(log|out)$'" C-m

    tmux send-keys -t "$SESSION_NAME:app-logs.1" "echo '=� Application Logs'" C-m
    if [ -f "$LOG_DIR/application.log" ]; then
        tmux send-keys -t "$SESSION_NAME:app-logs.1" "tail -f $LOG_DIR/application.log | grep -i error" C-m
    else
        tmux send-keys -t "$SESSION_NAME:app-logs.1" "echo 'Application log not found at $LOG_DIR/application.log'" C-m
    fi

    # Window 2: System Resources
    tmux new-window -t "$SESSION_NAME" -n "resources"
    tmux split-window -v

    tmux send-keys -t "$SESSION_NAME:resources.0" "echo '=� CPU & Memory'" C-m
    if command -v htop &> /dev/null; then
        tmux send-keys -t "$SESSION_NAME:resources.0" "htop" C-m
    else
        tmux send-keys -t "$SESSION_NAME:resources.0" "top" C-m
    fi

    tmux send-keys -t "$SESSION_NAME:resources.1" "echo '=� Disk I/O'" C-m
    tmux send-keys -t "$SESSION_NAME:resources.1" "iostat -x 1" C-m

    # Window 3: Network Status
    tmux new-window -t "$SESSION_NAME" -n "network"
    tmux split-window -v

    tmux send-keys -t "$SESSION_NAME:network.0" "echo '< Network Connections'" C-m
    tmux send-keys -t "$SESSION_NAME:network.0" "netstat -tulpn | grep LISTEN" C-m

    tmux send-keys -t "$SESSION_NAME:network.1" "echo '=� Network Traffic'" C-m
    if command -v nethogs &> /dev/null; then
        tmux send-keys -t "$SESSION_NAME:network.1" "nethogs" C-m
    else
        tmux send-keys -t "$SESSION_NAME:network.1" "watch -n 1 'cat /proc/net/dev'" C-m
    fi

    # Window 4: Service Status
    tmux new-window -t "$SESSION_NAME" -n "services"
    tmux send-keys -t "$SESSION_NAME:services" "echo '=' Service Status'" C-m
    tmux send-keys -t "$SESSION_NAME:services" "systemctl list-units --state=failed" C-m

    # Window 5: Emergency Actions
    tmux new-window -t "$SESSION_NAME" -n "actions"
    tmux split-window -v -p 30

    tmux send-keys -t "$SESSION_NAME:actions.0" "echo '=� EMERGENCY COMMANDS'" C-m
    tmux send-keys -t "$SESSION_NAME:actions.0" "echo 'Available actions:'" C-m
    tmux send-keys -t "$SESSION_NAME:actions.0" "echo '  restart-service <service>'" C-m
    tmux send-keys -t "$SESSION_NAME:actions.0" "echo '  check-logs <service>'" C-m
    tmux send-keys -t "$SESSION_NAME:actions.0" "echo '  rollback-deployment'" C-m
    tmux send-keys -t "$SESSION_NAME:actions.0" "echo '  escalate-incident'" C-m

    tmux send-keys -t "$SESSION_NAME:actions.1" "echo '=� Incident Notes'" C-m
    tmux send-keys -t "$SESSION_NAME:actions.1" "echo 'Incident ID: $INCIDENT_ID'" C-m
    tmux send-keys -t "$SESSION_NAME:actions.1" "echo 'Timeline:'" C-m
    tmux send-keys -t "$SESSION_NAME:actions.1" "echo '  $(date): Incident response initiated'" C-m

    # Select command center
    tmux select-window -t "$SESSION_NAME:command"

    log_success "Incident response session created"
}

# Start emergency monitoring
start_emergency_monitoring() {
    log_info "Starting emergency monitoring systems..."

    # Start background monitoring
    (
        while true; do
            # Check system load
            load_avg=$(uptime | awk -F'load average:' '{print $2}' | awk '{print $1}' | sed 's/,//')
            if (( $(echo "$load_avg > $ALERT_THRESHOLD" | bc -l) )); then
                log_warning "High system load detected: $load_avg"
            fi

            # Check disk space
            disk_usage=$(df / | awk 'NR==2 {print $5}' | sed 's/%//')
            if [ "$disk_usage" -gt 90 ]; then
                log_warning "High disk usage: ${disk_usage}%"
            fi

            sleep 30
        done
    ) &

    MONITOR_PID=$!
    echo $MONITOR_PID > "/tmp/incident-${INCIDENT_ID}-monitor.pid"

    log_success "Emergency monitoring started (PID: $MONITOR_PID)"
}

# Setup escalation procedures
setup_escalation() {
    log_info "Setting up escalation procedures..."

    # Create escalation timer
    (
        sleep $ESCALATION_TIMEOUT
        log_warning "ESCALATION TIMEOUT REACHED"
        log_warning "Incident has been active for more than $(($ESCALATION_TIMEOUT / 60)) minutes"
        log_warning "Consider escalating to senior team"
    ) &

    ESCALATION_PID=$!
    echo $ESCALATION_PID > "/tmp/incident-${INCIDENT_ID}-escalation.pid"

    log_success "Escalation timer started (will alert in $(($ESCALATION_TIMEOUT / 60)) minutes)"
}

# Show incident response procedures
show_procedures() {
    echo ""
    echo -e "${RED}${BOLD}=� INCIDENT RESPONSE PROCEDURES =�${NC}"
    echo "==================================="
    echo ""
    echo "=� Incident Details:"
    echo "   ID: $INCIDENT_ID"
    echo "   Session: $SESSION_NAME"
    echo "   Started: $(date)"
    echo ""
    echo "=�  Session Layout:"
    echo "   command:    Incident command center (4-pane)"
    echo "   app-logs:   Application logs analysis"
    echo "   resources:  System resource monitoring"
    echo "   network:    Network status monitoring"
    echo "   services:   Service status check"
    echo "   actions:    Emergency actions & notes"
    echo ""
    echo "� Quick Actions:"
    echo "   " Check command center for system overview"
    echo "   " Monitor app-logs for error patterns"
    echo "   " Watch resources for resource exhaustion"
    echo "   " Verify critical services in services window"
    echo "   " Document actions in actions window"
    echo ""
    echo "<� Escalation Criteria:"
    echo "   " System impact > 10 minutes"
    echo "   " Customer complaints > 5"
    echo "   " Revenue impact detected"
    echo "   " Security breach suspected"
    echo ""
    echo "=� Emergency Contacts:"
    echo "   " On-call Engineer: [CONTACT_INFO]"
    echo "   " Team Lead: [CONTACT_INFO]"
    echo "   " Engineering Manager: [CONTACT_INFO]"
    echo ""
}

# Main execution
main() {
    print_emergency_header

    # Validate input
    validate_incident

    # Setup emergency response
    check_emergency_tools
    create_incident_session
    start_emergency_monitoring
    setup_escalation

    # Show procedures
    show_procedures

    log_critical "INCIDENT RESPONSE SESSION READY"
    log_info "Attach to session: tmux attach -t $SESSION_NAME"
    log_info "All actions are being logged for post-mortem analysis"

    # Immediate attachment for emergency
    echo ""
    read -p "=� ATTACH TO INCIDENT SESSION NOW? (y/n): " -n 1 -r
    echo
    echo ""
    if [[ $REPLY =~ ^[Yy]$ ]]; then
        log_critical "ATTACHING TO INCIDENT RESPONSE SESSION"
        tmux attach-session -t "$SESSION_NAME"
    else
        log_critical "ATTACH TO INCIDENT SESSION WITH: tmux attach -t $SESSION_NAME"
        log_warning "EVERY SECOND COUNTS IN PRODUCTION INCIDENTS!"
    fi
}

# Cleanup function
cleanup() {
    log_info "Cleaning up monitoring processes..."

    # Kill monitoring processes
    if [ -f "/tmp/incident-${INCIDENT_ID}-monitor.pid" ]; then
        monitor_pid=$(cat "/tmp/incident-${INCIDENT_ID}-monitor.pid")
        kill $monitor_pid 2>/dev/null || true
        rm -f "/tmp/incident-${INCIDENT_ID}-monitor.pid"
    fi

    if [ -f "/tmp/incident-${INCIDENT_ID}-escalation.pid" ]; then
        escalation_pid=$(cat "/tmp/incident-${INCIDENT_ID}-escalation.pid")
        kill $escalation_pid 2>/dev/null || true
        rm -f "/tmp/incident-${INCIDENT_ID}-escalation.pid"
    fi

    log_info "Cleanup complete"
}

# Set up cleanup on exit
trap cleanup EXIT

# Run main function
main "$@"
```

**Expected Result:**
Emergency incident response:
```bash
# Start incident response
./incident-response.sh API-503

# Creates fully-equipped emergency session with:
# - 4-pane command center
# - Real-time log monitoring
# - System resource tracking
# - Network monitoring
# - Service status checking
# - Emergency action procedures
```

**Explanation:**
Professional incident response scripts include:
- Emergency-first design and visual indicators
- Comprehensive monitoring setup
- Automated alerting and escalation
- Detailed logging for post-mortem
- Background monitoring processes
- Cleanup procedures
- Clear escalation guidelines

---

## Hands-On Exercises

### Exercise 1: Build Your First Automation Script
**Difficulty:** Easy

**Task:**
Create a basic automation script that sets up a simple development environment for a project.

**Requirements:**
- Check if tmux is installed
- Create a session with 3 windows (dev, servers, git)
- Handle session name conflicts
- Provide clear user feedback

**Steps:**
1. Create a bash script called `simple-setup.sh`
2. Add shebang and error handling
3. Check for tmux installation
4. Create session with basic layout
5. Add user interaction for session attachment

**Success Criteria:**
- [ ] Script checks for dependencies
- [ ] Creates proper session structure
- [ ] Handles existing sessions gracefully
- [ ] Provides clear instructions to user
- [ ] Script runs without errors

**Solution:**
```bash
#!/bin/bash

# simple-setup.sh - Basic development environment setup

set -e

# Check if tmux is installed
if ! command -v tmux &> /dev/null; then
    echo "L tmux is not installed. Please install tmux first."
    exit 1
fi

SESSION_NAME="simple-dev"

# Check if session exists
if tmux has-session -t "$SESSION_NAME" 2>/dev/null; then
    echo "�  Session '$SESSION_NAME' already exists!"
    read -p "Kill existing session? (y/n): " -n 1 -r
    echo
    if [[ $REPLY =~ ^[Yy]$ ]]; then
        tmux kill-session -t "$SESSION_NAME"
    else
        echo "Attach with: tmux attach -t $SESSION_NAME"
        exit 0
    fi
fi

# Create session
echo "=� Creating development environment..."
tmux new-session -d -s "$SESSION_NAME"

# Setup windows
tmux rename-window -t "$SESSION_NAME" "dev"
tmux new-window -t "$SESSION_NAME" -n "servers"
tmux new-window -t "$SESSION_NAME" -n "git"

# Add some content
tmux send-keys -t "$SESSION_NAME:dev" "echo 'Development ready!'" C-m
tmux send-keys -t "$SESSION_NAME:git" "git status" C-m

echo " Development environment ready!"
echo "=� Session structure: dev, servers, git"
echo "= Attach with: tmux attach -t $SESSION_NAME"

read -p "Attach now? (y/n): " -n 1 -r
echo
if [[ $REPLY =~ ^[Yy]$ ]]; then
    tmux attach -t "$SESSION_NAME"
fi
```

---

### Exercise 2: Add Error Handling and Validation
**Difficulty:** Medium

**Task:**
Enhance the basic script with comprehensive error handling and validation.

**Requirements:**
- Validate project structure (check for required directories)
- Add command-line argument parsing
- Implement proper error messages
- Add logging with different levels
- Test script failure scenarios

**Steps:**
1. Start with the basic script from Exercise 1
2. Add argument parsing for project name
3. Add directory validation
4. Implement colored logging
5. Test error conditions

**Success Criteria:**
- [ ] Script accepts project name as argument
- [ ] Validates required directories exist
- [ ] Shows clear error messages on failures
- [ ] Uses colored output for different message types
- [ ] Handles edge cases gracefully

**Solution:**
```bash
#!/bin/bash

# enhanced-setup.sh - Enhanced development environment with validation

set -e

# Colors
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'

# Logging functions
log_info() { echo -e "${BLUE}9  $1${NC}"; }
log_success() { echo -e "${GREEN} $1${NC}"; }
log_warning() { echo -e "${YELLOW}�  $1${NC}"; }
log_error() { echo -e "${RED}L $1${NC}"; }

# Usage function
usage() {
    echo "Usage: $0 PROJECT_NAME"
    echo "Example: $0 myproject"
    exit 1
}

# Validate input
if [ $# -ne 1 ]; then
    usage
fi

PROJECT_NAME="$1"
SESSION_NAME="${PROJECT_NAME}-dev"

# Check dependencies
if ! command -v tmux &> /dev/null; then
    log_error "tmux is not installed!"
    exit 1
fi

# Validate project structure
validate_project() {
    log_info "Validating project structure..."

    local required_dirs=("src" "tests")
    local missing_dirs=()

    for dir in "${required_dirs[@]}"; do
        if [ ! -d "$dir" ]; then
            missing_dirs+=("$dir")
        fi
    done

    if [ ${#missing_dirs[@]} -gt 0 ]; then
        log_error "Missing required directories: ${missing_dirs[*]}"
        log_error "Please create these directories first"
        exit 1
    fi

    log_success "Project structure validated!"
}

# Main setup function
setup_environment() {
    log_info "Setting up development environment for: $PROJECT_NAME"

    # Check for existing session
    if tmux has-session -t "$SESSION_NAME" 2>/dev/null; then
        log_warning "Session '$SESSION_NAME' already exists!"
        read -p "Kill existing session? (y/n): " -n 1 -r
        echo
        if [[ $REPLY =~ ^[Yy]$ ]]; then
            tmux kill-session -t "$SESSION_NAME"
            log_info "Existing session removed"
        else
            log_info "Attach with: tmux attach -t $SESSION_NAME"
            exit 0
        fi
    fi

    # Create session
    tmux new-session -d -s "$SESSION_NAME"

    # Setup windows
    tmux rename-window -t "$SESSION_NAME" "dev"
    tmux split-window -h -p 30

    tmux new-window -t "$SESSION_NAME" -n "servers"
    tmux new-window -t "$SESSION_NAME" -n "tests"
    tmux new-window -t "$SESSION_NAME" -n "git"

    # Configure panes
    tmux send-keys -t "$SESSION_NAME:dev.0" "echo '<� Development ready for $PROJECT_NAME'" C-m
    tmux send-keys -t "$SESSION_NAME:dev.1" "echo '=� Terminal ready'" C-m
    tmux send-keys -t "$SESSION_NAME:tests" "echo '>� Test environment ready'" C-m
    tmux send-keys -t "$SESSION_NAME:git" "git status" C-m

    log_success "Environment created successfully!"
}

# Main execution
main() {
    log_info "Starting enhanced setup for: $PROJECT_NAME"
    validate_project
    setup_environment

    echo ""
    log_success "Development environment ready!"
    echo "=� Session: $SESSION_NAME"
    echo "=� Windows: dev (split), servers, tests, git"
    echo "= Attach: tmux attach -t $SESSION_NAME"

    read -p "Attach now? (y/n): " -n 1 -r
    echo
    if [[ $REPLY =~ ^[Yy]$ ]]; then
        tmux attach -t "$SESSION_NAME"
    fi
}

main "$@"
```

---

### Exercise 3: Create a Multi-Service Startup Script
**Difficulty:** Hard

**Task:**
Build a comprehensive script that automates the setup of a multi-service application with automatic service startup and health checking.

**Requirements:**
- Support multiple services with different startup commands
- Implement service health checking
- Add automatic retry logic for failed services
- Include progress indicators
- Provide detailed status reporting

**Steps:**
1. Design a configuration system for multiple services
2. Implement service startup functions
3. Add health checking with retries
4. Create progress indicators
5. Test with real service scenarios

**Success Criteria:**
- [ ] Script supports 3+ different services
- [ ] Services start automatically
- [ ] Health checking validates service readiness
- [ ] Failed services trigger retry logic
- [ ] User sees clear progress and status

**Solution:**
```bash
#!/bin/bash

# multi-service.sh - Multi-service application automation

set -e

# Configuration
PROJECT_NAME="$1"
SESSION_NAME="${PROJECT_NAME}-services"

# Service configuration (name:port:startup_command:health_check)
declare -A SERVICES
SERVICES[frontend]="3000:npm run dev:curl -s http://localhost:3000"
SERVICES[backend]="8000:npm run dev:curl -s http://localhost:8000/health"
SERVICES[database]="5432:docker-compose up -d:pg_isready -h localhost"

# Colors and progress
GREEN='\033[0;32m'
RED='\033[0;31m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'

# Progress indicator
show_progress() {
    local current=$1
    local total=$2
    local desc=$3

    local percent=$((current * 100 / total))
    local filled=$((percent / 5))
    local empty=$((20 - filled))

    printf "\r${BLUE}[%s%s] %d%% - %s${NC}" \
           "$(printf "%*s" $filled | tr ' ' '�')" \
           "$(printf "%*s" $empty | tr ' ' '�')" \
           "$percent" "$desc"
}

# Service startup with health check
start_service() {
    local service_name="$1"
    local service_info="${SERVICES[$service_name]}"

    IFS=':' read -r port startup_cmd health_check <<< "$service_info"

    echo ""
    echo -e "${BLUE}=� Starting $service_name (port: $port)...${NC}"

    # Start service in background
    case $service_name in
        "frontend"|"backend")
            tmux send-keys -t "$SESSION_NAME:$service_name" "cd $service_name" C-m
            tmux send-keys -t "$SESSION_NAME:$service_name" "$startup_cmd" C-m
            ;;
        "database")
            tmux send-keys -t "$SESSION_NAME:$service_name" "$startup_cmd" C-m
            ;;
    esac

    # Health check with retries
    local max_attempts=30
    local attempt=1

    while [ $attempt -le $max_attempts ]; do
        show_progress $attempt $max_attempts "Checking $service_name health"

        if eval "$health_check" >/dev/null 2>&1; then
            echo -e "\n${GREEN} $service_name is healthy!${NC}"
            return 0
        fi

        sleep 2
        ((attempt++))
    done

    echo -e "\n${RED}L $service_name failed to start after $max_attempts attempts${NC}"
    return 1
}

# Main setup
setup_multi_service() {
    echo -e "${BLUE}<�  Setting up multi-service environment for: $PROJECT_NAME${NC}"

    # Check if session exists
    if tmux has-session -t "$SESSION_NAME" 2>/dev/null; then
        echo -e "${YELLOW}�  Session already exists!${NC}"
        read -p "Replace existing session? (y/n): " -n 1 -r
        echo
        if [[ ! $REPLY =~ ^[Yy]$ ]]; then
            exit 0
        fi
        tmux kill-session -t "$SESSION_NAME"
    fi

    # Create session
    tmux new-session -d -s "$SESSION_NAME"

    # Create windows for each service
    for service in "${!SERVICES[@]}"; do
        tmux new-window -t "$SESSION_NAME" -n "$service"
        echo "Created window for $service"
    done

    # Add overview window
    tmux new-window -t "$SESSION_NAME" -n "overview"
    tmux send-keys -t "$SESSION_NAME:overview" "echo '=� Service Overview'" C-m
    tmux send-keys -t "$SESSION_NAME:overview" "echo 'Services: ${!SERVICES[*]}'" C-m

    # Start all services
    local failed_services=()
    local total_services=${#SERVICES[@]}
    local current_service=0

    for service in "${!SERVICES[@]}"; do
        ((current_service++))
        echo ""
        echo -e "${BLUE}[$current_service/$total_services] Processing $service...${NC}"

        if ! start_service "$service"; then
            failed_services+=("$service")
        fi
    done

    # Final status
    echo ""
    echo -e "${BLUE}=� Startup Summary:${NC}"

    if [ ${#failed_services[@]} -eq 0 ]; then
        echo -e "${GREEN} All services started successfully!${NC}"
    else
        echo -e "${YELLOW}�  Some services failed: ${failed_services[*]}${NC}"
    fi

    echo ""
    echo "= Session: $SESSION_NAME"
    echo "=� Windows: overview, ${!SERVICES[*]}"
    echo "< Access services:"

    for service in "${!SERVICES[@]}"; do
        local service_info="${SERVICES[$service]}"
        local port=$(echo "$service_info" | cut -d: -f1)
        echo "   $service: http://localhost:$port"
    done
}

# Main execution
if [ $# -ne 1 ]; then
    echo "Usage: $0 PROJECT_NAME"
    exit 1
fi

setup_multi_service

echo ""
read -p "Attach to session? (y/n): " -n 1 -r
echo
if [[ $REPLY =~ ^[Yy]$ ]]; then
    tmux attach -t "$SESSION_NAME"
fi
```

---

## Real-World Use Cases

### Use Case 1: Startup Onboarding Automation

**Scenario:** A rapidly growing startup needs to onboard new developers quickly with consistent development environments.

**Implementation:**
```bash
#!/bin/bash
# onboard-dev.sh - New developer onboarding automation

# Automated setup includes:
# - Complete development environment
# - Database seeding
# - Configuration files
# - Documentation access
# - Team communication setup

# Features:
# - Zero-configuration setup
# - Automatic dependency installation
# - Pre-configured IDE settings
# - Interactive onboarding checklist
```

**Benefit:** Reduces onboarding time from days to hours, ensures consistency across all developers.

---

### Use Case 2: Agency Client Project Templates

**Scenario:** Digital agency needs standardized environments for different client project types.

**Implementation:**
```bash
#!/bin/bash
# agency-project.sh - Agency project template system

# Supports multiple project types:
# - WordPress sites
# - Laravel applications
# - React SPAs
# - E-commerce platforms

# Each template includes:
# - Client-specific configuration
# - Staging/production deployment scripts
# - Backup procedures
# - Client reporting tools
```

**Benefit:** Consistent delivery across all client projects, reduced setup time, standardized workflows.

---

### Use Case 3: Emergency Production Response

**Scenario:** SaaS company needs rapid incident response with pre-configured debugging environments.

**Implementation:**
```bash
#!/bin/bash
# incident-response.sh - Production incident automation

# Auto-creates comprehensive debugging environment:
# - Real-time log monitoring
# - System resource tracking
# - Database query analysis
# - API endpoint testing
# - Team coordination workspace

# Includes automatic:
# - Alert escalation
# - Incident logging
# - Post-mortem collection
```

**Benefit:** Reduces incident resolution time by 60%, ensures thorough investigation, improves team coordination.

---

## P Pro Tips & Best Practices

### Tip 1: Always Include `set -e`

Start every script with `set -e` to exit immediately if any command fails. This prevents scripts from continuing in an inconsistent state.

```bash
#!/bin/bash
set -e  # Exit on any error

# Your script logic here
```

### Tip 2: Use Functions for Modularity

Break your script into logical functions. This makes code more readable, testable, and reusable.

```bash
#!/bin/bash

validate_dependencies() {
    # Dependency checking logic
}

create_session() {
    # Session creation logic
}

setup_windows() {
    # Window setup logic
}

main() {
    validate_dependencies
    create_session
    setup_windows
}

main "$@"
```

### Tip 3: Implement Colored Logging

Use colors to distinguish between different types of messages (info, success, warning, error).

```bash
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'

log_info() { echo -e "${BLUE}9  $1${NC}"; }
log_success() { echo -e "${GREEN} $1${NC}"; }
log_warning() { echo -e "${YELLOW}�  $1${NC}"; }
log_error() { echo -e "${RED}L $1${NC}"; }
```

### Tip 4: Validate Input Early

Check command-line arguments, required directories, and dependencies before making any changes.

```bash
# Validate arguments
if [ $# -lt 1 ]; then
    echo "Usage: $0 PROJECT_NAME"
    exit 1
fi

# Validate directories
if [ ! -d "src" ]; then
    log_error "src directory not found!"
    exit 1
fi

# Validate dependencies
if ! command -v tmux &> /dev/null; then
    log_error "tmux is not installed!"
    exit 1
fi
```

### Tip 5: Handle Existing Sessions Gracefully

Always check for existing sessions and provide options for handling conflicts.

```bash
if tmux has-session -t "$SESSION_NAME" 2>/dev/null; then
    log_warning "Session '$SESSION_NAME' already exists!"
    read -p "Kill existing session? (y/n): " -n 1 -r
    echo
    if [[ $REPLY =~ ^[Yy]$ ]]; then
        tmux kill-session -t "$SESSION_NAME"
    else
        log_info "Attach with: tmux attach -t $SESSION_NAME"
        exit 0
    fi
fi
```

### Tip 6: Add Progress Indicators

For long-running operations, show progress to keep users informed.

```bash
show_progress() {
    local current=$1
    local total=$2
    local desc=$3

    local percent=$((current * 100 / total))
    printf "\r[%d%%] %s" "$percent" "$desc"
}

# Usage
for i in {1..10}; do
    show_progress $i 10 "Processing item $i"
    sleep 1
done
echo ""
```

### Tip 7: Provide Clear Usage Instructions

Always include help text and clear instructions for using your script.

```bash
usage() {
    echo "Usage: $0 [OPTIONS] PROJECT_NAME"
    echo ""
    echo "OPTIONS:"
    echo "  -d, --detached    Create session but don't attach"
    echo "  -h, --help        Show this help message"
    echo ""
    echo "Examples:"
    echo "  $0 myproject"
    echo "  $0 --detached myproject"
    exit 1
}
```

**Best Practices:**

-  DO: Use `set -e` for error handling
-  DO: Break code into functions
-  DO: Use colored logging
-  DO: Validate input early
-  DO: Handle existing sessions gracefully
-  DO: Show progress for long operations
-  DO: Include clear usage instructions

- L DON'T: Skip error handling
- L DON'T: Write monolithic scripts
- L DON'T: Ignore user experience
- L DON'T: Assume success without validation
- L DON'T: Leave background processes running
- L DON'T: Forget cleanup procedures

---

## Common Pitfalls & Troubleshooting

### Pitfall 1: Scripts Fail Silently

**Symptom:** Script runs but doesn't create expected layout, with no error messages.

**Cause:** Missing `set -e` and proper error handling.

**Solution:**
```bash
#!/bin/bash
set -e  # Exit on any error

# Add error handling for specific commands
if ! tmux new-session -d -s "$SESSION_NAME"; then
    echo "Failed to create session"
    exit 1
fi
```

---

### Pitfall 2: Session Name Conflicts

**Symptom:** Script fails because session with same name already exists.

**Cause:** No conflict detection and handling.

**Solution:**
```bash
if tmux has-session -t "$SESSION_NAME" 2>/dev/null; then
    echo "Session already exists!"
    read -p "Kill and recreate? (y/n): " -n 1 -r
    echo
    if [[ $REPLY =~ ^[Yy]$ ]]; then
        tmux kill-session -t "$SESSION_NAME"
    else
        echo "Use different session name"
        exit 1
    fi
fi
```

---

### Pitfall 3: Commands Run Before Pane is Ready

**Symptom:** Commands sent to panes don't execute or appear in wrong order.

**Cause:** Not accounting for tmux's asynchronous nature.

**Solution:**
```bash
# Add small delays when needed
tmux send-keys -t "$SESSION_NAME:window.0" "cd /path/to/project" C-m
sleep 0.5  # Brief pause
tmux send-keys -t "$SESSION_NAME:window.0" "npm install" C-m
```

---

### Pitfall 4: Script Assumes Specific Directory Structure

**Symptom:** Script works on one machine but fails on another.

**Cause:** Hardcoded paths and assumptions about project structure.

**Solution:**
```bash
# Validate project structure
required_dirs=("src" "tests" "config")
for dir in "${required_dirs[@]}"; do
    if [ ! -d "$dir" ]; then
        echo "Required directory missing: $dir"
        exit 1
    fi
done
```

---

### Pitfall 5: No Cleanup on Script Failure

**Symptom:** Script fails and leaves partial tmux sessions or background processes.

**Cause:** No cleanup mechanism.

**Solution:**
```bash
#!/bin/bash

# Cleanup function
cleanup() {
    echo "Cleaning up..."
    # Kill background processes
    # Remove temporary files
    # Handle partial sessions
}

# Set up cleanup on exit
trap cleanup EXIT

# Your script logic here
```

---

## Quick Reference

| Script Pattern | Use Case | Key Features | Example Commands |
|----------------|----------|--------------|------------------|
| **Basic Setup** | Simple projects | Session creation, basic windows | `tmux new-session`, `tmux new-window` |
| **Multi-Service** | Microservices | Service startup, health checks | `tmux send-keys`, health check loops |
| **Parameterized** | Reusable templates | Argument parsing, multiple types | `getopts`, case statements |
| **Team Collaboration** | Group projects | Shared sessions, role-based setup | Session sharing, member coordination |
| **Emergency Response** | Production incidents | Rapid monitoring, escalation | Background monitoring, alerting |

| Essential Script Elements | Description | Example |
|--------------------------|-------------|---------|
| **Shebang & Error Handling** | Script header and failure behavior | `#!/bin/bash\nset -e` |
| **Dependency Checking** | Verify required tools | `command -v tmux || exit 1` |
| **Session Management** | Handle existing sessions | `tmux has-session -t name` |
| **Window Creation** | Build layout structure | `tmux new-window -n name` |
| **Command Execution** | Run commands in panes | `tmux send-keys -t target "cmd" C-m` |
| **User Interaction** | Get user input | `read -p "Prompt" response` |
| **Cleanup Procedures** | Handle script exit | `trap cleanup EXIT` |

---

## What's Next

In the next lesson, you'll learn:
- Advanced `send-keys` techniques for complex command sequences
- Timing and synchronization strategies
- Creating interactive tmux applications
- Building command pipelines across panes
- Implementing real-time data streaming in tmux

**Recommended Practice:**

Before moving to the next lesson, practice these tasks:
1. Build each of the 5 automation script examples
2. Create a custom script for your actual project
3. Test error handling scenarios
4. Add logging and progress indicators to your scripts
5. Practice session management and cleanup

**Additional Resources:**
- Bash Scripting Guide: https://www.gnu.org/software/bash/manual/
- tmux Scripting: `man tmux` and search for "send-keys"
- Process Management: Linux process management documentation
- Error Handling: Bash error handling best practices

---

**You've completed Lesson 7! You now have the skills to create powerful automation scripts that transform how you work with tmux.**
