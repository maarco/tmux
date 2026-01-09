# 26: Docker & Kubernetes Workflows

**Module:** Module 5 - Integration Patterns & Professional Workflows
**Lesson Duration:** 30-35 minutes
**Skill Level:** Advanced

## Learning Objectives

By the end of this lesson, you will be able to:
- Build comprehensive Docker container monitoring dashboards with tmux
- Monitor and manage Kubernetes pods, deployments, and services in real-time
- Create automated container orchestration workflows
- Implement multi-environment deployment monitoring (dev, staging, production)
- Design container health monitoring and auto-recovery systems

## Overview

This lesson transforms your tmux setup into a powerful container orchestration command center. You'll learn to monitor Docker containers, Kubernetes clusters, and multi-environment deployments with intelligent automation and real-time visibility into your containerized infrastructure.

**Why This Matters:**
Modern applications run in containers across distributed infrastructure. When you can see container health, resource usage, and deployment status in real-time, you can respond to issues instantly and maintain high availability. Tmux provides the perfect platform for building comprehensive container monitoring dashboards that replace multiple kubectl commands, Docker Desktop windows, and cloud consoles.

## Core Concepts

### Container Lifecycle Management
Containers have distinct lifecycle states that need monitoring:
- **Created**: Container initialized but not running
- **Running**: Container actively executing
- **Paused**: Container execution suspended
- **Restarting**: Container automatically restarting after failure
- **Exited**: Container stopped (successfully or with error)
- **Dead**: Container in unrecoverable state

### Kubernetes Resource Hierarchy
Understanding K8s resource relationships enables effective monitoring:
- **Cluster**: Top-level infrastructure containing nodes
- **Namespace**: Logical separation of resources
- **Deployment**: Declarative application management
- **ReplicaSet**: Ensures desired pod count
- **Pod**: Smallest deployable unit containing containers
- **Service**: Network abstraction for pod access

### Container Health Patterns
Effective health monitoring tracks multiple dimensions:
- **Liveness Probes**: Is the container alive and responsive?
- **Readiness Probes**: Is the container ready to accept traffic?
- **Startup Probes**: Has the container successfully started?
- **Resource Usage**: CPU, memory, disk, network utilization

## Command Reference

### Docker Container Management

**Container Listing and Inspection:**
```bash
docker ps                                    # List running containers
docker ps -a                                 # List all containers (including stopped)
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
docker inspect <container-id>               # Detailed container information
docker stats                                 # Real-time resource usage
docker stats --no-stream                     # One-time resource snapshot
```

**Container Logs and Health:**
```bash
docker logs -f <container-name>             # Follow container logs
docker logs --tail 100 <container-name>     # Last 100 log lines
docker exec -it <container-name> /bin/bash  # Interactive shell in container
docker top <container-name>                 # Container processes
```

**Container Operations:**
```bash
docker start <container-name>               # Start stopped container
docker stop <container-name>                # Stop running container
docker restart <container-name>             # Restart container
docker rm <container-name>                  # Remove container
docker system prune -a                      # Clean up unused resources
```

### Kubernetes Cluster Management

**Pod and Deployment Management:**
```bash
kubectl get pods --all-namespaces           # List all pods
kubectl get deployments -n <namespace>      # List deployments in namespace
kubectl describe pod <pod-name>             # Detailed pod information
kubectl logs -f <pod-name>                  # Follow pod logs
kubectl logs -f <pod-name> -c <container>   # Logs from specific container
```

**Cluster Resource Monitoring:**
```bash
kubectl top nodes                           # Node resource usage
kubectl top pods --all-namespaces           # Pod resource usage
kubectl get events --all-namespaces         # Cluster events
kubectl get services --all-namespaces       # List all services
```

**Cluster Operations:**
```bash
kubectl scale deployment <name> --replicas=3        # Scale deployment
kubectl rollout status deployment/<name>            # Deployment rollout status
kubectl rollout restart deployment/<name>           # Restart deployment
kubectl delete pod <pod-name>                       # Delete pod (triggers recreation)
kubectl exec -it <pod-name> -- /bin/bash           # Shell into pod
```

### Tmux Window Management for Containers

**Container Monitoring Layout:**
```bash
tmux new-window -n "docker-stats"
tmux new-window -n "container-logs"
tmux new-window -n "k8s-pods"
tmux new-window -n "k8s-deployments"
tmux new-window -n "cluster-health"
```

**Multi-Pane Container Dashboard:**
```bash
# 2x2 container monitoring grid
tmux split-window -h
tmux split-window -v
tmux select-pane -t 0
tmux split-window -v
```

## Practical Examples

### Example 1: Comprehensive Docker Container Monitoring Dashboard

**Scenario:** Monitor multiple Docker containers for a microservices application with real-time stats and logs.

