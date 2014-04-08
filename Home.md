# Ubuntu 12.04 setup

## Adding extra repositories

* `add-apt-repository ppa:ubuntugis/ubuntugis-unstable`

## Installing base packages

* `apt-get install git tig gdal-bin libgdal-dev python-dev python-virtualenv build-essential libyaml-dev libspatialindex-dev`

## Service setup

* clone git repository
* initialize python virtual environment
* manually install packages (do not use pip install -r pip-requires.txt)
  * `pip install Shapely==1.3.0 Rtree==0.7.0 PyYAML==3.11`
  * ubuntu specific fix to install GDAL in the virtual_env
    * as
** 
