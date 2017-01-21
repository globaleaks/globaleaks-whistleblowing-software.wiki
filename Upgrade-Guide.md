## Safety first

To safely backup a GlobaLeaks installation, being able to restore it after upgrade if something went wrong, before upgrading type the following commands:

    tar zcvfp /tmp/globaleaks-data-backup-pre-upgrade.tar.gz /var/globaleaks/ /etc/default/globaleaks
    tar zcvfp /tmp/globaleaks-package-backup-pre-upgrade.tar.gz /var/cache/apt/archives/globaleaks*   

If something goes wrong and you need to rollback, you will be able to just uninstall the current package, then install with "dpkg -i" the package you installed before from the deb file and unroll the /var/globaleaks data directory back.

If you are working with an hardware that do not use the GRUB bootloader, you should face a situation where the configuration of Globaleaks package fails in the postinstall script.

You can verify that you are in this situation looking for AppArmor opinion on this; type 

    aa-status
if the answer is something like "AppArmor not available in kernel" or you already know not having GRUB installed, you must deactivate it changing an option in Globaleaks conf file: open

    vi /etc/default/globaleaks

and give zero value to option APPARMOR_SANDBOXING=1 .
Then re-run the upgrade procedure.

## Upgrade script
GlobaLeaks includes an update script intented to easy the upgrade process.

In order to upgrade GlobaLeaks perform the following command:
```
gl-update
```

## Manual update
GlobaLeaks can be upgraded manually with the following commands:
```
apt-get update && apt-get install globaleaks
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