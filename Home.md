# Ubuntu 12.04 setup

## Adding extra repositories

* `add-apt-repository ppa:ubuntugis/ubuntugis-unstable`

## Installing base packages

* `apt-get install git tig gdal-bin libgdal-dev python-dev python-virtualenv build-essential libyaml-dev libspatialindex-dev`

## Service setup

* clone git repository
* initialize python virtual environment `virtualenv ~/posm_env`
* manually install packages (do not use pip install -r pip-requires.txt)
  * `pip install Shapely==1.3.0 Rtree==0.7.0 PyYAML==3.11`
  * ubuntu specific fix to install GDAL in the virtual_env
    * `pip install --no-install GDAL==1.10.0 && cd ~/posm_env/build/GDAL/ && python setup.py build_ext --include-dirs=/usr/include/gdal && pip install --no-download GDAL && cd -`

## Service configuration

* in `posm/extractor` directory copy template YAML configuration files: `cp admin_mapping.yaml.tmpl admin_mapping.yaml && cp settings.yaml.tmpl settings.yaml`
* configure `osm_data_file` and set memory to `'100'`
  * due to OSM data size (~500mb), script requires ~3Gb of memory to store temporary OSM data, additionally it will require 1.5Gb of memory for the actual Python processing
  * as the server has 3.7Gb, we can limit memory usage to 100Mb which will force the script to store temporary OSM data on the disk