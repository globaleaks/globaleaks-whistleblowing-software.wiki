The following guidelines show how to install and run a GlobaLeaks on a Linux system.

Before starting installing be sure to have read and satisfied the [[Technical Requirements]] .

If you are installing on a Virtual Server, please read [OpenVZ Special Requirement](https://github.com/globaleaks/GlobaLeaks/wiki/Technical-requirements#openvz-special-requirements-nat)

### Install GlobaLeaks
GlobaLeaks can be simply installed by copy & paste the following commands on your terminal:
```
wget https://deb.globaleaks.org/install-globaleaks.sh
chmod +x install-globaleaks.sh
./install-globaleaks.sh
```

### Configure GlobaLeaks
Now you can start configuring your freshly installed GlobaLeaks node by reading our [[Configuration Guide]]

### Expose GlobaLeaks via HTTPS as a normal website
GlobaLeaks is generally exposed only via Tor.

Whenever you need to expose it via HTTPS as a normal website that is doable by means of a specialized HTTPS proxy called Tor2web.

For doing this you can follow the step by step guide for setupping GlobaLeaks in HTTPS via Tor2web that show how to use Letsencrypt:

https://github.com/globaleaks/GlobaLeaks/wiki/Installing-GlobaLeaks-Tor2web-Letsencrypt