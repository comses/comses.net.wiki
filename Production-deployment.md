# Notes

- Set docker location in `/etc/docker/daemon.json` to large volume mountpoint, e.g., `/mnt/docker` see https://github.com/moby/moby/issues/3127 for more details. 

# Steps

- checkout latest stable release from git
- double check .env and appropriately symlinked docker-compose.yml file or run `./build.sh` first.
- `docker-compose build --pull`
- `docker-compose up --force-recreate`
- TODO: production JS deployment / build has not been implemented yet, see https://github.com/comses/core.comses.net/issues/52 for more details. In the meantime, staging is doing a `yarn run dev` and a manual `./manage.py collectstatic --clear` from the Django CMS container is still needed to properly move the webpack-generated JS files over. That may still be necessary from the production webpack deploy.
