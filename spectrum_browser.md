# The 4GP spectrum browser

4GP comes with a web-based tool for browsing the contents of spectrum
libraries.

This is very handy, as it lets you very quickly search for spectra, view graphs of their flux vs wavelength, and also export spectra as text files for use in other tools.

### Installation

The tool is based on python / flask, which is a simple framework for hosting websites from within a short python script.
It also requires additional Javascript dependencies. If you're using Ubuntu 16.04 (**not** older versions),
 you can install them as follows, using nodeJS / bower:

```
apt-get install nodejs
npm update
sudo npm install -g bower
cd 4most-4gp/src/spectrumBrowser
bower install
```

If you're running any other operating system, then it's a bit of a pain to install nodeJS. You can download
all the dependencies manually as follows:

```
cd 4most-4gp/src/spectrumBrowser/static
 
# Install jQuery
mkdir -p vendor/jquery/dist
wget https://code.jquery.com/jquery-1.12.4.min.js -O vendor/jquery/dist/jquery.min.js
 
# Install bootstrap
mkdir -p vendor/bootstrap
cd vendor/bootstrap
wget https://github.com/twbs/bootstrap/releases/download/v4.0.0-alpha.2/bootstrap-4.0.0-alpha.2-dist.zip
unzip bootstrap-4.0.0-alpha.2-dist.zip
mv bootstrap-4.0.0-alpha.2-dist dist
cd ../..
 
# Install font awesome
cd vendor
wget http://fontawesome.io/assets/font-awesome-4.7.0.zip
unzip font-awesome-4.7.0.zip
mv font-awesome-4.7.0 font-awesome
```

### Running the browser

Once you have all the dependencies installed, you can start the browser as follows:

```
python spectrumBrowser.py --library-path ../../../workspace
```

Once you start the python script,
Flask will then tell you what web address to point your web browser: the
address is usually `http://127.0.0.1:5000`.
