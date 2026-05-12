# prom_loki

Observability stack for local/dev use with:
- Metrics: Prometheus + Node Exporter + cAdvisor
- Logs: Loki (read/write/backend) + Alloy + flog
- Traces: Tempo + Alloy OTLP receiver
- UI: Grafana
- Alerting: Alertmanager
- Edge access: Nginx reverse proxy (`observability-proxy`)

## Architecture

All services are on internal Docker network `loki`.

- External access:
  - `http://<host>/` -> Grafana
  - `http://<host>/alertmanager/` -> Alertmanager
- Internal only (not exposed directly): Loki, Tempo, Prometheus, MinIO, cAdvisor, Alloy, etc.

This is intentional: only Nginx is publicly exposed.

## Folder contents

- `docker-compose.yaml` - full stack definition
- `nginx/conf.d/default.conf` - reverse proxy routes
- `prometheus.yml` - Prometheus scrape config
- `loki-config.yaml` - Loki distributed mode config
- `alloy-local-config.yaml` - Alloy config (logs + OTLP traces)
- `tempo.yaml` - Tempo config (OTLP + metrics_generator)
- `overrides.yaml` - Tempo overrides
- `alertmanager/config.yml` - Alertmanager config
- `.env` - runtime secrets/variables
- `tempo-data/` - Tempo local trace storage
- `.data/`, `rules/`, `config.alloy` - local artifacts/extra configs

## Required environment variables

Create/update `.env` in this folder:

```bash
MINIO_ROOT_USER=minioadmin
MINIO_ROOT_PASSWORD=strong_password
GF_SECURITY_ADMIN_USER=admin
GF_SECURITY_ADMIN_PASSWORD=strong_password
```

## Start / stop

Start stack:

```bash
cd ~/prom_loki
docker compose -f docker-compose.yaml up -d
```

Stop stack:

```bash
cd ~/prom_loki
docker compose -f docker-compose.yaml down
```

Recreate one service:

```bash
cd ~/prom_loki
docker compose -f docker-compose.yaml up -d --force-recreate cadvisor
```

## Access points

- Grafana: `http://<host>/`
- Alertmanager: `http://<host>/alertmanager/`

## Quick health checks

```bash
cd ~/prom_loki
docker compose -f docker-compose.yaml ps
```

```bash
curl -sS http://127.0.0.1/
curl -sS http://127.0.0.1:3200/ready
```

## Tracing flow

Tracing path:
1. App sends OTLP to Alloy (`4317` gRPC / `4318` HTTP inside network)
2. Alloy exports to Tempo (`ALLOY_OTLP_UPSTREAM=tempo:4317`)
3. Grafana queries Tempo datasource

Important: `flog` generates logs, not traces. For traces you need an OTLP-emitting app or a test span sender.

### Send one test span (manual smoke test)

```bash
trace_id=$(printf '%032x' $RANDOM$RANDOM$RANDOM$RANDOM)
span_id=$(printf '%016x' $RANDOM$RANDOM)
start_ns=$(date +%s%N)
end_ns=$((start_ns + 5000000))

cat > /tmp/otel-trace.json <<EOF
{
  "resourceSpans": [{
    "resource": {"attributes": [
      {"key":"service.name","value":{"stringValue":"flog"}}
    ]},
    "scopeSpans": [{
      "scope": {"name":"manual-test","version":"1.0"},
      "spans": [{
        "traceId":"$trace_id",
        "spanId":"$span_id",
        "name":"tempo-smoke-test",
        "kind":1,
        "startTimeUnixNano":"$start_ns",
        "endTimeUnixNano":"$end_ns"
      }]
    }]
  }]
}
EOF

curl -sS -o /tmp/otel-post.out -w "%{http_code}\n" \
  -H "Content-Type: application/json" \
  -X POST "http://127.0.0.1:4318/v1/traces" \
  --data-binary @/tmp/otel-trace.json

echo "trace_id=$trace_id"
```

In Grafana Explore -> Tempo, query by that `trace_id`.

## Notes about common logs

- Tempo `BackendScheduler ... no jobs found`: expected idle/background noise in this mode.
- cAdvisor warnings for missing CRI-O/Podman sockets in WSL: expected if only Docker is used.
- Alloy "no such container" during tailing: can happen when a container is recreated between discovery and inspect.

## Security notes

- Keep only Nginx exposed externally.
- Add TLS and auth at proxy level before internet exposure.
- Do not expose MinIO, Tempo OTLP, Prometheus, Loki APIs directly to WAN.

## Nginx authentication and TLS

This stack already routes traffic through `observability-proxy` (`nginx`).
Use Basic Auth + TLS on this proxy.

### 1) Create auth file

```bash
cd ~/prom_loki
mkdir -p nginx/auth nginx/certs
docker run --rm --entrypoint htpasswd httpd:2 -Bbn admin 'change_me_strong' > nginx/auth/.htpasswd
```

### 2) Provide TLS certificates

Use either:
- Let's Encrypt certs (recommended), or
- self-signed certs for local testing.

Self-signed example:

```bash
cd ~/prom_loki
openssl req -x509 -nodes -newkey rsa:2048 -days 365 \
  -keyout nginx/certs/privkey.pem \
  -out nginx/certs/fullchain.pem \
  -subj "/CN=localhost"
```

### 3) Update `nginx/conf.d/default.conf`

Use HTTPS redirect + auth:

```nginx
server {
  listen 80;
  server_name _;
  return 301 https://$host$request_uri;
}

server {
  listen 443 ssl;
  server_name _;

  ssl_certificate     /etc/nginx/certs/fullchain.pem;
  ssl_certificate_key /etc/nginx/certs/privkey.pem;

  auth_basic "Restricted";
  auth_basic_user_file /etc/nginx/auth/.htpasswd;

  location / {
    proxy_pass http://grafana:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }

  location /alertmanager/ {
    proxy_pass http://alertmanager:9093/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
}
```

### 4) Mount auth/cert folders in `docker-compose.yaml`

In service `nginx` add volumes:

```yaml
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./nginx/auth:/etc/nginx/auth:ro
      - ./nginx/certs:/etc/nginx/certs:ro
```

And expose HTTPS port:

```yaml
    ports:
      - "80:80"
      - "443:443"
```

### 5) Reload stack

```bash
cd ~/prom_loki
docker compose -f docker-compose.yaml up -d --force-recreate nginx
```

## Troubleshooting

Rendered config validation:

```bash
cd ~/prom_loki
docker compose -f docker-compose.yaml config
```

Service logs:

```bash
docker logs --tail 100 tempo
docker logs --tail 100 loki-alloy
docker logs --tail 100 observability-proxy
```

