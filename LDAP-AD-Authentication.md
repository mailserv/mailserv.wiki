**Can the Mailserv authenticate users to Active Directory / LDAP?**

Short answer: No, unfortunately not.

Long answer: The Mailserv is made up of many different components, each of which authenticate users. Primarily *postfix* (MTA), *dovecot* (IMAP and POP) and *roundcube* (webmail). Each of these have their own authentication mechanism, and neither of them can authenticate to multiple authentication sources. Doing local authentication is very different from doing LDAP authentication and since it can't be integrated where for instance one domain authenticates to the local database, and another authenticates to LDAP. Effectively this would mean that there would be a completely separate product for LDAP and a separate product for local authentication. 

