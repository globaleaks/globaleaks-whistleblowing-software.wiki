Installing and running GlobaLeaks on a Debian base system

Before starting the installation, make sure to read and understand the [[Technical Requirements]].

If you want to support our research you can follow the guidelines to set up the [[GlobaLeaks Experimental Release]].

### Install GlobaLeaks

PRIVACY DISCLAIMER: By executing the following set of commands, the IP address of your server will be logged by our system, that will further receive requests for downloading GlobaLeaks installation files and reports of failure of execution of installation script with the commandline that failed and it's status code.

Copy & Paste the following commands in your terminal:
```bash
wget https://deb.globaleaks.org/install-globaleaks.sh
chmod +x install-globaleaks.sh
./install-globaleaks.sh
```

### Configure GlobaLeaks
There is a [[Configuration Guide]] for your new GlobaLeaks node.

### Expose GlobaLeaks via HTTPS as a normal website
GlobaLeaks is generally exposed only via [Tor](https://www.torproject.org/) (which is preferable)

While not as secure, it is possible to run GlobaLeaks like a normal website through the admin interface under Network Settings.

The interface guides you through the configuration of an HTTPS certificate that could be manual setup or automatically setupped depending on your project needs.

The automad HTTPS enrollment makes us of certificates issued by [Let's Encrypt Certificate Authority](https://letsencrypt.org/).