**Solution:**
```bash
#!/bin/bash
# docker-monitor.sh - Comprehensive Docker container monitoring

# Get all running containers
CONTAINERS=$(docker ps --format "{{.Names}}")

if [ -z "$CONTAINERS" ]; then
    echo "No running Docker containers found"
    exit 1
fi

# Create Docker monitoring session
tmux new-session -d -s "docker-monitor"

# Main container dashboard window
tmux new-window -t "docker-monitor" -n "container-dashboard"
tmux send-keys -t "docker-monitor:container-dashboard" "echo '=3 Docker Container Dashboard'" C-m
tmux send-keys -t "docker-monitor:container-dashboard" "echo 'Running containers: $(docker ps -q | wc -l)'" C-m
tmux send-keys -t "docker-monitor:container-dashboard" "echo 'Started: $(date)'" C-m

# Create 2x2 grid for container stats
tmux send-keys -t "docker-monitor:container-dashboard" "echo '=� Container Resource Usage'" C-m
tmux send-keys -t "docker-monitor:container-dashboard" "docker stats --format 'table {{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.NetIO}}'" C-m
tmux split-window -h
tmux send-keys -t "docker-monitor:container-dashboard.1" "echo '= Container Status'" C-m
tmux send-keys -t "docker-monitor:container-dashboard.1" "watch -n 5 'docker ps --format \"table {{.Names}}\t{{.Status}}\t{{.Ports}}\"'" C-m
tmux split-window -v
tmux send-keys -t "docker-monitor:container-dashboard.2" "echo '=� Docker System Resources'" C-m
tmux send-keys -t "docker-monitor:container-dashboard.2" "watch -n 10 'docker system df'" C-m
tmux select-pane -t 1
tmux split-window -v
tmux send-keys -t "docker-monitor:container-dashboard.3" "echo '< Docker Networks'" C-m
tmux send-keys -t "docker-monitor:container-dashboard.3" "watch -n 15 'docker network ls'" C-m

# Container logs window
tmux new-window -t "docker-monitor" -n "container-logs"
tmux send-keys -t "docker-monitor:container-logs" "echo '=� Container Logs'" C-m

# Create panes for first 4 containers
container_array=($CONTAINERS)
for i in "${!container_array[@]}"; do
    container="${container_array[$i]}"

    if [ $i -eq 0 ]; then
        # First container (top-left)
        tmux send-keys -t "docker-monitor:container-logs" "echo '=== $container ==='; docker logs -f --tail 20 $container 2>&1" C-m
        tmux split-window -h
    elif [ $i -eq 1 ]; then
        # Second container (top-right)
        tmux send-keys -t "docker-monitor:container-logs.1" "echo '=== $container ==='; docker logs -f --tail 20 $container 2>&1" C-m
        tmux split-window -v
    elif [ $i -eq 2 ]; then
        # Third container (bottom-left)
        tmux send-keys -t "docker-monitor:container-logs.2" "echo '=== $container ==='; docker logs -f --tail 20 $container 2>&1" C-m
        tmux select-pane -t 1
        tmux split-window -v
    elif [ $i -eq 3 ]; then
        # Fourth container (bottom-right)
        tmux send-keys -t "docker-monitor:container-logs.3" "echo '=== $container ==='; docker logs -f --tail 20 $container 2>&1" C-m
        break  # Only monitor first 4 containers in grid
    fi
done

# Container health monitoring window
tmux new-window -t "docker-monitor" -n "health-monitoring"
tmux send-keys -t "docker-monitor:health-monitoring" "echo '<� Container Health Monitoring'" C-m

# Create health monitoring script
cat > /tmp/docker_health_monitor.sh << 'EOF'
#!/bin/bash
# Docker container health monitoring

check_container_health() {
    local container=$1

    # Check if container is running
    status=$(docker inspect --format='{{.State.Status}}' "$container" 2>/dev/null)

    if [ "$status" != "running" ]; then
        echo "=� $container is NOT running (Status: $status)"
        return 1
    fi

    # Check health status if healthcheck is defined
    health=$(docker inspect --format='{{.State.Health.Status}}' "$container" 2>/dev/null)

    if [ "$health" = "unhealthy" ]; then
        echo "L $container is UNHEALTHY"
        return 1
    elif [ "$health" = "healthy" ]; then
        echo " $container is healthy"
    else
        echo "� $container is running (no healthcheck)"
    fi

    # Check resource usage
    stats=$(docker stats --no-stream --format "{{.Container}}: CPU {{.CPUPerc}}, Memory {{.MemUsage}}" "$container")
    echo "   =� $stats"

    return 0
}

monitor_all_containers() {
    while true; do
        clear
        echo "<� Docker Container Health Report - $(date)"
        echo "=========================================="
        echo ""

        for container in $(docker ps --format "{{.Names}}"); do
            check_container_health "$container"
            echo ""
        done

        echo "=========================================="
        echo "Total containers running: $(docker ps -q | wc -l)"
        echo "Next check in 30 seconds..."

        sleep 30
    done
}

monitor_all_containers
EOF

chmod +x /tmp/docker_health_monitor.sh
tmux send-keys -t "docker-monitor:health-monitoring" "/tmp/docker_health_monitor.sh" C-m

# Docker Compose services window (if docker-compose is available)
if command -v docker-compose &> /dev/null; then
    tmux new-window -t "docker-monitor" -n "compose-services"
    tmux send-keys -t "docker-monitor:compose-services" "echo '<� Docker Compose Services'" C-m
    tmux send-keys -t "docker-monitor:compose-services" "watch -n 10 'docker-compose ps 2>/dev/null || echo \"No docker-compose.yml in current directory\"'" C-m
fi

# Container events window
tmux new-window -t "docker-monitor" -n "events"
tmux send-keys -t "docker-monitor:events" "echo '� Docker Events Stream'" C-m
tmux send-keys -t "docker-monitor:events" "docker events --format '{{.Time}}: {{.Type}} {{.Action}} {{.Actor.Attributes.name}}' | awk '{print \"\033[36m\" \$0 \"\033[0m\"}'" C-m

# Image management window
tmux new-window -t "docker-monitor" -n "images"
tmux send-keys -t "docker-monitor:images" "echo '=� Docker Images'" C-m
tmux send-keys -t "docker-monitor:images" "watch -n 30 'docker images --format \"table {{.Repository}}\t{{.Tag}}\t{{.Size}}\t{{.CreatedSince}}\"'" C-m

# Volume management window
tmux new-window -t "docker-monitor" -n "volumes"
tmux send-keys -t "docker-monitor:volumes" "echo '=� Docker Volumes'" C-m
tmux send-keys -t "docker-monitor:volumes" "watch -n 60 'docker volume ls'" C-m
tmux split-window -h
tmux send-keys -t "docker-monitor:volumes.1" "echo 'Volume Details:'; docker volume ls -q | while read vol; do echo \"=== \$vol ===\"; docker volume inspect \$vol | jq -r '.[0] | \"Mountpoint: \\(.Mountpoint)\\nDriver: \\(.Driver)\"'; echo; done" C-m

# Attach to the Docker monitoring session
tmux attach-session -t "docker-monitor"
```

