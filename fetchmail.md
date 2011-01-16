# How do I fetch mail using POP3 from another server

This functionality is not built in to the Mailserv as a standard feature, but can be achieved using fetchmail. You will need to install [fetchmail](http://fetchmail.berlios.de/index.html), and then run on the console:

              export PKG_PATH=http://ftp.OpenBSD.org/pub/OpenBSD/`uname -r`/packages/`uname -m`/
              pkg_add -i fetchmail

Please see the [fetchmail man page](http://fetchmail.berlios.de/fetchmail-man.html) for instructions on how to configure Fetchmail.
