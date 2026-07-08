# Applications

Source code for every application in the stack lives here. Each subfolder is
**bind-mounted** into its container at `/var/www/html/` (see the `volumes` key in
`docker-compose-full-flow.yml`), so edits on the host are reflected live inside the
running container — no rebuild required for code changes.

## Directory structure

```
applications/
├── applications.md                 # This file
├── simple_php_app/                 # Plain PHP app
│   └── simple-php-app.php
├── laravel_app_with_node/          # Laravel app that also needs Node/npm
│   └── laravel-with-node.php
└── laravel_angular_app/            # Laravel + Angular front-end app
    └── simple-laravel-file.php
```

## The applications

| Folder | Built by | Container / port | Description |
| --- | --- | --- | --- |
| `simple_php_app/` | `DockerFiles/Dockerfile` (PHP 8.1) | `simple_php_app` → `1103` | A plain PHP application, no framework. |
| `laravel_app_with_node/` | `DockerFiles/Dockerfile2` (PHP 7.2) | `laravel_app_with_node` → `1101` | A Laravel app whose build/assets require Node & npm. |
| `laravel_angular_app/` | `DockerFiles/BaselineDockerfile` (PHP 8.3) | `laravel_angular_app` → `1102` | A Laravel back-end paired with an Angular front-end. |

The `.php` files currently present are placeholders that mark each app root; drop the
real project source into the matching folder and it will be served by the associated
container.

## How the mount works

```yaml
volumes:
  - ./applications/simple_php_app:/var/www/html/
```

Apache in each image serves `/var/www/html`, so whatever lives in the app folder is the
document root for that container.