**Expected Result:**
A comprehensive Docker monitoring dashboard with 7 specialized windows tracking container stats, logs, health, compose services, events, images, and volumes.

**Explanation:**
This professional Docker monitoring setup provides complete visibility into your containerized environment. The dashboard monitors resource usage, container health, real-time logs, and system events, enabling you to spot and resolve issues before they impact your application.

---

### Example 2: Kubernetes Multi-Cluster Monitoring Dashboard

**Scenario:** Monitor multiple Kubernetes clusters with pod status, deployment health, and resource usage tracking.

**Solution:**
```bash
#!/bin/bash
# k8s-cluster-monitor.sh - Kubernetes multi-cluster monitoring

# Kubernetes contexts to monitor
CONTEXTS=$(kubectl config get-contexts -o name)

if [ -z "$CONTEXTS" ]; then
    echo "No Kubernetes contexts configured"
    exit 1
fi

# Create Kubernetes monitoring session
tmux new-session -d -s "k8s-monitor"

# Main cluster overview window
tmux new-window -t "k8s-monitor" -n "cluster-overview"
tmux send-keys -t "k8s-monitor:cluster-overview" "echo '8 Kubernetes Cluster Overview'" C-m
tmux send-keys -t "k8s-monitor:cluster-overview" "echo 'Active contexts: $(kubectl config get-contexts -o name | wc -l)'" C-m
tmux send-keys -t "k8s-monitor:cluster-overview" "echo 'Current context: $(kubectl config current-context)'" C-m

# Cluster status grid
tmux send-keys -t "k8s-monitor:cluster-overview" "echo '=� Cluster Status'" C-m
tmux send-keys -t "k8s-monitor:cluster-overview" "watch -n 10 'kubectl get nodes; echo; kubectl get namespaces; echo; kubectl get deployments --all-namespaces | head -10'" C-m

tmux split-window -h
tmux send-keys -t "k8s-monitor:cluster-overview.1" "echo '� Cluster Resources'" C-m
tmux send-keys -t "k8s-monitor:cluster-overview.1" "watch -n 15 'kubectl top nodes 2>/dev/null || echo \"Metrics server not available\"; echo; kubectl top pods --all-namespaces 2>/dev/null | head -10 || echo \"No pod metrics\"'" C-m

# Pod monitoring window
tmux new-window -t "k8s-monitor" -n "pod-status"
tmux send-keys -t "k8s-monitor:pod-status" "echo '=3 Pod Status Monitoring'" C-m

# Create pod status monitoring script
cat > /tmp/k8s_pod_monitor.sh << 'EOF'
#!/bin/bash
# Kubernetes pod status monitoring

monitor_pods() {
    while true; do
        clear
        echo "=3 Kubernetes Pod Status - $(date)"
        echo "=========================================="
        echo ""

        # Show pods by status
        echo "=� Running Pods:"
        kubectl get pods --all-namespaces --field-selector=status.phase=Running 2>/dev/null | head -10
        echo ""

        echo "=4 Failed/Error Pods:"
        kubectl get pods --all-namespaces --field-selector=status.phase!=Running,status.phase!=Succeeded 2>/dev/null
        echo ""

        echo "= Pending Pods:"
        kubectl get pods --all-namespaces --field-selector=status.phase=Pending 2>/dev/null
        echo ""

        echo "� Recent Events:"
        kubectl get events --all-namespaces --sort-by='.lastTimestamp' 2>/dev/null | grep -E "(Warning|Error)" | tail -5
        echo ""

        echo "Next update in 15 seconds..."
        sleep 15
    done
}

monitor_pods
EOF

chmod +x /tmp/k8s_pod_monitor.sh
tmux send-keys -t "k8s-monitor:pod-status" "/tmp/k8s_pod_monitor.sh" C-m

# Deployment monitoring window
tmux new-window -t "k8s-monitor" -n "deployments"
tmux send-keys -t "k8s-monitor:deployments" "echo '=� Deployment Status'" C-m

tmux split-window -h
tmux send-keys -t "k8s-monitor:deployments.0" "echo 'Production Deployments:'; watch -n 10 'kubectl get deployments -n production 2>/dev/null || kubectl get deployments --all-namespaces | grep production'" C-m
tmux send-keys -t "k8s-monitor:deployments.1" "echo 'Staging Deployments:'; watch -n 10 'kubectl get deployments -n staging 2>/dev/null || kubectl get deployments --all-namespaces | grep staging'" C-m

# Pod logs window
tmux new-window -t "k8s-monitor" -n "pod-logs"
tmux send-keys -t "k8s-monitor:pod-logs" "echo '=� Pod Logs'" C-m

# Get first few pods for log monitoring
PODS=$(kubectl get pods --all-namespaces -o custom-columns=NAMESPACE:.metadata.namespace,NAME:.metadata.name --no-headers | head -4)

if [ -n "$PODS" ]; then
    pod_count=0
    while IFS= read -r pod_line; do
        namespace=$(echo "$pod_line" | awk '{print $1}')
        pod_name=$(echo "$pod_line" | awk '{print $2}')

        if [ $pod_count -eq 0 ]; then
            tmux send-keys -t "k8s-monitor:pod-logs" "echo '=== $namespace/$pod_name ==='; kubectl logs -f --tail=20 -n $namespace $pod_name 2>&1" C-m
            tmux split-window -h
        elif [ $pod_count -eq 1 ]; then
            tmux send-keys -t "k8s-monitor:pod-logs.1" "echo '=== $namespace/$pod_name ==='; kubectl logs -f --tail=20 -n $namespace $pod_name 2>&1" C-m
            tmux split-window -v
        elif [ $pod_count -eq 2 ]; then
            tmux send-keys -t "k8s-monitor:pod-logs.2" "echo '=== $namespace/$pod_name ==='; kubectl logs -f --tail=20 -n $namespace $pod_name 2>&1" C-m
            tmux select-pane -t 1
            tmux split-window -v
        elif [ $pod_count -eq 3 ]; then
            tmux send-keys -t "k8s-monitor:pod-logs.3" "echo '=== $namespace/$pod_name ==='; kubectl logs -f --tail=20 -n $namespace $pod_name 2>&1" C-m
            break
        fi

        pod_count=$((pod_count + 1))
    done <<< "$PODS"
fi

# Service monitoring window
tmux new-window -t "k8s-monitor" -n "services"
tmux send-keys -t "k8s-monitor:services" "echo '< Kubernetes Services'" C-m
tmux send-keys -t "k8s-monitor:services" "watch -n 15 'kubectl get services --all-namespaces -o wide'" C-m

tmux split-window -h
tmux send-keys -t "k8s-monitor:services.1" "echo 'Ingress Resources:'; watch -n 20 'kubectl get ingress --all-namespaces 2>/dev/null || echo \"No ingress resources\"'" C-m

# Cluster events window
tmux new-window -t "k8s-monitor" -n "events"
tmux send-keys -t "k8s-monitor:events" "echo '� Cluster Events Stream'" C-m
tmux send-keys -t "k8s-monitor:events" "kubectl get events --all-namespaces --watch 2>/dev/null | awk '\$1 == \"ADDED\" || \$1 == \"MODIFIED\" {print \"\033[36m\" \$0 \"\033[0m\"; next} \$1 ~ /Warning/ {print \"\033[33m\" \$0 \"\033[0m\"; next} {print}'" C-m

# Resource quotas and limits
tmux new-window -t "k8s-monitor" -n "resources"
tmux send-keys -t "k8s-monitor:resources" "echo '=� Resource Quotas and Limits'" C-m
tmux send-keys -t "k8s-monitor:resources" "watch -n 30 'kubectl get resourcequotas --all-namespaces 2>/dev/null || echo \"No resource quotas\"; echo; kubectl describe nodes | grep -A 5 \"Allocated resources\"'" C-m

# Auto-scaling monitoring
tmux new-window -t "k8s-monitor" -n "autoscaling"
tmux send-keys -t "k8s-monitor:autoscaling" "echo '= Horizontal Pod Autoscaling'" C-m
tmux send-keys -t "k8s-monitor:autoscaling" "watch -n 10 'kubectl get hpa --all-namespaces 2>/dev/null || echo \"No HPA configured\"'" C-m

tmux split-window -h
tmux send-keys -t "k8s-monitor:autoscaling.1" "echo 'Vertical Pod Autoscaling:'; watch -n 15 'kubectl get vpa --all-namespaces 2>/dev/null || echo \"No VPA configured\"'" C-m

# Attach to Kubernetes monitoring session
tmux attach-session -t "k8s-monitor"
```

