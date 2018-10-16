# 4GP Dependencies

Before you start, you need to have all the dependencies you need to build Turbospectrum, 4FS, and the other tools that 4GP wraps.

4GP has currently only been tested on python 3.5.

The following external packages and libraries are required:

* **git** - required to check the code out from GitHub
* **SQLite3** - including the python-sqlite3 binding; you can test for this by typing `import sqlite3` into a python terminal
* **python-matplotlib** - required to use the 4GP Spectrum Browser and the Cannon; you can test for this by typing `import matplotlib` into a python terminal
* **python-tk** - required to use the 4GP Spectrum Browser and the Cannon; you can test for this by typing `import tkinter` into a python terminal
* **pyxplot** - required to produce plots of the Cannon's performance

The following packages are strongly recommended:

* **python-virtualenv** - required to set up a python virtual environment

The following packages are needed to run certain parts of 4GP:

* **libchealpix-dev** - required to build and install 4FS
* **python-healpy** - required to build and install 4FS
* **libcfitsio3-dev** - required to build and install 4FS
* **gfortran** - required to build and install Turbospectrum
* **pyphot** - required to do photometry on spectra
* **MySQL** - including the libmysqlclient and python-mysql bindings - currently only required by the 4GP unit tests, so not very important

## Ubuntu installation instructions

Under Ubuntu Linux, you can install all these packages with a single command, as follows:

Ubuntu 16.04:

```
apt-get install git python-sqlite mysql-server libmysqlclient-dev python-virtualenv libhealpix-cxx-dev libchealpix-dev libcfitsio3-dev python-healpy gfortran python-tk python-matplotlib sqlite3 python3-dev pyxplot
```

Ubuntu 14.04:

```
apt-get install git python-sqlite mysql-server libmysqlclient-dev python-virtualenv libcfitsio3-dev libblas-dev liblapack-dev libblas3gf liblapack3gf gfortran python-tk python-matplotlib sqlite3 python3-dev pyxplot
apt-get build-dep python-matplotlib
```

Note that owing to this issue described on [StackOverflow](https://stackoverflow.com/questions/17426087/why-pythonsqlite3-is-extremely-slow), the pipeline runs very slowly on Ubuntu 14.04.

