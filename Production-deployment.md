# Notes

- Set docker location in `/etc/docker/daemon.json` to large volume mountpoint, e.g., `/mnt/docker` see https://github.com/moby/moby/issues/3127 for more details. 

# Steps

- checkout latest stable release from git
- double check .env and appropriately symlinked docker-compose.yml file or run `./build.sh` first.
- `docker-compose pull --ignore-pull-failure`
- `docker-compose build --pull`
- `docker-compose up -d`
- Upgrade DB if necessary: `./manage.py makemigrations && ./manage.py migrate`
- Rebuild elasticsearch index: `./manage.py update_index`
- Move generated javascript and static assets: `./manage.py collectstatic -c --noinput`