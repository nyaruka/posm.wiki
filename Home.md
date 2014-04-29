# Ubuntu 14.04 setup

## Add additional software repositories

* create a file `/etc/apt/sources.list.d/nginx.list`:
```
deb http://nginx.org/packages/ubuntu/ codename nginx
deb-src http://nginx.org/packages/ubuntu/ codename nginx
```
* `curl http://nginx.org/keys/nginx_signing.key | apt-key add -`
* `apt-get update`

## Installing base packages

* `apt-get install git tig gdal-bin libgdal-dev python-dev python-virtualenv build-essential libyaml-dev libspatialindex-dev postgresql-9.3-postgis-2.1 nginx uwsgi uwsgi-plugin-python`

## Configure PostgreSQL

* in file `/etc/postgresql/9.3/main/postgresql.conf` update:
  * `shared_buffers = 512MB`, `temp_buffers = 16MB`, `work_mem = 32MB`, `maintenance_work_mem = 128MB`, `effective_cache_size = 1024MB`, `checkpoint_segments = 16`, `wal_buffers = 16MB`, `checkpoint_segments = 32`, `checkpoint_completion_target = 0.3`, `random_page_cost = 1.1 #AWS specific`
* as *postgres* user create `ubuntu` superuser
  * `createuser -s ubuntu`

## Service setup

* clone git repository
* initialize python virtual environment `virtualenv ~/posm_env`
* manually install packages (do not use pip install -r pip-requires.txt)
  * `pip install Shapely==1.3.0 Rtree==0.7.0 PyYAML==3.11`
  * ubuntu specific fix to install GDAL in the virtual_env
    * `pip install --no-install GDAL==1.10.0 && cd ~/posm_env/build/GDAL/ && python setup.py build_ext --include-dirs=/usr/include/gdal && pip install --no-download GDAL && cd -`

## Service configuration

* create database and install extensions
  * `createdb posm`
  * `psql -c 'create extension postgis;' posm`
  * `psql -c 'create extension postgis_topology;' posm`

* in `posm/extractor` directory copy template YAML configuration files: `cp admin_mapping.yaml.tmpl admin_mapping.yaml && cp settings.yaml.tmpl settings.yaml`
* configure `osm_data_file` and set memory to `'100'`
  * due to OSM data size (~500mb), script requires ~3Gb of memory to store temporary OSM data, additionally it will require 1.5Gb of memory for the actual Python processing
  * as the server has 3.7Gb, we can limit memory usage to 100Mb which will force the script to store temporary OSM data on the disk