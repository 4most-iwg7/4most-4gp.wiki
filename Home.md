# About 4GP

This is the code for the IWG7 Galactic pipeline for the 4MOST multi-object
spectrograph. It comprises a collection of Python modules which use a common
data format to store and manipulate spectra and their associated metadata. It
makes it easy to pass spectra between a range of spectral synthesis and
processing tools including Turbospectrum, the 4MOST Facility Simulator (4FS)
and the Cannon, without the need for manual data format conversion. It includes
the ability to store spectra in libraries and search for them by arbitrary
metadata constraints, making it easy to create new tests on subgroups of stars
filtered from larger samples.

In addition, a simple web interface allows the contents of spectrum libraries
to be searched and viewed quickly for diagnostic purposes.

The framework is available in two repositories on GitHub, and includes
step-by-step installation instructions. The first repository contains the
Python modules which provide programmatic interfaces for creating and
manipulating libraries of spectra, including wrappers for passing them to
various analysis tools:

<https://github.com/dcf21/4most-4gp>

The second repository contains python scripts which utilise these modules to
synthesise the spectra and perform the tests described in this report:

<https://github.com/dcf21/4most-4gp-scripts>

### Getting started

This code is under active development, and stable releases are periodically
made.

Visiting the GitHub URLs above will present you with the `master` branch of our
code, which should always correspond to the latest stable release. If you click
on the "branches" dropdown menu, you can select a different version of the code
to download.

Stable releases are given date stamps, for example, `release-2018-09-01-1`. The
master branch points to the most recent release. The `dev` branch is not stable
and should be used with extreme caution.

