# 24: CI/CD Pipeline Monitoring

**Module:** Module 5 - Integration Patterns & Professional Workflows
**Lesson Duration:** 25-30 minutes
**Skill Level:** Advanced

## Learning Objectives

By the end of this lesson, you will be able to:
- Build real-time CI/CD pipeline monitoring dashboards with tmux
- Monitor GitHub Actions, Jenkins, and GitLab CI pipelines simultaneously
- Create automated deployment tracking and rollback systems
- Implement webhook-based pipeline status notifications
- Design multi-environment deployment monitoring layouts

## Overview

This lesson transforms your tmux setup into a comprehensive CI/CD monitoring command center. You'll learn to track multiple pipelines, monitor deployments across environments, and create automated alerting systems that keep you informed of your application's health and deployment status.

**Why This Matters:**
In modern DevOps workflows, visibility into your CI/CD pipelines is crucial for fast, reliable deployments. When you can see pipeline failures, deployment progress, and system health in real-time, you can respond to issues instantly and maintain high deployment velocity. Tmux provides the perfect platform for building comprehensive monitoring dashboards that replace multiple browser tabs and tools.

## Core Concepts

### Pipeline State Management
CI/CD pipelines have distinct states that can be monitored and tracked:
- **Pending**: Jobs waiting to start
- **Running**: Jobs in progress
- **Success**: Completed successfully
- **Failure**: Failed and needs attention
- **Cancelled**: Manually or automatically stopped

### Real-Time Data Collection
Monitoring requires continuous data collection from various sources:
- **API Polling**: Periodic requests to CI/CD endpoints
- **Webhook Integration**: Real-time notifications from CI systems
- **Log Parsing**: Processing build and deployment logs
- **Health Checks**: Monitoring service availability

### Dashboard Layout Patterns
Effective monitoring layouts follow information hierarchy principles:
- **Critical Information**: Pipeline status, active failures
- **Contextual Data**: Build history, deployment logs
- **Reference Information**: Environment status, service health

## Command Reference

### CI/CD API Monitoring Tools

**GitHub CLI:**
```bash
gh run list --repo owner/repo --limit 10
gh run view --repo owner/repo <run-id>
gh api repos/owner/repo/actions/runs
```

**Jenkins API:**
```bash
curl -u user:token "$JENKINS_URL/job/pipeline/api/json?tree=jobs[name,lastBuild[number,result]]"
curl -u user:token "$JENKINS_URL/job/pipeline/lastBuild/api/json"
```

**GitLab CI API:**
```bash
curl --header "PRIVATE-TOKEN: $GITLAB_TOKEN" "https://gitlab.com/api/v4/projects/<project-id>/pipelines"
curl --header "PRIVATE-TOKEN: $GITLAB_TOKEN" "https://gitlab.com/api/v4/projects/<project-id>/jobs"
```

### Tmux Window Management for Monitoring

**Window Creation and Naming:**
```bash
tmux new-window -n "ci-dashboard"
tmux new-window -n "github-actions"
tmux new-window -n "jenkins-main"
tmux new-window -n "deploy-status"
tmux new-window -n "alerts"
```

**Pane Organization:**
```bash
# 2x2 monitoring layout
tmux split-window -h
tmux split-window -v
tmux select-pane -t 0
tmux split-window -v
```

### Automated Monitoring Scripts

**Watch Commands:**
```bash
# Watch GitHub Actions
watch -n 30 "gh run list --repo owner/repo --limit 5"

# Watch Jenkins builds
watch -n 15 "curl -s -u $JENKINS_USER:$JENKINS_TOKEN $JENKINS_URL/job/api/api/json"

# Watch GitLab pipelines
watch -n 20 "curl -s --header PRIVATE-TOKEN:$GITLAB_TOKEN https://gitlab.com/api/v4/projects/<id>/pipelines"
```

## Practical Examples

### Example 1: GitHub Actions Multi-Repo Monitoring Dashboard

**Scenario:** Monitor multiple repositories' GitHub Actions simultaneously in a single dashboard.

**Solution:**
```bash
#!/bin/bash
# ci-monitor-github.sh - Multi-repo GitHub Actions monitor

REPOS=(
    "owner/frontend"
    "owner/backend"
    "owner/mobile-app"
    "owner/infrastructure"
)

# Create monitoring session
tmux new-session -d -s "github-monitor"

# Main dashboard window
tmux new-window -t "github-monitor" -n "dashboard"
tmux send-keys -t "github-monitor:dashboard" "echo '=% GitHub Actions Multi-Repo Dashboard'" C-m
tmux send-keys -t "github-monitor:dashboard" "date" C-m

# Create individual repo monitoring panes
for i in "${!REPOS[@]}"; do
    repo="${REPOS[$i]}"
    repo_name=$(basename $repo)

    if [ $i -eq 0 ]; then
        # First repo in current window
        tmux send-keys -t "github-monitor:dashboard" "echo 'Monitoring $repo_name'" C-m
        tmux send-keys -t "github-monitor:dashboard" "watch -n 30 'gh run list --repo $repo --limit 5 --json status,conclusion,headBranch,createdAt'" C-m
        tmux split-window -h
    elif [ $i -eq 1 ]; then
        # Second repo in right pane
        tmux send-keys -t "github-monitor:dashboard.1" "echo 'Monitoring $repo_name'" C-m
        tmux send-keys -t "github-monitor:dashboard.1" "watch -n 30 'gh run list --repo $repo --limit 5 --json status,conclusion,headBranch,createdAt'" C-m
        tmux split-window -v
    elif [ $i -eq 2 ]; then
        # Third repo in bottom left
        tmux send-keys -t "github-monitor:dashboard.2" "echo 'Monitoring $repo_name'" C-m
        tmux send-keys -t "github-monitor:dashboard.2" "watch -n 30 'gh run list --repo $repo --limit 5 --json status,conclusion,headBranch,createdAt'" C-m
        tmux select-pane -t 1
        tmux split-window -v
    elif [ $i -eq 3 ]; then
        # Fourth repo in bottom right
        tmux send-keys -t "github-monitor:dashboard.3" "echo 'Monitoring $repo_name'" C-m
        tmux send-keys -t "github-monitor:dashboard.3" "watch -n 30 'gh run list --repo $repo --limit 5 --json status,conclusion,headBranch,createdAt'" C-m
    fi
done

# Create failures-only window
tmux new-window -t "github-monitor" -n "failures"
tmux send-keys -t "github-monitor:failures" "echo 'L Failed Runs Across All Repos'" C-m
for repo in "${REPOS[@]}"; do
    tmux send-keys -t "github-monitor:failures" "echo '=== $(basename $repo) ==='" C-m
    tmux send-keys -t "github-monitor:failures" "gh run list --repo $repo --status failure --limit 3 || echo 'No failures'" C-m
done

# Create deployment tracking window
tmux new-window -t "github-monitor" -n "deployments"
tmux send-keys -t "github-monitor:deployments" "echo '=� Recent Deployments'" C-m
for repo in "${REPOS[@]}"; do
    tmux send-keys -t "github-monitor:deployments" "echo '=== $(basename $repo) ==='" C-m
    tmux send-keys -t "github-monitor:deployments" "gh run list --repo $repo --workflow deploy.yml --limit 2 || echo 'No deployments'" C-m
done

# Attach to the session
tmux attach-session -t "github-monitor"
```

