# AIC Chain Testnet Browser Deployment Guide

This document covers the deployment of the `AIC` testnet browser (block explorer, AIC). Chain parameters are as follows:

- Chain ID: `30181`
- Network Name: `AIC Chain Testnet`
- Token Symbol: `AIC`
- Testnet Domain: `testscan.aicchain.io`

---

## 1. Deployment Architecture

- **Native AIC (runs on host):** Provides `HTTP:8545` and `WS:8546`
- **Docker Compose Stack:**
  - Frontend + Backend API
  - PostgreSQL + Redis
  - Stats / Visualizer / Sig-provider / User-ops-indexer
  - Nginx inside Docker, mapped to host ports:
    - `8000` (main site)
    - `8080` (stats-api)
    - `8081` (visualizer-api)
- **Host Nginx:** Listens on `80/443`, reverse proxies to `127.0.0.1:8000/8080/8081`

---

## 2. Prerequisites

On your server (Ubuntu/Debian), run:

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg lsb-release nginx git
```

To install Docker (if not already installed):

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker
docker --version
docker compose version
```

Recommended firewall openings:

- `22` (SSH)
- `80` (HTTP)
- `443` (HTTPS)

> It's strongly recommended not to expose `8545/8546` to the public, only allow access from local containers.

Before deployment, configure your DNS:

- Add an `A` record: `testscan.aicchain.io -> 64.176.53.92`
- Wait for DNS propagation, then verify:

```bash
dig +short testscan.aicchain.io
```

---

## 3. Clone and Enter the Project Directory

```bash
cd /opt
sudo git clone <your-repo-url> blockscout
sudo chown -R $USER:$USER /opt/blockscout
cd /opt/blockscout/docker-compose
```

---

## 4. Launch AIC 

Use the following parameters to start AIC (keep them consistent):

```bash
./AIC \
  --config ./config.toml \
  --datadir ./data \
  --networkid 30181 \
  --syncmode full \
  --gcmode archive \
  --http \
  --http.addr 0.0.0.0 \
  --http.port 8545 \
  --http.api eth,net,web3,debug,txpool,clique \
  --http.corsdomain "*" \
  --http.vhosts "*" \
  --ws \
  --ws.addr 0.0.0.0 \
  --ws.port 8546 \
  --ws.api eth,net,web3,debug,txpool,clique \
  --ws.origins "*" \
  --port 30303
```

### 4.1 Verify AIC RPC

```bash
curl -s -X POST http://127.0.0.1:8545 \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"eth_chainId","params":[],"id":1}'
```

The response should contain: `0x75e5` (decimal `30181`).

---

## 5. Pre-configured Settings (in this repo)

The `docker-compose` directory has already been adjusted for testnet parameters:

- `envs/common-blockscout.env`
  - `CHAIN_ID=30181`
  - `BLOCK_TRANSFORMER=clique`
  - `COIN_NAME=AIC Chain`
  - `COIN=AIC`
  - `BLOCKSCOUT_HOST=testscan.aicchain.io`
  - `BLOCKSCOUT_PROTOCOL=https`
  - `ETHEREUM_JSONRPC_HTTP_URL=http://host.docker.internal:8545/`
  - `ETHEREUM_JSONRPC_TRACE_URL=http://host.docker.internal:8545/`
  - `ETHEREUM_JSONRPC_WS_URL=ws://host.docker.internal:8546/`

