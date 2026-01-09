# 25: Log Aggregation

**Module:** Module 5 - Integration Patterns & Professional Workflows
**Lesson Duration:** 25-30 minutes
**Skill Level:** Advanced

## Learning Objectives

By the end of this lesson, you will be able to:
- Build real-time log aggregation dashboards for multi-service applications
- Implement intelligent log filtering and pattern matching systems
- Create color-coded log displays with severity-based highlighting
- Design rotating log panes for comprehensive application monitoring
- Build log-based alerting and anomaly detection systems

## Overview

This lesson transforms your tmux setup into a powerful log aggregation command center. You'll learn to monitor logs from multiple services simultaneously, filter out noise while highlighting critical issues, and create intelligent systems that automatically detect problems before they escalate.

**Why This Matters:**
In modern distributed systems, logs are your primary source of truth for understanding what's happening across your infrastructure. When you can see relevant logs from all services in real-time, filtered and organized by importance, you can identify and resolve issues faster than ever before. Tmux provides the perfect platform for building comprehensive log monitoring dashboards that replace multiple terminal windows and log viewers.

## Core Concepts

### Log Hierarchy and Prioritization
Not all logs are created equal. Understanding log levels helps prioritize attention:
- **CRITICAL/ERROR**: System failures, security breaches, data corruption
- **WARNING**: Degraded performance, configuration issues, potential problems
- **INFO**: Normal operational information, state changes, user actions
- **DEBUG**: Detailed troubleshooting information, development diagnostics

### Log Aggregation Patterns
Effective log monitoring follows established patterns:
- **Tail All**: Real-time monitoring of all log streams
- **Filter and Highlight**: Show only relevant logs with visual emphasis
- **Rotate and Archive**: Manage log pane space efficiently
- **Correlate and Group**: Group related log events across services

### Log Parsing and Structuring
Modern applications use structured logging formats:
- **JSON Logs**: Machine-readable, easily parsed and filtered
- **Structured Text**: Key-value pairs or consistent formats
- **Unstructured Logs**: Traditional text-based log entries
- **Multi-line Stacks**: Error traces and exception handling

## Command Reference

### Log Monitoring Tools

**Tail Command (Real-time following):**
```bash
tail -f /var/log/application.log
tail -n 100 -f /var/log/system.log
tail -F /var/log/rotating.log  # Follow across log rotations
```

**Multitail (Multiple log files):**
```bash
multitail /var/log/app1.log /var/log/app2.log
multitail -s 2 /var/log/frontend.log /var/log/backend.log
```

**Grep Filtering (Pattern matching):**
```bash
tail -f log.log | grep -E "(ERROR|CRITICAL)"
tail -f log.log | grep -v "DEBUG"
tail -f log.log | grep --color=always "ERROR"
```

### Tmux Window Management for Logs

**Log Window Organization:**
```bash
tmux new-window -n "logs-frontend"
tmux new-window -n "logs-backend"
tmux new-window -n "logs-database"
tmux new-window -n "logs-system"
tmux new-window -n "logs-alerts"
```

**Pane Layouts for Log Monitoring:**
```bash
# 2x2 log grid
tmux split-window -h
tmux split-window -v
tmux select-pane -t 0
tmux split-window -v

# Vertical stack for sequential viewing
tmux split-window -v
tmux split-window -v
tmux split-window -v
```

### Log Processing and Filtering

**Awk for Log Processing:**
```bash
tail -f app.log | awk '{print $1, $4, $NF}'  # Extract specific fields
tail -f app.log | awk '/ERROR/ {print "\033[31m" $0 "\033[0m"}'  # Color errors red
```

**Sed for Log Transformation:**
```bash
tail -f app.log | sed 's/ERROR/\x1b[31mERROR\x1b[0m/g'  # Highlight errors
tail -f app.log | sed 's/[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}/IP/g'  # Sanitize IPs
```

**JSON Log Parsing with jq:**
```bash
tail -f app.json | jq '.level, .message, .timestamp'
tail -f app.json | jq 'select(.level == "ERROR")'
tail -f app.json | jq -c '{level, service: .service_name, msg: .message}'
```

## Practical Examples

### Example 1: Multi-Service Web Application Log Dashboard

**Scenario:** Monitor logs for a web application with frontend, backend, database, and cache services.

**Solution:**
```bash
#!/bin/bash
# web-app-log-monitor.sh - Complete web application log monitoring

SERVICES=(
    "frontend:/var/log/nginx/access.log"
    "backend:/var/log/app/application.log"
    "database:/var/log/postgresql/postgresql.log"
    "redis:/var/log/redis/redis-server.log"
)

# Create log monitoring session
tmux new-session -d -s "web-app-logs"

# Main log aggregation window
tmux new-window -t "web-app-logs" -n "log-dashboard"
tmux send-keys -t "web-app-logs:log-dashboard" "echo '< Web Application Log Dashboard'" C-m
tmux send-keys -t "web-app-logs:log-dashboard" "echo 'Services: frontend, backend, database, redis'" C-m
tmux send-keys -t "web-app-logs:log-dashboard" "echo 'Started: $(date)'" C-m

# Create 2x2 service log grid
for i in "${!SERVICES[@]}"; do
    IFS=':' read -r service_name log_path <<< "${SERVICES[$i]}"

    if [ $i -eq 0 ]; then
        # Frontend logs (top-left)
        tmux send-keys -t "web-app-logs:log-dashboard" "echo '<� Frontend Logs (Nginx)'" C-m
        tmux send-keys -t "web-app-logs:log-dashboard" "tail -f $log_path | awk '\$9 >= 400 {print \"\033[31m\" \$0 \"\033[0m\"; next} \$9 >= 300 {print \"\033[33m\" \$0 \"\033[0m\"; next} {print}'" C-m
        tmux split-window -h
    elif [ $i -eq 1 ]; then
        # Backend logs (top-right)
        tmux send-keys -t "web-app-logs:log-dashboard.1" "echo '� Backend Logs (Application)'" C-m
        tmux send-keys -t "web-app-logs:log-dashboard.1" "tail -f $log_path | grep -E --color=always '(ERROR|CRITICAL|WARN|INFO).*' | sed 's/ERROR/\x1b[31mERROR\x1b[0m/g; s/CRITICAL/\x1b[35mCRITICAL\x1b[0m/g; s/WARN/\x1b[33mWARN\x1b[0m/g'" C-m
        tmux split-window -v
    elif [ $i -eq 2 ]; then
        # Database logs (bottom-left)
        tmux send-keys -t "web-app-logs:log-dashboard.2" "echo '=� Database Logs (PostgreSQL)'" C-m
        tmux send-keys -t "web-app-logs:log-dashboard.2" "tail -f $log_path | grep -E --color=always '(ERROR|FATAL|WARNING).*' | sed 's/ERROR/\x1b[31mERROR\x1b[0m/g; s/FATAL/\x1b[35mFATAL\x1b[0m/g'" C-m
        tmux select-pane -t 1
        tmux split-window -v
    elif [ $i -eq 3 ]; then
        # Redis logs (bottom-right)
        tmux send-keys -t "web-app-logs:log-dashboard.3" "echo '� Cache Logs (Redis)'" C-m
        tmux send-keys -t "web-app-logs:log-dashboard.3" "tail -f $log_path | grep -v --color=always '^.*\.[0-9]*.*#.*' | grep -E --color=always '(error|warning|critical).*'" C-m
    fi
done

# Error-only monitoring window
tmux new-window -t "web-app-logs" -n "errors-only"
tmux send-keys -t "web-app-logs:errors-only" "echo '=� Error-Only Monitoring'" C-m

for i in "${!SERVICES[@]}"; do
    IFS=':' read -r service_name log_path <<< "${SERVICES[$i]}"
    tmux send-keys -t "web-app-logs:errors-only" "echo '=== $service_name ==='" C-m
    tmux send-keys -t "web-app-logs:errors-only" "tail -f $log_path | grep -E --line-buffered '(ERROR|CRITICAL|FATAL|5xx)' | grep --color=always -E '(ERROR|CRITICAL|FATAL|5xx)'" C-m
    tmux send-keys -t "web-app-logs:errors-only" "echo ''" C-m
done

# Performance monitoring window
tmux new-window -t "web-app-logs" -n "performance"
tmux send-keys -t "web-app-logs:performance" "echo '=� Performance Logs'" C-m

tmux split-window -h -t "web-app-logs:performance"
tmux send-keys -t "web-app-logs:performance.0" "echo 'Response Times:'; tail -f /var/log/app/application.log | grep --line-buffered 'response_time' | awk '{print \"\033[36m\" \$0 \"\033[0m\"}'" C-m
tmux send-keys -t "web-app-logs:performance.1" "echo 'Database Queries:'; tail -f /var/log/postgresql/postgresql.log | grep --line-buffered -E '(duration|execution)' | awk '{print \"\033[34m\" \$0 \"\033[0m\"}'" C-m

# Security monitoring window
tmux new-window -t "web-app-logs" -n "security"
tmux send-keys -t "web-app-logs:security" "echo '= Security Monitoring'" C-m

# Monitor authentication attempts, API abuse, suspicious activity
tmux send-keys -t "web-app-logs:security" "tail -f /var/log/nginx/access.log | awk '\$9 == 401 {print \"\033[31m[UNAUTHORIZED]\033[0m \" \$0} \$9 == 403 {print \"\033[33m[FORBIDDEN]\033[0m \" \$0} \$9 >= 400 {print \"\033[31m[ERROR]\033[0m \" \$0}'" C-m

tmux split-window -h -t "web-app-logs:security"
tmux send-keys -t "web-app-logs:security.1" "echo 'Failed Login Attempts:'; tail -f /var/log/auth.log | grep --line-buffered 'authentication failure' | grep --color=always 'authentication failure'" C-m

# API request monitoring window
tmux new-window -t "web-app-logs" -n "api-requests"
tmux send-keys -t "web-app-logs:api-requests" "echo '= API Request Monitoring'" C-m

# Create API request analysis
tmux send-keys -t "web-app-logs:api-requests" "tail -f /var/log/nginx/access.log | awk -F '\"' '\$2 ~ /\\/api\\// {print \"\033[32m[API]\033[0m \" \$1 \" \" \$2 \" \" \$9}' | awk '\$NF >= 400 {print \"\033[31m\" \$0 \"\033[0m\"; next} {print}'" C-m

tmux split-window -h -t "web-app-logs:api-requests"
tmux send-keys -t "web-app-logs:api-requests.1" "echo 'Slow API Calls (>2s):'; tail -f /var/log/app/application.log | awk '\$NF > 2000 {print \"\033[33m[SLOW]\033[0m \" \$0}'" C-m

# System resources monitoring window
tmux new-window -t "web-app-logs" -n "system"
tmux send-keys -t "web-app-logs:system" "echo '=� System Resource Logs'" C-m

tmux send-keys -t "web-app-logs:system" "tail -f /var/log/syslog | grep --line-buffered -E '(error|warning|critical)' | grep --color=always -E '(error|warning|critical)'" C-m

tmux split-window -h -t "web-app-logs:system"
tmux send-keys -t "web-app-logs:system.1" "echo 'Memory Usage:'; dmesg -w | grep --line-buffered -E '(killed|oom-killer|out of memory)' | grep --color=always -E '(killed|oom-killer|out of memory)'" C-m

# Attach to the log monitoring session
tmux attach-session -t "web-app-logs"
```

