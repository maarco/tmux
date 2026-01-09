# 27: Module 5 Exercises - Integration Patterns Capstone

**Module:** Module 5 - Integration Patterns & Professional Workflows
**Lesson Duration:** 60-90 minutes
**Skill Level:** Advanced

## Learning Objectives

By the end of this lesson, you will be able to:
- Combine multiple tmux integration patterns into comprehensive workflows
- Build complete DevOps command centers integrating all module concepts
- Design professional development and operations dashboards
- Implement real-world scenarios requiring advanced tmux orchestration
- Create production-ready monitoring and automation systems

## Overview

This capstone lesson brings together everything you've learned in Module 5. You'll tackle comprehensive exercises that integrate IDE workflows, Git automation, CI/CD monitoring, log aggregation, and container orchestration into unified, professional-grade tmux environments.

**Why This Matters:**
In real-world scenarios, you rarely use these patterns in isolation. A professional DevOps engineer might need to monitor CI/CD pipelines while watching container logs, track deployment status across environments, and maintain multiple development sessions simultaneously. These exercises prepare you for the complexity of production systems.

## Exercise Categories

This module includes exercises in five categories:

1. **Development Workflows**: Full-stack development environments
2. **Operations Dashboards**: Production monitoring and management
3. **DevOps Integration**: Complete CI/CD and deployment pipelines
4. **Troubleshooting Scenarios**: Real-world problem-solving exercises
5. **Capstone Project**: Comprehensive DevOps command center

## Comprehensive Exercises

### Exercise 1: Full-Stack Development Command Center
**Difficulty:** Hard
**Estimated Time:** 45 minutes
**Concepts:** IDE Integration, Git Workflows, Log Monitoring

**Scenario:**
You're developing a full-stack web application with React frontend, Node.js backend, and PostgreSQL database. Create a comprehensive development environment that monitors all components, tracks Git changes, and provides instant feedback.

**Requirements:**

**Technical Specifications:**
- Monitor frontend dev server with hot reload
- Track backend API server logs with error highlighting
- Monitor database logs and queries
- Display Git status with uncommitted changes
- Show running tests with real-time results
- Track resource usage (CPU/Memory) for all services

**Dashboard Layout:**
```
Window 1: Development Overview

 Frontend Server   Backend Server
 (port 3000)       (port 8080)
$
 Database Logs     Test Runner


Window 2: Git Workflow

 Git Status        Recent Commits
$
 File Changes      Branch Info


Window 3: Error Monitoring

 Frontend Errors   Backend Errors
$
 Database Errors   Test Failures

```

