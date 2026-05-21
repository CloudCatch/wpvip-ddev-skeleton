# VIP local development (DDEV)

DDEV overlay for an existing [WordPress VIP skeleton](https://docs.wpvip.com/wordpress-skeleton/) repo. Does **not** include application code (`plugins/`, `themes/`, `vip-config/`, etc.) — only local environment wiring.

## Prerequisites

- VIP skeleton repo (or create one from VIP docs)
- [DDEV](https://ddev.com/) installed

## Install on a VIP skeleton repo

1. Copy this repo’s **local env files** into your skeleton (see table below).
2. Set `docroot: wordpress` in `.ddev/config.yaml` (or merge `.ddev/config.yaml` from this project).
3. Merge `config/vip-config.local.php.example` into your `vip-config/vip-config.php`.
4. Copy `config/ddev-elasticsearch.php` → `client-mu-plugins/ddev-elasticsearch.php`.
5. Run:

```bash
./bin/vip-setup.sh
ddev start
./bin/install-wordpress.sh
```

## Files in this repo (commit these)

| Path | Purpose |
|------|---------|
| `.ddev/config.yaml` | `docroot: wordpress`, PHP version (adjust `name`) |
| `.ddev/config.vip.yaml` | `VIP_GO_APP_ENVIRONMENT=local`, post-start hook |
| `.ddev/docker-compose.vip.yaml` | Bind-mount VIP skeleton dirs |
| `.ddev/vip-post-start.sh` | VIP object-cache symlink |
| `.ddev/docker-compose.memcached.yaml` | Memcached add-on |
| `.ddev/docker-compose.elasticsearch.yaml` | Elasticsearch add-on |
| `.ddev/addon-metadata/`, `.ddev/elasticsearch/` | Pinned add-on config |
| `bin/vip-setup.sh` | Clone `mu-plugins`, install add-ons, copy `wp-config` |
| `bin/install-wordpress.sh` | Download/install WordPress in `wordpress/` |
| `config/wp-config.php.sample` | Copy → `wordpress/wp-config.php`; then `ddev wp config shuffle-salts` |
| `config/vip-config.local.php.example` | Merge into your `vip-config/vip-config.php` |
| `config/ddev-elasticsearch.php` | Copy to `client-mu-plugins/` |
| `wp-cli.yml` | `path: wordpress` |
| `.gitignore` | Ignore `/wordpress/`, `/mu-plugins/` |

## Not in this repo (your VIP skeleton / generated)

| Path | Source |
|------|--------|
| `wordpress/` | `install-wordpress.sh` (gitignored) |
| `mu-plugins/` | `vip-setup.sh` clones VIP platform (gitignored) |
| `vip-config/`, `client-mu-plugins/`, `plugins/`, `themes/`, … | Your application repo |

## First-time setup (this sandbox)

```bash
./bin/vip-setup.sh
ddev start
./bin/install-wordpress.sh
ddev wp vip-search index --setup --skip-confirm   # optional
```

## Services

- **Web:** `https://<project>.ddev.site`
- **Memcached:** `memcached:11211`
- **Elasticsearch:** `https://<project>.ddev.site:9201`

Object cache matches hosted VIP: `php-memcached` → `mu-plugins/drop-ins/object-cache.php` → `wp-memcached/`.