**Expected Result:**
A comprehensive 6-window log monitoring dashboard tracking all aspects of your web application with color-coded severity levels and intelligent filtering.

**Explanation:**
This professional log monitoring setup provides complete visibility into your web application with separate windows for different concerns (overview, errors, performance, security, API, system). Each pane uses color coding to highlight important information, making it easy to spot issues at a glance.

---

### Example 2: JSON Structured Log Aggregation with jq

**Scenario:** Monitor microservices that output JSON logs with intelligent parsing and correlation.

**Solution:**
```bash
#!/bin/bash
# json-log-monitor.sh - Structured log monitoring for microservices

MICROSERVICES=(
    "user-service:/var/log/user-service/app.log"
    "order-service:/var/log/order-service/app.log"
    "payment-service:/var/log/payment-service/app.log"
    "notification-service:/var/log/notification-service/app.log"
)

# Create JSON log monitoring session
tmux new-session -d -s "json-logs"

# JSON log aggregation window
tmux new-window -t "json-logs" -n "json-dashboard"
tmux send-keys -t "json-logs:json-dashboard" "echo '=� JSON Log Aggregation Dashboard'" C-m

# Create microservice monitoring grid
for i in "${!MICROSERVICES[@]}"; do
    IFS=':' read -r service_name log_path <<< "${MICROSERVICES[$i]}"

    if [ $i -eq 0 ]; then
        # User service (top-left)
        tmux send-keys -t "json-logs:json-dashboard" "echo '=d User Service Logs'" C-m
        tmux send-keys -t "json-logs:json-dashboard" "tail -f $log_path | jq -c --unbuffered 'select(.level == \"ERROR\") | {timestamp, level, message, user_id}' | awk '{print \"\033[31m\" \$0 \"\033[0m\"}'" C-m
        tmux split-window -h
    elif [ $i -eq 1 ]; then
        # Order service (top-right)
        tmux send-keys -t "json-logs:json-dashboard.1" "echo '=� Order Service Logs'" C-m
        tmux send-keys -t "json-logs:json-dashboard.1" "tail -f $log_path | jq -c --unbuffered 'select(.level == \"ERROR\" or .event_type == \"order_failed\") | {timestamp, level, order_id, amount}' | awk '{print \"\033[31m\" \$0 \"\033[0m\"}'" C-m
        tmux split-window -v
    elif [ $i -eq 2 ]; then
        # Payment service (bottom-left)
        tmux send-keys -t "json-logs:json-dashboard.2" "echo '=� Payment Service Logs'" C-m
        tmux send-keys -t "json-logs:json-dashboard.2" "tail -f $log_path | jq -c --unbuffered 'select(.level == \"ERROR\" or .payment_status == \"failed\") | {timestamp, level, payment_id, amount}' | awk '{print \"\033[31m\" \$0 \"\033[0m\"}'" C-m
        tmux select-pane -t 1
        tmux split-window -v
    elif [ $i -eq 3 ]; then
        # Notification service (bottom-right)
        tmux send-keys -t "json-logs:json-dashboard.3" "echo '=� Notification Service Logs'" C-m
        tmux send-keys -t "json-logs:json-dashboard.3" "tail -f $log_path | jq -c --unbuffered 'select(.level == \"ERROR\" or .delivery_status == \"failed\") | {timestamp, level, notification_id, recipient}' | awk '{print \"\033[31m\" \$0 \"\033[0m\"}'" C-m
    fi
done

# Request tracing window
tmux new-window -t "json-logs" -n "request-tracing"
tmux send-keys -t "json-logs:request-tracing" "echo '=
 Request Tracing Across Services'" C-m

# Trace requests across microservices by correlation_id
tmux send-keys -t "json-logs:request-tracing" "echo 'Monitoring request flows...'" C-m
tmux send-keys -t "json-logs:request-tracing" "tail -f /var/log/*/app.log | jq -c --unbuffered 'select(.correlation_id) | {service: .service_name, correlation_id: .correlation_id, level: .level, message: .message}' | sort -t: -k2" C-m

# Error correlation window
tmux new-window -t "json-logs" -n "error-correlation"
tmux send-keys -t "json-logs:error-correlation" "echo '= Error Correlation Analysis'" C-m

# Correlate errors across services
tmux send-keys -t "json-logs:error-correlation" "echo 'Finding related errors...'" C-m
tmux send-keys -t "json-logs:error-correlation" "tail -f /var/log/*/app.log | jq -c --unbuffered 'select(.level == \"ERROR\") | {service: .service_name, correlation_id: .correlation_id, error_code: .error_code, message: .message}'" C-m

# Performance metrics window
tmux new-window -t "json-logs" -n "performance-metrics"
tmux send-keys -t "json-logs:performance-metrics" "echo '=� Performance Metrics from Logs'" C-m

tmux split-window -h -t "json-logs:performance-metrics"
tmux send-keys -t "json-logs:performance-metrics.0" "echo 'Response Times:'; tail -f /var/log/*/app.log | jq -c --unbuffered 'select(.response_time) | select(.response_time > 1000) | {service: .service_name, response_time: .response_time, endpoint: .endpoint}' | awk '{print \"\033[33m\" \$0 \"\033[0m\"}'" C-m
tmux send-keys -t "json-logs:performance-metrics.1" "echo 'Database Query Times:'; tail -f /var/log/*/app.log | jq -c --unbuffered 'select(.db_query_time) | select(.db_query_time > 500) | {service: .service_name, db_query_time: .db_query_time, query_type: .query_type}'" C-m

# User activity monitoring window
tmux new-window -t "json-logs" -n "user-activity"
tmux send-keys -t "json-logs:user-activity" "echo '=e User Activity Tracking'" C-m

# Track user actions across services
tmux send-keys -t "json-logs:user-activity" "tail -f /var/log/user-service/app.log /var/log/order-service/app.log | jq -c --unbuffered 'select(.user_id) | {service: .service_name, user_id: .user_id, action: .action, timestamp: .timestamp}' | sort -t: -k2" C-m

tmux split-window -h -t "json-logs:user-activity"
tmux send-keys -t "json-logs:user-activity.1" "echo 'Security Events:'; tail -f /var/log/*/app.log | jq -c --unbuffered 'select(.event_type == \"security\" or .level == \"ERROR\") | {service: .service_name, event_type: .event_type, user_id: .user_id, ip_address: .ip_address}' | awk '{print \"\033[31m\" \$0 \"\033[0m\"}'" C-m

# Business metrics window
tmux new-window -t "json-logs" -n "business-metrics"
tmux send-keys -t "json-logs:business-metrics" "echo '=� Business Metrics from Logs'" C-m

# Extract business metrics from logs
tmux send-keys -t "json-logs:business-metrics" "echo 'Order Metrics:'; tail -f /var/log/order-service/app.log | jq -c --unbuffered 'select(.event_type == \"order_completed\") | {timestamp: .timestamp, order_id: .order_id, amount: .amount, user_id: .user_id}'" C-m

tmux split-window -h -t "json-logs:business-metrics"
tmux send-keys -t "json-logs:business-metrics.1" "echo 'Payment Metrics:'; tail -f /var/log/payment-service/app.log | jq -c --unbuffered 'select(.event_type == \"payment_processed\") | {timestamp: .timestamp, payment_id: .payment_id, amount: .amount, payment_method: .payment_method}'" C-m

# Alert detection window
tmux new-window -t "json-logs" -n "alert-detection"
tmux send-keys -t "json-logs:alert-detection" "echo '=� Alert Detection from Log Patterns'" C-m

# Detect patterns that should trigger alerts
tmux send-keys -t "json-logs:alert-detection" "tail -f /var/log/*/app.log | jq -c --unbuffered 'select(.level == \"ERROR\" or (.error_rate > 0.1) or (.response_time > 5000)) | {service: .service_name, alert_type: .level, message: .message, timestamp: .timestamp}' | awk '{print \"\033[31m=� ALERT:\033[0m \" \$0}'" C-m

tmux split-window -h -t "json-logs:alert-detection"
tmux send-keys -t "json-logs:alert-detection.1" "echo 'System Health:'; tail -f /var/log/*/app.log | jq -c --unbuffered 'select(.health_status) | {service: .service_name, health_status: .health_status, cpu_usage: .cpu_usage, memory_usage: .memory_usage}'" C-m

# Attach to JSON log monitoring session
tmux attach-session -t "json-logs"
```

