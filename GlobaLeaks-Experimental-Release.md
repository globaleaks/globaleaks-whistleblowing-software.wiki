This page contains the instructions for the installation of an experimental release of GlobaLeaks.

This release implements the [Browser PGP Encryption specification](link-to-pdf.pdf).

This specification is still under peer review.

```WARNING```: The GlobaLeaks Experimental Release MUST NOT be used in production and should be used only for testing purposes.

## Installation instructions
The following script installs this experimental release from the GlobaLeaks [/unstable](https://deb.globaleaks.org/unstable) repository.

Requirement for the experimental release is a `Ubuntu 14.04 trusty`.

```bash
wget https://deb.globaleaks.org/install-globaleaks.sh
chmod +x install-globaleaks.sh
./install-globaleaks.sh --install-experimental-version-and-accept-the-consequences
```

## Build instructions
```bash
./scripts/build.sh -n -t browser-crypto -d unstable
```