**Expected Result:**
A comprehensive Kubernetes monitoring dashboard with 8 specialized windows tracking cluster status, pods, deployments, logs, services, events, resources, and autoscaling.

**Explanation:**
This enterprise-grade K8s monitoring setup provides complete visibility into your Kubernetes infrastructure. The dashboard tracks pod health, deployment status, resource usage, and cluster events in real-time, enabling proactive issue detection and rapid response.

---

### Example 3: Multi-Environment Deployment Monitoring

**Scenario:** Monitor deployments across development, staging, and production environments with automated health checks.

**Solution:**
```bash
#!/bin/bash
# multi-env-monitor.sh - Multi-environment deployment monitoring

ENVIRONMENTS=("development" "staging" "production")

# Create multi-environment monitoring session
tmux new-session -d -s "multi-env"

# Main environment overview window
tmux new-window -t "multi-env" -n "env-overview"
tmux send-keys -t "multi-env:env-overview" "echo '<
 Multi-Environment Deployment Overview'" C-m
tmux send-keys -t "multi-env:env-overview" "echo 'Monitoring: ${ENVIRONMENTS[@]}'" C-m

# Create environment status grid
for i in "${!ENVIRONMENTS[@]}"; do
    env="${ENVIRONMENTS[$i]}"

    if [ $i -eq 0 ]; then
        # Development environment (top-left)
        tmux send-keys -t "multi-env:env-overview" "echo '=� Development Environment'" C-m
        tmux send-keys -t "multi-env:env-overview" "watch -n 15 'kubectl get deployments -n $env 2>/dev/null || docker ps --filter \"label=environment=$env\" --format \"table {{.Names}}\t{{.Status}}\" 2>/dev/null || echo \"No containers for $env\"'" C-m
        tmux split-window -h
    elif [ $i -eq 1 ]; then
        # Staging environment (top-right)
        tmux send-keys -t "multi-env:env-overview.1" "echo '>� Staging Environment'" C-m
        tmux send-keys -t "multi-env:env-overview.1" "watch -n 15 'kubectl get deployments -n $env 2>/dev/null || docker ps --filter \"label=environment=$env\" --format \"table {{.Names}}\t{{.Status}}\" 2>/dev/null || echo \"No containers for $env\"'" C-m
        tmux split-window -v
    elif [ $i -eq 2 ]; then
        # Production environment (bottom-left)
        tmux send-keys -t "multi-env:env-overview.2" "echo '<� Production Environment'" C-m
        tmux send-keys -t "multi-env:env-overview.2" "watch -n 15 'kubectl get deployments -n $env 2>/dev/null || docker ps --filter \"label=environment=$env\" --format \"table {{.Names}}\t{{.Status}}\" 2>/dev/null || echo \"No containers for $env\"'" C-m
        tmux select-pane -t 1
        tmux split-window -v
    fi
done

# Add metrics pane
tmux send-keys -t "multi-env:env-overview.3" "echo '=� Cross-Environment Metrics'" C-m
tmux send-keys -t "multi-env:env-overview.3" "watch -n 30 'echo \"Development: \$(kubectl get pods -n development 2>/dev/null | grep -c Running || echo 0) running\"; echo \"Staging: \$(kubectl get pods -n staging 2>/dev/null | grep -c Running || echo 0) running\"; echo \"Production: \$(kubectl get pods -n production 2>/dev/null | grep -c Running || echo 0) running\"'" C-m

# Health monitoring window
tmux new-window -t "multi-env" -n "health-checks"
tmux send-keys -t "multi-env:health-checks" "echo '<� Multi-Environment Health Checks'" C-m

# Create health check script
cat > /tmp/multi_env_health.sh << 'EOF'
#!/bin/bash
# Multi-environment health monitoring

ENVIRONMENTS=("development" "staging" "production")

check_k8s_health() {
    local env=$1

    echo "=== $env Environment (Kubernetes) ==="

    # Check deployment status
    deployments=$(kubectl get deployments -n "$env" --no-headers 2>/dev/null | wc -l)
    ready_deployments=$(kubectl get deployments -n "$env" --no-headers 2>/dev/null | awk '$2==$3 && $2>0' | wc -l)

    if [ "$deployments" -gt 0 ]; then
        echo "  Deployments: $ready_deployments/$deployments ready"
    else
        echo "  No deployments in namespace"
    fi

    # Check pod health
    total_pods=$(kubectl get pods -n "$env" --no-headers 2>/dev/null | wc -l)
    running_pods=$(kubectl get pods -n "$env" --field-selector=status.phase=Running --no-headers 2>/dev/null | wc -l)
    failed_pods=$(kubectl get pods -n "$env" --field-selector=status.phase=Failed --no-headers 2>/dev/null | wc -l)

    if [ "$total_pods" -gt 0 ]; then
        echo "  Pods: $running_pods/$total_pods running"
        if [ "$failed_pods" -gt 0 ]; then
            echo "  � Failed pods: $failed_pods"
        fi
    fi

    echo ""
}

check_docker_health() {
    local env=$1

    echo "=== $env Environment (Docker) ==="

    containers=$(docker ps --filter "label=environment=$env" --format "{{.Names}}" 2>/dev/null)

    if [ -z "$containers" ]; then
        echo "  No Docker containers for $env"
        echo ""
        return
    fi

    running_count=0
    unhealthy_count=0

    while IFS= read -r container; do
        status=$(docker inspect --format='{{.State.Status}}' "$container" 2>/dev/null)
        health=$(docker inspect --format='{{.State.Health.Status}}' "$container" 2>/dev/null)

        if [ "$status" = "running" ]; then
            running_count=$((running_count + 1))
        fi

        if [ "$health" = "unhealthy" ]; then
            unhealthy_count=$((unhealthy_count + 1))
            echo "  L $container is unhealthy"
        fi
    done <<< "$containers"

    echo "  Containers: $running_count running"
    if [ "$unhealthy_count" -gt 0 ]; then
        echo "  � Unhealthy: $unhealthy_count"
    fi

    echo ""
}

monitor_environments() {
    while true; do
        clear
        echo "<� Multi-Environment Health Report - $(date)"
        echo "=========================================="
        echo ""

        for env in "${ENVIRONMENTS[@]}"; do
            # Try Kubernetes first, fall back to Docker
            if kubectl get namespace "$env" &>/dev/null; then
                check_k8s_health "$env"
            else
                check_docker_health "$env"
            fi
        done

        echo "=========================================="
        echo "Next check in 30 seconds..."

        sleep 30
    done
}

monitor_environments
EOF

chmod +x /tmp/multi_env_health.sh
tmux send-keys -t "multi-env:health-checks" "/tmp/multi_env_health.sh" C-m

# Deployment comparison window
tmux new-window -t "multi-env" -n "deployment-diff"
tmux send-keys -t "multi-env:deployment-diff" "echo '=
 Deployment Version Comparison'" C-m

# Create deployment comparison script
cat > /tmp/deployment_comparison.sh << 'EOF'
#!/bin/bash
# Compare deployments across environments

ENVIRONMENTS=("development" "staging" "production")

compare_deployments() {
    echo "=
 Deployment Version Comparison - $(date)"
    echo "=========================================="
    echo ""

    # Get all unique deployment names
    deployments=()
    for env in "${ENVIRONMENTS[@]}"; do
        while IFS= read -r deployment; do
            if [[ ! " ${deployments[@]} " =~ " ${deployment} " ]]; then
                deployments+=("$deployment")
            fi
        done < <(kubectl get deployments -n "$env" -o custom-columns=NAME:.metadata.name --no-headers 2>/dev/null)
    done

    # Compare each deployment across environments
    for deployment in "${deployments[@]}"; do
        echo "=== $deployment ==="

        for env in "${ENVIRONMENTS[@]}"; do
            image=$(kubectl get deployment "$deployment" -n "$env" -o jsonpath='{.spec.template.spec.containers[0].image}' 2>/dev/null)
            replicas=$(kubectl get deployment "$deployment" -n "$env" -o jsonpath='{.spec.replicas}' 2>/dev/null)
            ready=$(kubectl get deployment "$deployment" -n "$env" -o jsonpath='{.status.readyReplicas}' 2>/dev/null)

            if [ -n "$image" ]; then
                echo "  $env: $image (replicas: $ready/$replicas)"
            else
                echo "  $env: Not deployed"
            fi
        done

        echo ""
    done

    echo "=========================================="
}

while true; do
    clear
    compare_deployments
    echo "Next update in 60 seconds..."
    sleep 60
done
EOF

chmod +x /tmp/deployment_comparison.sh
tmux send-keys -t "multi-env:deployment-diff" "/tmp/deployment_comparison.sh" C-m

# Resource usage comparison
tmux new-window -t "multi-env" -n "resource-usage"
tmux send-keys -t "multi-env:resource-usage" "echo '=� Resource Usage Comparison'" C-m

tmux send-keys -t "multi-env:resource-usage" "watch -n 20 'for env in development staging production; do echo \"=== \$env ===\"; kubectl top pods -n \$env 2>/dev/null | head -5 || echo \"No metrics for \$env\"; echo; done'" C-m

# Attach to multi-environment monitoring session
tmux attach-session -t "multi-env"
```

