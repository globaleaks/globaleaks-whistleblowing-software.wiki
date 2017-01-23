```
mkdir -p /backups/globaleaks/
date=`date +"%Y-%m-%d"`
version=`dpkg -l | awk '$2=="globaleaks" { print $3 }'`
tar zcvfp /backups/globaleaks/backup-$date-$version.tar.gz /var/globaleaks/ /etc/default/globaleaks
```