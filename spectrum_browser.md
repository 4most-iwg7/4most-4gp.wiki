# The 4GP spectrum browser

4GP comes with a web-based tool for browsing the contents of spectrum
libraries. The tool is based on python/flask, and requires additional Javascript
dependencies to be installed using bower. bower is a part of nodeJS and can be
installed with the node package manager (npm).

```
apt-get install nodejs
npm update
sudo npm install -g bower
cd src/spectrumBrowser
bower install
python spectrumBrowser.py --library-path ../../../workspace
```

Flask will then tell you what web address to point your web browser: the
address is usually `http://127.0.0.1:5000`.