**Expected Result:**
A comprehensive multi-environment monitoring dashboard tracking deployments, health, versions, and resource usage across dev, staging, and production.

**Explanation:**
This sophisticated monitoring system provides unified visibility across all environments, enabling quick identification of version mismatches, configuration drift, and environment-specific issues.

---

### Example 4: Container Auto-Recovery and Orchestration

**Scenario:** Build an automated system that monitors container health and triggers recovery actions when issues are detected.

**Solution:**
```bash
#!/bin/bash
# container-auto-recovery.sh - Automated container recovery system

# Create auto-recovery monitoring session
tmux new-session -d -s "auto-recovery"

# Main recovery dashboard
tmux new-window -t "auto-recovery" -n "recovery-dashboard"
tmux send-keys -t "auto-recovery:recovery-dashboard" "echo '> Container Auto-Recovery System'" C-m
tmux send-keys -t "auto-recovery:recovery-dashboard" "echo 'Monitoring and auto-healing containers...'" C-m

# Create auto-recovery script
cat > /tmp/container_auto_recovery.sh << 'EOF'
#!/bin/bash
# Automated container recovery system

RECOVERY_LOG="/tmp/container_recovery.log"
CHECK_INTERVAL=30
MAX_RESTART_ATTEMPTS=3

declare -A restart_counts

log_recovery_action() {
    local message="$1"
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $message" | tee -a "$RECOVERY_LOG"
}

check_docker_container() {
    local container=$1

    # Check if container is running
    status=$(docker inspect --format='{{.State.Status}}' "$container" 2>/dev/null)

    if [ "$status" != "running" ]; then
        log_recovery_action "=� Container $container is NOT running (Status: $status)"

        # Check restart count
        current_restarts=${restart_counts[$container]:-0}

        if [ "$current_restarts" -lt "$MAX_RESTART_ATTEMPTS" ]; then
            log_recovery_action "= Attempting to restart $container (Attempt $((current_restarts + 1))/$MAX_RESTART_ATTEMPTS)"

            if docker start "$container" &>/dev/null; then
                log_recovery_action " Successfully restarted $container"
                restart_counts[$container]=$((current_restarts + 1))
            else
                log_recovery_action "L Failed to restart $container"
            fi
        else
            log_recovery_action "� $container exceeded max restart attempts, manual intervention required"
        fi

        return 1
    fi

    # Check health status
    health=$(docker inspect --format='{{.State.Health.Status}}' "$container" 2>/dev/null)

    if [ "$health" = "unhealthy" ]; then
        log_recovery_action "L Container $container is UNHEALTHY"

        # Attempt restart
        log_recovery_action "= Restarting unhealthy container $container"
        docker restart "$container" &>/dev/null

        return 1
    fi

    # Container is healthy - reset restart counter
    restart_counts[$container]=0

    return 0
}

check_k8s_pod() {
    local namespace=$1
    local pod=$2

    # Check pod phase
    phase=$(kubectl get pod "$pod" -n "$namespace" -o jsonpath='{.status.phase}' 2>/dev/null)

    if [ "$phase" != "Running" ]; then
        log_recovery_action "=� Pod $namespace/$pod is NOT running (Phase: $phase)"

        # Delete pod to trigger recreation
        log_recovery_action "= Deleting pod $namespace/$pod to trigger recreation"
        kubectl delete pod "$pod" -n "$namespace" &>/dev/null

        return 1
    fi

    return 0
}

monitor_containers() {
    while true; do
        echo "> Running health checks - $(date)"

        # Monitor Docker containers
        for container in $(docker ps -a --format "{{.Names}}" 2>/dev/null); do
            check_docker_container "$container"
        done

        # Monitor Kubernetes pods
        if command -v kubectl &>/dev/null; then
            kubectl get pods --all-namespaces -o custom-columns=NAMESPACE:.metadata.namespace,NAME:.metadata.name --no-headers 2>/dev/null | while read namespace pod; do
                check_k8s_pod "$namespace" "$pod"
            done
        fi

        echo "Sleeping for $CHECK_INTERVAL seconds..."
        sleep "$CHECK_INTERVAL"
    done
}

log_recovery_action "=� Container auto-recovery system started"
monitor_containers
EOF

chmod +x /tmp/container_auto_recovery.sh
tmux send-keys -t "auto-recovery:recovery-dashboard" "/tmp/container_auto_recovery.sh" C-m

# Recovery log viewer
tmux new-window -t "auto-recovery" -n "recovery-logs"
tmux send-keys -t "auto-recovery:recovery-logs" "echo '=� Recovery Action Logs'" C-m
tmux send-keys -t "auto-recovery:recovery-logs" "tail -f /tmp/container_recovery.log | grep --line-buffered -E '(=�|L|=|)' --color=always" C-m

# Recovery statistics
tmux new-window -t "auto-recovery" -n "recovery-stats"
tmux send-keys -t "auto-recovery:recovery-stats" "echo '=� Recovery Statistics'" C-m

cat > /tmp/recovery_stats.sh << 'EOF'
#!/bin/bash

while true; do
    clear
    echo "=� Container Recovery Statistics - $(date)"
    echo "=========================================="
    echo ""

    if [ -f /tmp/container_recovery.log ]; then
        echo "Total recovery actions: $(grep -c '=' /tmp/container_recovery.log)"
        echo "Successful recoveries: $(grep -c '' /tmp/container_recovery.log)"
        echo "Failed recoveries: $(grep -c 'L' /tmp/container_recovery.log)"
        echo "Alerts triggered: $(grep -c '=�' /tmp/container_recovery.log)"
        echo ""

        echo "Recent recovery actions (last 5):"
        tail -5 /tmp/container_recovery.log | grep '='
    else
        echo "No recovery data yet"
    fi

    sleep 60
done
EOF

chmod +x /tmp/recovery_stats.sh
tmux send-keys -t "auto-recovery:recovery-stats" "/tmp/recovery_stats.sh" C-m

# Attach to auto-recovery session
tmux attach-session -t "auto-recovery"
```

