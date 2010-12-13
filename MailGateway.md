# Using the Mailserv as a Mail Gateway

First - Mailserv is primarily ... a mail server. It was never designed as a mail gateway and except for that it works and does a very good job of keeping spam at bay, nothing will be made in order to make this more in to a mail gateway than it already is, so all the limitations of using the Mailserv as a mail gateway is likely always going to be there. 


###Configuration on the Mailserv

**Mail routing**

The first configuration that's needed is in the Mailrouting section in the mail admin gui. There's the option of adding mail routes, these should be setup as follows:

          source: springfield.com
          destination: smtp:internalmail.mydomain.com

or

          source: springfield.com
          destination: smtp:10.1.2.3

where springfield.com is the incoming domain to accept, and internalmail.mydomain.com or 10.1.2.3 is the internal mail server. Repeat this for all domains you want to accept mail to.


**Allow mail relay for internal servers**

in the permitted relays section, please add 10.1.2.3 or 10.1.2.0/24 (or whatever the internal network is). This will allow the internal mailserver (and other internal hosts) to route mails through the Mailserv.


**Configuration on the internal mailserver**

The only thing that's needed on the internal mailserver is to setup mail relaying to the Mailserv (now turned in to a mail gateway). This will make sure that outgoing mailservers are whitelisted in the greylist filter.


### What works and what doesn't

All the global mail controls like greylisting, antivirus and antispam works just as expected. What doesn't work is any user based controls - simply because there are no users on the system.