- `envs/common-frontend.env`
  - `NEXT_PUBLIC_NETWORK_NAME=AIC Chain`
  - `NEXT_PUBLIC_NETWORK_ID=30181`
  - `NEXT_PUBLIC_NETWORK_CURRENCY_SYMBOL=AIC`
  - `NEXT_PUBLIC_API_HOST=testscan.aicchain.io`
  - `NEXT_PUBLIC_API_PROTOCOL=https`
  - `NEXT_PUBLIC_APP_HOST=testscan.aicchain.io`
  - `NEXT_PUBLIC_APP_PROTOCOL=https`
  - `NEXT_PUBLIC_STATS_API_HOST=https://testscan.aicchain.io/stats-api`
  - `NEXT_PUBLIC_VISUALIZE_API_HOST=https://testscan.aicchain.io/visualizer-api`
  - `NEXT_PUBLIC_WALLET_CONNECT_PROJECT_ID=a9d966afcba223d1bbc00fefd7c30db5`
  - Logo/Icon/Favicon/Featured networks are already configured

- `services/nginx.yml` and `services/nginx-explorer.yml`
  - Host ports set to `8000` (avoiding conflict with system Nginx on `80`)

---

## 6. Start Scan (Recommended for Testnet)

In the `docker-compose` directory, run:

```bash
docker compose -f geth-clique-consensus.yml up -d
```

Check container statuses:

```bash
docker compose -f geth-clique-consensus.yml ps
```

View logs (observe separately as needed):

```bash
docker logs --tail 50 backend
docker logs --tail 50 frontend
docker logs --tail 50 proxy
docker logs --tail 50 stats
```

---

## 7. Host Nginx Reverse Proxy (Testnet Domain)

Create the site configuration:

```bash
sudo nano /etc/nginx/sites-available/testscan.aicchain.io
```

Add the following configuration (consistent with your current setup):

```nginx
server {
    listen 80;
    server_name testscan.aicchain.io;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /stats-api/ {
        proxy_pass http://127.0.0.1:8080/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /visualizer-api/ {
        proxy_pass http://127.0.0.1:8081/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Enable and reload Nginx:

```bash
sudo ln -sf /etc/nginx/sites-available/testscan.aicchain.io /etc/nginx/sites-enabled/testscan.aicchain.io
sudo nginx -t
sudo systemctl reload nginx
```

---

## 8. HTTPS Certificates (Let’s Encrypt)

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d testscan.aicchain.io
```

Check auto-renewal:

```bash
sudo systemctl status certbot.timer
sudo certbot renew --dry-run
```

---

## 9. Go-Live Checklist

### 9.1 Domain & Frontend

- Open: `https://testscan.aicchain.io/`
- The site should display:
  - `AIC Chain`
  - `Chain ID: 30181`
  - `Symbol: AIC`

### 9.2 API & Microservices

```bash
curl -I https://testscan.aicchain.io/api/v2/main-page/blocks
curl -I https://testscan.aicchain.io/stats-api/
curl -I https://testscan.aicchain.io/visualizer-api/
```

### 9.3 Container Health

```bash
docker compose -f geth-clique-consensus.yml ps
docker stats --no-stream
```

---

## 10. Common Operations

### Start/Stop/Restart

```bash
docker compose -f geth-clique-consensus.yml up -d
docker compose -f geth-clique-consensus.yml down
docker compose -f geth-clique-consensus.yml restart
```

### Pull New Image and Rebuild

```bash
docker compose -f geth-clique-consensus.yml pull
docker compose -f geth-clique-consensus.yml up -d
```

### View Logs

```bash
docker logs --tail 200 backend
docker logs --tail 200 frontend
docker logs --tail 200 proxy
docker logs --tail 200 stats
```

### Restart All Scan Services (Non-destructive)

Use this first when data seems stale or partially missing:

```bash
docker compose -f geth-clique-consensus.yml down
docker compose -f geth-clique-consensus.yml up -d
docker compose -f geth-clique-consensus.yml ps
```

Check indexing status:

```bash
curl -s https://testscan.aicchain.io/api/v2/main-page/indexing-status
```

### Restart AIC + Scan Stack

If total blocks still look incorrect, restart AIC first, then restart scan services:

```bash
# Example if AIC is managed by systemd:
sudo systemctl restart AIC

docker compose -f geth-clique-consensus.yml down
docker compose -f geth-clique-consensus.yml up -d
```

