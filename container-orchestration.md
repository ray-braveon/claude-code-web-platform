# Container Orchestration & Scale-to-Zero System

## Feature Overview
Docker-based container orchestration with scale-to-zero capabilities for cost optimization and resource efficiency.

## Location
`/opt/cdev-containers/`

## Architecture

### Docker Compose Configuration
**Location:** `/opt/cdev-containers/compose/`
```yaml
# docker-compose.base.yml
version: '3.9'

services:
  orchestrator:
    image: cdev-orchestrator:latest
    environment:
      - SCALE_TO_ZERO=true
      - IDLE_TIMEOUT=300
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - cdev-network

  agent-template:
    image: cdev-agent:latest
    deploy:
      replicas: 0  # Scale to zero by default
    environment:
      - AGENT_TYPE=${AGENT_TYPE}
      - TASK_ID=${TASK_ID}
```

### Scaling Controller
**Location:** `/opt/cdev-containers/scaler/`
```python
# scale_controller.py
class ScaleController:
    def __init__(self):
        self.docker = docker.from_env()
        self.idle_timeout = 300
        
    def scale_up(self, service_name, count=1):
        service = self.docker.services.get(service_name)
        service.scale(count)
        self.track_scaling_event(service_name, 'up', count)
        
    def scale_to_zero(self, service_name):
        if self.check_idle(service_name):
            service = self.docker.services.get(service_name)
            service.scale(0)
            self.track_scaling_event(service_name, 'zero', 0)
```

### Container Images
**Location:** `/opt/cdev-containers/dockerfiles/`
```dockerfile
# Dockerfile.agent
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y python3 nodejs
COPY agent-runtime /opt/agent
WORKDIR /opt/agent
CMD ["python3", "agent.py"]

# Dockerfile.worker
FROM alpine:3.18
RUN apk add --no-cache python3 py3-pip
COPY worker /opt/worker
CMD ["python3", "/opt/worker/main.py"]
```

## Resource Management

### Resource Allocator
```python
# resource_allocator.py
class ResourceAllocator:
    def allocate(self, task):
        resources = {
            'cpu': self.calculate_cpu_needs(task),
            'memory': self.calculate_memory_needs(task),
            'gpu': self.check_gpu_requirement(task)
        }
        
        container_config = {
            'mem_limit': f"{resources['memory']}m",
            'cpu_quota': resources['cpu'] * 100000,
            'device_requests': self.get_gpu_config(resources['gpu'])
        }
        return container_config
```

### Idle Detection
```python
# idle_detector.py
class IdleDetector:
    def monitor_containers(self):
        for container in self.docker.containers.list():
            if self.is_idle(container):
                self.mark_for_scaling(container)
    
    def is_idle(self, container):
        stats = container.stats(stream=False)
        cpu_usage = self.calculate_cpu_usage(stats)
        last_activity = self.get_last_activity(container)
        
        return cpu_usage < 1.0 and time.time() - last_activity > 300
```

## User Isolation

### Namespace Configuration
```yaml
user_isolation:
  network:
    mode: isolated
    subnet: 10.${USER_ID}.0.0/16
  
  storage:
    type: volume
    driver: local
    prefix: user_${USER_ID}_
  
  security:
    user_namespace: true
    readonly_rootfs: true
    no_new_privileges: true
```

## Cost Optimization

### Billing Calculator
```python
# cost_tracker.py
class CostTracker:
    def calculate_cost(self, user_id, period):
        usage = self.get_usage(user_id, period)
        
        cost = {
            'compute': usage['cpu_hours'] * 0.02,
            'memory': usage['gb_hours'] * 0.001,
            'storage': usage['gb_stored'] * 0.01,
            'network': usage['gb_transferred'] * 0.05
        }
        
        return sum(cost.values())
```

## Monitoring

### Container Metrics
```json
{
  "container_id": "abc123",
  "metrics": {
    "cpu_usage": 45.2,
    "memory_usage": 512,
    "network_rx": 1024,
    "network_tx": 2048,
    "uptime": 3600,
    "idle_time": 120
  }
}
```

## Bash Utilities
**Location:** `/usr/local/bin/cdev-containers/`
- `container-scale.sh`: Manual scaling
- `container-stats.sh`: Resource usage
- `container-cleanup.sh`: Remove idle containers
- `container-backup.sh`: Backup volumes
- `container-cost.sh`: Cost report

## Success Metrics
- <10s container startup
- >80% cost reduction via scale-to-zero
- <5% resource waste
- 99.9% isolation integrity
- <1min idle detection