**Solution Template:**
```bash
#!/bin/bash
# fullstack-dev-environment.sh - Complete development command center

PROJECT_ROOT="/path/to/your/project"
FRONTEND_DIR="$PROJECT_ROOT/frontend"
BACKEND_DIR="$PROJECT_ROOT/backend"

# Create development session
tmux new-session -d -s "fullstack-dev" -c "$PROJECT_ROOT"

# Window 1: Development Overview
tmux new-window -t "fullstack-dev" -n "dev-overview" -c "$PROJECT_ROOT"

# Frontend dev server (top-left)
tmux send-keys -t "fullstack-dev:dev-overview" "echo '<� Frontend Development Server'" C-m
tmux send-keys -t "fullstack-dev:dev-overview" "cd $FRONTEND_DIR && npm run dev" C-m
tmux split-window -h -c "$BACKEND_DIR"

# Backend server (top-right)
tmux send-keys -t "fullstack-dev:dev-overview.1" "echo '� Backend API Server'" C-m
tmux send-keys -t "fullstack-dev:dev-overview.1" "npm run dev | grep --line-buffered -E '(ERROR|WARN|INFO)' --color=always" C-m
tmux split-window -v -c "$PROJECT_ROOT"

# Test runner (bottom-right)
tmux send-keys -t "fullstack-dev:dev-overview.2" "echo '>� Test Runner'" C-m
tmux send-keys -t "fullstack-dev:dev-overview.2" "npm run test:watch 2>&1 | grep --line-buffered -E '(PASS|FAIL)' --color=always" C-m
tmux select-pane -t 0
tmux split-window -v -c "$PROJECT_ROOT"

# Database logs (bottom-left)
tmux send-keys -t "fullstack-dev:dev-overview.3" "echo '=� Database Logs'" C-m
tmux send-keys -t "fullstack-dev:dev-overview.3" "tail -f /var/log/postgresql/postgresql.log 2>/dev/null | grep --line-buffered -E '(ERROR|FATAL)' --color=always || echo 'Database logs not available'" C-m

# Window 2: Git Workflow
tmux new-window -t "fullstack-dev" -n "git-workflow" -c "$PROJECT_ROOT"

# Git status (top-left)
tmux send-keys -t "fullstack-dev:git-workflow" "echo '=� Git Status'" C-m
tmux send-keys -t "fullstack-dev:git-workflow" "watch -n 5 'git status -sb; echo; echo \"Uncommitted changes:\"; git diff --stat'" C-m
tmux split-window -h -c "$PROJECT_ROOT"

# Recent commits (top-right)
tmux send-keys -t "fullstack-dev:git-workflow.1" "echo '=� Recent Commits'" C-m
tmux send-keys -t "fullstack-dev:git-workflow.1" "watch -n 10 'git log --oneline --graph --decorate -10'" C-m
tmux split-window -v -c "$PROJECT_ROOT"

# Branch info (bottom-right)
tmux send-keys -t "fullstack-dev:git-workflow.2" "echo '<? Branch Information'" C-m
tmux send-keys -t "fullstack-dev:git-workflow.2" "watch -n 15 'git branch -vv; echo; git remote -v'" C-m
tmux select-pane -t 0
tmux split-window -v -c "$PROJECT_ROOT"

# File changes (bottom-left)
tmux send-keys -t "fullstack-dev:git-workflow.3" "echo '=� File Changes'" C-m
tmux send-keys -t "fullstack-dev:git-workflow.3" "watch -n 5 'git diff --name-status'" C-m

# Window 3: Error Monitoring
tmux new-window -t "fullstack-dev" -n "error-monitoring" -c "$PROJECT_ROOT"

# Frontend errors (top-left)
tmux send-keys -t "fullstack-dev:error-monitoring" "echo '=� Frontend Errors'" C-m
tmux send-keys -t "fullstack-dev:error-monitoring" "tail -f $FRONTEND_DIR/logs/error.log 2>/dev/null | grep --line-buffered 'ERROR' --color=always || echo 'No frontend error log'" C-m
tmux split-window -h -c "$PROJECT_ROOT"

# Backend errors (top-right)
tmux send-keys -t "fullstack-dev:error-monitoring.1" "echo '� Backend Errors'" C-m
tmux send-keys -t "fullstack-dev:error-monitoring.1" "tail -f $BACKEND_DIR/logs/error.log 2>/dev/null | grep --line-buffered 'ERROR' --color=always || echo 'No backend error log'" C-m
tmux split-window -v -c "$PROJECT_ROOT"

# Test failures (bottom-right)
tmux send-keys -t "fullstack-dev:error-monitoring.2" "echo 'L Test Failures'" C-m
tmux send-keys -t "fullstack-dev:error-monitoring.2" "tail -f $PROJECT_ROOT/test-results.log 2>/dev/null | grep --line-buffered 'FAIL' --color=always || echo 'No test failures'" C-m
tmux select-pane -t 0
tmux split-window -v -c "$PROJECT_ROOT"

# Database errors (bottom-left)
tmux send-keys -t "fullstack-dev:error-monitoring.3" "echo '=� Database Errors'" C-m
tmux send-keys -t "fullstack-dev:error-monitoring.3" "tail -f /var/log/postgresql/postgresql.log 2>/dev/null | grep --line-buffered -E '(ERROR|FATAL)' --color=always || echo 'No database errors'" C-m

# Attach to development session
tmux attach-session -t "fullstack-dev"
```

**Success Criteria:**
- [ ] All services (frontend, backend, database) running in separate panes
- [ ] Git workflow tracking uncommitted changes and branch status
- [ ] Error monitoring aggregating errors from all components
- [ ] Test runner providing real-time feedback
- [ ] Resource monitoring showing CPU/Memory usage
- [ ] Color-coded log output for easy visual scanning

**Extension Challenges:**
1. Add hot reload indicator showing when files are recompiled
2. Implement automatic test running on file changes
3. Add performance monitoring showing API response times
4. Create automated commit reminders for long-running sessions
5. Integrate linting results into error monitoring

---

### Exercise 2: Production Operations Dashboard
**Difficulty:** Expert
**Estimated Time:** 60 minutes
**Concepts:** CI/CD Monitoring, Log Aggregation, Container Orchestration

**Scenario:**
You're responsible for a production microservices application deployed on Kubernetes. Create a comprehensive operations dashboard that monitors deployments, aggregates logs, tracks CI/CD pipelines, and provides automated recovery capabilities.

**Requirements:**