**Expected Result:**
A comprehensive tmux session with 3 windows monitoring multiple repositories' GitHub Actions in real-time.

**Explanation:**
This script creates a professional monitoring dashboard with separate views for overall status, failures, and deployments across multiple repositories. Each pane updates independently, giving you continuous visibility into your entire GitHub Actions ecosystem.

---

### Example 2: Jenkins Pipeline Production Monitoring

**Scenario:** Monitor Jenkins pipelines for production deployments with rollback capabilities.

**Solution:**
```bash
#!/bin/bash
# jenkins-prod-monitor.sh - Production deployment monitoring

JENKINS_URL="https://jenkins.company.com"
JENKINS_USER="your-api-user"
JENKINS_TOKEN="your-api-token"

# Production pipelines to monitor
PIPELINES=(
    "production-deploy"
    "production-rollback"
    "security-scan"
    "performance-test"
)

# Create Jenkins monitoring session
tmux new-session -d -s "jenkins-prod"

# Main production status window
tmux new-window -t "jenkins-prod" -n "prod-status"
tmux send-keys -t "jenkins-prod:prod-status" "echo '<� Production Pipeline Status'" C-m
tmux send-keys -t "jenkins-prod:prod-status" "echo 'Last updated: $(date)'" C-m

# Create status monitoring panes
for i in "${!PIPELINES[@]}"; do
    pipeline="${PIPELINES[$i]}"

    if [ $i -eq 0 ]; then
        # Primary deployment pipeline
        tmux send-keys -t "jenkins-prod:prod-status" "echo '=� $pipeline'" C-m
        tmux send-keys -t "jenkins-prod:prod-status" "watch -n 10 'curl -s -u $JENKINS_USER:$JENKINS_TOKEN $JENKINS_URL/job/$pipeline/lastBuild/api/json | jq -r \".result, .duration\"'" C-m
        tmux split-window -h
    elif [ $i -eq 1 ]; then
        # Rollback pipeline
        tmux send-keys -t "jenkins-prod:prod-status.1" "echo '= $pipeline'" C-m
        tmux send-keys -t "jenkins-prod:prod-status.1" "watch -n 10 'curl -s -u $JENKINS_USER:$JENKINS_TOKEN $JENKINS_URL/job/$pipeline/lastBuild/api/json | jq -r \".result, .duration\"'" C-m
        tmux split-window -v
    elif [ $i -eq 2 ]; then
        # Security scan
        tmux send-keys -t "jenkins-prod:prod-status.2" "echo '= $pipeline'" C-m
        tmux send-keys -t "jenkins-prod:prod-status.2" "watch -n 30 'curl -s -u $JENKINS_USER:$JENKINS_TOKEN $JENKINS_URL/job/$pipeline/lastBuild/api/json | jq -r \".result, .duration\"'" C-m
        tmux select-pane -t 1
        tmux split-window -v
    elif [ $i -eq 3 ]; then
        # Performance tests
        tmux send-keys -t "jenkins-prod:prod-status.3" "echo '� $pipeline'" C-m
        tmux send-keys -t "jenkins-prod:prod-status.3" "watch -n 60 'curl -s -u $JENKINS_USER:$JENKINS_TOKEN $JENKINS_URL/job/$pipeline/lastBuild/api/json | jq -r \".result, .duration\"'" C-m
    fi
done

# Deployment log monitoring window
tmux new-window -t "jenkins-prod" -n "deploy-logs"
tmux send-keys -t "jenkins-prod:deploy-logs" "echo '=� Live Deployment Logs'" C-m
tmux send-keys -t "jenkins-prod:deploy-logs" "curl -s -u $JENKINS_USER:$JENKINS_TOKEN $JENKINS_URL/job/production-deploy/lastBuild/logText/progressiveText | tail -50" C-m

# Create rollback ready window
tmux new-window -t "jenkins-prod" -n "rollback-ready"
tmux send-keys -t "jenkins-prod:rollback-ready" "echo '=� Rollback Commands Ready'" C-m
tmux send-keys -t "jenkins-prod:rollback-ready" "echo 'Trigger rollback: curl -X POST -u $JENKINS_USER:$JENKINS_TOKEN $JENKINS_URL/job/production-rollback/build'" C-m
tmux send-keys -t "jenkins-prod:rollback-ready" "echo 'Check rollback status: curl -u $JENKINS_USER:$JENKINS_TOKEN $JENKINS_URL/job/production-rollback/lastBuild/api/json'" C-m

# Health check window
tmux new-window -t "jenkins-prod" -n "health-check"
tmux send-keys -t "jenkins-prod:health-check" "echo '<� Production Health Checks'" C-m
tmux send-keys -t "jenkins-prod:health-check" "watch -n 30 'curl -s https://api.production.com/health | jq -r \".status, .version\"'" C-m
tmux split-window -h
tmux send-keys -t "jenkins-prod:health-check.1" "watch -n 30 'curl -s https://app.production.com/ping || echo \"App is DOWN\"'" C-m

# Alert monitoring window
tmux new-window -t "jenkins-prod" -n "alerts"
tmux send-keys -t "jenkins-prod:alerts" "echo '=� Pipeline Alerts'" C-m
tmux send-keys -t "jenkins-prod:alerts" "watch -n 60 'for pipeline in production-deploy security-scan; do result=\$(curl -s -u $JENKINS_USER:$JENKINS_TOKEN $JENKINS_URL/job/\$pipeline/lastBuild/api/json | jq -r \".result\"); if [[ \"\$result\" == \"FAILURE\" || \"\$result\" == \"null\" ]]; then echo \"=� \$pipeline: \$result\"; fi; done'" C-m

# Attach to monitoring session
tmux attach-session -t "jenkins-prod"
```

**Expected Result:**
A comprehensive Jenkins production monitoring setup with deployment tracking, rollback capabilities, and health monitoring.

**Explanation:**
This professional monitoring setup gives you complete visibility into production deployments with quick access to rollback commands and health monitoring. The layout separates critical information (production status, alerts) from reference data (logs, health checks).

---

### Example 3: Multi-Platform CI/CD Unified Dashboard

**Scenario:** Monitor GitHub Actions, Jenkins, and GitLab CI pipelines in a single unified dashboard.

