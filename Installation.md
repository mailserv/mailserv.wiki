The simple install is to

```bash
    export PKG_PATH=http://ftp.OpenBSD.org/pub/OpenBSD/`uname -r`/packages/`uname -m`/
    pkg_add git
    cd /var
    git clone git://github.com/mailserv/mailserv.git
    /var/mailserv/install/install.sh
```

The Mailserv installer honours any existing PKG_PATH you have set so please set in your login profile a closer mirror if you want. Mirrors can be found at: [http://www.openbsd.org/ftp.html](http://www.openbsd.org/ftp.html), so if you live in Germany, something like:

```bash
    export PKG_PATH=http://openbsd.informatik.uni-erlangen.de/pub/OpenBSD/`uname -r`/packages/`uname -m`/
```

will give you a faster download of packages.

## Base System

Mailserv requires OpenBSD, and has been tested on i386 only. There's no real dependencies and it'll probably work just fine on amd64, or other architectures. When you're installing OpenBSD, please make sure that you include at least these packages:

* baseXX.tgz (the base operating system)
* etcXX.tgz (all the configuration files)
* xbaseXX.tgz (has quite a few library dependecies to install some graphics libraries needed for rrdtool)
* xetcXX.tgz 
* xfontsXX.tgz (because of fonts configuration for rrdtool is there)
 
XX in the above refers to the OpenBSD release (48 for OpenBSD 4.8, and so on).

## Disk Partitioning

If you follow the default OpenBSD disk layout, you'll get a relatively small `/var` partition, which is not ideal for running a mail server. Change the default to either run all the disk in the root partion (don't forget to add swap - twice the size of your RAM is a good ballpark figure), or a 1Gb root partition and the rest for `/var`.

## Where everything gets stored

The base directory is `/var/mailserv`. This is hard coded in quite a few places. If you want to move it, please make sure that you symlink appropriately. Something like this, assuming you want to store in in `/usr/local/mailserv` instead:

```bash
    mv /var/mailserv /usr/local/
    ln -s /usr/local/mailserv /var/mailserv
```

