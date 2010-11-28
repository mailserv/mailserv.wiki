ClamAV is installed as an OpenBSD package. They are typically only updated with each major release, once every 6 months.

With ClamAV, there's two components - the engine and the pattern file. The pattern file is what's containing the av signatures to protect against viruses. This is updated every couple of hours.

When the engine has been updated, the next time an update is run you'll get a message like this:

    WARNING: Current functionality level = 53, recommended = 54
    Please check if ClamAV tools are linked against the proper version of libclamav
    DON'T PANIC! Read http://www.clamav.net/support/faq

This simply states that there's a new version of the engine. This is the one that will be updated as part of the OpenBSD packages.

If you're absolutely determined to run the latest version at any given time, you have two options. Uninstall the pre-compiled OpenBSD one (`pkg_delete clamav`) and compile your own. Or, if you're familiar with the OpenBSD ports tree, it almost always works to compile the latest version as long as the current version is too old (it'll probably won't work to use a 4.8 ports tree on a 4.6 install). If you want to try, something like this may work.

First time you try this should work:

```bash
  VER="OPENBSD_"`uname -r | sed 's/\./_/'`
  cd /usr && cvs -d anoncvs@anoncvs.openbsd.org:/cvs get -r${VER} ports/security/clamav
  make update clean
```

subsequent times, you should be able to run run:

```bash
  cd /usr/ports/security/clamav
  cvs -q up -PAd
  make update clean
```

As you *may* have noticed, this article contains lots of loose words like *may* and *should*. This should be taken as a warning that you have to be fairly comfortable in unix cli's so that you can sort things out if things goes wrong.