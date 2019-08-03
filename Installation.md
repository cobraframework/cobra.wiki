PIP to install cobra globally. For Linux sudo may be required.
```
pip install eth-cobra
```
Or install from PyPI https://pypi.org/project/eth-cobra

## Requirements
This library requires the `solc` executable to be present.

* [Python](https://www.python.org/downloads/release/python-368/) v3.6.0 or later
* Linux, Windows or Mac OS X
* [Solc](http://solidity.readthedocs.io/en/latest/installing-solidity.html) ethereum solidity compiler only versions `>=0.4.2` are supported and tested though this library may work with other versions.
* [Ganache CLI](https://github.com/trufflesuite/ganache-cli) a command-line version of Ethereum blockchain server.
* [PIP](https://pypi.org/project/pip/) to install packages from the Python Package Index and other indexes.

## Development
We welcome pull requests. To get started, just fork this repo, clone it locally, and run:
```
pip install -e . -r requirements.txt
```