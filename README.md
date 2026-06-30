# Apple Silicon Prometheus + Grafana

A Docker Compose setup that collects Apple Silicon hardware metrics via [macmon](https://github.com/vladkens/macmon) and visualizes them in Grafana.

## How it works

```
macmon serve        →   Prometheus (Docker)   →   Grafana (Docker)
(host :9090)            scrapes host:9090          dashboard at :3000
```

- **macmon** exposes a Prometheus metrics endpoint on the host at port `9090`
- **Prometheus** scrapes it every 5 seconds via `host.docker.internal:9090` and retains 30 days of data (accessible at `:9091` to avoid conflicting with macmon)
- **Grafana** reads from Prometheus and serves a pre-provisioned dashboard at `http://localhost:3000`

## Prerequisites

- Docker and Docker Compose
- [macmon](https://github.com/vladkens/macmon) installed and **running as a standalone process** (`macmon serve`)

> **Important:** This setup assumes `macmon serve` is already running on the host before you start Docker Compose. Prometheus scrapes macmon directly over the host network — if macmon is not running, there will be no data.

## Usage

Start macmon on the host (if it isn't already running):

```sh
macmon serve
```

Then start Prometheus and Grafana:

```sh
docker compose up -d
```

Open Grafana at [http://localhost:3000](http://localhost:3000) and log in with `admin` / `admin`.

The **Apple Silicon Monitor** dashboard is provisioned automatically and shows:

- **GPU** — usage, frequency, temperature, power
- **CPU** — overall, efficiency-core, and performance-core usage, temperature, frequency
- **Memory** — RAM and swap usage
- **Power** — total power consumption

## Stopping

```sh
docker compose down
```

Data volumes (`prometheus_data`, `grafana_data`) persist between restarts. To wipe them:

```sh
docker compose down -v
```