**Technical Specifications:**
- Monitor 5+ microservices across 3 namespaces (dev, staging, production)
- Aggregate logs from all services with intelligent filtering
- Track GitHub Actions/Jenkins CI/CD pipeline status
- Monitor Kubernetes pod health and resource usage
- Provide deployment history and rollback capabilities
- Implement automated alerting for critical issues

**Dashboard Layout:**
```
Window 1: Cluster Overview

 Production Pods   Staging Pods
$
 Dev Pods          Cluster Metrics


Window 2: Service Logs

 API Gateway       User Service
$
 Payment Service   Notification Service


Window 3: CI/CD Pipeline

 Active Builds     Deploy Status
$
 Test Results      Pipeline History


Window 4: Health & Alerts

 Service Health    Alert Dashboard
$
 Auto-Recovery     System Events

```

**Solution Template:**
```bash
#!/bin/bash
# production-ops-dashboard.sh - Complete operations command center

NAMESPACES=("production" "staging" "development")
SERVICES=("api-gateway" "user-service" "payment-service" "notification-service" "order-service")

# Create operations dashboard session
tmux new-session -d -s "ops-dashboard"

# Window 1: Cluster Overview
tmux new-window -t "ops-dashboard" -n "cluster-overview"
tmux send-keys -t "ops-dashboard:cluster-overview" "echo '8 Kubernetes Cluster Overview'" C-m

# Production pods (top-left)
tmux send-keys -t "ops-dashboard:cluster-overview" "echo '<� Production Pods'; watch -n 10 'kubectl get pods -n production'" C-m
tmux split-window -h

# Staging pods (top-right)
tmux send-keys -t "ops-dashboard:cluster-overview.1" "echo '>� Staging Pods'; watch -n 10 'kubectl get pods -n staging'" C-m
tmux split-window -v

# Cluster metrics (bottom-right)
tmux send-keys -t "ops-dashboard:cluster-overview.2" "echo '=� Cluster Metrics'; watch -n 15 'kubectl top nodes; echo; kubectl top pods --all-namespaces | head -10'" C-m
tmux select-pane -t 0
tmux split-window -v

# Dev pods (bottom-left)
tmux send-keys -t "ops-dashboard:cluster-overview.3" "echo '=� Development Pods'; watch -n 10 'kubectl get pods -n development'" C-m

# Window 2: Service Logs
tmux new-window -t "ops-dashboard" -n "service-logs"
tmux send-keys -t "ops-dashboard:service-logs" "echo '=� Microservice Logs'" C-m

# Get pods for each service
for i in "${!SERVICES[@]}"; do
    service="${SERVICES[$i]}"

    # Find pod for this service in production
    pod=$(kubectl get pods -n production -l app="$service" -o custom-columns=NAME:.metadata.name --no-headers 2>/dev/null | head -1)

    if [ -z "$pod" ]; then
        continue
    fi

    if [ $i -eq 0 ]; then
        # API Gateway (top-left)
        tmux send-keys -t "ops-dashboard:service-logs" "echo '< API Gateway'; kubectl logs -f -n production $pod 2>&1 | grep --line-buffered -E '(ERROR|WARN)' --color=always" C-m
        tmux split-window -h
    elif [ $i -eq 1 ]; then
        # User Service (top-right)
        tmux send-keys -t "ops-dashboard:service-logs.1" "echo '=d User Service'; kubectl logs -f -n production $pod 2>&1 | grep --line-buffered -E '(ERROR|WARN)' --color=always" C-m
        tmux split-window -v
    elif [ $i -eq 2 ]; then
        # Payment Service (bottom-right)
        tmux send-keys -t "ops-dashboard:service-logs.2" "echo '=� Payment Service'; kubectl logs -f -n production $pod 2>&1 | grep --line-buffered -E '(ERROR|WARN)' --color=always" C-m
        tmux select-pane -t 0
        tmux split-window -v
    elif [ $i -eq 3 ]; then
        # Notification Service (bottom-left)
        tmux send-keys -t "ops-dashboard:service-logs.3" "echo '=� Notification Service'; kubectl logs -f -n production $pod 2>&1 | grep --line-buffered -E '(ERROR|WARN)' --color=always" C-m
        break
    fi
done

# Window 3: CI/CD Pipeline
tmux new-window -t "ops-dashboard" -n "cicd-pipeline"
tmux send-keys -t "ops-dashboard:cicd-pipeline" "echo '=� CI/CD Pipeline Monitoring'" C-m

# Active builds (top-left)
tmux send-keys -t "ops-dashboard:cicd-pipeline" "echo '=( Active Builds'; watch -n 20 'gh run list --repo owner/repo --limit 5 --json status,conclusion,workflowName --template \"{{range .}}{{.workflowName}}: {{.status}}/{{.conclusion}}{{\\n}}{{end}}\" 2>/dev/null || echo \"GitHub CLI not configured\"'" C-m
tmux split-window -h

# Deploy status (top-right)
tmux send-keys -t "ops-dashboard:cicd-pipeline.1" "echo '=� Deployment Status'; watch -n 15 'for ns in production staging development; do echo \"=== \$ns ===\"; kubectl get deployments -n \$ns 2>/dev/null; echo; done'" C-m
tmux split-window -v

# Pipeline history (bottom-right)
tmux send-keys -t "ops-dashboard:cicd-pipeline.2" "echo '=� Pipeline History'; watch -n 30 'gh run list --repo owner/repo --limit 10 2>/dev/null || echo \"No pipeline history\"'" C-m
tmux select-pane -t 0
tmux split-window -v

# Test results (bottom-left)
tmux send-keys -t "ops-dashboard:cicd-pipeline.3" "echo '>� Test Results'; watch -n 20 'gh run list --repo owner/repo --workflow tests.yml --limit 5 2>/dev/null || echo \"No test results\"'" C-m

# Window 4: Health & Alerts
tmux new-window -t "ops-dashboard" -n "health-alerts"
tmux send-keys -t "ops-dashboard:health-alerts" "echo '<� Health Monitoring & Alerts'" C-m

# Create health monitoring script
cat > /tmp/ops_health_monitor.sh << 'EOF'
#!/bin/bash
# Operations health monitoring

ALERT_LOG="/tmp/ops_alerts.log"

check_service_health() {
    local namespace=$1
    local service=$2

    # Get pod for service
    pod=$(kubectl get pods -n "$namespace" -l app="$service" -o custom-columns=NAME:.metadata.name --no-headers 2>/dev/null | head -1)

    if [ -z "$pod" ]; then
        echo "� No pod found for $service in $namespace"
        return 1
    fi

    # Check pod phase
    phase=$(kubectl get pod "$pod" -n "$namespace" -o jsonpath='{.status.phase}' 2>/dev/null)

    if [ "$phase" != "Running" ]; then
        echo "=� $service ($namespace) is NOT running: $phase" | tee -a "$ALERT_LOG"
        return 1
    fi

    # Check readiness
    ready=$(kubectl get pod "$pod" -n "$namespace" -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}' 2>/dev/null)

    if [ "$ready" != "True" ]; then
        echo "� $service ($namespace) is not ready" | tee -a "$ALERT_LOG"
        return 1
    fi

    echo " $service ($namespace) is healthy"
    return 0
}

monitor_health() {
    while true; do
        clear
        echo "<� Service Health Report - $(date)"
        echo "=========================================="
        echo ""

        for service in api-gateway user-service payment-service notification-service order-service; do
            check_service_health "production" "$service"
        done

        echo ""
        echo "=========================================="
        echo "Next check in 30 seconds..."

        sleep 30
    done
}

monitor_health
EOF

chmod +x /tmp/ops_health_monitor.sh

# Service health (top-left)
tmux send-keys -t "ops-dashboard:health-alerts" "/tmp/ops_health_monitor.sh" C-m
tmux split-window -h

# Alert dashboard (top-right)
tmux send-keys -t "ops-dashboard:health-alerts.1" "echo '=� Alert Dashboard'; tail -f /tmp/ops_alerts.log | grep --line-buffered -E '(=�|�)' --color=always" C-m
tmux split-window -v

# System events (bottom-right)
tmux send-keys -t "ops-dashboard:health-alerts.2" "echo '� System Events'; kubectl get events --all-namespaces --watch | grep --line-buffered -E '(Warning|Error)' --color=always" C-m
tmux select-pane -t 0
tmux split-window -v

# Auto-recovery (bottom-left)
tmux send-keys -t "ops-dashboard:health-alerts.3" "echo '> Auto-Recovery Status'; watch -n 60 'echo \"Recovery actions: \$(grep -c \"Deleting pod\" /tmp/ops_alerts.log 2>/dev/null || echo 0)\"; echo \"Active alerts: \$(tail -20 /tmp/ops_alerts.log 2>/dev/null | grep -c \"=�\" || echo 0)\"'" C-m

# Attach to operations dashboard
tmux attach-session -t "ops-dashboard"
```