Verify node block height:

```bash
curl -s -X POST http://127.0.0.1:8545 \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}'
```

### Rebuild Index from Scratch (Destructive)

Use this only if block totals are still incorrect after restart.  
This removes Blockscout data volumes and re-indexes from block 0.

```bash
docker compose -f geth-clique-consensus.yml down -v
docker compose -f geth-clique-consensus.yml up -d
```

---

## 11. Troubleshooting

### Issue 1: Page Loads but No Chain Data

- Check if AIC is accessible:
  - Does `curl http://127.0.0.1:8545` respond?
- Check for RPC timeout/connection errors in `backend` logs
- Make sure AIC has enabled `debug`, `txpool`, and `clique` APIs

### Issue 2: Incorrect Frontend Network Info

- Confirm `envs/common-frontend.env` uses testnet parameters
- Restart frontend container: `docker restart frontend`
- If necessary, restart Docker Compose stack

### Issue 3: Nginx 502 Error

- Use `docker compose ... ps` to verify `backend/frontend/proxy` are running
- Run `sudo nginx -t` to check host Nginx config
- Check ports:
  - `127.0.0.1:8000` (main site)
  - `127.0.0.1:8080` (stats)
  - `127.0.0.1:8081` (visualizer)

### Issue 4: WebSocket (WS) Issues

- Ensure usage of `ws://host.docker.internal:8546/`
- Check AIC launch parameters include:
  - `--ws --ws.port 8546`
  - `--ws.api eth,net,web3,debug,txpool,clique`

### Issue 5: Total Blocks Count Is Incorrect

Follow this order:

1. Run non-destructive full restart:
   - `docker compose -f geth-clique-consensus.yml down`
   - `docker compose -f geth-clique-consensus.yml up -d`
2. Verify indexer status:
   - `curl -s https://testscan.aicchain.io/api/v2/main-page/indexing-status`
3. Verify node chain ID and block height:
   - `eth_chainId` should be `0x75e5` (`30181`)
   - compare `eth_blockNumber` with explorer latest block
4. If still mismatched, rebuild index using `down -v` and re-sync

### Issue 6: Backend Starts but API/WS Return 502

- Symptom:
  - Home page loads, but `/api/*` and `/socket/*` return `502`
- Check proxy logs:
  - `docker logs --tail 200 proxy`
- If you see `connect() failed (111: Connection refused) while connecting to upstream`:
  - force recreate backend and proxy:
    - `docker compose -f geth-clique-consensus.yml up -d --force-recreate backend proxy`
  - re-test:
    - `curl -i http://127.0.0.1:8000/api/v2/main-page/indexing-status`
    - `curl -I https://testscan.aicchain.io/api/v2/main-page/indexing-status`

### Issue 7: `./dets/queue_storage` Permission Denied (`eacces`)

- Symptom:
  - `backend` logs include:
    - `file_error,"./dets/queue_storage",eacces`
- Root cause:
  - container user is `10001(blockscout)` but `./dets` is owned by `root` and not writable
- Fix:
  1. Ensure backend volume mapping exists in `geth-clique-consensus.yml`:
     - `./dets:/app/dets`
  2. Create and set directory ownership on host:
     - `mkdir -p ./dets`
     - `chown -R 10001:10001 ./dets`
     - `chmod 775 ./dets`
  3. Recreate backend:
     - `docker compose -f geth-clique-consensus.yml up -d --force-recreate backend`
  4. Verify:
     - `docker logs --tail 100 backend`

---

## 12. Security Recommendations (Production)

- NEVER expose `8545/8546` to the public (restrict to local access only)
- Use Nginx request limiting (`limit_req`) and basic security protection
- Regularly back up database volumes:
  - `blockscout-db-data`
  - `stats-db-data`
- Store sensitive environment variables (keys, db passwords) using proper secret management or with least privilege isolation

---
