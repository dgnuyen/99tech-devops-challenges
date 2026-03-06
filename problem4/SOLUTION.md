## Problems Found

### 1. NGINX Proxy Port Misconfiguration

default.conf proxied requests to port **3001** while the API listens on
**3000**.

Impact: - `/api/*` requests fail - users see `502 Bad Gateway`

Fix:

    location /api/ {
        proxy_pass http://api:3000;
    }

------------------------------------------------------------------------

### 3. Empty nginx.conf

An empty `nginx.conf` prevents NGINX from loading server blocks.

Fix:

    worker_processes auto;

    events {
        worker_connections 1024;
    }

    http {
        include /etc/nginx/mime.types;
        include /etc/nginx/conf.d/*.conf;
    }

------------------------------------------------------------------------

### 4. Startup Race Condition

`depends_on` only controls container order, not service readiness.

Impact: - API may start before Postgres or Redis are ready -
intermittent connection failures

Fix: Add health checks and wait for healthy dependencies.

------------------------------------------------------------------------

### 5. Postgres Connection Limit Too Low

init.sql sets:

    ALTER SYSTEM SET max_connections = 20;

Impact: - DB connection exhaustion - intermittent API failures

Fix: Increase limit or remove override.

------------------------------------------------------------------------

## Monitoring and Alerts

Recommended monitoring:

Infrastructure: - container restarts - CPU usage - memory usage

Application: - API latency - HTTP 5xx errors - request throughput

Database: - active connections - slow queries

Alert examples:

  Metric               Threshold
  -------------------- ------------------
  API error rate       \>5%
  DB connections       \>80%
  Container restarts   \>3 in 5 minutes

------------------------------------------------------------------------

## Prevention in Production

Recommended improvements:

-   add health checks
-   readiness probes
-   CI validation for NGINX configs (`nginx -t`)
-   integration tests through NGINX
-   centralized logging (ELK/Loki/CloudWatch)
-   production orchestration (Kubernetes / ECS)