**Expected Result:**
A sophisticated JSON log monitoring system that parses structured logs from microservices and correlates events across services.

**Explanation:**
This advanced log monitoring setup leverages jq for intelligent JSON log parsing, enabling correlation of events across microservices. The dashboard tracks request flows, correlates errors, monitors performance metrics, and detects business events, providing comprehensive visibility into your distributed system.

---

### Example 3: Real-time Log Filtering and Alerting System

**Scenario:** Build an intelligent log filtering system that automatically detects patterns and sends alerts.

**Solution:**
```bash
#!/bin/bash
# log-alerting-system.sh - Intelligent log filtering and alerting

ALERT_PATTERNS=(
    "database connection failed"
    "out of memory"
    "disk space critical"
    "authentication failed"
    "payment declined"
    "api rate limit exceeded"
)

LOG_SOURCES=(
    "/var/log/app/application.log"
    "/var/log/nginx/error.log"
    "/var/log/postgresql/postgresql.log"
    "/var/log/system/syslog"
)

# Create alerting system session
tmux new-session -d -s "log-alerts"

# Main alert dashboard
tmux new-window -t "log-alerts" -n "alert-dashboard"
tmux send-keys -t "log-alerts:alert-dashboard" "echo '=� Intelligent Log Alerting System'" C-m
tmux send-keys -t "log-alerts:alert-dashboard" "echo 'Monitoring critical patterns across all logs...'" C-m
tmux send-keys -t "log-alerts:alert-dashboard" "echo 'Started: $(date)'" C-m

# Pattern monitoring panes
for i in "${!ALERT_PATTERNS[@]}"; do
    pattern="${ALERT_PATTERNS[$i]}"

    if [ $i -eq 0 ]; then
        # Database issues
        tmux send-keys -t "log-alerts:alert-dashboard" "echo '=� Database Issues:'" C-m
        tmux send-keys -t "log-alerts:alert-dashboard" "tail -f ${LOG_SOURCES[*]} | grep -i --line-buffered '$pattern' | awk '{print \"\033[31m[CRITICAL]\033[0m \" \$0}'" C-m
        tmux split-window -h
    elif [ $i -eq 1 ]; then
        # Memory issues
        tmux send-keys -t "log-alerts:alert-dashboard.1" "echo '=� Memory Issues:'" C-m
        tmux send-keys -t "log-alerts:alert-dashboard.1" "tail -f ${LOG_SOURCES[*]} | grep -i --line-buffered '$pattern' | awk '{print \"\033[35m[CRITICAL]\033[0m \" \$0}'" C-m
        tmux split-window -v
    elif [ $i -eq 2 ]; then
        # Disk space
        tmux send-keys -t "log-alerts:alert-dashboard.2" "echo '=� Disk Space Issues:'" C-m
        tmux send-keys -t "log-alerts:alert-dashboard.2" "tail -f ${LOG_SOURCES[*]} | grep -i --line-buffered '$pattern' | awk '{print \"\033[33m[WARNING]\033[0m \" \$0}'" C-m
        tmux select-pane -t 1
        tmux split-window -v
    elif [ $i -eq 3 ]; then
        # Authentication failures
        tmux send-keys -t "log-alerts:alert-dashboard.3" "echo '= Authentication Issues:'" C-m
        tmux send-keys -t "log-alerts:alert-dashboard.3" "tail -f ${LOG_SOURCES[*]} | grep -i --line-buffered '$pattern' | awk '{print \"\033[33m[WARNING]\033[0m \" \$0}'" C-m
    fi
done

# Advanced pattern detection window
tmux new-window -t "log-alerts" -n "pattern-detection"
tmux send-keys -t "log-alerts:pattern-detection" "echo '=
 Advanced Pattern Detection'" C-m

# Create advanced pattern detection script
cat > /tmp/pattern_detector.sh << 'EOF'
#!/bin/bash
# Advanced log pattern detection

LOG_FILES="/var/log/app/application.log /var/log/nginx/error.log"
ALERT_LOG="/tmp/log_alerts.log"

# Define patterns and their severity
declare -A PATTERNS=(
    ["CRITICAL"]="database connection failed|out of memory|segmentation fault|kernel panic"
    ["HIGH"]="authentication failed|permission denied|disk space critical|temperature critical"
    ["MEDIUM"]="connection timeout|retry later|service unavailable|rate limit exceeded"
    ["LOW"]="deprecated warning|configuration outdated|minor warning"
)

detect_patterns() {
    local severity=$1
    local patterns=$2

    tail -f $LOG_FILES | grep -i --line-buffered -E "$patterns" | while read line; do
        timestamp=$(date '+%Y-%m-%d %H:%M:%S')
        echo "[$timestamp] [$severity] $line" | tee -a "$ALERT_LOG"

        # Send to monitoring system (could be Slack, PagerDuty, etc.)
        if [[ "$severity" == "CRITICAL" ]]; then
            # Trigger immediate alert
            echo "=� CRITICAL ALERT: $line" | tee -a "/tmp/critical_alerts.log"
        fi
    done
}

# Start detectors for each severity level
detect_patterns "CRITICAL" "${PATTERNS[CRITICAL]}" &
detect_patterns "HIGH" "${PATTERNS[HIGH]}" &
detect_patterns "MEDIUM" "${PATTERNS[MEDIUM]}" &
detect_patterns "LOW" "${PATTERNS[LOW]}" &

wait
EOF

chmod +x /tmp/pattern_detector.sh
tmux send-keys -t "log-alerts:pattern-detection" "/tmp/pattern_detector.sh" C-m

# Anomaly detection window
tmux new-window -t "log-alerts" -n "anomaly-detection"
tmux send-keys -t "log-alerts:anomaly-detection" "echo '> Anomaly Detection'" C-m

# Create anomaly detection script
cat > /tmp/anomaly_detector.py << 'EOF'
#!/usr/bin/env python3
import re
import time
import sys
from collections import defaultdict, deque
from datetime import datetime, timedelta

class LogAnomalyDetector:
    def __init__(self):
        self.error_rates = defaultdict(lambda: deque(maxlen=60))  # Last 60 minutes
        self.response_times = defaultdict(lambda: deque(maxlen=100))
        self.ip_requests = defaultdict(lambda: defaultdict(int))

    def detect_error_rate_spike(self, service, error_count):
        current_rate = error_count
        historical_avg = sum(self.error_rates[service]) / len(self.error_rates[service]) if self.error_rates[service] else 0

        if historical_avg > 0 and current_rate > historical_avg * 3:
            return f"=� ERROR RATE SPIKE: {service} - Current: {current_rate}/min, Historical Avg: {historical_avg:.1f}/min"
        return None

    def detect_response_time_anomaly(self, service, response_time):
        if len(self.response_times[service]) < 10:
            return None

        historical_avg = sum(self.response_times[service]) / len(self.response_times[service])
        if response_time > historical_avg * 2:
            return f"� RESPONSE TIME ANOMALY: {service} - Current: {response_time}ms, Historical Avg: {historical_avg:.0f}ms"
        return None

    def detect_ip_abuse(self, ip_address, service):
        if self.ip_requests[service][ip_address] > 100:  # More than 100 requests per minute
            return f"=� IP ABUSE DETECTED: {ip_address} -> {service} - {self.ip_requests[service][ip_address]} requests/min"
        return None

    def process_log_line(self, line):
        # Extract metrics from log line (customize based on your log format)
        service_match = re.search(r'service[=:]\s*(\w+)', line, re.IGNORECASE)
        response_time_match = re.search(r'response_time[=:]\s*(\d+)', line, re.IGNORECASE)
        ip_match = re.search(r'(\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3})', line)
        error_match = re.search(r'(error|exception|failed)', line, re.IGNORECASE)

        service = service_match.group(1) if service_match else 'unknown'

        # Track response times
        if response_time_match:
            response_time = int(response_time_match.group(1))
            self.response_times[service].append(response_time)

            anomaly = self.detect_response_time_anomaly(service, response_time)
            if anomaly:
                print(f"[{datetime.now().strftime('%H:%M:%S')}] {anomaly}")

        # Track IP addresses
        if ip_match:
            ip = ip_match.group(1)
            self.ip_requests[service][ip] += 1

            anomaly = self.detect_ip_abuse(ip, service)
            if anomaly:
                print(f"[{datetime.now().strftime('%H:%M:%S')}] {anomaly}")

        # Track errors
        if error_match:
            self.error_rates[service].append(1)
        else:
            self.error_rates[service].append(0)

            error_rate = sum(self.error_rates[service])  # Count errors in last minute
            anomaly = self.detect_error_rate_spike(service, error_rate)
            if anomaly:
                print(f"[{datetime.now().strftime('%H:%M:%S')}] {anomaly}")

if __name__ == "__main__":
    detector = LogAnomalyDetector()

    try:
        for line in sys.stdin:
            detector.process_log_line(line.strip())
    except KeyboardInterrupt:
        print("\nAnomaly detector stopped")
EOF

chmod +x /tmp/anomaly_detector.py
tmux send-keys -t "log-alerts:anomaly-detection" "tail -f /var/log/app/application.log | /tmp/anomaly_detector.py" C-m

# Alert history window
tmux new-window -t "log-alerts" -n "alert-history"
tmux send-keys -t "log-alerts:alert-history" "echo '=� Alert History'" C-m
tmux send-keys -t "log-alerts:alert-history" "tail -100 /tmp/log_alerts.log | less +F" C-m

# Real-time statistics window
tmux new-window -t "log-alerts" -n "statistics"
tmux send-keys -t "log-alerts:statistics" "echo '=� Real-time Alert Statistics'" C-m

# Create statistics monitoring script
cat > /tmp/alert_stats.sh << 'EOF'
#!/bin/bash
ALERT_LOG="/tmp/log_alerts.log"

while true; do
    clear
    echo "=� Alert Statistics (Last Hour)"
    echo "================================"
    echo "Time: $(date)"
    echo ""

    if [[ -f "$ALERT_LOG" ]]; then
        one_hour_ago=$(date -d '1 hour ago' '+%Y-%m-%d %H:%M:%S')

        echo "Critical Alerts: $(grep -c '\[CRITICAL\]' <(grep "\[$one_hour_ago" "$ALERT_LOG" || echo "0"))"
        echo "High Alerts: $(grep -c '\[HIGH\]' <(grep "\[$one_hour_ago" "$ALERT_LOG" || echo "0"))"
        echo "Medium Alerts: $(grep -c '\[MEDIUM\]' <(grep "\[$one_hour_ago" "$ALERT_LOG" || echo "0"))"
        echo "Low Alerts: $(grep -c '\[LOW\]' <(grep "\[$one_hour_ago" "$ALERT_LOG" || echo "0"))"
        echo ""

        echo "Top Error Sources (Last Hour):"
        grep "\[$one_hour_ago" "$ALERT_LOG" 2>/dev/null | awk '{print $NF}' | sort | uniq -c | sort -nr | head -5
        echo ""

        echo "Recent Critical Alerts:"
        tail -10 "$ALERT_LOG" | grep '\[CRITICAL\]' | tail -3
    else
        echo "No alert data available yet"
    fi

    sleep 60
done
EOF

chmod +x /tmp/alert_stats.sh
tmux send-keys -t "log-alerts:statistics" "/tmp/alert_stats.sh" C-m

# Alert notification window
tmux new-window -t "log-alerts" -n "notifications"
tmux send-keys -t "log-alerts:notifications" "echo '=� Alert Notifications'" C-m

# Create notification script
cat > /tmp/alert_notifier.sh << 'EOF'
#!/bin/bash
# Alert notification system

CRITICAL_ALERTS="/tmp/critical_alerts.log"
NOTIFICATION_SENT="/tmp/notifications_sent.log"

send_notification() {
    local message="$1"
    local severity="$2"

    # Log the notification
    echo "[$(date)] SENT: $severity - $message" >> "$NOTIFICATION_SENT"

    # Here you would integrate with your notification system
    # Examples:
    # - Send to Slack webhook
    # - Send to PagerDuty
    # - Send email
    # - Send SMS

    echo "=� NOTIFICATION SENT: $severity - $message"
}

# Monitor for critical alerts
tail -f "$CRITICAL_ALERTS" | while read line; do
    # Check if we've already sent notification for this alert
    alert_hash=$(echo "$line" | md5sum | cut -d' ' -f1)

    if ! grep -q "$alert_hash" "$NOTIFICATION_SENT" 2>/dev/null; then
        send_notification "$line" "CRITICAL"
    fi
done
EOF

chmod +x /tmp/alert_notifier.sh
tmux send-keys -t "log-alerts:notifications" "/tmp/alert_notifier.sh" C-m

# Attach to alerting session
tmux attach-session -t "log-alerts"
```

