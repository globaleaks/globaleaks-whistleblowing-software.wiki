This page contains the instructions for the installation of an experimental release of GlobaLeaks.

This release implements the [Browser PGP Encryption specification](https://docs.google.com/document/d/1ShdxubexlFPKedhO28i0RvnjHSiQU4lma5B0DSs2xsQ/pub).

This specification is still under peer review.

```WARNING```: The GlobaLeaks Experimental Release MUST NOT be used in production and should be used only for testing purposes.

## Installation instructions
The following script installs this experimental release from the GlobaLeaks [/unstable](https://deb.globaleaks.org/unstable) repository.

The required platform is `Ubuntu 16.04 xenial`.

```bash
wget https://deb.globaleaks.org/install-globaleaks.sh
chmod +x install-globaleaks.sh
./install-globaleaks.sh --install-experimental-version-and-accept-the-consequences
```

## Build instructions
To produce the `.deb` package that lives in `/unstable` run the following command:

```bash
./scripts/build.sh -n -t browser-crypto -d unstable
```