**Solution:**
```bash
#!/bin/bash
# unified-cicd-monitor.sh - Multi-platform CI/CD dashboard

# Platform configurations
GITHUB_REPOS=("owner/frontend" "owner/backend")
GITLAB_PROJECTS=("12345" "67890")  # GitLab project IDs
JENKINS_PIPELINES=("mobile-build" "api-deploy")

# Create unified monitoring session
tmux new-session -d -s "cicd-unified"

# Main overview window
tmux new-window -t "cicd-unified" -n "overview"
tmux send-keys -t "cicd-unified:overview" "echo '< Unified CI/CD Dashboard'" C-m
tmux send-keys -t "cicd-unified:overview" "echo 'Updated: $(date)'" C-m

# Platform status summary
tmux split-window -h -t "cicd-unified:overview"

# GitHub status (left pane)
tmux send-keys -t "cicd-unified:overview.0" "echo '= GitHub Actions Status'" C-m
tmux send-keys -t "cicd-unified:overview.0" "while true; do clear; echo '=== GitHub Actions ==='; for repo in ${GITHUB_REPOS[@]}; do echo \"\$(basename \$repo):\"; gh run list --repo \$repo --limit 1 --json status,conclusion --template '{{range .}}{{.status}}/{{.conclusion}}{{end}}' 2>/dev/null || echo 'No access'; done; sleep 30; done" C-m

# Jenkins status (right pane)
tmux send-keys -t "cicd-unified:overview.1" "echo '=' Jenkins Status'" C-m
tmux send-keys -t "cicd-unified:overview.1" "while true; do clear; echo '=== Jenkins Pipelines ==='; for pipeline in ${JENKINS_PIPELINES[@]}; do result=\$(curl -s -u \$JENKINS_USER:\$JENKINS_TOKEN \$JENKINS_URL/job/\$pipeline/lastBuild/api/json 2>/dev/null | jq -r '.result // \"UNKNOWN\"'); echo \"\$pipeline: \$result\"; done; sleep 30; done" C-m

# GitLab CI window
tmux new-window -t "cicd-unified" -n "gitlab-ci"
tmux send-keys -t "cicd-unified:gitlab-ci" "echo '>� GitLab CI Pipelines'" C-m
tmux send-keys -t "cicd-unified:gitlab-ci" "watch -n 45 'for project in ${GITLAB_PROJECTS[@]}; do echo \"Project \$project:\"; curl -s --header PRIVATE-TOKEN:\$GITLAB_TOKEN https://gitlab.com/api/v4/projects/\$project/pipelines?per_page=1 | jq -r \".[0].status // \"No pipelines\"\"; done'" C-m

# Deployment tracking window
tmux new-window -t "cicd-unified" -n "deployments"
tmux send-keys -t "cicd-unified:deployments" "echo '=� Active Deployments'" C-m

# Split for multiple deployment sources
tmux split-window -h -t "cicd-unified:deployments"
tmux send-keys -t "cicd-unified:deployments.0" "echo 'GitHub Deployments:'; watch -n 60 'gh run list --repo owner/frontend --workflow deploy.yml --status running --limit 3 2>/dev/null || echo \"No running deployments\"'" C-m
tmux send-keys -t "cicd-unified:deployments.1" "echo 'Jenkins Deployments:'; watch -n 60 'curl -s -u \$JENKINS_USER:\$JENKINS_TOKEN \$JENKINS_URL/job/api-deploy/lastBuild/api/json | jq -r \".building, .result\"'" C-m

# Failure analysis window
tmux new-window -t "cicd-unified" -n "failures"
tmux send-keys -t "cicd-unified:failures" "echo 'L Recent Failures Analysis'" C-m

tmux split-window -h -t "cicd-unified:failures"
tmux send-keys -t "cicd-unified:failures.0" "echo 'GitHub Failures (last 24h):'; for repo in ${GITHUB_REPOS[@]}; do echo \"=== \$(basename \$repo) ===\"; gh run list --repo \$repo --status failure --created \"\$(date -d '1 day ago' -Iseconds)\" --limit 2 2>/dev/null || echo \"No failures\"; done" C-m

tmux send-keys -t "cicd-unified:failures.1" "echo 'Jenkins Failures (last 24h):'; for pipeline in ${JENKINS_PIPELINES[@]}; do echo \"=== \$pipeline ===\"; curl -s -u \$JENKINS_USER:\$JENKINS_TOKEN \"\$JENKINS_URL/job/\$pipeline/api/json?tree=jobs[name,lastBuild[number,result,timestamp]]\" | jq -r '.jobs[] | select(.lastBuild.result == \"FAILURE\" and (.lastBuild.timestamp > (now * 1000 - 86400000))) | \"\(.name): \(.lastBuild.result)\"' 2>/dev/null || echo \"No recent failures\"; done" C-m

# Performance monitoring window
tmux new-window -t "cicd-unified" -n "performance"
tmux send-keys -t "cicd-unified:performance" "echo '=� Pipeline Performance Metrics'" C-m

tmux split-window -h -t "cicd-unified:performance"
tmux send-keys -t "cicd-unified:performance.0" "echo 'GitHub Actions Duration:'; watch -n 300 'gh run list --repo owner/frontend --limit 10 --json status,conclusion,duration,createdAt --template \"{{range .}}{{.createdAt}}: {{.duration}}ms{{\\n}}{{end}}\"'" C-m
tmux send-keys -t "cicd-unified:performance.1" "echo 'Jenkins Build Times:'; watch -n 300 'for pipeline in ${JENKINS_PIPELINES[@]}; do duration=\$(curl -s -u \$JENKINS_USER:\$JENKINS_TOKEN \$JENKINS_URL/job/\$pipeline/lastBuild/api/json | jq -r \".duration\"); echo \"\$pipeline: \${duration}ms\"; done'" C-m

# Attach to the unified dashboard
tmux attach-session -t "cicd-unified"
```

**Expected Result:**
A comprehensive multi-platform CI/CD dashboard that monitors all your pipelines from different platforms in one unified interface.

**Explanation:**
This unified dashboard approach consolidates monitoring across GitHub Actions, Jenkins, and GitLab CI into a single tmux session. Each window focuses on specific aspects (overview, deployments, failures, performance) making it easy to spot issues across your entire CI/CD ecosystem.

---

### Example 4: Automated Webhook CI/CD Alert System

**Scenario:** Create an automated alert system that receives webhook notifications from CI/CD systems and displays them in real-time.

