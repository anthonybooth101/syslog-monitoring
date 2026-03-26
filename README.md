cat > README.md << 'EOF'
# Syslog Monitoring Stack

Docker setup for centralized syslog with Grafana.

## Quick Start

```bash
mkdir -p loki/data grafana/data syslog-ng/logs
docker-compose up -d