**Success Criteria:**
- [ ] All microservices monitored across 3 environments
- [ ] Real-time log aggregation with intelligent filtering
- [ ] CI/CD pipeline status visible and updating
- [ ] Pod health monitoring with automated checks
- [ ] Alert system tracking and logging critical issues
- [ ] Resource usage metrics for cluster nodes and pods

**Extension Challenges:**
1. Add deployment rollback automation on failure detection
2. Implement performance regression detection across deployments
3. Create automated scaling triggers based on resource usage
4. Add security scanning results to CI/CD monitoring
5. Integrate with external alerting systems (Slack, PagerDuty)

---

### Exercise 3: DevOps Integration Pipeline
**Difficulty:** Expert
**Estimated Time:** 75 minutes
**Concepts:** Full Module 5 Integration

**Scenario:**
Create a complete DevOps workflow that integrates development, CI/CD, deployment, and operations in a single tmux environment. This should support the entire software delivery lifecycle from code commit to production deployment.

**Requirements:**

**Technical Specifications:**
- Development environment with IDE integration
- Git workflow automation with pre-commit hooks
- CI/CD pipeline monitoring (GitHub Actions/Jenkins)
- Multi-environment deployment tracking
- Container orchestration (Docker/Kubernetes)
- Comprehensive log aggregation
- Automated testing and quality gates
- Production monitoring and alerting

