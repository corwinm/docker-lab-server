# docker-lab-server

Playground for docker home lab server config.

This repository is home to my home lab docker server configuration.

This server runs Ubuntu 24 as a virtual machine on my Proxmox server.

## Services

- Traefik — reverse proxy and TLS provider.
- Portainer CE — Docker management dashboard.
- WUD and its socket proxy — Discord update notifications. Only cAdvisor and Node Exporter deploy unattended; Traefik and Portainer are notification-only, and WUD and its proxy do not update themselves.
- Node Exporter and cAdvisor — host and container metrics collected by the separate observability Pi.

## Parked services

LiteLLM, its dedicated PostgreSQL and Prometheus, and Open WebUI are stopped. Their Compose definitions and data are retained. Ordinary Compose startup does not select these services; neither stack restarts automatically. A deliberate restore requires reviewing the saved images, configuration and dependencies, then running `docker compose --profile parked up -d` from the corresponding directory. Explicitly targeting a profiled service can also start it. Do not use `down -v`.

Watchtower and ExcaliDash are retired; their stopped containers and retained data are not part of routine startup.

## Planned Additions

These are the services I plan to add to this server or ideas for services to add.

- Additional service-specific metrics and alerts

## Setup

1. Install Docker (Using Ubuntu App store)
2. Setup traefik shared network

```bash
sudo docker network create traefiknet
```

3. Navigate to the folder of the service you want to run. (Usually start with traefik)
    1. If needed, create a .env file with any secrets or config. Some services include a `.env.example` you can copy.
    1. Run the docker compose command to start the container in the background:
        ```bash
        sudo docker compose up -d
        ```
    3. Repeat for any other services.

The `monitoring` project publishes Node Exporter on port `9100` and cAdvisor
on port `8081`. These listeners are intended only for the trusted home LAN;
do not route them through Traefik or expose them to the Internet.

