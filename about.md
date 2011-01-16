# About Mailserv

Mailserv aims to be a simple and stable mail server with a base on OpenBSD operating system, with OpenBSD standard ports and packages.

* Uses standard OpenBSD pre-compiled packages only. This makes it really easy to keep the system up to date according to the OpenBSD twice yearly upgrade cycle.
* There's no references to a specific OpenBSD version or platform. Mailserv has been tested on i386 only, but there's no realy reason why it shouldn't install and run on any supported OpenBSD platform.

A couple of pointers to why certain things was chosen:

* **nginx webserver: ** OpenBSD comes with Apache 1.3 which doesn't support gzip compression over ssl. This quite substantially improve performance.
* **postfix:** OpenBSD comes with sendmail, but postfix is much, much nicer and easier to configure and maintain.
* **dovecot:** In OpenBSD ports there's dovecot, cyrus and imap-uw. Dovecot is the one that seems best from a development point of view and behaves most like other unix services (you can kill -HUP it for instance).
* **ruby on rails:** Ruby on Rails is used for the webadmin interface. There's many options, a lot of people like PHP, mostly based on what they already know. Rails is a very good web application framework with great builtin support for many things like unit testing that is not as tightly integrated into PHP.
* **storing of passwords in cleartext:** basically the option is to support encrypting passwords in transit or in storage. It's not possibly to use CRAM-MD5 unless Dovecot has access to the cleartext password. It could be chosen to only support plain password schema and only support SSL.

Please feel free to fork and change Mailserv to suit your wants and needs, if you feel like running the builtin Apache instead of Nginx for instance.

Also, please see the [[Participating in Development|development]] page to see how you can participate.