**Expected Result:**
An intelligent log monitoring system that automatically detects critical patterns, anomalies, and sends appropriate notifications.

**Explanation:**
This sophisticated alerting system goes beyond simple pattern matching to include anomaly detection, rate limiting, and intelligent notification management. The Python script detects unusual patterns like error rate spikes, response time anomalies, and IP abuse, while the bash components handle traditional pattern-based alerting.

---

### Example 4: Rotating Log Panes for High-Volume Systems

**Scenario:** Monitor high-volume logging systems with automatic pane rotation to avoid information overload.

**Solution:**
```bash
#!/bin/bash
# rotating-log-monitor.sh - High-volume log monitoring with pane rotation

LOG_GROUPS=(
    "application:/var/log/app"
    "infrastructure:/var/log/infra"
    "security:/var/log/security"
    "performance:/var/log/perf"
)

# Create rotating log monitoring session
tmux new-session -d -s "rotating-logs"

# Main rotating dashboard
tmux new-window -t "rotating-logs" -n "rotating-dashboard"
tmux send-keys -t "rotating-logs:rotating-dashboard" "echo '= High-Volume Rotating Log Monitor'" C-m

# Create log rotation manager
cat > /tmp/pane_rotator.py << 'EOF'
#!/usr/bin/env python3
import subprocess
import time
import sys
from datetime import datetime

class PaneRotator:
    def __init__(self, session_name, base_window):
        self.session_name = session_name
        self.base_window = base_window
        self.pane_configs = []
        self.current_index = 0

    def add_pane_config(self, log_source, pattern, duration_seconds):
        self.pane_configs.append({
            'log_source': log_source,
            'pattern': pattern,
            'duration': duration_seconds
        })

    def rotate_to_next(self):
        if not self.pane_configs:
            return

        config = self.pane_configs[self.current_index]

        # Update pane content
        self.update_pane_content(config)

        # Move to next configuration
        self.current_index = (self.current_index + 1) % len(self.pane_configs)

        # Display current info
        self.display_rotation_info(config)

    def update_pane_content(self, config):
        # Kill any existing tail process in the pane
        subprocess.run(['tmux', 'send-keys', '-t', f'{self.session_name}:{self.base_window}.0', 'C-c'])

        # Start new monitoring command
        command = f"echo '=� Monitoring: {config['log_source']} - Pattern: {config['pattern']}'"
        subprocess.run(['tmux', 'send-keys', '-t', f'{self.session_name}:{self.base_window}.0', command])
        subprocess.run(['tmux', 'send-keys', '-t', f'{self.session_name}:{self.base_window}.0', 'C-m'])

        tail_command = f"tail -f {config['log_source']} | grep -E --line-buffered '{config['pattern']}' | head -50"
        subprocess.run(['tmux', 'send-keys', '-t', f'{self.session_name}:{self.base_window}.0', tail_command])
        subprocess.run(['tmux', 'send-keys', '-t', f'{self.session_name}:{self.base_window}.0', 'C-m'])

    def display_rotation_info(self, config):
        info = f"= Rotating to: {config['log_source']} | Pattern: {config['pattern']} | Duration: {config['duration']}s"
        subprocess.run(['tmux', 'display-message', info])

        # Update status line
        subprocess.run(['tmux', 'set-option', '-gt', 'status-left', info])

    def start_rotation(self):
        while True:
            try:
                self.rotate_to_next()
                time.sleep(self.pane_configs[self.current_index - 1]['duration'])
            except KeyboardInterrupt:
                print("Rotation stopped")
                break

if __name__ == "__main__":
    if len(sys.argv) < 3:
        print("Usage: python3 pane_rotator.py <session_name> <window_name>")
        sys.exit(1)

    session_name = sys.argv[1]
    window_name = sys.argv[2]

    rotator = PaneRotator(session_name, window_name)

    # Add rotation configurations
    rotator.add_pane_config("/var/log/app/application.log", "ERROR|CRITICAL", 30)
    rotator.add_pane_config("/var/log/nginx/access.log", "5xx|4xx", 30)
    rotator.add_pane_config("/var/log/postgresql/postgresql.log", "ERROR|FATAL", 30)
    rotator.add_pane_config("/var/log/syslog", "error|warning", 30)
    rotator.add_pane_config("/var/log/app/performance.log", "slow|timeout", 30)

    print(f"Starting log rotation for {session_name}:{window_name}")
    rotator.start_rotation()
EOF

chmod +x /tmp/pane_rotator.py

# Set up main monitoring pane
tmux send-keys -t "rotating-logs:rotating-dashboard" "echo 'Initializing rotating log monitor...'" C-m

# Create secondary panes for static monitoring
tmux split-window -h -t "rotating-logs:rotating-dashboard"
tmux send-keys -t "rotating-logs:rotating-dashboard.1" "echo '=� Critical Errors (Always Visible)'" C-m
tmux send-keys -t "rotating-logs:rotating-dashboard.1" "tail -f /var/log/app/application.log /var/log/nginx/error.log | grep -i --line-buffered 'critical\|fatal\|segfault' | awk '{print \"\033[31m\" \$0 \"\033[0m\"}'" C-m

tmux split-window -v -t "rotating-logs:rotating-dashboard"
tmux send-keys -t "rotating-logs:rotating-dashboard.2" "echo '=� System Metrics'" C-m
tmux send-keys -t "rotating-logs:rotating-dashboard.2" "watch -n 10 'echo \"CPU: \$(top -bn1 | grep \"Cpu(s)\" | awk \"{print \\\$2}\") | Memory: \$(free -m | awk \"/Mem:/ {printf \\\"%.1f%%\\\", \\$3/\\$2 * 100.0}\") | Load: \$(uptime | awk -F\"load average:\" \"{print \\\$2}\")\"'" C-m

tmux select-pane -t 1
tmux split-window -v -t "rotating-logs:rotating-dashboard"
tmux send-keys -t "rotating-logs:rotating-dashboard.3" "echo '� Rotation Schedule'" C-m
tmux send-keys -t "rotating-logs:rotating-dashboard.3" "echo '" Application Errors (30s)'" C-m
tmux send-keys -t "rotating-logs:rotating-dashboard.3" "echo '" HTTP Errors (30s)'" C-m
tmux send-keys -t "rotating-logs:rotating-dashboard.3" "echo '" Database Errors (30s)'" C-m
tmux send-keys -t "rotating-logs:rotating-dashboard.3" "echo '" System Errors (30s)'" C-m
tmux send-keys -t "rotating-logs:rotating-dashboard.3" "echo '" Performance Issues (30s)'" C-m

# Start the rotation system
python3 /tmp/pane_rotator.py rotating-logs rotating-dashboard &

# Create log buffer management window
tmux new-window -t "rotating-logs" -n "buffer-management"
tmux send-keys -t "rotating-logs:buffer-management" "echo '=� Log Buffer Management'" C-m

# Create log buffer manager
cat > /tmp/buffer_manager.sh << 'EOF'
#!/bin/bash
# Log buffer management to prevent memory overload

LOG_BUFFERS="/tmp/log_buffers"
MAX_BUFFER_SIZE=1000  # Lines
BUFFER_AGE_LIMIT=300  # 5 minutes

create_buffer() {
    local log_source="$1"
    local buffer_name="$2"
    local buffer_file="$LOG_BUFFERS/$buffer_name.buffer"

    mkdir -p "$LOG_BUFFERS"

    # Create named pipe for real-time log streaming
    mkfifo "$buffer_file.pipe" 2>/dev/null || true

    # Start buffer writer
    (
        while true; do
            tail -n 100 "$log_source" > "$buffer_file"
            sleep 1
        done
    ) &

    echo "$!"
}

clean_old_buffers() {
    find "$LOG_BUFFERS" -name "*.buffer" -type f -mmin +$BUFFER_AGE_LIMIT -delete 2>/dev/null || true
}

manage_buffers() {
    while true; do
        clean_old_buffers

        # Check buffer sizes
        for buffer_file in "$LOG_BUFFERS"/*.buffer; do
            if [[ -f "$buffer_file" ]]; then
                line_count=$(wc -l < "$buffer_file")
                if [[ $line_count -gt $MAX_BUFFER_SIZE ]]; then
                    # Trim buffer to most recent entries
                    tail -n $MAX_BUFFER_SIZE "$buffer_file" > "${buffer_file}.tmp"
                    mv "${buffer_file}.tmp" "$buffer_file"
                fi
            fi
        done

        sleep 60  # Check every minute
    done
}

echo "Starting buffer management..."
manage_buffers
EOF

chmod +x /tmp/buffer_manager.sh
tmux send-keys -t "rotating-logs:buffer-management" "/tmp/buffer_manager.sh" C-m

# Create high-frequency monitoring window
tmux new-window -t "rotating-logs" -n "high-freq"
tmux send-keys -t "rotating-logs:high-freq" "echo '� High-Frequency Event Monitor'" C-m

# Monitor high-frequency events with rate limiting
tmux send-keys -t "rotating-logs:high-freq" "tail -f /var/log/app/application.log | pv -q -l -L 100 | grep -E --line-buffered '(ERROR|WARN)' | awk '{print \"\033[33m[\$(date +%H:%M:%S)]\033[0m \" \$0}' | tail -20" C-m

tmux split-window -h -t "rotating-logs:high-freq"
tmux send-keys -t "rotating-logs:high-freq.1" "echo '=% Hot Events (Rate Limited)'" C-m
tmux send-keys -t "rotating-logs:high-freq.1" "tail -f /var/log/nginx/access.log | pv -q -l -L 50 | awk '\$9 >= 500 {print \"\033[31m[CRITICAL]\033[0m \" \$0} \$9 >= 400 {print \"\033[33m[WARNING]\033[0m \" \$0}' | tail -20" C-m

# Attach to rotating log session
tmux attach-session -t "rotating-logs"
```

