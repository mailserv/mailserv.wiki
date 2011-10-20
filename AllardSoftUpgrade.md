To upgrade from the AllardSoft Mailserver, there are two basic options. Either do an in-place upgrade, or do a clean Mailserv installation and move the data from the AllardSoft Mailserver to the new Mailserv server.

# Option 1 – In-place upgrade

In this option, we're upgrading your existing Mailserver to a Mailserv installation.

Please follow the following steps:

* Upgrade OpenBSD to version 4.8. This is easiest done by downloading the <a href="http://ftp.openbsd.org/pub/OpenBSD/4.8/i386/install48.iso">OpenBSD 4.8 install ISO</a>, boot from it and select (u)pgrade, and follow the prompts.

* Make sure that you select at least:
  * base48.tgz
  * xbase48.tgz
* reboot
* login to the console as root and run the upgrade script: `ftp -o - http://mailserv.github.com/allardsoft_upgrade.sh | /bin/sh`
* Verify that everything is working as expected, if it doesn't - please report on the [Mailserv mailing list](http://groups.google.com/group/mailserv/).
* When you're comfortable that everything works, please remove the old mailserver components: 
  `rm -r /var/mailserver /usr/local/share/mailserver`.

**Please note that this has only been tested when upgrading from the Mailserver version 4.7.x.**
**Please also note that this is only supported from a licensed Mailserver installation.**

# Option 2 – Migrate to a new Mailserv server

In this option, first begin by installing a fresh Mailserv based on OpenBSD 4.8. You then have to delete the 'mail' database by running:

    mysqladmin drop -f mail
    mysqladmin create mail

This is because Mailserv has a slightly different database structure than the Mailserver has. Your old database will be migrated to the new format, but it needs to start from scratch.

When you have done this, please follow the instructions on the [[Move Server|MoveServer]] page.


What has changed
==============
Although most things remain the same, not everything works the same in Mailserv. The following major things has changed:

* **Greylisting:** The AllardSoft Mailserver used <a href="http://hcpnet.free.fr/milter-greylist/">milter-greylist</a> and Mailserv uses <a href="http://sqlgrey.sourceforge.net/">SQLgrey</a>. Milter-greylist had a more flexible configuration but proved unreliable in quite a few installations. SQLgrey seems more stable, but have fewer options.
* **Backups:** The previous backup function utilised a custom built version of <a href="http://curl.haxx.se/">cURL</a> with the libssh2 package installed. This allowed backups to use either ftp or sftp with the same command. Mailserv uses the standard pre-built cURL without libssh2 compiled and will therefore not support sftp. The Backup function has been removed for now.

As a generalised comment, Mailserv uses only standard pre-built OpenBSD packages, with the exception of postfix that uses a port-flavor to enable both sasl and mysql. But no further tweaking of any ports or packages is performed.