**Dashboard Layout:**
```
Window 1: Development
- Code editing integration
- Git status and changes
- Local testing
- Linting and formatting

Window 2: Build & Test
- CI/CD pipeline status
- Test results and coverage
- Code quality metrics
- Security scanning

Window 3: Deployment
- Staging deployment
- Production deployment
- Deployment health checks
- Rollback capabilities

Window 4: Operations
- Production monitoring
- Log aggregation
- Alert dashboard
- System health

Window 5: Analytics
- Performance metrics
- Error rates
- User analytics
- Resource usage
```

**Solution Template:**
```bash
#!/bin/bash
# devops-integration-pipeline.sh - Complete DevOps workflow

PROJECT_ROOT="/path/to/project"
REPO_OWNER="your-org"
REPO_NAME="your-repo"

# Create DevOps integration session
tmux new-session -d -s "devops-pipeline" -c "$PROJECT_ROOT"

# Window 1: Development
tmux new-window -t "devops-pipeline" -n "development" -c "$PROJECT_ROOT"

# Git status with auto-refresh (top-left)
tmux send-keys -t "devops-pipeline:development" "echo '=� Git Workflow Dashboard'" C-m
tmux send-keys -t "devops-pipeline:development" "watch -n 5 'git status -sb; echo; echo \"Modified files:\"; git diff --name-status; echo; echo \"Recent commits:\"; git log --oneline -5'" C-m
tmux split-window -h -c "$PROJECT_ROOT"

# Pre-commit hook status (top-right)
tmux send-keys -t "devops-pipeline:development.1" "echo '=
 Code Quality Checks'" C-m
tmux send-keys -t "devops-pipeline:development.1" "watch -n 10 'echo \"Linting:\"; npm run lint --silent 2>&1 | tail -10; echo; echo \"Tests:\"; npm run test --silent 2>&1 | grep -E \"(PASS|FAIL)\" | tail -5'" C-m
tmux split-window -v -c "$PROJECT_ROOT"

# Local test runner (bottom-right)
tmux send-keys -t "devops-pipeline:development.2" "echo '>� Local Test Runner'" C-m
tmux send-keys -t "devops-pipeline:development.2" "npm run test:watch 2>&1 | grep --line-buffered -E '(PASS|FAIL|Test Suites)' --color=always" C-m
tmux select-pane -t 0
tmux split-window -v -c "$PROJECT_ROOT"

# File changes watcher (bottom-left)
tmux send-keys -t "devops-pipeline:development.3" "echo '=@ File Change Monitor'; watch -n 3 'echo \"Last modified:\"; find . -name \"*.js\" -o -name \"*.ts\" -type f -mmin -60 | head -10'" C-m

# Window 2: Build & Test
tmux new-window -t "devops-pipeline" -n "build-test"

# CI/CD pipeline status (top-left)
tmux send-keys -t "devops-pipeline:build-test" "echo '=� CI/CD Pipeline Status'" C-m
tmux send-keys -t "devops-pipeline:build-test" "watch -n 20 'gh run list --repo $REPO_OWNER/$REPO_NAME --limit 10 --json status,conclusion,workflowName,createdAt --template \"{{range .}}{{.createdAt}}: {{.workflowName}} - {{.status}}/{{.conclusion}}{{\\n}}{{end}}\" 2>/dev/null || echo \"GitHub CLI not configured\"'" C-m
tmux split-window -h

# Test results (top-right)
tmux send-keys -t "devops-pipeline:build-test.1" "echo '=� Test Results & Coverage'" C-m
tmux send-keys -t "devops-pipeline:build-test.1" "watch -n 30 'gh run list --repo $REPO_OWNER/$REPO_NAME --workflow tests.yml --limit 5 2>/dev/null | head -10 || echo \"No test results\"'" C-m
tmux split-window -v

# Security scanning (bottom-right)
tmux send-keys -t "devops-pipeline:build-test.2" "echo '= Security Scanning'" C-m
tmux send-keys -t "devops-pipeline:build-test.2" "watch -n 60 'npm audit 2>&1 | grep -E \"(vulnerabilities|Severity)\" | head -10'" C-m
tmux select-pane -t 0
tmux split-window -v

# Code quality metrics (bottom-left)
tmux send-keys -t "devops-pipeline:build-test.3" "echo '=� Code Quality Metrics'; watch -n 45 'echo \"Lines of code:\"; find . -name \"*.js\" -o -name \"*.ts\" | xargs wc -l 2>/dev/null | tail -1; echo; echo \"Test coverage:\"; npm run test:coverage --silent 2>&1 | grep \"Statements\" || echo \"No coverage data\"'" C-m

# Window 3: Deployment
tmux new-window -t "devops-pipeline" -n "deployment"

# Staging deployment (top-left)
tmux send-keys -t "devops-pipeline:deployment" "echo '>� Staging Deployment'" C-m
tmux send-keys -t "devops-pipeline:deployment" "watch -n 15 'kubectl get deployments -n staging 2>/dev/null || echo \"No staging deployments\"'" C-m
tmux split-window -h

# Production deployment (top-right)
tmux send-keys -t "devops-pipeline:deployment.1" "echo '<� Production Deployment'" C-m
tmux send-keys -t "devops-pipeline:deployment.1" "watch -n 15 'kubectl get deployments -n production 2>/dev/null || echo \"No production deployments\"'" C-m
tmux split-window -v

# Deployment health (bottom-right)
tmux send-keys -t "devops-pipeline:deployment.2" "echo '<� Deployment Health'" C-m
tmux send-keys -t "devops-pipeline:deployment.2" "watch -n 20 'kubectl get pods --all-namespaces | grep -v Running | grep -v Completed || echo \"All pods healthy\"'" C-m
tmux select-pane -t 0
tmux split-window -v

# Rollback capabilities (bottom-left)
tmux send-keys -t "devops-pipeline:deployment.3" "echo '= Rollback Status'; watch -n 30 'kubectl rollout history deployment --all-namespaces 2>/dev/null | head -20 || echo \"No rollout history\"'" C-m

# Window 4: Operations
tmux new-window -t "devops-pipeline" -n "operations"

# Production monitoring (top-left)
tmux send-keys -t "devops-pipeline:operations" "echo '=� Production Monitoring'" C-m
tmux send-keys -t "devops-pipeline:operations" "kubectl logs -f deployment/api-gateway -n production 2>&1 | grep --line-buffered -E '(ERROR|CRITICAL|WARN)' --color=always || echo 'No production logs'" C-m
tmux split-window -h

# Alert dashboard (top-right)
tmux send-keys -t "devops-pipeline:operations.1" "echo '=� Alert Dashboard'; tail -f /tmp/ops_alerts.log 2>/dev/null | grep --line-buffered -E '(ERROR|CRITICAL)' --color=always || echo 'No alerts'" C-m
tmux split-window -v

# System health (bottom-right)
tmux send-keys -t "devops-pipeline:operations.2" "echo '=� System Health'; watch -n 30 'kubectl top nodes 2>/dev/null; echo; kubectl get nodes 2>/dev/null || echo \"Cluster not available\"'" C-m
tmux select-pane -t 0
tmux split-window -v

# Log aggregation (bottom-left)
tmux send-keys -t "devops-pipeline:operations.3" "echo '=� Aggregated Logs'; kubectl logs -f -l tier=backend -n production --all-containers=true 2>&1 | grep --line-buffered 'ERROR' --color=always || echo 'No backend logs'" C-m

# Window 5: Analytics
tmux new-window -t "devops-pipeline" -n "analytics"

# Performance metrics (top-left)
tmux send-keys -t "devops-pipeline:analytics" "echo '� Performance Metrics'" C-m
tmux send-keys -t "devops-pipeline:analytics" "watch -n 30 'kubectl top pods -n production 2>/dev/null | head -10 || echo \"No metrics available\"'" C-m
tmux split-window -h

# Error rates (top-right)
tmux send-keys -t "devops-pipeline:analytics.1" "echo '=� Error Rates'; watch -n 45 'kubectl logs --tail=100 -n production deployment/api-gateway 2>&1 | grep -c \"ERROR\" || echo 0'" C-m
tmux split-window -v

# Resource usage (bottom-right)
tmux send-keys -t "devops-pipeline:analytics.2" "echo '=� Resource Usage'; watch -n 60 'kubectl top pods --all-namespaces 2>/dev/null | sort -k3 -rn | head -10 || echo \"No resource data\"'" C-m
tmux select-pane -t 0
tmux split-window -v

# Deployment frequency (bottom-left)
tmux send-keys -t "devops-pipeline:analytics.3" "echo '=� Deployment Frequency'; watch -n 120 'echo \"Deployments today:\"; kubectl get events --all-namespaces --field-selector reason=ScalingReplicaSet | grep -c \"\$(date +%Y-%m-%d)\" 2>/dev/null || echo 0'" C-m

# Attach to DevOps pipeline session
tmux attach-session -t "devops-pipeline"
```