**Expected Result:**
An intelligent auto-recovery system that monitors container and pod health, automatically restarts failed containers, and logs all recovery actions.

**Explanation:**
This enterprise-grade auto-recovery system provides self-healing capabilities for your containerized infrastructure. It detects unhealthy containers, attempts automated recovery, and tracks recovery statistics.

---

### Example 5: Container Build and Deployment Pipeline Monitor

**Scenario:** Monitor the complete container lifecycle from build to deployment across environments.

**Solution:**
```bash
#!/bin/bash
# container-pipeline-monitor.sh - Build and deployment pipeline monitoring

# Create pipeline monitoring session
tmux new-session -d -s "pipeline-monitor"

# Build monitoring window
tmux new-window -t "pipeline-monitor" -n "build-status"
tmux send-keys -t "pipeline-monitor:build-status" "echo '<� Container Build Pipeline'" C-m

# Monitor Docker builds
tmux send-keys -t "pipeline-monitor:build-status" "echo 'Recent Docker builds:'; docker images --format 'table {{.Repository}}\t{{.Tag}}\t{{.Size}}\t{{.CreatedSince}}' | head -10" C-m

tmux split-window -h
tmux send-keys -t "pipeline-monitor:build-status.1" "echo 'Build progress:'; docker system events --filter 'type=image' --format '{{.Status}}: {{.ID}}' | awk '{print \"\033[36m\" \$0 \"\033[0m\"}'" C-m

# Deployment tracking window
tmux new-window -t "pipeline-monitor" -n "deployment-tracking"
tmux send-keys -t "pipeline-monitor:deployment-tracking" "echo '=� Deployment Tracking'" C-m

# Create deployment tracker
cat > /tmp/deployment_tracker.sh << 'EOF'
#!/bin/bash

track_deployments() {
    echo "=� Active Deployments - $(date)"
    echo "=========================================="

    # Track Kubernetes rollouts
    echo "=== Kubernetes Rollouts ==="
    for deployment in $(kubectl get deployments --all-namespaces -o custom-columns=NAMESPACE:.metadata.namespace,NAME:.metadata.name --no-headers 2>/dev/null); do
        namespace=$(echo "$deployment" | awk '{print $1}')
        name=$(echo "$deployment" | awk '{print $2}')

        status=$(kubectl rollout status deployment/"$name" -n "$namespace" 2>&1 | head -1)
        echo "$namespace/$name: $status"
    done

    echo ""
    echo "=== Docker Container Deployments ==="
    docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.CreatedAt}}" | head -10
}

while true; do
    clear
    track_deployments
    echo ""
    echo "Next update in 15 seconds..."
    sleep 15
done
EOF

chmod +x /tmp/deployment_tracker.sh
tmux send-keys -t "pipeline-monitor:deployment-tracking" "/tmp/deployment_tracker.sh" C-m

# Image registry monitoring
tmux new-window -t "pipeline-monitor" -n "registry"
tmux send-keys -t "pipeline-monitor:registry" "echo '=� Container Registry Monitoring'" C-m
tmux send-keys -t "pipeline-monitor:registry" "echo 'Local images:'; watch -n 30 'docker images --format \"table {{.Repository}}\t{{.Tag}}\t{{.Size}}\" | head -15'" C-m

# Deployment history
tmux new-window -t "pipeline-monitor" -n "history"
tmux send-keys -t "pipeline-monitor:history" "echo '=� Deployment History'" C-m
tmux send-keys -t "pipeline-monitor:history" "kubectl rollout history deployment --all-namespaces 2>/dev/null | head -20 || echo 'No Kubernetes deployment history'" C-m

# Attach to pipeline monitoring session
tmux attach-session -t "pipeline-monitor"
```

