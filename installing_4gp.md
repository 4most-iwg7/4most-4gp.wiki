# Installing 4GP

4GP is distributed with a standard `setuptools` installation script `setup.py` which allows you to install its
constituent modules into your local python environment.

Note that 4GP is currently only tested against python 2.7.

We recommended that you install them in a python virtual
environment, rather than tampering with your
system-wide python installation.

Follow these steps in a Linux shell to do this:

```
# Check out code from GitHub
git clone https://github.com/dcf21/4most-4gp.git

# Sometimes this line is necessary if your locale is broke
export LC_ALL=C
 
# Set up a python virtual environment
virtualenv virtualenv
source virtualenv/bin/activate

# Install some of the python packages we required
pip install numpy scipy astropy MySQL-python flask tables

# I recommend installing an old version of matplotlib, as the latest has additional dependencies
pip install matplotlib==1.5.3

# These additional packages are required by Sergey's RV code
pip install pyyaml numdifftools pandas functools32

# Install 4GP code
cd src/pythonModules/fourgp_speclib
python setup.py install
cd ../fourgp_cannon
python setup.py install
cd ../fourgp_degrade
python setup.py install
cd ../fourgp_rv
python setup.py install
cd ../fourgp_specsynth
python setup.py install
cd ../fourgp_telescope_data
python setup.py install
cd ../fourgp_fourfs
python setup.py install
 
# Create API documentation using sphinx
pip install Sphinx
cd ../../../docs
make html
 
# View HTML documentation
# At this point you need to edit your Apache configuration and point a webserver at the directory
# docs/_build/html
```

After doing this, you probably want to move on to install some of the
[tools which 4GP wraps](tools_wrapped).
