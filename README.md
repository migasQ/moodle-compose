# moodle-compose

Moodle core lives in the `www` git submodule (https://github.com/moodle/moodle), pinned to a release tag. Contrib/custom plugins are placed inside `www` as plain directories (see "Plugins" below).

## Start

- `cp .env-template .env` and edit accordingly
- `cp www/config-dist.php www/config.php` and edit accordingly
  (`config.php` is ignored by Moodle's own `.gitignore`)
- `git submodule update --init`
- Copy contrib plugins into `www` (see "Plugins")
- `docker compose build --build-arg UID=$(id -u) --build-arg GID=$(id -g) --no-cache`
- `docker compose up -d`
- Set up cronjob `* * * * * docker exec php-fpm /usr/local/bin/php /var/www/html/admin/cli/cron.php`

## Plugins

- Update plugins manually
- List of plugins:
  - `public/mod/choicegroup`
  - `public/mod/questionnaire`
  - `public/course/format/tiles`

## Update Moodle

- On server
  - Activate maintenance mode
  - Update all plugins
  - File backup & DB backup
  - `git pull`
  - In www directory: `git submodule update`
  - Update plugins by copying then from the backup to the `www` directory
  - `docker compose pull && docker compose build --build-arg UID=$(id -u) --build-arg GID=$(id -g) --no-cache`
  - `rm -rf /data/moodle-data/sessions/* /data/moodle-data/cache/* /data/moodle-data/localcache/* /data/moodle-data/muc/*`
  - `docker compose up -d`
  - `docker compose exec -u www-data php-fpm /bin/bash` & `composer install --no-dev --classmap-authoritative`
  - Upgrade in browser
  - Update all plugins again
  - Deactivate maintenance mode

## Bump Moodle version

```bash
git -C www fetch --tags
git -C www checkout vX.Y.Z
git add www && git commit -m "moodle X.Y.Z"
```

Or track the stable branch instead: `git -C www checkout MOODLE_503_STABLE`
then `git -C www pull` for future 5.3.x releases.