**Solution:**
```bash
#!/bin/bash
# cicd-webhook-alerts.sh - Webhook-based CI/CD alert system

WEBHOOK_PORT=8080
ALERT_LOG="/tmp/cicd-alerts.log"

# Create alert monitoring session
tmux new-session -d -s "cicd-alerts"

# Alert dashboard window
tmux new-window -t "cicd-alerts" -n "alert-dashboard"
tmux send-keys -t "cicd-alerts:alert-dashboard" "echo '=� CI/CD Alert Dashboard'" C-m
tmux send-keys -t "cicd-alerts:alert-dashboard" "echo 'Listening for webhook alerts on port $WEBHOOK_PORT'" C-m

# Real-time alerts pane
tmux send-keys -t "cicd-alerts:alert-dashboard" "tail -f $ALERT_LOG | grep --line-buffered -E '(SUCCESS|FAILURE|ERROR|WARNING)' | while read line; do echo \"\$(date '+%H:%M:%S') \$line\"; done" C-m

# Alert statistics pane
tmux split-window -h -t "cicd-alerts:alert-dashboard"
tmux send-keys -t "cicd-alerts:alert-dashboard.1" "echo '=� Alert Statistics (Last Hour)'" C-m
tmux send-keys -t "cicd-alerts:alert-dashboard.1" "watch -n 60 'echo \"Successes: \$(grep -c SUCCESS $ALERT_LOG 2>/dev/null || echo 0)\"; echo \"Failures: \$(grep -c FAILURE $ALERT_LOG 2>/dev/null || echo 0)\"; echo \"Warnings: \$(grep -c WARNING $ALERT_LOG 2>/dev/null || echo 0)\"; echo \"Errors: \$(grep -c ERROR $ALERT_LOG 2>/dev/null || echo 0)\"'" C-m

# Recent alerts history window
tmux new-window -t "cicd-alerts" -n "alert-history"
tmux send-keys -t "cicd-alerts:alert-history" "echo '=� Recent Alert History'" C-m
tmux send-keys -t "cicd-alerts:alert-history" "tail -100 $ALERT_LOG | less +F" C-m

# Active monitoring window
tmux new-window -t "cicd-alerts" -n "active-monitoring"
tmux send-keys -t "cicd-alerts:active-monitoring" "echo '=@ Active CI/CD Monitoring'" C-m

tmux split-window -h -t "cicd-alerts:active-monitoring"
tmux send-keys -t "cicd-alerts:active-monitoring.0" "echo 'GitHub Actions Monitor:'; watch -n 30 'gh run list --repo owner/main --limit 5 --json status,conclusion,workflowName --template \"{{range .}}{{.workflowName}}: {{.status}}/{{.conclusion}}{{\\n}}{{end}}\"'" C-m
tmux send-keys -t "cicd-alerts:active-monitoring.1" "echo 'Jenkins Monitor:'; watch -n 30 'curl -s -u \$JENKINS_USER:\$JENKINS_TOKEN \$JENKINS_URL/job/production/api/json | jq -r \".jobs[] | \\\"\\(.name): \\(.lastBuild.result // \\\"RUNNING\\\")\\\"\"'" C-m

# Start webhook server
cat > /tmp/webhook_server.py << 'EOF'
#!/usr/bin/env python3
import http.server
import socketserver
import json
import datetime
import os

class CIWebhookHandler(http.server.SimpleHTTPRequestHandler):
    def do_POST(self):
        content_length = int(self.headers['Content-Length'])
        post_data = self.rfile.read(content_length)

        try:
            data = json.loads(post_data.decode('utf-8'))
            alert_log = os.environ.get('ALERT_LOG', '/tmp/cicd-alerts.log')

            # Parse different webhook formats
            if 'action' in data and 'workflow' in data:  # GitHub
                self._handle_github_webhook(data, alert_log)
            elif 'build' in data:  # Jenkins
                self._handle_jenkins_webhook(data, alert_log)
            elif 'object_kind' in data:  # GitLab
                self._handle_gitlab_webhook(data, alert_log)
            else:
                self._log_alert(alert_log, "UNKNOWN", f"Received unknown webhook format: {self.path}")

            self.send_response(200)
            self.send_header('Content-type', 'application/json')
            self.end_headers()
            self.wfile.write(b'{"status": "received"}')

        except Exception as e:
            print(f"Error processing webhook: {e}")
            self.send_response(400)
            self.end_headers()

    def _handle_github_webhook(self, data, alert_log):
        if data.get('action') == 'completed':
            workflow = data.get('workflow', {}).get('name', 'Unknown')
            status = data.get('workflow_job', {}).get('conclusion', 'UNKNOWN')
            repo = data.get('repository', {}).get('full_name', 'Unknown')

            self._log_alert(alert_log, status.upper(), f"GitHub {repo} - {workflow}: {status}")

    def _handle_jenkins_webhook(self, data, alert_log):
        build = data.get('build', {})
        status = build.get('status', 'UNKNOWN')
        project = build.get('full_name', 'Unknown')

        self._log_alert(alert_log, status.upper(), f"Jenkins {project}: {status}")

    def _handle_gitlab_webhook(self, data, alert_log):
        if data.get('object_kind') == 'pipeline':
            status = data.get('object_attributes', {}).get('status', 'UNKNOWN')
            project = data.get('project', {}).get('name', 'Unknown')

            self._log_alert(alert_log, status.upper(), f"GitLab {project}: {status}")

    def _log_alert(self, alert_log, status, message):
        timestamp = datetime.datetime.now().strftime('%Y-%m-%d %H:%M:%S')
        alert_entry = f"[{timestamp}] {status}: {message}\n"

        with open(alert_log, 'a') as f:
            f.write(alert_entry)

        print(f"ALERT: {alert_entry.strip()}")

def start_server(port):
    with socketserver.TCPServer(("", port), CIWebhookHandler) as httpd:
        print(f"CI/CD Webhook server listening on port {port}")
        httpd.serve_forever()

if __name__ == "__main__":
    import sys
    port = int(sys.argv[1]) if len(sys.argv) > 1 else 8080
    start_server(port)
EOF

# Start the webhook server in background
ALERT_LOG=$ALERT_LOG python3 /tmp/webhook_server.py $WEBHOOK_PORT &

# Create webhook management window
tmux new-window -t "cicd-alerts" -n "webhook-mgmt"
tmux send-keys -t "cicd-alerts:webhook-mgmt" "echo '� Webhook Management'" C-m
tmux send-keys -t "cicd-alerts:webhook-mgmt" "echo 'Webhook server PID: $!'" C-m
tmux send-keys -t "cicd-alerts:webhook-mgmt" "echo 'Configure webhooks to send to: http://your-server:$WEBHOOK_PORT'" C-m
tmux send-keys -t "cicd-alerts:webhook-mgmt" "echo 'Test webhook: curl -X POST -H \"Content-Type: application/json\" -d'{\"test\": true}' http://localhost:$WEBHOOK_PORT'" C-m

# Alert filtering window
tmux new-window -t "cicd-alerts" -n "alert-filtering"
tmux send-keys -t "cicd-alerts:alert-filtering" "echo '=
 Filtered Alerts'" C-m
tmux send-keys -t "cicd-alerts:alert-filtering" "tail -f $ALERT_LOG | grep --line-buffered -E 'FAILURE|ERROR' --color=always" C-m

# Attach to alert session
tmux attach-session -t "cicd-alerts"
```

**Expected Result:**
A real-time CI/CD alert system that receives webhook notifications from multiple CI/CD platforms and displays them in an organized dashboard.

**Explanation:**
This sophisticated alert system provides real-time notifications from your CI/CD platforms via webhooks. The Python webhook server processes different webhook formats (GitHub, Jenkins, GitLab) and displays them in categorized tmux panes, making it easy to track issues as they happen.

---

### Example 5: Production Deployment Monitoring with Auto-Recovery

**Scenario:** Monitor production deployments with automated recovery triggers and comprehensive health tracking.

