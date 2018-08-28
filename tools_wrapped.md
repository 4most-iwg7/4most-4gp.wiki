# Installing the tools wrapped by 4GP

You will probably also want to install the Cannon, Turbospectrum and / or 4FS, depending how you envisage using 4GP.
Note that this is only necessary if you plan to use the `fourgp_cannon`, `fourgp_specsynth` and `fourgp_fourfs` modules respectively.

In due course, your 4GP installation will also need to know the paths to these tools so that it can invoke them as required. You can configure search paths whenever you invoke the wrappers for these tools.

### Installing the Cannon

At the time of writing, there are various branches of the Cannon (also known as Annie's Lasso), and each has its
own different API. To avoid confusion, we have our own 4GP [GitHub repository](https://github.com/dcf21/AnniesLasso) containing the version of the Cannon
that we use. This is a fork of a recent version released by Andy Casey.

Within this repository, there are branches named after each release of 4GP, e.g. `release-2018-09-01-1`. These
contain the versions of the Cannon expected by each release of 4GP with the same name. The `master` branch
always represents the most recent stable release.  

```
git clone https://github.com/dcf21/AnniesLasso.git
cd AnniesLasso
python setup.py install
```

Do not use the `dev` branch in this repository. It contains the latest release of the Cannon by Andy Casey,
which has some bugs which are unresolved at the time of writing. It produces *worse* results than before.

### Installing pyphot


The pyphot source code can be obtained from a GitHub repository. As with the Cannon,
we maintain our own fork of the repository with branches labelled `release-2018-01-12-1`,
etc, to indicate versions which are compatible with each release of 4GP.

```
git clone https://github.com/dcf21/pyphot.git
cd pyphot
python setup.py install
```

### Installing Turbospectrum

If you want to synthesize spectra using Turbospectrum, the following commands will download and install it for you.

Download the code, as follows:

```
wget http://www.pages-perso-bertrand-plez.univ-montp2.fr/DATA/Turbospectrum-v15.1.tar.gz
wget http://marcs.astro.uu.se/documents/auxiliary/interpol_marcs.tar.gz
```

Proceed to build the tools as follows:

```
tar xvfz Turbospectrum-v15.1.tar.gz
mv EXPORT-15.1 turbospectrum-15.1
cd turbospectrum-15.1/exec-gf-v15.1/
make

tar xvfz interpol_marcs.tar.gz
cd interpol_marcs
gfortran interpol_modeles.f -o interpol_modeles
```

For more information, read the README.md file in the fourgp_specsynth directory.

### Installing 4FS

If you want to use 4FS, build it as follows:

```
git checkout https://dcf21@gitlab.4most.eu/tdwelly/OpSys.git
sudo apt-get install libhealpix-cxx-dev libchealpix-dev libcfitsio3-dev python-healpy
cd OpSys
make
```

Note that the 4MOST GitLab account is password protected, so you will need to get your own account before you will be able to check out the code.