**Expected Result:**
A comprehensive pipeline monitoring dashboard tracking container builds, deployments, registry status, and deployment history.

**Explanation:**
This monitoring system provides end-to-end visibility into your container pipeline, from image builds through deployment rollouts.

## Hands-On Exercises

### Exercise 1: Docker Container Dashboard
**Difficulty:** Medium

**Task:**
Create a Docker monitoring dashboard that tracks container stats, logs, and health for a multi-container application.

**Success Criteria:**
- [ ] tmux session with 3 windows (stats, logs, health)
- [ ] Real-time container stats with resource usage
- [ ] 3 container log panes showing last 20 lines each
- [ ] Health monitoring with status checks every 30 seconds
- [ ] Docker events stream with color coding

---

### Exercise 2: Kubernetes Cluster Health Monitor
**Difficulty:** Hard

**Task:**
Build a comprehensive Kubernetes monitoring dashboard tracking pods, deployments, and cluster events.

**Success Criteria:**
- [ ] tmux session monitoring K8s cluster
- [ ] Pod status showing Running/Failed/Pending pods
- [ ] Deployment health with replica status
- [ ] Filtered event stream showing only warnings and errors
- [ ] Resource usage metrics for nodes and pods

---

### Exercise 3: Multi-Environment Deployment Tracker
**Difficulty:** Hard