**Success Criteria:**
- [ ] Complete development environment with Git integration
- [ ] CI/CD pipeline monitoring with build and test status
- [ ] Multi-environment deployment tracking
- [ ] Production monitoring with log aggregation
- [ ] Analytics dashboard showing key metrics
- [ ] All windows updating automatically with appropriate intervals

**Extension Challenges:**
1. Add automated deployment triggers based on CI/CD success
2. Implement blue-green deployment visualization
3. Create custom metrics aggregation from application logs
4. Add A/B testing deployment monitoring
5. Integrate feature flag management into deployment tracking

---

### Exercise 4: Troubleshooting Scenarios
**Difficulty:** Varied
**Estimated Time:** 30-60 minutes
**Concepts:** Problem Solving, Debugging, Operations

These scenarios test your ability to diagnose and resolve real-world issues using tmux dashboards.

#### Scenario A: Production Incident Response
**Difficulty:** Hard

**Situation:**
At 2:00 AM, you receive a PagerDuty alert: "High error rate detected in production API service." You need to quickly diagnose the issue, identify the root cause, and implement a fix or rollback.

**Your Task:**
Create a tmux session that helps you:
1. Identify which service is causing errors
2. Analyze error logs to find root cause
3. Check recent deployments that might have caused the issue
4. Monitor system resources for capacity issues
5. Prepare rollback commands if needed