**Expected Result:**
A sophisticated high-volume log monitoring system with automatic pane rotation, buffer management, and rate limiting to prevent information overload.

**Explanation:**
This advanced system handles high-volume logging environments through intelligent pane rotation, buffer management, and rate limiting. The Python pane rotator automatically cycles through different log sources and patterns, ensuring you see all important information without being overwhelmed by any single source.

---

### Example 5: Cross-Platform Log Correlation Dashboard

**Scenario:** Correlate logs across different platforms (Docker containers, Kubernetes pods, cloud services) in a unified dashboard.

**Solution:**
```bash
#!/bin/bash
# cross-platform-log-correlator.sh - Multi-platform log correlation

# Platform configurations
declare -A LOG_SOURCES=(
    ["docker_containers"]="docker logs -f"
    ["kubernetes_pods"]="kubectl logs -f"
    ["aws_cloudwatch"]="aws logs tail"
    ["gcp_logging"]="gcloud logging read"
    ["azure_monitor"]="az monitor activity-log list"
)

# Services to monitor across platforms
SERVICES=(
    "user-service"
    "order-service"
    "payment-service"
    "api-gateway"
    "notification-service"
)

# Create cross-platform monitoring session
tmux new-session -d -s "cross-platform-logs"

# Main correlation dashboard
tmux new-window -t "cross-platform-logs" -n "correlation-dashboard"
tmux send-keys -t "cross-platform-logs:correlation-dashboard" "echo '< Cross-Platform Log Correlation Dashboard'" C-m
tmux send-keys -t "cross-platform-logs:correlation-dashboard" "echo 'Platforms: Docker, Kubernetes, AWS, GCP, Azure'" C-m
tmux send-keys -t "cross-platform-logs:correlation-dashboard" "echo 'Started: $(date)'" C-m

# Platform-specific monitoring panes
platforms=("docker" "kubernetes" "aws" "gcp" "azure")

for i in "${!platforms[@]}"; do
    platform="${platforms[$i]}"

    case $platform in
        "docker")
            if [ $i -eq 0 ]; then
                tmux send-keys -t "cross-platform-logs:correlation-dashboard" "echo '=3 Docker Container Logs'" C-m
                tmux send-keys -t "cross-platform-logs:correlation-dashboard" "docker ps --format 'table {{.Names}}\t{{.Status}}' | head -10" C-m
                tmux split-window -h
            fi
            ;;
        "kubernetes")
            if [ $i -eq 1 ]; then
                tmux send-keys -t "cross-platform-logs:correlation-dashboard.1" "echo '8 Kubernetes Pod Logs'" C-m
                tmux send-keys -t "cross-platform-logs:correlation-dashboard.1" "kubectl get pods --all-namespaces | grep -E '(Running|Error|CrashLoopBackOff)' | head -10" C-m
                tmux split-window -v
            fi
            ;;
        "aws")
            if [ $i -eq 2 ]; then
                tmux send-keys -t "cross-platform-logs:correlation-dashboard.2" "echo ' AWS CloudWatch Logs'" C-m
                tmux send-keys -t "cross-platform-logs:correlation-dashboard.2" "aws logs describe-log-groups --max-items 5 | jq '.logGroups[].logGroupName' 2>/dev/null || echo 'AWS CLI not configured'" C-m
                tmux select-pane -t 1
                tmux split-window -v
            fi
            ;;
        "gcp")
            if [ $i -eq 3 ]; then
                tmux send-keys -t "cross-platform-logs:correlation-dashboard.3" "echo '=7 GCP Cloud Logging'" C-m
                tmux send-keys -t "cross-platform-logs:correlation-dashboard.3" "gcloud logging logs list --limit 5 2>/dev/null || echo 'GCP CLI not configured'" C-m
            fi
            ;;
    esac
done

# Service correlation window
tmux new-window -t "cross-platform-logs" -n "service-correlation"
tmux send-keys -t "cross-platform-logs:service-correlation" "echo '= Service-Level Log Correlation'" C-m

# Create service correlation script
cat > /tmp/service_correlator.py << 'EOF'
#!/usr/bin/env python3
import subprocess
import json
import re
import time
from datetime import datetime
from collections import defaultdict

class ServiceLogCorrelator:
    def __init__(self):
        self.service_logs = defaultdict(list)
        self.correlation_ids = defaultdict(list)

    def get_docker_logs(self, service_name):
        try:
            # Find container for service
            result = subprocess.run(['docker', 'ps', '--format', '{{.Names}}'],
                                  capture_output=True, text=True)
            containers = result.stdout.strip().split('\n')

            service_container = None
            for container in containers:
                if service_name.replace('-', '_') in container.lower():
                    service_container = container
                    break

            if service_container:
                result = subprocess.run(['docker', 'logs', '--tail', '10', '--timestamps',
                                       service_container], capture_output=True, text=True)
                return result.stdout.strip().split('\n')
        except Exception as e:
            print(f"Docker error: {e}")
        return []

    def get_k8s_logs(self, service_name):
        try:
            # Find pod for service
            result = subprocess.run(['kubectl', 'get', 'pods', '--all-namespaces',
                                   '--no-headers'], capture_output=True, text=True)
            pods = result.stdout.strip().split('\n')

            service_pod = None
            for pod_line in pods:
                if service_name in pod_line.lower():
                    pod_parts = pod_line.split()
                    if len(pod_parts) >= 2:
                        service_pod = f"{pod_parts[0]}/{pod_parts[1]}"
                        break

            if service_pod:
                result = subprocess.run(['kubectl', 'logs', '--tail', '10', '--timestamps=true',
                                       service_pod], capture_output=True, text=True)
                return result.stdout.strip().split('\n')
        except Exception as e:
            print(f"Kubernetes error: {e}")
        return []

    def extract_correlation_id(self, log_line):
        # Extract correlation ID from various log formats
        patterns = [
            r'correlation_id[=:]\s*([a-zA-Z0-9-]+)',
            r'trace_id[=:]\s*([a-zA-Z0-9-]+)',
            r'request_id[=:]\s*([a-zA-Z0-9-]+)',
            r'X-Request-ID[=:]\s*([a-zA-Z0-9-]+)',
            r'X-Correlation-ID[=:]\s*([a-zA-Z0-9-]+)'
        ]

        for pattern in patterns:
            match = re.search(pattern, log_line, re.IGNORECASE)
            if match:
                return match.group(1)
        return None

    def parse_log_level(self, log_line):
        if re.search(r'\b(ERROR|CRITICAL|FATAL|SEVERE)\b', log_line, re.IGNORECASE):
            return 'ERROR'
        elif re.search(r'\b(WARN|WARNING|ALERT)\b', log_line, re.IGNORECASE):
            return 'WARNING'
        elif re.search(r'\b(INFO|INFORMATION)\b', log_line, re.IGNORECASE):
            return 'INFO'
        elif re.search(r'\b(DEBUG|TRACE)\b', log_line, re.IGNORECASE):
            return 'DEBUG'
        return 'UNKNOWN'

    def correlate_service_logs(self, services):
        print(f"[{datetime.now().strftime('%H:%M:%S')}] Correlating logs for services: {', '.join(services)}")

        all_correlations = defaultdict(list)

        for service in services:
            # Get logs from all platforms
            docker_logs = self.get_docker_logs(service)
            k8s_logs = self.get_k8s_logs(service)

            all_logs = docker_logs + k8s_logs

            for log_line in all_logs:
                if not log_line.strip():
                    continue

                correlation_id = self.extract_correlation_id(log_line)
                log_level = self.parse_log_level(log_line)

                log_entry = {
                    'service': service,
                    'timestamp': datetime.now(),
                    'level': log_level,
                    'message': log_line,
                    'platform': 'docker' if log_line in docker_logs else 'kubernetes'
                }

                if correlation_id:
                    all_correlations[correlation_id].append(log_entry)

        # Display correlated logs
        self.display_correlations(all_correlations)

    def display_correlations(self, correlations):
        for correlation_id, logs in correlations.items():
            if len(logs) > 1:  # Only show multi-service correlations
                print(f"\n= Correlation ID: {correlation_id}")
                print("=" * 50)

                # Sort logs by timestamp
                logs.sort(key=lambda x: x['timestamp'])

                for log in logs:
                    color_code = {
                        'ERROR': '\033[31m',    # Red
                        'WARNING': '\033[33m',  # Yellow
                        'INFO': '\033[32m',     # Green
                        'DEBUG': '\033[36m',    # Cyan
                        'UNKNOWN': '\033[37m'   # White
                    }.get(log['level'], '\033[37m')

                    reset_color = '\033[0m'

                    print(f"{color_code}[{log['service']}/{log['platform']}] {log['level']}: {log['message'][:100]}...{reset_color}")

    def start_monitoring(self, services, interval_seconds=30):
        print(f"Starting service log correlation monitoring (interval: {interval_seconds}s)")

        while True:
            try:
                self.correlate_service_logs(services)
                time.sleep(interval_seconds)
            except KeyboardInterrupt:
                print("\nCorrelation monitoring stopped")
                break

if __name__ == "__main__":
    import sys

    services_to_monitor = ["user-service", "order-service", "payment-service", "api-gateway"]

    if len(sys.argv) > 1:
        services_to_monitor = sys.argv[1:]

    correlator = ServiceLogCorrelator()
    correlator.start_monitoring(services_to_monitor)
EOF

chmod +x /tmp/service_correlator.py
tmux send-keys -t "cross-platform-logs:service-correlation" "python3 /tmp/service_correlator.py user-service order-service payment-service" C-m

# Error correlation across platforms
tmux new-window -t "cross-platform-logs" -n "error-correlation"
tmux send-keys -t "cross-platform-logs:error-correlation" "echo '=� Error Correlation Across Platforms'" C-m

# Create error correlation script
cat > /tmp/error_correlator.sh << 'EOF'
#!/bin/bash
# Correlate errors across all platforms

echo "=� Error Correlation Across Platforms"
echo "===================================="

# Function to extract errors from different sources
extract_docker_errors() {
    docker ps --format "{{.Names}}" | head -5 | while read container; do
        echo "=== $container (Docker) ==="
        docker logs --tail 5 "$container" 2>&1 | grep -i "error\|exception\|failed" | head -3
        echo ""
    done
}

extract_k8s_errors() {
    echo "=== Kubernetes Pods ==="
    kubectl get pods --all-namespaces --no-headers | grep -E "(Error|CrashLoopBackOff|ImagePullBackOff)" | head -5
    echo ""
}

extract_cloud_errors() {
    echo "=== Cloud Provider Errors ==="
    # AWS CloudTrail errors (if configured)
    aws logs describe-log-groups --log-group-name-prefix "/aws/lambda" 2>/dev/null | \
        jq -r '.logGroups[].logGroupName' | head -3 | while read log_group; do
            echo "$log_group:"
            aws logs filter-log-events --log-group-name "$log_group" \
                --filter-pattern "ERROR" 2>/dev/null | \
                jq -r '.events[].message' | head -2 || echo "No access"
        done
}

# Continuous monitoring
while true; do
    clear
    echo "=� Cross-Platform Error Correlation - $(date)"
    echo "=========================================="

    extract_docker_errors
    extract_k8s_errors
    extract_cloud_errors

    sleep 60
done
EOF

chmod +x /tmp/error_correlator.sh
tmux send-keys -t "cross-platform-logs:error-correlation" "/tmp/error_correlator.sh" C-m

# Performance correlation window
tmux new-window -t "cross-platform-logs" -n "performance-correlation"
tmux send-keys -t "cross-platform-logs:performance-correlation" "echo '=� Performance Correlation Analysis'" C-m

# Monitor performance metrics across platforms
tmux send-keys -t "cross-platform-logs:performance-correlation" "echo 'Container Resource Usage:'; docker stats --no-stream --format 'table {{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}' | head -10" C-m

tmux split-window -h -t "cross-platform-logs:performance-correlation"
tmux send-keys -t "cross-platform-logs:performance-correlation.1" "echo 'Kubernetes Resource Usage:'; kubectl top pods --all-namespaces 2>/dev/null | head -10 || echo 'Metrics server not available'" C-m

# Security event correlation
tmux new-window -t "cross-platform-logs" -n "security-correlation"
tmux send-keys -t "cross-platform-logs:security-correlation" "echo '= Security Event Correlation'" C-m

# Monitor security events across platforms
tmux send-keys -t "cross-platform-logs:security-correlation" "echo 'Security Events (Last 10 minutes):'" C-m
tmux send-keys -t "cross-platform-logs:security-correlation" "
# Docker security events
echo '=== Docker Security ==='
docker events --since 10m --format '{{.Type}} {{.Action}} {{.Actor.Attributes.name}}' 2>/dev/null | grep -E '(kill|die|pause|stop)' || echo 'No recent events'
echo ''

# Kubernetes security events
echo '=== Kubernetes Security ==='
kubectl get events --all-namespaces --field-selector type=Warning --since=10m 2>/dev/null | head -5 || echo 'No recent events'
" C-m

tmux split-window -h -t "cross-platform-logs:security-correlation"
tmux send-keys -t "cross-platform-logs:security-correlation.1" "echo 'Cloud Security Events:'; aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=ConsoleLogin --start-time \$(date -u -d '10 minutes ago' +%Y-%m-%dT%H:%M:%SZ) 2>/dev/null | jq -r '.Events[].EventName' | head -5 || echo 'No CloudTrail access'" C-m

# Attach to cross-platform monitoring session
tmux attach-session -t "cross-platform-logs"
```