**Solution:**
```bash
#!/bin/bash
# prod-deploy-monitor.sh - Production deployment monitoring with auto-recovery

ENVIRONMENTS=("production" "staging" "development")
SERVICES=("api" "frontend" "worker" "database")

# Create production monitoring session
tmux new-session -d -s "prod-monitor"

# Main deployment status window
tmux new-window -t "prod-monitor" -n "deploy-status"
tmux send-keys -t "prod-monitor:deploy-status" "echo '=� Production Deployment Status'" C-m
tmux send-keys -t "prod-monitor:deploy-status" "echo 'Monitoring started: $(date)'" C-m

# Create 2x2 environment grid
for i in "${!ENVIRONMENTS[@]}"; do
    env="${ENVIRONMENTS[$i]}"

    if [ $i -eq 0 ]; then
        # Production environment
        tmux send-keys -t "prod-monitor:deploy-status" "echo '<� Production Environment'" C-m
        tmux send-keys -t "prod-monitor:deploy-status" "watch -n 15 'curl -s https://api.production.com/health | jq -r \".status, .version, .deployed_at\" || echo \"PRODUCTION DOWN\"'" C-m
        tmux split-window -h
    elif [ $i -eq 1 ]; then
        # Staging environment
        tmux send-keys -t "prod-monitor:deploy-status.1" "echo '>� Staging Environment'" C-m
        tmux send-keys -t "prod-monitor:deploy-status.1" "watch -n 30 'curl -s https://api.staging.com/health | jq -r \".status, .version\" || echo \"STAGING DOWN\"'" C-m
        tmux split-window -v
    elif [ $i -eq 2 ]; then
        # Development environment
        tmux send-keys -t "prod-monitor:deploy-status.2" "echo '=� Development Environment'" C-m
        tmux send-keys -t "prod-monitor:deploy-status.2" "watch -n 60 'curl -s https://api.dev.com/health | jq -r \".status, .version\" || echo \"DEV DOWN\"'" C-m
        tmux select-pane -t 1
        tmux split-window -v
    elif [ $i -eq 3 ]; then
        # Additional monitoring slot
        tmux send-keys -t "prod-monitor:deploy-status.3" "echo '=� Deployment Metrics'" C-m
        tmux send-keys -t "prod-monitor:deploy-status.3" "watch -n 120 'echo \"Production uptime: \$(curl -s https://api.production.com/metrics | jq -r .uptime 2>/dev/null || echo \"unknown\")%\"'" C-m
    fi
done

# Service health monitoring window
tmux new-window -t "prod-monitor" -n "service-health"
tmux send-keys -t "prod-monitor:service-health" "echo '<� Service Health Dashboard'" C-m

# Create service monitoring grid
for i in "${!SERVICES[@]}"; do
    service="${SERVICES[$i]}"

    if [ $i -eq 0 ]; then
        # API service
        tmux send-keys -t "prod-monitor:service-health" "echo '= API Service'" C-m
        tmux send-keys -t "prod-monitor:service-health" "watch -n 30 'curl -s https://api.production.com/health | jq -r \".status, .response_time\" || echo \"API DOWN\"'" C-m
        tmux split-window -h
    elif [ $i -eq 1 ]; then
        # Frontend service
        tmux send-keys -t "prod-monitor:service-health.1" "echo '< Frontend Service'" C-m
        tmux send-keys -t "prod-monitor:service-health.1" "watch -n 30 'curl -s https://app.production.com/ping && echo \"FRONTEND OK\" || echo \"FRONTEND DOWN\"'" C-m
        tmux split-window -v
    elif [ $i -eq 2 ]; then
        # Worker service
        tmux send-keys -t "prod-monitor:service-health.2" "echo '� Worker Service'" C-m
        tmux send-keys -t "prod-monitor:service-health.2" "watch -n 60 'curl -s https://worker.production.com/health | jq -r \".status, .queue_size\" || echo \"WORKER DOWN\"'" C-m
        tmux select-pane -t 1
        tmux split-window -v
    elif [ $i -eq 3 ]; then
        # Database service
        tmux send-keys -t "prod-monitor:service-health.3" "echo '=� Database Service'" C-m
        tmux send-keys -t "prod-monitor:service-health.3" "watch -n 120 'curl -s https://db.production.com/health | jq -r \".status, .connections\" || echo \"DB DOWN\"'" C-m
    fi
done

# Deployment pipeline monitoring window
tmux new-window -t "prod-monitor" -n "deploy-pipeline"
tmux send-keys -t "prod-monitor:deploy-pipeline" "echo '=� Active Deployment Pipeline'" C-m

tmux split-window -h -t "prod-monitor:deploy-pipeline"
tmux send-keys -t "prod-monitor:deploy-pipeline.0" "echo 'GitHub Actions Deploy:'; watch -n 20 'gh run list --repo company/production --workflow deploy.yml --status running --limit 3 --json status,conclusion,createdAt --template \"{{range .}}{{.createdAt}}: {{.status}}{{\\n}}{{end}}\"'" C-m
tmux send-keys -t "prod-monitor:deploy-pipeline.1" "echo 'Rollback Status:'; watch -n 30 'curl -s -u \$JENKINS_USER:\$JENKINS_TOKEN \$JENKINS_URL/job/production-rollback/lastBuild/api/json | jq -r \".result, .building\"'" C-m

# Auto-recovery system window
tmux new-window -t "prod-monitor" -n "auto-recovery"
tmux send-keys -t "prod-monitor:auto-recovery" "echo '> Auto-Recovery System'" C-m
tmux send-keys -t "prod-monitor:auto-recovery" "echo 'Monitoring service failures and triggering recoveries...'" C-m

# Create auto-recovery script
cat > /tmp/auto_recovery.sh << 'EOF'
#!/bin/bash
# Auto-recovery monitoring script

LOG_FILE="/tmp/auto-recovery.log"
HEALTH_CHECK_INTERVAL=60
MAX_FAILURES=3

check_service_health() {
    local service=$1
    local url=$2

    response=$(curl -s -w "%{http_code}" "$url" -o /dev/null)
    if [ "$response" = "200" ]; then
        echo " $service is healthy"
        return 0
    else
        echo "L $service is unhealthy (HTTP $response)"
        return 1
    fi
}

trigger_recovery() {
    local service=$1
    local action=$2

    echo "=� Triggering recovery for $service: $action" | tee -a "$LOG_FILE"

    case $action in
        "restart")
            # Trigger service restart via API or script
            curl -X POST "https://api.production.com/admin/restart/$service" 2>/dev/null
            ;;
        "rollback")
            # Trigger deployment rollback
            curl -X POST -u "$JENKINS_USER:$JENKINS_TOKEN" "$JENKINS_URL/job/production-rollback/build" 2>/dev/null
            ;;
        "scale")
            # Scale up service
            curl -X POST "https://api.production.com/admin/scale/$service?replicas=3" 2>/dev/null
            ;;
    esac
}

# Service definitions
declare -A SERVICES=(
    ["api"]="https://api.production.com/health"
    ["frontend"]="https://app.production.com/ping"
    ["worker"]="https://worker.production.com/health"
    ["database"]="https://db.production.com/health"
)

# Failure counters
declare -A FAILURE_COUNTS

echo "> Auto-recovery system started at $(date)" | tee "$LOG_FILE"

while true; do
    for service in "${!SERVICES[@]}"; do
        url="${SERVICES[$service]}"

        if ! check_service_health "$service" "$url"; then
            FAILURE_COUNTS[$service]=$((${FAILURE_COUNTS[$service]:-0} + 1))
            failure_count=${FAILURE_COUNTS[$service]}

            echo "� $service failure count: $failure_count" | tee -a "$LOG_FILE"

            if [ "$failure_count" -ge "$MAX_FAILURES" ]; then
                case $service in
                    "api"|"worker")
                        trigger_recovery "$service" "restart"
                        ;;
                    "frontend")
                        trigger_recovery "$service" "rollback"
                        ;;
                    "database")
                        trigger_recovery "$service" "scale"
                        ;;
                esac

                # Reset failure count after triggering recovery
                FAILURE_COUNTS[$service]=0
            fi
        else
            # Reset failure count on successful health check
            FAILURE_COUNTS[$service]=0
        fi
    done

    sleep $HEALTH_CHECK_INTERVAL
done
EOF

chmod +x /tmp/auto_recovery.sh
/tmp/auto_recovery.sh &

# Alert and notification window
tmux new-window -t "prod-monitor" -n "alerts"
tmux send-keys -t "prod-monitor:alerts" "echo '=� Production Alerts'" C-m
tmux send-keys -t "prod-monitor:alerts" "tail -f /tmp/auto-recovery.log | grep --line-buffered -E '(=�|L|�)' --color=always" C-m

# Performance metrics window
tmux new-window -t "prod-monitor" -n "metrics"
tmux send-keys -t "prod-monitor:metrics" "echo '=� Performance Metrics'" C-m

tmux split-window -h -t "prod-monitor:metrics"
tmux send-keys -t "prod-monitor:metrics.0" "echo 'API Response Times:'; watch -n 60 'curl -s https://api.production.com/metrics | jq -r \".response_time_p95, .response_time_avg\" || echo \"Metrics unavailable\"'" C-m
tmux send-keys -t "prod-monitor:metrics.1" "echo 'System Resources:'; watch -n 120 'curl -s https://api.production.com/system | jq -r \".cpu_percent, .memory_percent, .disk_usage\" || echo \"System metrics unavailable\"'" C-m

# Create emergency commands window
tmux new-window -t "prod-monitor" -n "emergency"
tmux send-keys -t "prod-monitor:emergency" "echo '=� Emergency Commands'" C-m
tmux send-keys -t "prod-monitor:emergency" "echo 'Immediate rollback: curl -X POST -u \$JENKINS_USER:\$JENKINS_TOKEN \$JENKINS_URL/job/emergency-rollback/build'" C-m
tmux send-keys -t "prod-monitor:emergency" "echo 'Kill switch: curl -X POST https://api.production.com/admin/emergency-shutdown'" C-m
tmux send-keys -t "prod-monitor:emergency" "echo 'Service restart: curl -X POST https://api.production.com/admin/restart/all'" C-m
tmux send-keys -t "prod-monitor:emergency" "echo 'Check status: curl -s https://api.production.com/status'" C-m

# Attach to monitoring session
tmux attach-session -t "prod-monitor"
```

