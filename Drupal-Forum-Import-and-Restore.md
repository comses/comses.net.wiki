Forum Migration Instructions
============================

Create the comses network in Docker

```
docker network create comses
```

Ensure that your Discourse app install has this in your config (`container/app.yml`) file

Docker

```
docker_args:
  - "--network=comses"
  - "--link=$NAME_OF_DOCKER_OPENABM_DB_CONTAINER:db"
```

Redis should also be exposed so that the expose section looks like

```
expose:
  - "80:80"   # http
  - "443:443" # https
  - "6379:6379"
```

Then recreate the container

```
./launcher destroy app
./launcher start app
```

## Add the migration ruby script to the Discourse container

```

docker cp deploy/discourse/drupal_openabm.rb app:/var/www/discourse/script/import_scripts/
```
assuming that you are in the root directory of the [docker-openabm](https://github.com/comses/docker-openabm) repo

# Add system dependencies for IMPORT gems

The discourse Gemfile includes an IMPORT environment variable feature toggle that also requires libsqlite3-dev and libmysqlclient-dev. 
```
./launcher enter app
# In the container
% apt-get update && apt-get install -y libmysqlclient-dev libsqlite3-dev
```

## Install MySQL Ruby Gem and import data

```
# Exec into the container as the discourse user so that permissions on files are set properly
docker exec -it -u discourse app /bin/bash

## In the container
cd /var/www/discourse
export IMPORT=1 # this will include development gemfiles for mysql2 and other imports
bundle install --no-deployment --without test --without development --path vendor/bundle
bundle exec ruby script/import_scripts/drupal_openabm.rb
```

To Restore from Dump
====================

```
./launcher enter app

# In the container
cd script 

# Enable restoring from a database dump
discourse enable_restore

# This will give a list of possible restore files. Then select one and run `discourse restore $RESTORE_FILE_NAME`
discourse restore
```

Forum localhost settings
========================

The container's `/etc/hosts` file should have localhost be the gateway (most likely 172.24.0.1). This is why Redis was exposed to the host previously. Without this change Discourse embedding will be able to create new topics.