**Time Limit:** 15 minutes to diagnose and create action plan

#### Scenario B: Deployment Failure Investigation
**Difficulty:** Medium

**Situation:**
A deployment to staging failed, and you need to understand why. The CI/CD pipeline shows "deployment failed" but no detailed information.

**Your Task:**
Build a debugging dashboard that:
1. Shows the failed deployment logs
2. Compares staging environment with production
3. Displays pod/container status and events
4. Shows resource availability
5. Tracks deployment configuration differences

**Time Limit:** 20 minutes to identify root cause

#### Scenario C: Performance Degradation Analysis
**Difficulty:** Hard

**Situation:**
Users are reporting slow response times. Application logs show increased latency but no errors. You need to identify the bottleneck.

**Your Task:**
Create a performance analysis dashboard showing:
1. API response times across all endpoints
2. Database query performance
3. Container resource usage (CPU/Memory)
4. Network latency between services
5. Cache hit rates and queue depths

**Time Limit:** 25 minutes to isolate performance bottleneck

---

## Capstone Project: Complete DevOps Command Center

**Difficulty:** Expert
**Estimated Time:** 2-3 hours
**All Module 5 Concepts Integrated**

### Project Overview

Build a comprehensive DevOps command center that integrates all concepts from Module 5 into a production-ready monitoring and management system.

### Requirements

**System Architecture:**
- Multi-environment support (dev, staging, production)
- Microservices architecture (5+ services)
- Container orchestration (Kubernetes or Docker Swarm)
- CI/CD integration (GitHub Actions, Jenkins, or GitLab CI)
- Centralized logging and monitoring

**Dashboard Windows (Minimum 8):**

1. **Development Environment**
   - IDE integration (VSCode/Neovim)
   - Git workflow tracking
   - Local testing and linting
   - File change monitoring

2. **CI/CD Pipeline**
   - Build status across all branches
   - Test results and coverage
   - Security scanning results
   - Deployment pipeline status

