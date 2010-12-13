Greylisting is a very effective method of reducing spam and malware. It works by initially refusing connections to the mailserver for a new server for 5 minutes, exploiting the fact that almost all spammers don't use proper mail servers and cannot properly handling resending of messages. The drawback is that emails from unknown mail servers will be delayed by at least 5 minutes (the first resend from the other mailserver after 5 minutes). The mailserver tries to limit this delay as much as possible. Greylisting is enabled on default in Mailserv. The default configuration is good enough in most cases and works by:

 * Allow any mailserver that has previously passed the greylisting (in the last 60 days)
 * Allow any user that authenticates before sending emails
 * Allow a fixed list of known good, but troublesome, mailservers like Yahoo groups and Amazon.com
 * Allow or block any ip addresses or mailservers that matches the above Greylist Exceptions
 * Greylist all other incoming emails for 5 minutes
 * Further tweaking can be done from the webadmin, Mailserver -> Greylisting settings page.
* The SQLgrey configuration is availble in /etc/sqlgrey/sqlgrey.conf


