# Move Server

From time to time, it may be needed to move to a new server. Either because the old hardware is to old, or something really bad happened to the old server. In this example, we're moving from *oldserver* to *newserver*.

### Installation 
 
Install the new server  like is described in [[the installation instruction|installation]]. Newserver needs to install the same or newer version as oldserver. The hostname can be changed as required.

### Configuration

Almost all configuration is stored in the MySQL database (less some system configuration and manual tweaks that has to be set manually).

**Please note that updating between releases might break with this method. You're much safer installing the same version on the new server and then upgrade.**

**oldserver:**

    /usr/local/bin/mysqldump --all-databases --force 2>/dev/null | gzip -9 > /var/tmp/mysql.sql.gz
    scp /var/tmp/mysql.sql.gz newserver:/var/tmp
    scp /etc/ssl/server.crt newserver:/etc/ssl/server.crt
    scp /etc/ssl/private/server.key newserver:/etc/ssl/private/server.key

**newserver:**

    gzip -cd /var/tmp/mysql.sql.gz | mysql
    rm /var/tmp/mysql.sql.gz
    cd /var/mailserv/admin
    rake db:migrate

This last step updates the database schema if newserver is running a later version than oldserver.

#### Alternative script
This script can be run solely on the new server if you have set up an ssh key on the old server:

    mysqladmin drop --force mail
    mysqladmin create mail
    ssh root@oldserver "/usr/local/bin/mysqldump --all-databases --force 2>/dev/null | gzip -c -9" | gzip -cd | mysql
    cd /var/mailserv/admin
    rake db:migrate
    scp oldserver:/etc/ssl/server.crt /etc/ssl/server.crt
    scp oldserver:/etc/ssl/private/server.key /etc/ssl/private/server.key

As well as being a bit more convenient it should be a bit faster as it never has to write the compressed DB data to disk.

### Mail data

All the mail data is stored in the directory /var/mailserv and can be copied as is:

**oldserver:**

         cd /var/mailserver/mail
         gtar zcfp - . | ssh root@newserver 'gtar zxvfp - -C /var/mailserv/mail'

**newserver:**

         mailserv fix_permissions

All mails and all configuration has now been migrated to the new server and the old server can now be decommissioned.
