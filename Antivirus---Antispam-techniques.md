
[[http://s3.amazonaws.com/entp-tender-production/assets/42c84fa2d5ca3e21ec9e75eb4c459cf0828dc92f/antispam_architecture_normal.png]]

The following steps is taken inside the mailserver before any mail is accepted for delivery:
 
   1. An optional Greylisting will determine that the sending mailserver is a "proper" mail server.
   2. Postfix will make a conformance check on the mail headers to make sure that the send email address make sense
   3. Postfix will use DNS to check that the sender domain exists
   4. Postfix checks against a couple of Realtime Blocklist Lists (RBL) for known spammer domains and ip addresses
   5. Amavis makes a very basic spam check before checking external helpers (Clam AV and Spamassassin). Amavis will also block attachments of type: exe, vbs, pif, scr, bat, cmd, com, cpl.
   6. ClamAV checks if any attachment contains any viruses. If any attachment is infected, the email gets silently dropped
   7. SpamAssassin checks if the mail is spam using various techniques like keywords, autowhite listing and Bayes scanning. If the email has been found to be a spam (above 5 points on SpamAssassins score), the email will be tagged with a SPAM subject prefix and delivered to the users Spam mailbox.