**Expected Result:**
A comprehensive cross-platform log correlation dashboard that unifies monitoring across Docker containers, Kubernetes pods, and major cloud providers.

**Explanation:**
This enterprise-grade monitoring system correlates logs and events across multiple platforms, providing unified visibility into your entire infrastructure. The Python correlator tracks requests across services and platforms, while specialized scripts monitor security events, performance metrics, and errors regardless of where they occur.

## Hands-On Exercises

### Exercise 1: Multi-Service Log Dashboard
**Difficulty:** Medium

**Task:**
Create a log monitoring dashboard for a 3-service application (frontend, backend, database) with color-coded severity levels.

**Steps:**
1. Create a tmux session called "service-logs"
2. Set up 3 monitoring panes for each service
3. Implement color coding for ERROR (red), WARNING (yellow), INFO (green)
4. Add an error-only summary pane
5. Include a system resource monitoring pane

**Success Criteria:**
- [ ] tmux session with 2 windows (main-dashboard, errors-only)
- [ ] 3 service log panes with color-coded severity levels
- [ ] Error summary pane showing only ERROR and CRITICAL messages
- [ ] System resource monitoring with memory and CPU usage
- [ ] All panes use appropriate log filtering and highlighting

**Solution:**
```bash
#!/bin/bash
# Exercise 1 Solution

tmux new-session -d -s "service-logs"

# Main dashboard
tmux new-window -t "service-logs" -n "main-dashboard"
tmux send-keys -t "service-logs:main-dashboard" "echo '< Multi-Service Log Dashboard'" C-m
tmux send-keys -t "service-logs:main-dashboard" "echo '<� Frontend:'; tail -f /var/log/nginx/access.log | awk '\$9 >= 400 {print \"\033[31m\" \$0 \"\033[0m\"; next} \$9 >= 300 {print \"\033[33m\" \$0 \"\033[0m\"; next} {print}'" C-m
tmux split-window -h
tmux send-keys -t "service-logs:main-dashboard.1" "echo '� Backend:'; tail -f /var/log/app/application.log | grep -E --color=always '(ERROR|CRITICAL|WARN|INFO).*' | sed 's/ERROR/\x1b[31mERROR\x1b[0m/g; s/CRITICAL/\x1b[35mCRITICAL\x1b[0m/g; s/WARN/\x1b[33mWARN\x1b[0m/g'" C-m
tmux split-window -v
tmux send-keys -t "service-logs:main-dashboard.2" "echo '=� Database:'; tail -f /var/log/postgresql/postgresql.log | grep -E --color=always '(ERROR|FATAL|WARNING).*' | sed 's/ERROR/\x1b[31mERROR\x1b[0m/g; s/FATAL/\x1b[35mFATAL\x1b[0m/g'" C-m

# Errors only
tmux new-window -t "service-logs" -n "errors-only"
tmux send-keys -t "service-logs:errors-only" "echo '=� Error-Only Monitoring'" C-m
tmux send-keys -t "service-logs:errors-only" "tail -f /var/log/app/application.log | grep -E --line-buffered '(ERROR|CRITICAL)' | grep --color=always -E '(ERROR|CRITICAL)'" C-m

tmux attach-session -t "service-logs"
```

