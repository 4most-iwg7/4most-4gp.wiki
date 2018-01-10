# 4GP Data Formats

4GP stores spectra in collections called "libraries". Each library contains a database of metadata associated with
each spectrum in an SQL database, and
a collection of files containing the flux data for each spectrum.

By default these are stored in the directory `workspace`, with each library being stored in a separate subdirectory.
The metadata database is stored in an SQLite3 file alongside the files, so libraries may be transferred from one
machine to another simply by copying the relevant subdirectory from the `workspace` directory.

Beyond this, you should never tamper with the contents of these directories except via the `fourgp_speclib` module. Don't imagine that you can copy or delete the binary files to move spectra between libraries, because the metadata database needs to be kept up to date too. There are python scripts in the
[4most-4gp-scripts](https://github.com/dcf21/4most-4gp-scripts) for doing this kind of thing properly.

The majority of users do not need to worry about the exact details of the file format used, since 4GP utility
functions should always be used. In practice, the format
of the files on disk is an optimised binary format (a numpy binary table) which cannot easily be read with any tool other than 4GP.

The repository [4most-4gp-scripts](https://github.com/dcf21/4most-4gp-scripts) contains examples of how to write a
python script to import spectra from other formats into a 4GP library.
