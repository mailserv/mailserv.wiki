There's a few different components in Mailserv that can be upgraded.

Upgrading the web interface and database
-------------------------------------------------------------

to update the general web interface, database schema (sometimes needed when the webadmin interface changes), and general installation updates.

    cd /var/mailserv
    git pull
    ./script/update

Upgrading the RoundCube
--------------------------------------

The [RoundCube Webmail](http://roundcube.net/) is installed and updated separately from the other components. It also comes with a few plugins. The way to install and update RoundCube is to run the following command:

    /var/mailserv/scripts/install_roundcube

This will check and install the latest stable version from sourceforge, and four plugins from [http://www.tehinterweb.co.uk/roundcube/](http://www.tehinterweb.co.uk/roundcube/), namely:

* contextmenu
* messagesize
* sieverules
* sauserprefs

The latest version of these plugins are installed when the install_roundcube is executed.

Upgrading the AWStats
--------------------------------------

[AWStats](http://awstats.sourceforge.net/) is installed directly from SourceForge. To update, please run the following on the cli:

    /var/mailserv/scripts/install_awstats

This will check and install the latest stable version from sourceforge.

Upgrading OpenBSD
-------------------------------------

The base [OpenBSD](http://www.openbsd.org) operating system is upgraded once every 6 months, roughly November and May. With OpenBSD comes upgraded packages such as Postfix, Dovecot, SpamAssassin, ClamAV engine. Please follow the upgrade guide at [the OpenBSD FAQ](http://www.openbsd.org/faq/) when upgrading to a new version of OpenBSD. This should basically include:

* Upgrading the actual operating system
* Updating any new system configuration
* Updating the packages

After the packages has been updated, you probably want to ensure that you're running the latest version of the admin gui as well by updating Mailserv:

    cd /var/mailserv
    git pull
    ./script/update

For upgrading from commercial Mailserver v4.7.6 please read this [link](https://github.com/mailserv/mailserv/wiki/Upgrading-from-the-AllardSoft-server-v4.7.6-to-mailserv-step-by-step-guide).