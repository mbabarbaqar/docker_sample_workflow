# DockerFiles

All Dockerfiles for the workspace live here. They are **classified by the needs of the
container** each one builds, so a single build context (`./DockerFiles`) can produce
several different application images.

The Compose file selects which Dockerfile to use for each service via the
`build.dockerfile` key.

## Directory structure

```
DockerFiles/
├── DockerFiles.md          # This file
├── Dockerfile              # Ubuntu 20.04 + PHP 8.1  → simple_php_app
├── Dockerfile2             # Ubuntu 20.04 + PHP 7.2  → laravel_app_with_node
└── BaselineDockerfile      # php:8.3-apache (modern) → laravel_angular_app
```

## The images

### `Dockerfile` — Ubuntu 20.04 + PHP 8.1
Legacy-style, OS-first build. Starts from `ubuntu:20.04`, adds the `ondrej/php` PPA and
installs Apache + **PHP 8.1** with the common extensions (curl, mbstring, xml, zip,
mysql, intl, xdebug, redis) plus Node/npm. Bakes a custom `php-config.ini`, remaps the
`www-data` UID to `1000` for host file compatibility, enables Apache `ssl`/`rewrite`,
and generates a self-signed SSL certificate. Used by the **`simple_php_app`** service.

### `Dockerfile2` — Ubuntu 20.04 + PHP 7.2
Same OS-first approach but pinned to the older **PHP 7.2** runtime, for apps that are
not yet upgraded. Written as a single chained `RUN` (fewer layers) with `apt-get clean`.
Otherwise mirrors `Dockerfile`: custom PHP config, `www-data` UID remap, Apache SSL, and
the entrypoint scripts. Used by the **`laravel_app_with_node`** service.

### `BaselineDockerfile` — official `php:8.3-apache`
The modern, recommended baseline. Instead of building on a bare OS it starts from the
official **`php:8.3-apache`** image and uses `docker-php-ext-install` /
`pecl` to add extensions (pdo_mysql, mbstring, xml, zip, intl, gd, bcmath, opcache,
redis, xdebug). Installs a custom `php-custom.ini`, remaps `www-data`, enables Apache
`ssl`/`rewrite`/`headers`, copies a project-specific virtual host
(`apache/000-baseline.conf`), and sets the entrypoint scripts executable. Used by the
**`laravel_angular_app`** service.

## Supporting files expected in the build context

These are referenced by the Dockerfiles (relative to `./DockerFiles`) and must exist to
build successfully:

- `scripts/docker-php-entrypoint`
- `scripts/apache2-foreground`
- `apache/000-baseline.conf` (only for `BaselineDockerfile`)