**Expected Result:**
A comprehensive production monitoring system with auto-recovery capabilities, health tracking, and emergency response commands.

**Explanation:**
This enterprise-grade monitoring setup provides complete visibility into production deployments with automated recovery mechanisms. The auto-recovery script continuously monitors service health and triggers appropriate recovery actions (restarts, rollbacks, scaling) based on failure patterns, while the tmux layout provides clear visibility into all aspects of your production environment.

## Hands-On Exercises

### Exercise 1: Multi-Repo GitHub Actions Monitor
**Difficulty:** Medium

**Task:**
Create a tmux session that monitors GitHub Actions across 3 different repositories simultaneously with custom alerting.

**Steps:**
1. Create a new tmux session called "github-multi-monitor"
2. Set up monitoring for frontend, backend, and infrastructure repositories
3. Create separate panes for running builds, failed builds, and deployment status
4. Add a summary pane that shows the overall status across all repositories
5. Implement color coding for different statuses (green for success, red for failures)

**Success Criteria:**
- [ ] tmux session created with 3 windows (overview, failures, deployments)
- [ ] Each repository monitored in separate panes with 30-second refresh
- [ ] Failed builds highlighted in summary pane
- [ ] Deployments tracked with current branch and status
- [ ] Overall health indicator showing system status

**Solution:**
```bash
#!/bin/bash
# Exercise 1 Solution

REPOS=("company/frontend" "company/backend" "company/infrastructure")

tmux new-session -d -s "github-multi-monitor"

# Overview window
tmux new-window -t "github-multi-monitor" -n "overview"
tmux send-keys -t "github-multi-monitor:overview" "echo '= Multi-Repo GitHub Actions Overview'" C-m

for i in "${!REPOS[@]}"; do
    repo="${REPOS[$i]}"
    repo_name=$(basename $repo)

    if [ $i -eq 0 ]; then
        tmux send-keys -t "github-multi-monitor:overview" "echo '<� $repo_name:' && watch -n 30 'gh run list --repo $repo --limit 3 --json status,conclusion'" C-m
        tmux split-window -h
    elif [ $i -eq 1 ]; then
        tmux send-keys -t "github-multi-monitor:overview.1" "echo '� $repo_name:' && watch -n 30 'gh run list --repo $repo --limit 3 --json status,conclusion'" C-m
        tmux split-window -v
    elif [ $i -eq 2 ]; then
        tmux send-keys -t "github-multi-monitor:overview.2" "echo '<� $repo_name:' && watch -n 30 'gh run list --repo $repo --limit 3 --json status,conclusion'" C-m
    fi
done

# Failures window
tmux new-window -t "github-multi-monitor" -n "failures"
tmux send-keys -t "github-multi-monitor:failures" "for repo in ${REPOS[@]}; do echo \"=== \$(basename \$repo) ===\"; gh run list --repo \$repo --status failure --limit 2 2>/dev/null || echo \"No failures\"; done" C-m

# Deployments window
tmux new-window -t "github-multi-monitor" -n "deployments"
tmux send-keys -t "github-multi-monitor:deployments" "for repo in ${REPOS[@]}; do echo \"=== \$(basename \$repo) ===\"; gh run list --repo \$repo --workflow deploy.yml --limit 2 2>/dev/null || echo \"No deployments\"; done" C-m

tmux attach-session -t "github-multi-monitor"
```

---

### Exercise 2: Jenkins Production Rollback Monitor
**Difficulty:** Hard

**Task:**
Build a comprehensive Jenkins monitoring dashboard with one-click rollback capabilities and deployment tracking.

**Steps:**
1. Create a Jenkins monitoring session with 4 specialized windows
2. Set up real-time monitoring of production deployment pipeline
3. Create rollback ready pane with pre-configured commands
4. Implement deployment history tracking with success/failure analysis
5. Add health monitoring for production services

**Success Criteria:**
- [ ] tmux session with 4 windows (prod-status, rollback-ready, history, health)
- [ ] Real-time Jenkins pipeline status monitoring
- [ ] One-click rollback commands ready and tested
- [ ] 24-hour deployment history with success rates
- [ ] Production service health checks with failure alerts

**Solution:**
```bash
#!/bin/bash
# Exercise 2 Solution

JENKINS_URL="https://jenkins.company.com"
JENKINS_USER="monitor-user"
JENKINS_TOKEN="your-token"

tmux new-session -d -s "jenkins-prod"

# Production status
tmux new-window -t "jenkins-prod" -n "prod-status"
tmux send-keys -t "jenkins-prod:prod-status" "watch -n 15 'curl -s -u $JENKINS_USER:$JENKINS_TOKEN $JENKINS_URL/job/production-deploy/lastBuild/api/json | jq -r \".result, .duration\"'" C-m
tmux split-window -h
tmux send-keys -t "jenkins-prod:prod-status.1" "watch -n 30 'curl -s -u $JENKINS_USER:$JENKINS_TOKEN $JENKINS_URL/job/production-deploy/lastBuild/api/json | jq -r \".building\"'" C-m

# Rollback ready
tmux new-window -t "jenkins-prod" -n "rollback-ready"
tmux send-keys -t "jenkins-prod:rollback-ready" "echo '=� Rollback Commands Ready'" C-m
tmux send-keys -t "jenkins-prod:rollback-ready" "echo 'Trigger: curl -X POST -u \$JENKINS_USER:\$JENKINS_TOKEN $JENKINS_URL/job/production-rollback/build'" C-m

# Deployment history
tmux new-window -t "jenkins-prod" -n "history"
tmux send-keys -t "jenkins-prod:history" "curl -s -u $JENKINS_USER:$JENKINS_TOKEN \"$JENKINS_URL/job/production-deploy/api/json?tree=builds[number,result,timestamp]\" | jq '.builds[0:10] | reverse | .[] | \"\(.number): \(.result) at \(.timestamp)\"'" C-m

# Health monitoring
tmux new-window -t "jenkins-prod" -n "health"
tmux send-keys -t "jenkins-prod:health" "watch -n 30 'curl -s https://api.production.com/health || echo \"PRODUCTION DOWN\"'" C-m

tmux attach-session -t "jenkins-prod"
```

