# Squid AI — `squid-grafana-dashboard`

> **OCR des 6 captures d'écran GitLab fournies.** Texte anglais conservé, passages communs regroupés et ordre logique rétabli. Les points de suspension suivis de `[truncated in screenshot]` signalent le texte masqué dans les captures. Ce fichier ne constitue pas une extraction du dépôt GitLab lui-même.

## 1. GitLab repository

- **Project:** `squid-grafana-dashboard`
- **Group:** `grc-cacib / AIFactory / Projects / SQUID AI`
- **Branch shown:** `main`
- **Last commit displayed:** `6000d553`
- **Last commit message:** `Merge branch 'develop' into 'main'`
- **Author:** `CHAN`
- **Displayed commit age:** `3 months ago`

### Repository files and folders

```text
squid-grafana-dashboard/
├── SquidGrafanaDashboard/
├── ci-templates/
├── dashboards/
│   └── SquidAI/
├── documentation/
├── .env
├── .gitignore
├── .gitlab-ci.yml
└── README.md
```

| Name | Last commit (as visible) | Last update (as visible) |
|---|---|---|
| `SquidGrafanaDashboard/` | `fix(dashboard): replace hardcoded collec...` [truncated in screenshot] | 3 months ago |
| `ci-templates/` | `fixing ci for prd` | 6 months ago |
| `dashboards/SquidAI/` | `Update file squid-ai-pre.json` | 11 months ago |
| `documentation/` | `feat(readme): add documentation section...` [truncated in screenshot] | 4 months ago |
| `.env` | `first version` | 10 months ago |
| `.gitignore` | `first version` | 10 months ago |
| `.gitlab-ci.yml` | `first version` | 10 months ago |
| `README.md` | `feat(readme): add documentation section...` [truncated in screenshot] | 4 months ago |

---

## 2. README.md

# Grafana Docker Setup with Redis and Infinity Plugins

This setup includes Grafana with Redis datasource plugin and Infinity plugin for API data sources.

## Documentation

| Guide | Description |
|---|---|
| Local Windows installation (CACIB) | How to install Grafana locally on a CACIB Windows workstation and edit dashboards with this repository |

## Prerequisites

- Docker
- Docker Compose

## What's Included

- **Grafana:** Latest version with Redis and Infinity plugins pre-installed
- **Redis:** Alpine version for testing Redis datasource
- **Provisioning:** Pre-configured datasources for Redis and Infinity

## Quick Start

### 1. Start the Services

```bash
docker-compose up -d
```

### 2. Access Grafana

Open your browser and navigate to: http://localhost:3000

Default Credentials:

- **Username:** `admin`
- **Password:** `admin`

### 3. Verify Plugins

Go to Configuration → Plugins to verify:

- Redis Datasource
- Infinity Datasource

### 4. Verify Datasources

Go to Configuration → Data Sources to verify:

- Redis (connected to local Redis container)
- Infinity (for API queries)

## Commands

### Start services

```bash
docker-compose up -d
```

### Stop services

```bash
docker-compose down
```

### View logs

```bash
docker-compose logs -f grafana
```

### Restart services

```bash
docker-compose restart
```

### Stop and remove volumes (clean slate)

```bash
docker-compose down -v
```

## Configuration

### Grafana

- **Port:** 3000
- **Config file:** `grafana.ini`
- **Provisioning:** `provisioning/` directory

### Redis

- **Port:** 6379
- **Host:** `redis` (within Docker network)

## Plugins

The following plugins are automatically installed:

1. **redis-datasource:** For Redis data queries
2. **yesoreyeram-infinity-datasource:** For REST API, GraphQL, CSV, JSON queries

## Testing Redis Connection

Once Grafana is running, you can test the Redis connection by:

1. Adding some test data to Redis:

   ```bash
   docker exec -it redis redis-cli SET test:key "Hello from Redis"
   ```

2. In Grafana, use the Redis datasource to query the data

## Using Infinity Plugin

The Infinity plugin allows you to query:

- REST APIs
- JSON/CSV data
- GraphQL endpoints
- XML data

Example API to test with: https://jsonplaceholder.typicode.com/users

## Volumes

- **`grafana-storage`:** Persists Grafana data (dashboards, users, etc.)
- **`redis-data`:** Persists Redis data

## Network

All services communicate via the `grafana-network` bridge network.

## Customization

### Change Admin Password

Edit the `.env` file or `docker-compose.yml`:

```dotenv
GF_SECURITY_ADMIN_PASSWORD=your_secure_password
```

### Add More Plugins

Edit `docker-compose.yml` and add to `GF_INSTALL_PLUGINS`:

```dotenv
GF_INSTALL_PLUGINS=redis-datasource,yesoreyeram-infinity-datasource,another-plugin
```

## Troubleshooting

### Check if containers are running

```bash
docker-compose ps
```

### View Grafana logs

```bash
docker-compose logs grafana
```

### Check plugin installation

```bash
docker exec -it grafana grafana-cli plugins ls
```

### Restart with clean state

```bash
docker-compose down -v
docker-compose up -d
```

---

## Transcription notes

- All content above is transcribed or reorganized from the **six provided screenshots**; repeated portions between screenshots were merged.
- The source screenshots only show a portion of the GitLab interface and README; the full source repository, configuration files and linked documentation were not available.
- Some GitLab commit messages are clipped by the interface; they are explicitly marked as truncated.
- **Operational caution (not part of the original README):** `docker-compose down -v` deletes Docker Compose volumes. The credentials `admin` / `admin` are documented defaults; change the administrator password before using a real environment.
