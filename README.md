# WebSocket Tunnel Server

## Description

This configuration deploys a WebSocket tunneling server based on Caddy and wstunnel. The system allows clients to create secure tunnels through WebSocket connections for traffic proxying.

## Components

- **Caddy** - reverse proxy and web server providing HTTPS and WebSocket connection routing
- **wstunnel** - WebSocket tunneling server that creates tunnels for traffic proxying

## Requirements

- Docker
- Docker Compose
- Domain name `myhost.example.org` (or change it in Caddyfile)

## Installation and Server Setup

1. Clone the repository or copy the configuration files
2. Make sure `compose.yml` and `Caddyfile` files are in the same directory
3. Start the services:

```bash
docker compose up -d
```

4. Check container status:

```bash
docker compose ps
```

5. View logs (if needed):

```bash
docker compose logs -f
```

## Client Usage

### Installing wstunnel Client

Download the wstunnel client for your operating system from the [official repository](https://github.com/erebe/wstunnel/releases).

### Connecting via SOCKS5 Proxy

To create a local SOCKS5 proxy that will tunnel traffic through a WebSocket connection:

```bash
./wstunnel client -L socks5://127.0.0.1:60000 \
  --connection-min-idle 5 \
  --http-upgrade-path-prefix IzCFS1ICUgAG2PGg \
  wss://myhost.example.org
```

After running the command, the local SOCKS5 proxy will be available at `127.0.0.1:60000`.

### Configuring Applications to Use Proxy

Configure your applications (browser, curl, etc.) to use the SOCKS5 proxy:
- **Address:** `127.0.0.1`
- **Port:** `60000`
- **Type:** SOCKS5

### Example Usage with curl

```bash
curl --socks5-hostname 127.0.0.1:60000 https://example.com
```

### Browser Configuration Example

In browser settings or through extensions (e.g., FoxyProxy), specify:
- Proxy type: SOCKS5
- Host: `127.0.0.1`
- Port: `60000`

## Configuration Parameters

- **WebSocket tunnel port:** 8080 (internal)
- **Public ports:** 80 (HTTP), 443 (HTTPS)
- **WebSocket path:** `/IzCFS1ICUgAG2PGg/events`
- **Domain:** `myhost.example.org`

## Stopping Services

```bash
docker compose down
```

To also remove volumes:

```bash
docker compose down -v
```

## Security

⚠️ **Important:** Make sure that:
- The domain is properly configured and points to your server
- SSL certificates are automatically issued via Let's Encrypt (Caddy does this automatically)
- The WebSocket path (`IzCFS1ICUgAG2PGg`) is known only to authorized users

## Troubleshooting

- Check container logs: `docker compose logs caddy` and `docker compose logs wstunnel`
- Make sure ports 80 and 443 are open in the firewall
- Verify that the domain is properly configured and points to the server IP
- Ensure the client uses the correct path (`--http-upgrade-path-prefix IzCFS1ICUgAG2PGg`)
