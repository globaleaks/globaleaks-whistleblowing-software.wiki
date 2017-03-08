Installing and running GlobaLeaks on a Debian base system

Before starting the installation, make sure to read and understand the [[Technical Requirements]] .

If installing on a Virtual Server, please read [OpenVZ Special Requirement](https://github.com/globaleaks/GlobaLeaks/wiki/Technical-requirements#openvz-special-requirements-nat)

If you want to support our research you can follow the guidelines to set up the [[GlobaLeaks Experimental Release]].

### Install GlobaLeaks
Copy & paste the following commands in your terminal:
```
wget https://deb.globaleaks.org/install-globaleaks.sh
chmod +x install-globaleaks.sh
./install-globaleaks.sh
```

### Configure GlobaLeaks
There is a [[Configuration Guide]] for your new GlobaLeaks node.

### Expose GlobaLeaks via HTTPS as a normal website
GlobaLeaks is generally exposed only via [Tor](https://www.torproject.org/) (which is preferable)

While not as secure, it is possible to run GlobaLeaks like a normal website. It is possible through the admin interface under Network Settings. You interface there will help you get a certificate. We recommend using [Letsencrypt](https://letsencrypt.org/) as your Certificate Authority.