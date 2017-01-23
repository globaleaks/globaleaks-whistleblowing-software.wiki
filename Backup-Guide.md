The following commands are required in order to create a backup of GlobaLeaks:

```
mkdir -p /backups/globaleaks/
date=`date +"%Y-%m-%d"`
version=`dpkg -l | awk '$2=="globaleaks" { print $3 }'`
tar zcvfp /backups/globaleaks/backup-$date-$version.tar.gz /var/globaleaks/ /etc/default/globaleaks
```

After the completion of the command you will find inside the directory ```/backups/globaleaks/``` a tar.gz archive with the name ```backup-YYYY-MM-DD-XX-YY.ZZ.tar.gz``` including the archived globaleaks data necessary for backup and restore needs.