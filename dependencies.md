# 4GP Dependencies

Before you start, you need to have all the dependencies you need to build Turbospectrum, 4FS, and the other tools that 4GP wraps.

These packages and libraries are as follows:

* *git* (required to check the code out from GitHub)
* *SQLite3* (including the python-sqlite3 binding)
* *MySQL* (including the libmysqlclient and python-mysql bindings)
* *python-virtualenv* (required to set up a python virtual environment)
* *libchealpix-dev* (required to build and install 4FS)
* *python-healpy* (required to build and install 4FS)
* *libcfitsio3-dev* (required to build and install 4FS)
* *gfortran* (required to build and install 4FS)
* *python-tk* (required to use the 4GP Spectrum Browser)

Under Ubuntu Linux, you can install all these packages with a single command, as follows:

Ubuntu 16.04:

```
apt-get install git python-sqlite3 mysql-server libmysqlclient-dev python-virtualenv libhealpix-cxx-dev libchealpix-dev libcfitsio3-dev python-healpy gfortran python-tk
```

Ubuntu 14.04:

```
apt-get install git python-sqlite mysql-server libmysqlclient-dev python-virtualenv libcfitsio3-dev libblas-dev liblapack-dev libblas3gf liblapack3gf gfortran python-tk
```