---

### Exercise 3: Cross-Platform CI/CD Correlation Analysis
**Difficulty:** Hard

**Task:**
Create a unified monitoring dashboard that correlates pipeline performance across GitHub Actions, Jenkins, and GitLab CI.

**Steps:**
1. Build a correlation analysis dashboard with performance metrics
2. Track pipeline duration trends across all platforms
3. Create failure pattern analysis with root cause identification
4. Implement success rate monitoring with SLA tracking
5. Add automated performance regression detection

**Success Criteria:**
- [ ] Unified dashboard monitoring all 3 CI/CD platforms
- [ ] Pipeline duration tracking with trend analysis
- [ ] Failure correlation analysis across platforms
- [ ] Success rate SLA monitoring with alerts
- [ ] Performance regression detection and alerting

**Solution:**
```bash
#!/bin/bash
# Exercise 3 Solution

tmux new-session -d -s "cicd-correlation"

# Correlation overview
tmux new-window -t "cicd-correlation" -n "correlation"
tmux send-keys -t "cicd-correlation:correlation" "echo '=� CI/CD Correlation Analysis'" C-m
tmux send-keys -t "cicd-correlation:correlation" "echo 'GitHub: $(gh run list --repo company/main --limit 10 --json duration | jq -r \"map(.duration) | add / length | floor\")ms avg'" C-m
tmux split-window -h
tmux send-keys -t "cicd-correlation:correlation.1" "echo 'Jenkins: $(curl -s -u \$JENKINS_USER:\$JENKINS_TOKEN \$JENKINS_URL/job/api/api/json | jq -r \".jobs[0].lastBuild.duration // 0\")ms avg'" C-m

# Performance trends
tmux new-window -t "cicd-correlation" -n "trends"
tmux send-keys -t "cicd-correlation:trends" "echo '=� Performance Trends (Last 10 runs)'" C-m
tmux send-keys -t "cicd-correlation:trends" "gh run list --repo company/main --limit 10 --json duration,createdAt --template \"{{range .}}{{.createdAt}}: {{.duration}}ms{{\\n}}{{end}}\"" C-m

# Failure analysis
tmux new-window -t "cicd-correlation" -n "failures"
tmux send-keys -t "cicd-correlation:failures" "echo '=
 Failure Pattern Analysis'" C-m
tmux send-keys -t "cicd-correlation:failures" "for platform in GitHub Jenkins GitLab; do echo \"=== \$platform ===\"; # Add platform-specific failure analysis; done" C-m

tmux attach-session -t "cicd-correlation"
```

## Real-World Use Cases

### Use Case 1: E-commerce Platform Production Monitoring
**Scenario:** Large e-commerce platform monitoring deployment pipelines for frontend, backend, payment, and inventory services.

```bash
#!/bin/bash
# E-commerce platform monitoring

tmux new-session -d -s "ecommerce-prod"

# Core services monitoring
tmux new-window -t "ecommerce-prod" -n "core-services"
tmux send-keys -t "ecommerce-prod:core-services" "watch -n 30 'curl -s https://api.ecommerce.com/health | jq -r \".status, .active_users, .order_count\"'" C-m
tmux split-window -h
tmux send-keys -t "ecommerce-prod:core-services.1" "watch -n 30 'curl -s https://payments.ecommerce.com/health | jq -r \".status, .transaction_success_rate\"'" C-m

# Deployment tracking
tmux new-window -t "ecommerce-prod" -n "deployments"
tmux send-keys -t "ecommerce-prod:deployments" "gh run list --repo company/ecommerce --workflow deploy.yml --limit 5" C-m

tmux attach-session -t "ecommerce-prod"
```

### Use Case 2: Financial Services CI/CD Compliance Dashboard
**Scenario:** Financial institution monitoring deployments with compliance tracking and audit trail requirements.

```bash
#!/bin/bash
# Financial services compliance monitoring

tmux new-session -d -s "finance-compliance"

# Compliance tracking
tmux new-window -t "finance-compliance" -n "compliance"
tmux send-keys -t "finance-compliance:compliance" "echo '<� Compliance Dashboard'" C-m
tmux send-keys -t "finance-compliance:compliance" "echo 'Last security scan: $(curl -s \$JENKINS_URL/security-scan/lastBuild/api/json | jq -r .timestamp)'" C-m

# Audit trail
tmux new-window -t "finance-compliance" -n "audit-trail"
tmux send-keys -t "finance-compliance:audit-trail" "echo '=� Deployment Audit Trail'" C-m
tmux send-keys -t "finance-compliance:audit-trail" "gh run list --repo company/banking --limit 20 --json status,conclusion,headBranch,createdAt" C-m

tmux attach-session -t "finance-compliance"
```

### Use Case 3: SaaS Multi-Tenant Deployment Monitor
**Scenario:** SaaS platform monitoring deployments across multiple tenant environments with isolated tracking.

```bash
#!/bin/bash
# Multi-tenant SaaS monitoring

TENANTS=("enterprise-a" "startup-b" "enterprise-c")

tmux new-session -d -s "saas-multi-tenant"

# Tenant monitoring
tmux new-window -t "saas-multi-tenant" -n "tenants"
for i in "${!TENANTS[@]}"; do
    tenant="${TENANTS[$i]}"
    if [ $i -eq 0 ]; then
        tmux send-keys -t "saas-multi-tenant:tenants" "echo '<� $tenant:' && watch -n 60 'curl -s https://$tenant.saas.com/health | jq -r .status'" C-m
        tmux split-window -h
    elif [ $i -eq 1 ]; then
        tmux send-keys -t "saas-multi-tenant:tenants.1" "echo '=� $tenant:' && watch -n 60 'curl -s https://$tenant.saas.com/health | jq -r .status'" C-m
        tmux split-window -v
    elif [ $i -eq 2 ]; then
        tmux send-keys -t "saas-multi-tenant:tenants.2" "echo '=� $tenant:' && watch -n 60 'curl -s https://$tenant.saas.com/health | jq -r .status'" C-m
    fi
done

tmux attach-session -t "saas-multi-tenant"
```

## P Pro Tips & Best Practices

### Tip 1: Use API Rate Limiting Respectfully
When monitoring CI/CD APIs, implement rate limiting to avoid hitting API limits:

