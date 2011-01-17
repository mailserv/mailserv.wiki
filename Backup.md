# Backup and Restore

There's no "formal" backup and restore function included in Mailserv. There are almost as many backup strategies as there are sysadmins. This guide outlines how to backup Mailserv using the builtin `dump` and `restore` functions with encryption over ssh to a remote server.

# Backup

What's needed to backup in Mailserv is the MySQL database and all the mails in `/var/mailserv/mail`. Everything else can be recreated from a fresh install. This guide nevertheless will backup the entire system.

## Setting it up

We're assuming that you have a backup server called /backupserver/, and a user on that system called /backup/. Please change to suit your environment.

From Mailserv, please copy `/etc/ssh/ssh_host_rsa_key.pub` to `~backup/.ssh/authorized_keys2` (~backup = the backup users home directory) on backupserver. Make sure you `chmod 700 ~backup/.ssh`.

You should now be able to login without password from Mailserv to backupserver using: `ssh -i /etc/ssh/ssh_host_rsa_key backup@backupserver`. If you can you're good to go.

## Monthly full backup

Please add the following to `/etc/montly.local`:

    /sbin/dump -0au -f - / | gzip -9c | openssl aes-128-cbc -salt -k random_key |\
       ssh -i /etc/ssh/ssh_host_rsa_key backup@backupserver \
       'cat > /backup/mailserv/full/data-`date +%B`.dump.enc.gz'

This will do a full backup of the root ("/") partition. Please add other partitions as needed. Other parameters that may need tweaking:

  * random_key: replace with a random key used to encrypt the backups. If you lose this key, you won't be able to restore the system.
  * /backup/mailserv/full: where the full backup is stored on the backupserver. Make sure /backup/mailserv/full exists.

## Daily incremental backup

Please add the following to `/etc/daily.local`:

    /usr/local/bin/mysqldump --all-databases --force | gzip -9c > /var/db/mysql_backup.gz
    /sbin/dump -5au -f - / | gzip -9c | openssl aes-128-cbc -salt -k random_key |\
       ssh -i /etc/ssh/ssh_host_rsa_key backup@backupserver \
       'cat > /backup/mailserv/daily/data-`date +%B`.dump.enc.gz'

The same parameters apply as for the monthly backup above.

## Restore

When restoring, please make sure that the database and the directory structure stays in sync. If you restore an older database you will lose users that has been created after the backup.

The mail data is very easy to restore in the sense that the system will never overwrite any existing mails. The worst that can happen by restoring the mail data to an existing system is that old, deleted emails reappear. Newer mails and existing mails and folders are all preserved.

Please run the following command:

    ssh -i /etc/ssh/ssh_host_rsa_key backup@backupserver 'cat /backup/mailserv/file_to_restore_from.dump.enc.gz' |\
       openssl aes-128-cbc -salt -k random_key -d -in - | gzip -cd | restore -if -

this will give you a prompt and you can follow the instructions from the [OpenBSD man page](http://www.openbsd.org/cgi-bin/man.cgi?apropos=0&sektion=0&manpath=OpenBSD+Current&arch=i386&format=html&query=restore)

To restore the database, restore (if needed) the required file from the backup and then run:

    gzip -cd /path/to/mysql_backup.gz | mysql
