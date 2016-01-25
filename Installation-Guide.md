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

### GlobaLeaks in HTTPS with Tor2web?
If you want to setup GlobaLeaks to be reachable, not just over Tor, but also in HTTPS with Tor2web, please follow this step by sep guide to setup GlobaLeaks in HTTPS with Tor2web and Letsencrypt free digital certificate: 
https://github.com/globaleaks/GlobaLeaks/wiki/Installing-GlobaLeaks-Tor2web-Letsencrypt