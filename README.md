# Docker Sample Workflow

A hands-on reference workspace built while following a Docker course. It brings
together everything covered in the course into a **single, runnable multi-container
stack** — application containers built from different Dockerfiles, a database with a
persistent volume, a cache, a database GUI, and a mail catcher — all wired together
with Docker Compose.

The goal of this workspace is to demonstrate, end to end, how a realistic local
development environment is assembled with Docker.

---

## Purpose — what this workspace teaches

This project is a working example of the core concepts practiced in the Docker course:

| Concept | Where it is implemented |
| --- | --- |
| **Writing Dockerfiles** | [`DockerFiles/`](DockerFiles/DockerFiles.md) — three different images (Ubuntu + PHP 8.1, Ubuntu + PHP 7.2, official `php:8.3-apache`) |
| **Multiple build strategies** | Legacy OS-based builds vs. the modern official-image baseline |
| **Multi-container orchestration** | [`docker-compose-full-flow.yml`](docker-compose-full-flow.yml) — 7 services in one network |
| **Bind mounts for live code** | Each app folder in [`applications/`](applications/applications.md) is mounted into its container |
| **Named / host volumes for data** | [`db_volume/`](db_volume/volumes.md) persists MySQL data across restarts |
| **Service dependencies** | `depends_on` links every app to the database and mailhog |
| **Networking & port mapping** | Every service is reachable on a distinct host port |
| **Caching layer** | A Redis container |
| **Database tooling** | phpMyAdmin GUI wired to the MySQL service |
| **Local mail testing** | MailHog to capture outgoing email |
| **Host ↔ container access** | `extra_hosts: host.docker.internal` for reaching the host machine |
| **Apache + SSL + PHP config** | Self-signed certificates and custom `php.ini` baked into the images |

---

## Directory structure

```
docker_sample_workflow/
├── README.md                        # This file — purpose & overview of the workspace
├── LICENSE
├── docker-compose-full-flow.yml     # Orchestrates the entire multi-container stack
│
├── DockerFiles/                     # All Dockerfiles, one per container flavour
│   ├── DockerFiles.md               # Docs for the images (see folder README)
│   ├── Dockerfile                   # Ubuntu 20.04 + PHP 8.1  → simple_php_app
│   ├── Dockerfile2                  # Ubuntu 20.04 + PHP 7.2  → laravel_app_with_node
│   └── BaselineDockerfile           # php:8.3-apache (modern)  → laravel_angular_app
│
├── applications/                    # Application source code (bind-mounted into containers)
│   ├── applications.md              # Docs for the apps (see folder README)
│   ├── simple_php_app/              # Plain PHP app
│   │   └── simple-php-app.php
│   ├── laravel_app_with_node/       # Laravel app that also needs Node/npm
│   │   └── laravel-with-node.php
│   └── laravel_angular_app/         # Laravel + Angular front-end app
│       └── simple-laravel-file.php
│
└── db_volume/                       # Persistent MySQL data volume (bind mount)
    └── volumes.md                   # Docs for the volume (see folder README)
```

> Each subfolder has its own Markdown file describing its role in more detail. Follow
> the links in the table above.

---

## Services in the stack

Defined in [`docker-compose-full-flow.yml`](docker-compose-full-flow.yml):

| Service | Image / Build | Host port | Purpose |
| --- | --- | --- | --- |
| `laravel_app_with_node` | Built from `DockerFiles/Dockerfile2` (PHP 7.2) | `1101 → 80` | Laravel app requiring Node/npm |
| `laravel_angular_app` | Built from `DockerFiles/BaselineDockerfile` (PHP 8.3) | `1102 → 80` | Laravel + Angular app |
| `simple_php_app` | Built from `DockerFiles/Dockerfile` (PHP 8.1) | `1103 → 80` | Plain PHP app |
| `database-app` | `mysql` | `1106 → 3306` | MySQL database, data persisted to `db_volume/` |
| `database-phpmyadmin` | `phpmyadmin/phpmyadmin` | `1100 → 80` | Web GUI for MySQL |
| `app-redis-container` | `redis` | `16379 → 6379` | Cache / queue backend |
| `mailhog` | `mailhog/mailhog` | `11025 → 1025` (SMTP), `18025 → 8025` (UI) | Captures outgoing mail |

---

## Running the stack

From inside `docker_sample_workflow/`:

```bash
# Build images and start every container in the background
docker compose -f docker-compose-full-flow.yml up -d --build

# Watch logs
docker compose -f docker-compose-full-flow.yml logs -f

# Stop and remove the containers
docker compose -f docker-compose-full-flow.yml down
```

Then open:

- Apps: <http://localhost:1101>, <http://localhost:1102>, <http://localhost:1103>
- phpMyAdmin: <http://localhost:1100>
- MailHog inbox: <http://localhost:18025>

### Supporting files referenced by the build

The Dockerfiles and Compose file expect a few helper files relative to the build
context (`./DockerFiles`) and project root. Provide these when reproducing the full
course setup:

- `DockerFiles/scripts/docker-php-entrypoint`
- `DockerFiles/scripts/apache2-foreground`
- `DockerFiles/apache/000-baseline.conf` (used by `BaselineDockerfile`)
- `docker/mysql/init-databases.sql` (mounted into the MySQL init directory)

---

## MySQL credentials (development only)

Set via environment variables in the Compose file — **for local use only**:

- Database: `sample_database`
- Root password: `MYSQL_ROOT_PASSWORD`
- User / password: `MYSQL_USER` / `MYSQL_PASSWORD`
