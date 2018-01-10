# 4GP Code Structure

The code is organised into a collection of python modules, most of which do not
depend on each other. These can be found in the directory `src/pythonModules`.

The code is divided up in this way since each module has different dependencies,
and it allows functions to be used without installing every dependency.

It is strongly recommended that they be installed in the python virtual
environment as described in a following section, and that you do not tamper with your
system-wide python installation.

The python modules are as follows:

**fourgp_speclib** - Defines core classes representing spectra and libraries to keep them in. Functionality to search for spectra within libraries is provided using both SQLite and MySQL. All other 4GP modules depend on this core module.

**fourgp_specsynth** -- Provides a wrapper for synthesising spectra with given stellar parameters using Turbospectrum.

**fourgp_fourfs** -- Provides a wrapper for degrading spectra using 4FS; specifically, using the 4MOST Exposure Time Calculator (ETC).

**fourgp_cannon** -- Provides a wrapper for passing arrays of spectra to the Cannon.

**fourgp_rv** -- Provides a simple MCMC code for estimating the radial velocities of spectra.

**fourgp_degrade** -- Provides very simple functions for convolving spectra with Gaussians and for interpolating them onto new wavelength rasters.

**fourgp_telescope_data** -- Provides some basic data about 4MOST, including its wavelength coverage and spectral resolution.