```bash
# Stagger API calls across different intervals
tmux send-keys -t "pane1" "watch -n 30 'github-api-call'" C-m
tmux send-keys -t "pane2" "watch -n 45 'jenkins-api-call'" C-m
tmux send-keys -t "pane3" "watch -n 60 'gitlab-api-call'" C-m
```

### Tip 2: Implement Smart Alert Filtering
Reduce alert fatigue by filtering out noise and focusing on critical issues:

```bash
# Only alert on consecutive failures
watch -n 60 'failed_builds=$(gh run list --status failure --limit 5); if [[ $(echo "$failed_builds" | wc -l) -gt 3 ]]; then echo "=� MULTIPLE FAILURES DETECTED"; fi'
```

### Tip 3: Cache API Responses
Reduce API load and improve responsiveness by caching responses:

```bash
# Cache API responses for 30 seconds
cache_file="/tmp/api_cache.json"
if [[ ! -f "$cache_file" || $(($(date +%s) - $(stat -c %Y "$cache_file"))) -gt 30 ]]; then
    curl -s "api-url" > "$cache_file"
fi
cat "$cache_file"
```

### Tip 4: Use Color Coding for Quick Status Recognition
Implement visual indicators for instant status assessment:

```bash
# Color-coded status display
watch -n 30 'status=$(curl -s api/health | jq -r .status); if [[ "$status" == "healthy" ]]; then echo -e "\033[32m OK\033[0m"; else echo -e "\033[31mL FAILED\033[0m"; fi'
```

### Tip 5: Create Context-Sensitive Window Names
Use descriptive window names that indicate content and urgency:

```bash
tmux rename-window "=�-CRITICAL-PROD-FAIL"  # For critical production issues
tmux rename-window "=�-PERFORMANCE-METRICS"  # For performance monitoring
tmux rename-window "=-DEPLOY-IN-PROGRESS"   # For active deployments
```

### Tip 6: Implement Automated Health Check Escalation
Create escalating alert patterns based on failure duration:

```bash
# Escalating monitoring intervals
case $failure_count in
    1) watch -n 60 'health-check' ;;      # First failure: 1 minute
    2) watch -n 30 'health-check' ;;      # Second failure: 30 seconds
    3) watch -n 15 'health-check' ;;      # Third failure: 15 seconds
    *) watch -n 5 'health-check' ;;       # Multiple failures: 5 seconds
esac
```

### Tip 7: Use tmux Hooks for Automated Alerts
Leverage tmux hooks to trigger actions on window activity:

```bash
# Alert on window activity
tmux set-hook -g after-new-window 'display-message "New CI/CD monitoring window created"'

# Alert on specific window selection
tmux set-hook -g client-session-changed 'if [ "#{window_name}" = "alerts" ]; then display-message "=� ALERT WINDOW SELECTED"; fi'
```

**Best Practices:**
-  DO: Use separate tmux sessions for different environments (prod, staging, dev)
-  DO: Implement proper error handling for all API calls
-  DO: Set up monitoring for your monitoring systems
-  DO: Document all webhook endpoints and API credentials securely
-  DO: Test rollback procedures regularly
- L DON'T: Store API tokens in scripts - use environment variables
- L DON'T: Ignore rate limits on CI/CD APIs
- L DON'T: Create monitoring that generates more noise than signal
- L DON'T: Forget to monitor the monitoring tools themselves
- L DON'T: Skip testing your alerting systems

## Common Pitfalls & Troubleshooting

### Pitfall 1: API Rate Limiting Exhaustion
**Symptom:** CI/CD APIs start returning 429 Too Many Requests errors
**Cause:** Too frequent API calls without proper rate limiting
**Solution:** Implement staggered polling intervals and cache API responses:

```bash
# Implement exponential backoff for failed API calls
retry_api_call() {
    local attempts=0
    local max_attempts=3

    while [ $attempts -lt $max_attempts ]; do
        if curl -s "$1"; then
            return 0
        fi
        attempts=$((attempts + 1))
        sleep $((2 ** attempts))
    done
    return 1
}
```

### Pitfall 2: tmux Session Overload
**Symptom:** Monitoring dashboard becomes slow and unresponsive
**Cause:** Too many concurrent watch commands or high-frequency API calls
**Solution:** Optimize refresh intervals and use selective monitoring:

```bash
# Use different refresh intervals based on importance
tmux send-keys -t "critical" "watch -n 15 'critical-health-check'" C-m
tmux send-keys -t "normal" "watch -n 60 'normal-health-check'" C-m
tmux send-keys -t "background" "watch -n 300 'background-metrics'" C-m
```

### Pitfall 3: Webhook Server Failures
**Symptom:** Webhook alerts stop being received
**Cause:** Python webhook server crashed or lost connection
**Solution:** Implement proper error handling and process monitoring:

```bash
# Start webhook server with automatic restart
while true; do
    python3 webhook_server.py
    echo "Webhook server crashed, restarting in 10 seconds..."
    sleep 10
done
```

### Pitfall 4: Authentication Token Expiration
**Symptom:** API calls start returning 401 Unauthorized errors
**Cause:** CI/CD tokens expired or were revoked
**Solution:** Implement token refresh mechanism and expiration monitoring:

```bash
# Check token validity before use
check_token_validity() {
    if curl -s -u "$JENKINS_USER:$JENKINS_TOKEN" "$JENKINS_URL/api/json" | grep -q "authentication required"; then
        echo "=� Jenkins token expired or invalid"
        return 1
    fi
    return 0
}
```

### Pitfall 5: Network Connectivity Issues
**Symptom:** Monitoring panes show connection timeout errors
**Cause:** Network connectivity problems or DNS resolution failures
**Solution:** Implement network connectivity checks and fallback mechanisms:

```bash
# Check network connectivity before API calls
check_connectivity() {
    if ! ping -c 1 api.github.com &> /dev/null; then
        echo "< Network connectivity issue detected"
        return 1
    fi
    return 0
}
```

## Quick Reference

| Command | Description | Example |
|---------|-------------|---------|
| `gh run list` | List GitHub Actions runs | `gh run list --repo owner/repo --limit 10` |
| `curl -u user:token` | Jenkins API authentication | `curl -u $USER:$TOKEN $JENKINS_URL/api/json` |
| `watch -n 30` | Repeat command every 30 seconds | `watch -n 30 'curl -s api/health'` |
| `tmux split-window -h` | Split window horizontally | `tmux split-window -h` |
| `tmux new-window -n name` | Create named window | `tmux new-window -n "alerts"` |
| `jq -r .field` | Parse JSON API responses | `curl api | jq -r .status` |
| `tail -f file.log` | Follow log file in real-time | `tail -f /var/log/deploy.log` |

## What's Next

In the next lesson, you'll learn:
- Advanced log aggregation techniques for multi-service applications
- Real-time log filtering and pattern matching strategies
- Building comprehensive log monitoring dashboards
- Implementing log-based alerting and anomaly detection

**Recommended Practice:**
Set up a basic CI/CD monitoring dashboard for your current project and spend at least one day monitoring it to understand the patterns and optimize the layout.

**Additional Resources:**
- [GitHub REST API Documentation](https://docs.github.com/en/rest)
- [Jenkins API Documentation](https://www.jenkins.io/doc/book/using/remote-access-api/)
- [GitLab CI/CD API Documentation](https://docs.gitlab.com/ee/api/pipelines.html)
