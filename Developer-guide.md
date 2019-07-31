# Open Manifesto Project webextension

Currently under heavy development. For testing purposes see the [developer guide](https://github.com/open-manifesto-project/omp-webextension/wiki/Developer-guide).


# Dependencies
- python3
- virtualenv
- npm
- node
- web-ext
# Setup

clone the repo

## test server

`git clone https://github.com/open-manifesto-project/omp-webextension/ -b staging ompw`

install testserver's dependencies - we recommend doing it the `virtualenv` way:  

```bash
cd ompw
virtualenv env
source env/bin/source
pip install -r testserver/requirements.txt
```

run testserver

`python testserver/api.py`

## the extension

open a firefox instance and load it at `about:debugging`

## web-ext

firefox developed a node.js module in order to run extensions on a clean firefox instance without too much hassle

install the node.js module

`npm install -g web-ext`

run the extension

`web-ext run`

more info [here](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Getting_started_with_web-ext)

