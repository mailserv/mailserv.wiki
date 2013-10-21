 
This page describe step by step upgrade from last Allardsoft Mailserver v4.7.6 to Mailserv running on OBSD 4.8. The description is based on [[Migrate server method (Option 2)|https://github.com/mailserv/mailserv/wiki/AllardSoftUpgrade]].

## 1 Install new machine

At first begin by installing a fresh Mailserv based on OpenBSD 4.8. The installation is detailed described [[here|https://github.com/mailserv/mailserv/wiki/Installation]]. Use different hostname than your Mailserver has. f.e Mailserv48.

## 2 Deleting Mailserv database

Delete the 'mail' database on newly installed server by running:

`mysqladmin drop mail`

`mysqladmin create mail`

This is because Mailserv has a slightly different database structure than the Mailserver has. Your old database will be migrated to the new format, but it needs to start from scratch.

## 3 Copying configuration

Almost all configuration is stored in the MySQL database (less some system configuration and manual tweaks that has to be set manually).

### 3.1 Mailserver 
Following steps must be done from Mailserver console.

a) Stop your mailservice by typing

`god stop mailserver` 

b) Dump and copy Mailserver DB 

This command dump all databases and copy it to new Mailserv48 

`/usr/local/bin/mysqldump --all-databases --force 2>/dev/null | gzip -9 > /var/tmp/mysql.sql.gz \ 
 scp /var/tmp/mysql.sql.gz Mailserv48:/var/tmp` 

c) Certificate 

Copy your certificate from Mailserver to Mailserv48

`scp /etc/ssl/server.crt Mailse48rv:/etc/ssl/server.crt` 

`scp /etc/ssl/private/server.key Mailserv48:/etc/ssl/private/server.key`

### 3.2 Mailserv48
Following steps must be done from Mailserv48 console.

a) Fill-up DB with exported data and delete the zip package.
 
`gzip -cd /var/tmp/mysql.sql.gz | mysql`

`rm /var/tmp/mysql.sql.gz`

b) This command updates the database schema.

`cd /var/mailserv/admin`

`rake db:migrate`

c) Last command fix the path in mail DB after update. It changes the path from `/var/Mailserver` to `/var/Mailserv`

`mysql -D mail -sss -e "select home,id from users;" |
awk '{sub(/mailserver/,"mailserv"); print "UPDATE users SET home=\""$1"\" WHERE id="$2";"}' |
mysql -v -D mail > /tmp/replace_home.log`

## 4 Mail data
There are two options how to copy data from Mailserver to Mailserv48. 

* Gzip & SSH
* Rsync

### 4.1 Gzip & SSH
All the mail data is stored in the directory `/var/mailserver` and can be copied as is:

**Mailserver:** 

`cd /var/mailserver/mail`

`gtar zcfp - .| ssh root@newserver 'gtar zxvfp - -C /var/mailserv/mail'`

**Mailserv48:** 

`mailserv fix_permissions`

###4.2 Rsync
This tool uses differential backup methods. The first run takes long time in case you have big amount of data, but you don't need to run fix permission afterwards.
This method you can run before Mailserver to Mailserv48 upgrade process. f.e. a night before upgrade you can run Rsync first time. In the day of upgrade run it again. Then Rsync will make just differential copy which will be done quicker and the service down time will be shorter.  

**Mailserver:**

`pkg_add rsync` 

`rsync -av /var/mailserver/mail/ root@Mailserv48:/var/mailserv/mail`


## 5 Finishing
Check if all is working properly. 
Try to: 

 * create/manage domain and mail account
 * log-in to some migrated accounts check if mails are there    
 * Check sieve filter functions in webmail > settings > filters

All mails and all configuration has now been migrated to the Mailserv48 and the Mailserver can now be decommissioned. Finally, change **IP** address and **hostname** with same as your Mailserver had. This can be done in `System` menu of webmin interface.