---

### Exercise 2: JSON Log Parser with Correlation
**Difficulty:** Hard

**Task:**
Build a JSON log monitoring system that correlates requests across multiple microservices using correlation IDs.

**Steps:**
1. Create a tmux session monitoring 3 microservice JSON log files
2. Parse JSON logs using jq to extract correlation IDs, service names, and response times
3. Correlate logs by correlation ID across services
4. Highlight slow requests (>1000ms) and errors
5. Display a summary of active request chains

**Success Criteria:**
- [ ] tmux session with 3 windows (correlation-dashboard, slow-requests, active-chains)
- [ ] JSON log parsing with jq extracting correlation IDs and metrics
- [ ] Request correlation across services showing complete request flows
- [ ] Slow request highlighting with response time filtering
- [ ] Active request chain monitoring showing multi-service interactions

**Solution:**
```bash
#!/bin/bash
# Exercise 2 Solution

tmux new-session -d -s "json-correlation"

# Correlation dashboard
tmux new-window -t "json-correlation" -n "correlation-dashboard"
tmux send-keys -t "json-correlation:correlation-dashboard" "echo '= JSON Log Correlation Dashboard'" C-m
tmux send-keys -t "json-correlation:correlation-dashboard" "tail -f /var/log/user-service/app.log /var/log/order-service/app.log | jq -c --unbuffered 'select(.correlation_id) | {service: .service_name, correlation_id: .correlation_id, level: .level, response_time: .response_time}' | sort -t: -k2" C-m

# Slow requests
tmux new-window -t "json-correlation" -n "slow-requests"
tmux send-keys -t "json-correlation:slow-requests" "echo '� Slow Requests (>1000ms)'" C-m
tmux send-keys -t "json-correlation:slow-requests" "tail -f /var/log/*/app.log | jq -c --unbuffered 'select(.response_time > 1000) | {service: .service_name, correlation_id: .correlation_id, response_time: .response_time, endpoint: .endpoint}' | awk '{print \"\033[33m\" \$0 \"\033[0m\"}'" C-m

# Active chains
tmux new-window -t "json-correlation" -n "active-chains"
tmux send-keys -t "json-correlation:active-chains" "echo '� Active Request Chains'" C-m
tmux send-keys -t "json-correlation:active-chains" "tail -f /var/log/*/app.log | jq -c --unbuffered 'select(.correlation_id) | {timestamp: .timestamp, service: .service_name, correlation_id: .correlation_id, action: .action}' | sort -k2 | uniq -c" C-m

tmux attach-session -t "json-correlation"
```

---

### Exercise 3: Intelligent Log Alerting System
**Difficulty:** Hard

**Task:**
Create an intelligent log monitoring system that detects patterns, anomalies, and sends alerts for critical issues.

**Steps:**
1. Set up monitoring for multiple log sources with pattern detection
2. Implement anomaly detection for error rate spikes and response time anomalies
3. Create an alerting system that tracks alert frequency and prevents alert fatigue
4. Build a statistics dashboard showing alert trends and patterns
5. Add rate limiting to prevent notification spam

**Success Criteria:**
- [ ] Multi-source log monitoring with intelligent pattern detection
- [ ] Anomaly detection for error rates and response times
- [ ] Alert rate limiting and fatigue prevention
- [ ] Real-time statistics dashboard with alert trends
- [ ] Pattern learning and adaptive alerting thresholds

**Solution:**
```bash
#!/bin/bash
# Exercise 3 Solution

tmux new-session -d -s "intelligent-alerts"

# Pattern detection
tmux new-window -t "intelligent-alerts" -n "pattern-detection"
tmux send-keys -t "intelligent-alerts:pattern-detection" "echo '=
 Intelligent Pattern Detection'" C-m
tmux send-keys -t "intelligent-alerts:pattern-detection" "tail -f /var/log/app/application.log | awk '/database connection failed/ {print \"\033[31m[CRITICAL]\033[0m \" \$0} /out of memory/ {print \"\033[35m[CRITICAL]\033[0m \" \$0} /authentication failed/ {print \"\033[33m[WARNING]\033[0m \" \$0}'" C-m

# Anomaly detection
tmux new-window -t "intelligent-alerts" -n "anomaly-detection"
tmux send-keys -t "intelligent-alerts:anomaly-detection" "echo '> Anomaly Detection'" C-m
tmux send-keys -t "intelligent-alerts:anomaly-detection" "echo 'Error Rate Monitoring:'; tail -f /var/log/app/application.log | grep -c 'ERROR' | while read count; do if [ \$count -gt 10 ]; then echo \"\033[31m=� ERROR RATE SPIKE: \$count errors/min\033[0m\"; fi; sleep 60; done" C-m

# Statistics dashboard
tmux new-window -t "intelligent-alerts" -n "statistics"
tmux send-keys -t "intelligent-alerts:statistics" "echo '=� Alert Statistics Dashboard'" C-m
tmux send-keys -t "intelligent-alerts:statistics" "watch -n 60 'echo \"Time: \$(date)\"; echo \"Critical Alerts: \$(grep -c CRITICAL /tmp/alerts.log 2>/dev/null || echo 0)\"; echo \"Warning Alerts: \$(grep -c WARNING /tmp/alerts.log 2>/dev/null || echo 0)\"'" C-m

tmux attach-session -t "intelligent-alerts"
```

## Real-World Use Cases

### Use Case 1: E-commerce Platform Real-time Monitoring
**Scenario:** Large e-commerce platform monitoring user transactions, payments, and inventory systems.

```bash
#!/bin/bash
# E-commerce platform log monitoring

tmux new-session -d -s "ecommerce-logs"

# Transaction monitoring
tmux new-window -t "ecommerce-logs" -n "transactions"
tmux send-keys -t "ecommerce-logs:transactions" "echo '=� Transaction Monitoring'" C-m
tmux send-keys -t "ecommerce-logs:transactions" "tail -f /var/log/payment-service/app.log | jq -c 'select(.event_type == \"payment\") | {timestamp: .timestamp, amount: .amount, status: .status, user_id: .user_id}'" C-m

# Inventory monitoring
tmux new-window -t "ecommerce-logs" -n "inventory"
tmux send-keys -t "ecommerce-logs:inventory" "echo '=� Inventory System Logs'" C-m
tmux send-keys -t "ecommerce-logs:inventory" "tail -f /var/log/inventory-service/app.log | grep -E --color=always '(out_of_stock|low_inventory|restock)'" C-m

tmux attach-session -t "ecommerce-logs"
```

### Use Case 2: Financial Services Compliance Monitoring
**Scenario:** Bank monitoring all transactions for compliance, fraud detection, and audit requirements.

```bash
#!/bin/bash
# Financial services compliance monitoring

tmux new-session -d -s "finance-compliance"

# Transaction compliance
tmux new-window -t "finance-compliance" -n "compliance"
tmux send-keys -t "finance-compliance:compliance" "echo '<� Transaction Compliance Monitoring'" C-m
tmux send-keys -t "finance-compliance:compliance" "tail -f /var/log/transactions/app.log | jq -c 'select(.amount > 10000 or .country == \"high-risk\") | {timestamp: .timestamp, transaction_id: .id, amount: .amount, risk_score: .risk_score}' | awk '{print \"\033[31m[HIGH-RISK]\033[0m \" \$0}'" C-m

# Fraud detection
tmux new-window -t "finance-compliance" -n "fraud-detection"
tmux send-keys -t "finance-compliance:fraud-detection" "echo '=� Fraud Detection System'" C-m
tmux send-keys -t "finance-compliance:fraud-detection" "tail -f /var/log/fraud-detection/app.log | grep -i --line-buffered 'fraud\|suspicious\|blocked' | grep --color=always -E '(fraud|suspicious|blocked)'" C-m

tmux attach-session -t "finance-compliance"
```

