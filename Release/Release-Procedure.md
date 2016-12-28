# Release procedure

This is the procedure to release a GlobaLeaks software version.

### REQUIREMENTS - Setup Release Packaging Environment

On your local pc:
```bash
apt-get install dput
```
Hopefully, you already have the GlobaLeaks' signing key (email: `info@globaleaks.org`), and a user at `deb.globaleaks.org` in group `dput`. You are warmly suggested to configure ssh (i.e., your `.ssh/config`) to login with your assigned user, and with your associated identity file.

Configure dput for the upload to `deb.globaleaks.org`:

    $ cat ~/.dput.cf

    [globaleaks]
    method = scp
    fqdn = deb.globaleaks.org
    incoming = /srv/packages/mini-dinstall/incoming
    allowed_distributions = (jessie|wheezy|trusty|precise)

## Step by Step Release Tagging

### Update Translation
On your local PC:
```bash
git clone https://github.com/globaleaks/GlobaLeaks.git
```

You must first update the translation strings from transifex and commit them by running the following commands over the client source code directory:
```bash
"cd client"
"grunt updateTranslations"
"git commit -a -m "Update translatons"
"git push"
```

### Tag and Sign the Release

You must first create new tags in the GlobaLeaks tree. Every time either one of these is updated a new incremental tag version must be created. In this example we will use "0.1".

##### Update the client

First edit the client version described in package.json and in bower.json changing the release version:

```
vi client/package.json

{
  ...
  "version": "0.1",
  ...
}


vi bower.json

{
  ...
  "version": "0.1",
  ...
}
```

Than you have to commit, tag and rebuild it.

##### Update the backend

First edit the version described in [globaleaks/\_\_init\_\_.py](https://github.com/globaleaks/GlobaLeaks/blob/master/backend/globaleaks/__init__.py) changing the release tag version:

```bash
vi backend/globaleaks/__init__.py
```
__version__ = '0.1'

##### Add a git tag

To complete you must **commit and tag GlobaLeaks** with:
```bash
export DEBFULLNAME="GlobaLeaks software signing key"
export DEBEMAIL="info@globaleaks.org"
dch -i
git commit -a -m "commit before new tag message"
git push origin
git tag -s v0.1 -m 'GlobaLeaks version 0.1' -u $signing_user
git push origin --tags
```
### Install build dependencies
To install build dependencies execute:
```bash
"mk-build-deps -i"
```
At this point, you are ready to build the package.

### Build GlobaLeaks for each supported platform
GlobaLeaks can be built just like any other debian package. Refer to Debian's [New Maintainer Guide](https://www.debian.org/doc/manuals/maint-guide/) for any trouble.

For each distro/version you should checkout on the relevant branch and perform the following packaging steps.

Available distributions: precise, trusty,(ubuntu) wheezy, jessie (debian)

```bash
"mkdir GLRelease"
"cd GLRelease"
"git clone git@github.com:globaleaks/GlobaLeaks.git"
"cd GlobaLeaks"
"ln -s control.$DISTRIBUTION debian/control"
"sed -i "s/UNRELEASED/$DISTRIBUTION/g" debian/changelog"
"debuild"
```

Note that `dpkg` is supposed to run also the unit-tests via `python setup.py test`.
At any moment, you can exclude (or include, resp.) this by uncommenting (or commenting) the line
```bash
export PYBUILD_DISABLE=test
```
in your `debian/rules` file.

### Upload to deb.globaleaks.org

Simply as

```bash
dput globaleaks ../globaleaks_${version}_all.changes
```

### Generate GlobaLeaks images

After generating a `GlobaLeaks` package, you can build the new images.
Don't forget to test it manually too!

```bash
cd appliance/platform-version/
/path/to/packer build -var deb=/path/to/globaleaks_*.deb template.json
```

### GlobaLeaks Release Announcement Procedure
* Prepare email message for announcement
* Send an email to mailing lists
* Send a Tweet (and retweet trough other social accounts)
* Send an IRC message to relevant chat/channels and social networks groups

### Rollback Procedure (in case of broken packages)
This procedure is a guideline to rollback deb.globaleaks.org to an older GlobaLeaks version

```
# become buildbot user
su buildbot

# kill dinstall
mini-dinstall -k

# delete old package definition
cd /srv/packages
rm *.db

# delete old version (here we're just removing last broken release 2.60.114)
rm */globaleaks_2.60.114* */Sources* */Packages* */Release*

# re-sign everything
gpg --detach-sign --digest-algo SHA512 -o Release.gpg Release
cd precise
gpg --detach-sign --digest-algo SHA512 -o Release.gpg Release
cd ../trusty
gpg --detach-sign --digest-algo SHA512 -o Release.gpg Release
cd ../wheezy
gpg --detach-sign --digest-algo SHA512 -o Release.gpg Release
cd ../jessie
gpg --detach-sign --digest-algo SHA512 -o Release.gpg Release

# done
```