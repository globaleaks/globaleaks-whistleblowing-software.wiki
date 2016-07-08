This page contains the instructions for the installation of the GlobaLeaks Experimental Release.

This release implement the [Browser PGP Encryption specification](link-to-pdf.pdf).

This specification is still under peer review.

```WARNING```: The GlobaLeaks Experimental Release MUST NOT be used in production and should be used only for testing purposes.

## Installation instructions
```bash
wget https://deb.globaleaks.org/install-globaleaks.sh
chmod +x install-globaleaks.sh
./install-globaleaks.sh --install-experimental-version-and-accept-the-consequences
```

## Build instructions
```
./scripts/build.sh -n -t browser-crypto -d experimental
```