### Use Case 3: Healthcare System Patient Data Monitoring
**Scenario:** Hospital system monitoring patient records, appointments, and medical device logs with HIPAA compliance.

```bash
#!/bin/bash
# Healthcare system monitoring

tmux new-session -d -s "healthcare-logs"

# Patient data access
tmux new-window -t "healthcare-logs" -n "patient-access"
tmux send-keys -t "healthcare-logs:patient-access" "echo '<� Patient Data Access Monitoring'" C-m
tmux send-keys -t "healthcare-logs:patient-access" "tail -f /var/log/patient-service/app.log | jq -c 'select(.access_type == \"patient_record\") | {timestamp: .timestamp, user_id: .user_id, patient_id: .patient_id, action: .action}' | grep -E '(delete|export|bulk)'" C-m

# Medical device monitoring
tmux new-window -t "healthcare-logs" -n "medical-devices"
tmux send-keys -t "healthcare-logs:medical-devices" "echo '>z Medical Device Status Logs'" C-m
tmux send-keys -t "healthcare-logs:medical-devices" "tail -f /var/log/medical-devices/app.log | grep -E --color=always '(error|malfunction|critical|offline)'" C-m

tmux attach-session -t "healthcare-logs"
```

## P Pro Tips & Best Practices

### Tip 1: Use Log Buffering for High-Volume Systems
Implement intelligent buffering to prevent terminal overload:

```bash
# Use named pipes for log buffering
mkfifo /tmp/log_buffer
tail -f /var/log/app.log > /tmp/log_buffer &
grep "ERROR" /tmp/log_buffer | head -100
```

### Tip 2: Implement Smart Log Rotation
Rotate log displays to show the most relevant information:

```bash
# Rotate through different log views automatically
for view in "errors" "warnings" "performance" "security"; do
    clear
    echo "=== $view view ==="
    case $view in
        "errors") tail -f log.log | grep ERROR ;;
        "warnings") tail -f log.log | grep WARN ;;
        "performance") tail -f log.log | grep "slow\|timeout" ;;
        "security") tail -f log.log | grep "auth\|security" ;;
    esac
    sleep 300  # 5 minutes per view
done
```

### Tip 3: Use Context-Aware Color Coding
Implement semantic coloring based on log content and context:

```bash
# Color code based on service and severity
tail -f app.log | awk '
/USER-SERVICE/ { if(/ERROR/) print "\033[31m" $0 "\033[0m"; else print "\033[36m" $0 "\033[0m" }
/PAYMENT-SERVICE/ { if(/ERROR/) print "\033[35m" $0 "\033[0m"; else print "\033[33m" $0 "\033[0m" }
{ print }
'
```

### Tip 4: Create Intelligent Log Summaries
Generate real-time summaries from log streams:

```bash
# Create rolling summaries
tail -f app.log | awk '
/ERROR/ { errors++ }
/WARN/ { warnings++ }
/INFO/ { infos++ }
NR % 100 == 0 {
    printf "Summary (last 100 lines): Errors: %d, Warnings: %d, Info: %d\n", errors, warnings, infos
    errors=warnings=infos=0
}
'
```

### Tip 5: Implement Log Sampling for Performance
Sample high-volume logs to maintain performance:

```bash
# Sample 1 in 10 log lines for high-volume streams
tail -f high_volume.log | awk 'NR % 10 == 0' | grep ERROR
```

### Tip 6: Use tmux Hooks for Log-Based Actions
Trigger tmux actions based on log content:

```bash
# Alert on critical errors in logs
tmux set-hook -g alert-bell 'command-prompt -p "Alert detected! View logs?" "run-shell \"tail -n 20 /var/log/critical.log\""'

# Monitor logs and trigger tmux alerts
tail -f /var/log/app.log | grep CRITICAL && tmux display-message "=� CRITICAL ERROR DETECTED!"
```

### Tip 7: Create Log Persistence Sessions
Use tmux continuous sessions to maintain log monitoring across reboots:

```bash
# Create persistent log monitoring session
tmux new-session -d -s "persistent-logs" -c /var/log
tmux send-keys -t "persistent-logs" "tail -f application.log" C-m

# Add to .tmux.conf for automatic restoration
new-session -s "persistent-logs" -c /var/log
send-keys "tail -f application.log" C-m
```

**Best Practices:**
-  DO: Use appropriate log levels and filtering to reduce noise
-  DO: Implement rate limiting for high-volume log streams
-  DO: Color code logs by severity for quick visual scanning
-  DO: Use structured logging (JSON) for better parsing and correlation
-  DO: Monitor your monitoring tools to ensure they don't become the bottleneck
-  DO: Implement log rotation to prevent disk space issues
- L DON'T: Monitor every log line in high-volume systems without sampling
- L DON'T: Ignore log timestamps and correlation IDs
- L DON'T: Store sensitive information in log monitoring scripts
- L DON'T: Forget to handle log file rotation gracefully
- L DON'T: Use blocking operations in log monitoring pipelines

## Common Pitfalls & Troubleshooting

### Pitfall 1: Terminal Buffer Overflow
**Symptom:** Log monitoring becomes slow or unresponsive with high-volume logs
**Cause:** tmux terminal buffer fills up and consumes excessive memory
**Solution:** Implement buffer limits and log sampling:

```bash
# Limit terminal history and use log sampling
tmux set-option -g history-limit 1000
tail -f high_volume.log | awk 'NR % 10 == 0'  # Sample every 10th line
```

### Pitfall 2: Pipe Buffer Blocking
**Symptom:** Log processing stops when downstream command can't keep up
**Cause:** Unix pipe buffer fills and blocks upstream processes
**Solution:** Use non-buffering techniques and flow control:

```bash
# Use stdbuf to control buffering
tail -f app.log | stdbuf -o0 grep ERROR | stdbuf -o0 awk '{print}'

# Or use named pipes for better control
mkfifo /tmp/log_pipe
tail -f app.log > /tmp/log_pipe &
grep ERROR < /tmp/log_pipe
```

### Pitfall 3: JSON Parsing Failures
**Symptom:** jq command fails on malformed JSON logs
**Cause:** Log files contain partial or malformed JSON entries
**Solution:** Implement robust JSON parsing with error handling:

```bash
# Handle malformed JSON gracefully
tail -f app.log | while read line; do
    echo "$line" | jq -e . > /dev/null 2>&1 && echo "$line" | jq '.level, .message' || echo "Invalid JSON: $line"
done
```

### Pitfall 4: File Rotation Issues
**Symptom:** Log monitoring stops when log files are rotated
**Cause:** tail command doesn't follow file across rotations
**Solution:** Use tail -F instead of tail -f:

```bash
# Use -F flag to follow file across rotations
tail -F /var/log/app/application.log

# Or implement custom rotation handling
while true; do
    tail -f /var/log/app/application.log
    sleep 1  # Brief pause to detect file changes
done
```

### Pitfall 5: Memory Leaks in Long-Running Scripts
**Symptom:** Log monitoring scripts consume increasing amounts of memory
**Cause:** Variables or data structures accumulate without cleanup
**Solution:** Implement periodic cleanup and memory management:

```bash
# Periodic cleanup in monitoring scripts
cleanup_count=0
tail -f app.log | while read line; do
    # Process log line
    echo "$line" | grep ERROR

    # Cleanup every 1000 lines
    cleanup_count=$((cleanup_count + 1))
    if [ $cleanup_count -gt 1000 ]; then
        # Clear accumulated data
        unset cleanup_count
        cleanup_count=0
    fi
done
```

## Quick Reference

| Command | Description | Example |
|---------|-------------|---------|
| `tail -f file.log` | Follow log file in real-time | `tail -f /var/log/app.log` |
| `grep -E pattern` | Pattern matching with regex | `tail -f log | grep -E "(ERROR|WARN)"` |
| `jq -c .field` | Parse JSON logs compactly | `tail -f app.json | jq -c .level` |
| `awk '{print $1, $NF}'` | Extract specific fields | `tail -f log | awk '{print $1, $4}'` |
| `sed 's/ERROR/\\x1b[31mERROR\\x1b[0m/g'` | Color text output | `tail -f log | sed 's/ERROR/\x1b[31mERROR\x1b[0m/g'` |
| `stdbuf -o0 command` | Disable output buffering | `tail -f log | stdbuf -o0 grep ERROR` |
| `pv -L rate` | Rate limit output | `tail -f log | pv -q -l -L 100` |

## What's Next

In the next lesson, you'll learn:
- Docker container log monitoring and management strategies
- Kubernetes pod log aggregation across clusters
- Container orchestration workflow automation
- Multi-environment deployment monitoring
- Building comprehensive containerized application monitoring systems

**Recommended Practice:**
Set up a basic log monitoring dashboard for your current application and spend time understanding the log patterns and optimizing the filters for your specific needs.

**Additional Resources:**
- [GNU Awk User's Guide](https://www.gnu.org/software/gawk/manual/)
- [jq Manual](https://stedolan.github.io/jq/manual/)
- [Linux Log Management Best Practices](https://www.linux.org/docs/linux_log_management.html)
