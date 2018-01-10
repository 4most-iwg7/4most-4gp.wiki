# 4GP Data Formats

4GP stores spectra in libraries, each of which contains metadata associated with the spectra in an SQL database, and
a collection of files containing the flux data.

By default these are stored in the directory `workspace`, with each library being stored in a separate subdirectory.
The metadata database is stored in an SQLite3 file alongside the files, so libraries may be transferred from one
machine to another simply by copying subdirectories from the `workspace` directory.

The majority of users do not need to worry about the exact details of the file format used, since 4GP utility
functions should always be used to insert spectra into libraries, and to read them out. In practice, the format
of the files on disk is an optimised binary format which cannot easily be read with any tool other than 4GP.

The repository [4most-4gp-scripts](https://github.com/dcf21/4most-4gp-scripts) contains examples of how to write a
python script to import spectra from other formats into a 4GP library.
