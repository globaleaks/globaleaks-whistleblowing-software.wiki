## How to update GlobaLeaks
To safely upgrade a GlobaLeaks please proceed with a backup of your setup by following the [Backup Guide](https://github.com/globaleaks/GlobaLeaks/wiki/backup-guide)

This is necessary so that if something goes wrong and you need to rollback, you will be able to just uninstall the current package, then install the same version of globaleaks that is currently installed.

In order to update GlobaLeaks perform the following commands:
```bash
apt-get update && apt-get install globaleaks
```
## In case of errors
The above commands should allow you to perform regularly updates.
On some conditions due to special updates it could be possible that those commands result in a failure.
Consult this page for known specific FAQs on precise failures.

In case you do not find any specific documented solution for your failure, you could run the GlobaLeaks install script again that is designed to allow the update of GlobaLeaks and fixing most common compatibility issues.

To run the install script for updating globaleaks perform the following commands:
```bash
curl https://deb.globaleaks.org/install-globaleaks.sh | bash
```

If your system will report a missing or expired PGP key (W: GPG error: http://deb.globaleaks.org trusty/ Release: The following signatures were invalid: KEYEXPIRED) for the repository be sure to fetch the updated key:
```bash
curl https://deb.globaleaks.org/globaleaks.asc | apt-key add -
```

# FAQs

### When are database migrations necessary?

Occasionally we need to update the structure of the database. When this happens we denote the change in our version string. For example when going from version `2.64.6` to version `2.65.0` you can know that a migration will occur because the middle number 64 has changed to 65. We use the minor release or major release number to signify that a migration will occur.

However when for example updating from `2.64.6` to `2.64.13` no migration will occur because only the patch number (the last number in the version string) is changing.

### Support for my language has been dropped!
<a name="lang-drop"></a>

If you see this text when migrating your node:

```
FATAL: Cannot proceed with the upgrade because the support for the following languages has been dropped:
```

You have encountered a situation where the latest release of GlobaLeaks has lost support for a language you have chosen to use. Instead of deleting data and configuration that you have setup, the node will refuse to migrate its database preserving your configuration. To resolve this issue by deleting the language you can run:

```bash
> gl-admin delete-dropped-langs
```

If you don't want to drop the language, contact us at support@logioshermes.org.


### How do I use the built in HTTPS server instead of Tor2Web?

Version `2.66` of GlobaLeaks introduced HTTPS functionality directly controllable from the administration interface (under `Network Settings > HTTPS Settings`). In order to migrate an existing installation of GlobaLeaks that uses Tor2Web as the public web proxy you can do the following. 

Note that this guide assumes you can still connect to the service over tor.

- Update to a version later than `2.66`
- Add the hostname that will appear on the SSL certificate to `Network Settings > Hostname`
- Disable Network application sand boxing under `Network Settings`
- Stop GlobaLeaks with: `service globaleaks stop`
- Remove Tor2Web from the system with: `apt-get remove tor2web`
- Start GlobaLeaks with: `service globaleaks start`
- Check iptables is disabled with: `iptables --list`
- Connect through Tor and upload your private key, certificate, chain file to `Network Settings > HTTPS Settings`
- Click enable in `Network Settings > HTTPS Settings`
- Verify that the service is listening on port `80` with: `netstat -tulpen`
If the output does not look like the following you may need to remove the following line to `/etc/default/globaleaks` and restart the service.

Netstat output
```bash
ubuntu@ip-172-1-0-2:~$ netstat -tulpen
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       User       Inode       PID/Program name
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN      0          34391       python               
tcp        0      0 127.0.0.1:9040          0.0.0.0:*               LISTEN      0          31936       tor               
tcp        0      0 0.0.0.0:8082            0.0.0.0:*               LISTEN      0          31592       python                              
tcp        0      0 127.0.0.1:9050          0.0.0.0:*               LISTEN      0          30134       tor          
```

Line to add to `/etc/default/globaleaks`
```
LISTENING_IP=0.0.0.0
```
- Try to visit the URL displayed in `Network Settings > HTTPS Settings` with a normal web browser.

If the steps worked subprocesses managed by GlobaLeaks should be listening publicly on port 443. You can test the connect against an external service like [ssl labs](https://www.ssllabs.com/ssltest/) to verify the quality of the session.

### HTTPS is disabled and I can no longer connect to GlobaLeaks

If you accidentally disabled HTTPS or determined from `/var/globaleaks/log/globaleaks.log` that the service is no longer serving HTTPS, you may have limited options to connect safely to the platform. If you are running Tor, the platform will be available at its onion address through the Tor browser. If you have specifically removed Tor you may have to proxy your http connections from the application server to re-access the service to repair the configuration.

### GlobaLeaks fails to update due to Tor version incompatibility

If while running ```apt-get install globaleaks``` in order to update the platform you encounter a Tor version incompatibility be sure to have added to your distribution the official Tor repository.
This requirement has been probably added after your first setup and to fix the inconvenience you should run the following command:
```bash
add-apt-repository "deb http://deb.torproject.org/torproject.org $(lsb_release -sc) main"
```