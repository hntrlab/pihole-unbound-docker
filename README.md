# Pi-hole + Unbound Docker Compose

This repository contains a Docker Compose deployment for Pi-hole with Unbound as the upstream recursive DNS resolver.

## Services

- Pi-hole: DNS filtering and web dashboard
- Unbound: Recursive DNS resolver used by Pi-hole

## Setup

Copy the example environment file:

```bash
cp .env.example .env
```

Edit the real environment file:

```bash
nano .env
```

Start the stack:

```bash
docker compose up -d
```

Access the Pi-hole dashboard:

```text
http://<docker-host-ip>/admin
```

Test DNS:

```bash
dig google.com @<docker-host-ip>
```

## Files intentionally not committed

The following are local-only:

- `.env`
- `etc-pihole/`
- database files
- log files