3. **Production Cluster Overview**
   - Pod/container status
   - Node health and resources
   - Namespace overview
   - Critical alerts

4. **Service Logs**
   - Aggregated logs from all microservices
   - Error highlighting and filtering
   - Request tracing
   - Performance metrics

5. **Deployment Management**
   - Multi-environment deployment status
   - Version comparison
   - Rollback capabilities
   - Deployment history

6. **Health Monitoring**
   - Service health checks
   - Automated recovery status
   - Alert dashboard
   - System events

7. **Performance Analytics**
   - Response time metrics
   - Resource usage trends
   - Error rate tracking
   - Traffic patterns

8. **Security & Compliance**
   - Vulnerability scanning
   - Access logs
   - Compliance checks
   - Security events

### Implementation Guidelines

**Phase 1: Foundation (30 minutes)**
- Set up basic tmux session structure
- Create window layouts
- Implement basic monitoring commands

**Phase 2: Integration (45 minutes)**
- Connect to real services and APIs
- Implement log aggregation
- Add CI/CD pipeline monitoring
- Configure health checks

**Phase 3: Automation (30 minutes)**
- Add automated recovery scripts
- Implement alert systems
- Create deployment automation
- Configure refresh intervals

**Phase 4: Polish (30 minutes)**
- Add color coding and visual indicators
- Optimize pane sizes and layouts
- Test all monitoring functions
- Document usage and commands

### Evaluation Criteria

**Functionality (40%):**
- [ ] All required windows implemented
- [ ] Real-time updates working correctly
- [ ] Integration with actual services functional
- [ ] Automated recovery functioning
- [ ] Alert system operational

**Professional Quality (30%):**
- [ ] Clean, organized layout
- [ ] Appropriate color coding
- [ ] Efficient resource usage
- [ ] Error handling implemented
- [ ] Documentation provided

**Advanced Features (20%):**
- [ ] Custom automation scripts
- [ ] Intelligent filtering
- [ ] Performance optimization
- [ ] Security considerations
- [ ] Extensibility built-in

**User Experience (10%):**
- [ ] Easy to navigate
- [ ] Clear visual hierarchy
- [ ] Intuitive pane organization
- [ ] Helpful status indicators
- [ ] Quick access to common tasks

### Bonus Challenges

1. **Multi-Cluster Support**: Extend to monitor multiple Kubernetes clusters
2. **Custom Metrics**: Implement application-specific metrics tracking
3. **Incident Playbooks**: Create automated incident response workflows
4. **Cost Tracking**: Add cloud resource cost monitoring
5. **Compliance Dashboard**: Implement regulatory compliance monitoring

## Additional Practice Resources

### Recommended Projects

1. **Personal Development Environment**
   - Create your ideal development setup
   - Customize for your tech stack
   - Optimize for your workflow

2. **Open Source Contribution Dashboard**
   - Monitor multiple repositories
   - Track PRs and issues
   - Automate contribution workflows

3. **Home Lab Monitoring**
   - Monitor home server/NAS
   - Track media servers
   - Manage home automation

4. **Learning Environment**
   - Create study sessions for courses
   - Monitor learning progress
   - Track practice exercises

### Community Challenges

Share your solutions and get feedback:
- GitHub Discussions for this course
- r/tmux subreddit
- DevOps Discord communities
- Twitter #tmux hashtag

## Certification Challenge

### Module 5 Mastery Assessment

**Time Limit:** 90 minutes
**Passing Score:** 80%

**Task:**
Build a production-ready DevOps command center from scratch that meets all requirements in the Capstone Project specification.

**Submission Requirements:**
1. Complete tmux session script
2. Screenshots of all dashboard windows
3. Documentation explaining your design choices
4. Video walkthrough (5-10 minutes)

## What's Next

Congratulations on completing Module 5! You've mastered:
-  IDE integration and development workflows
-  Git automation and optimization
-  CI/CD pipeline monitoring
-  Log aggregation and analysis
-  Container orchestration
-  Complete DevOps integration

**Continue Your Journey:**
- Take on the Module 5 Certification Challenge
- Share your custom dashboards with the community
- Explore advanced tmux plugins and extensions
- Build your own tmux configuration framework
- Mentor others in tmux mastery

**Final Project Ideas:**
1. Multi-cloud monitoring dashboard
2. Machine learning pipeline orchestration
3. Gaming server management system
4. Content creator production environment
5. Educational live-coding setup

---

*You've completed the most advanced tmux training available. You're now equipped to build world-class development and operations environments. Keep building, keep optimizing, and keep sharing your knowledge with the community!*
