When upgrading Mailserv moving from on version of OpenBSD to the next, please follow the upgrade guide at: http://www.openbsd.org/faq/. This should basically include:

* Upgrading the actual operating system
* Updating any new system configuration
* Updating the packages

After the packages has been updated, you probably want to ensure that you're running the latest version of the admin gui as well by updating Mailserv:

```bash
    cd /var/mailserv
    git pull
````


