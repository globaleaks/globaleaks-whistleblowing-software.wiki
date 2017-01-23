To safely upgrade a GlobaLeaks please proceed with a backup of your setup by following the [Backup Guide](https://github.com/globaleaks/GlobaLeaks/wiki/backup-guide)

If something goes wrong and you need to rollback, you will be able to just uninstall the current package, then install the same version of globaleaks that is currently installed.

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