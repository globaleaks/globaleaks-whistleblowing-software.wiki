Warning this is an 
`EXPERIMENT`
use it at your own risk.

This page contains a guide for the development setup and installation of the globaleaks-experimental branch. 
This is the implementation of the [GlobaLeaks Browser
PGP Encryption specification](link-to-pdf.pdf)


## Installation


```
> wget https://deb.globaleaks.org/install-globaleaks.sh
> chmod +x install-globaleaks.sh
> ./install-globaleaks.sh --install-experimental-version-and-accept-the-consequences
```


## Development and build instructions



```
> ./scripts/build.sh -n -t browser-crypto
```