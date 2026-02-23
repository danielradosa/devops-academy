# Task A – 502 Bad Gateway (Nginx + Node.js)

## Root cause
`nginx.conf` proxied traffic to `web:8080`, but the Node.js app listens on `3000`.
That mismatch causes Nginx upstream connection failure and returns **502 Bad Gateway**.

## Fix applied
- Updated Nginx upstream target:
  - from: `proxy_pass http://web:8080;`
  - to: `proxy_pass http://web:3000;`
- Kept app container exposing/listening on port `3000`.

## Files in this solution
- `docker-compose.yml`
- `nginx.conf`
- `server.js`
- `Dockerfile`
- `package.json`

## Validate
```bash
docker compose up --build
curl http://localhost/
```
Expected: JSON response from Node app through Nginx.

## Production prevention
1. Define app/listener port via single env var and reuse in templates.
2. Add startup checks: container healthcheck and synthetic HTTP check from reverse proxy.
3. Add CI validation for Nginx config + integration test (`curl nginx -> app`).
4. Monitor 5xx rate and alert quickly (Nginx + app metrics/logs).
