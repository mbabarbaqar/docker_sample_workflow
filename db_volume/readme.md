# db_volume

Persistent storage for the MySQL database container. This folder is bind-mounted into
the `database-app` service at `/var/lib/mysql/`, so **the database survives container
restarts, rebuilds, and `docker compose down`** — the data lives on the host, not
inside the ephemeral container.

## Directory structure

```
db_volume/
└── volumes.md      # This file
```

Once the `database-app` container starts, MySQL writes its data files here. Docker (and
MySQL) populate the folder automatically at runtime — you do not create these files by
hand.

## How the mount works

From `docker-compose-full-flow.yml`:

```yaml
database-app:
  image: mysql
  volumes:
    - ./db_volume:/var/lib/mysql/
    - ./docker/mysql/init-databases.sql:/docker-entrypoint-initdb.d/init-databases.sql:ro
```

- `./db_volume:/var/lib/mysql/` — persists all MySQL data to this host folder.
- The second mount seeds the database on first boot from
  `docker/mysql/init-databases.sql` (read-only).

## Notes

- **Do not commit** the generated MySQL data files to version control — they are
  runtime state, not source. Keep only this `volumes.md` (and a `.gitkeep` if needed).
- To reset the database completely, stop the stack and empty this folder (keeping
  `volumes.md`), then start again to re-run the init SQL.