**Task:**
Create a monitoring system that tracks deployments across dev, staging, and production with version comparison.

**Success Criteria:**
- [ ] 3-pane environment overview showing deployment status
- [ ] Version comparison showing image tags across environments
- [ ] Deployment history for audit trail
- [ ] Health checks specific to each environment
- [ ] Rollout status tracking for in-progress deployments

## Real-World Use Cases

### Use Case 1: Microservices Platform Monitoring
**Scenario:** SaaS company monitoring 20+ microservices across Docker and Kubernetes.

### Use Case 2: ML/AI Model Serving Infrastructure
**Scenario:** AI company monitoring GPU-accelerated containers running ML models.

### Use Case 3: E-commerce Platform High-Traffic Monitoring
**Scenario:** E-commerce platform monitoring autoscaling during traffic spikes.

## P Pro Tips & Best Practices

**Best Practices:**
-  DO: Use health checks for all production containers
-  DO: Set appropriate resource limits and requests
-  DO: Label containers and pods for organization
-  DO: Monitor logs with structured logging (JSON)
-  DO: Implement automated recovery for critical services
-  DO: Track deployment history for rollback capabilities
- L DON'T: Run containers as root user in production
- L DON'T: Ignore resource limits and quotas
- L DON'T: Store secrets in environment variables
- L DON'T: Skip readiness and liveness probes
- L DON'T: Deploy without proper logging and monitoring

## Common Pitfalls & Troubleshooting

### Pitfall 1: Container Resource Starvation
**Symptom:** Containers become unresponsive or get OOM killed
**Cause:** Insufficient memory or CPU limits
**Solution:** Set appropriate resource requests and limits

### Pitfall 2: Kubernetes Pod Stuck in Pending
**Symptom:** Pods remain in Pending state indefinitely
**Cause:** Insufficient cluster resources or scheduling constraints

### Pitfall 3: Container Logs Not Appearing
**Symptom:** docker logs or kubectl logs show no output
**Cause:** Application logging to file instead of stdout/stderr

## Quick Reference

| Command | Description | Example |
|---------|-------------|---------|
| `docker ps` | List running containers | `docker ps --format "table {{.Names}}\t{{.Status}}"` |
| `docker stats` | Container resource usage | `docker stats --no-stream` |
| `docker logs -f` | Follow container logs | `docker logs -f mycontainer` |
| `kubectl get pods` | List Kubernetes pods | `kubectl get pods --all-namespaces` |
| `kubectl top nodes` | Node resource usage | `kubectl top nodes` |
| `kubectl logs -f` | Follow pod logs | `kubectl logs -f mypod` |
| `kubectl describe` | Detailed resource info | `kubectl describe pod mypod` |
| `kubectl rollout status` | Deployment rollout status | `kubectl rollout status deployment/myapp` |

## What's Next

In the next lesson, you'll learn:
- Module 5 capstone exercises combining all integration patterns
- Real-world scenarios requiring multiple tmux techniques
- Professional workflow optimization challenges
- Building complete development and operations dashboards
- Final project: Comprehensive DevOps command center

**Recommended Practice:**
Set up a container monitoring dashboard for your current project (Docker or Kubernetes) and spend time optimizing the layout and automation for your specific needs.

**Additional Resources:**
- [Docker Documentation](https://docs.docker.com/)
- [Kubernetes Documentation](https://kubernetes.io/docs/home/)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)
- [Kubernetes Production Best Practices](https://kubernetes.io/docs/setup/best-practices/)
