# 4GP Code Structure

The code is organised into a collection of python modules, most of which do not
depend on each other. These can be found in the directory `src/pythonModules`.

The code is divided up in this way since each module has different dependencies,
and it allows functions to be used without installing every dependency.

It is recommended that they be installed in a python virtual
environment as described in a following section, and that you do not install them into your
system-wide python installation.

The python modules are stable:

**fourgp_speclib** - Core classes representing spectra and libraries to keep them in. Functionality to search for spectra within libraries based on arbitrary metadata constraints. Behind the scnes, this metadata is stored in a SQL database, and both SQLite (recommended) and MySQL are supported. All other 4GP modules depend on this core module.

**fourgp_specsynth** -- A wrapper for synthesising spectra with given stellar parameters using Turbospectrum.

**fourgp_fourfs** -- A wrapper for degrading spectra using 4FS; specifically, using the 4MOST Exposure Time Calculator (ETC).

**fourgp_cannon** -- A wrapper for passing arrays of spectra to the Cannon.

**fourgp_degrade** -- Some simple functions for convolving spectra with Gaussians and for interpolating them onto new wavelength rasters.

**fourgp_telescope_data** -- A container for basic instrumental data about 4MOST, including its wavelength coverage and spectral resolution.

The following python module is rather experimental and should be used with caution:

**fourgp_rv** -- A simple MCMC code for estimating the radial velocities of spectra.

