# The 4GP spectrum browser

4GP comes with a web-based tool for browsing the contents of spectrum
libraries.

This is very handy, as it lets you very quickly search for spectra, view graphs of their flux vs wavelength, and also export spectra as text files for use in other tools.

### Installation

The tool is based on python/flask, which is a simple framework for hosting websites from within a short python script.
It also requires additional Javascript
dependencies to be installed using bower. bower is a part of nodeJS and can be
installed with the node package manager (npm).

Under Ubuntu Linux, you can install nodejs really quickly and easily from the package manager. 

```
apt-get install nodejs
npm update
sudo npm install -g bower
cd src/spectrumBrowser
bower install
python spectrumBrowser.py --library-path ../../../workspace
```

Once you start the python script,
Flask will then tell you what web address to point your web browser: the
address is usually `http://127.0.0.1:5000`.
