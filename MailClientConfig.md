# Mail Client configuration

The Mailserver tries to be as flexible as possible while maintaining security. All supported configurations require that connections between the mail client and the Mailserver are encrypted.

The following are supported configuration options for clients when connecting to the Mailserver.

<table class="inline">
	<tr class="row0">
		<th class="col0"> Protocol </th><th class="col1"> Unencrypted port </th><th class="col2 centeralign">  TLS Port  </th><th class="col3 leftalign"> <acronym title="Secure Sockets Layer">SSL</acronym> Port  </th>
	</tr>
	<tr class="row1">
		<th class="col0 rightalign">      <acronym title="Internet Message Access Protocol">IMAP</acronym></th><td class="col1 centeralign">  <del>143</del>  </td><td class="col2 centeralign">  <strong>143</strong>   </td><td class="col3 centeralign">  <strong>993</strong>  </td>
	</tr>
	<tr class="row2">
		<th class="col0 rightalign">      <acronym title="Post Office Protocol 3">POP3</acronym></th><td class="col1 centeralign">  <del>110</del>  </td><td class="col2 centeralign">  <strong>110</strong>   </td><td class="col3 centeralign">  <strong>995</strong>  </td>
	</tr>
	<tr class="row3">
		<th class="col0 rightalign">      <acronym title="Simple Mail Transfer Protocol">SMTP</acronym></th><td class="col1 centeralign">  <del>25</del>   </td><td class="col2 centeralign">  <strong>587</strong>   </td><td class="col3 centeralign">  <strong>465</strong>  </td>
	</tr>
</table>

Port 25 is normally blocked with Greylisting, and it's not uncommon that ISP's block outgoing port 25 either, but otherwise port 25 could be used for SMTP. With port 587 with TLS or 465 with SSL, none of these problems exists though.

## Should I use POP3 or IMAP?

Short answer: Use IMAP!

Longer answer: POP3 is an older protocol that doesn't support folders. If you use POP3, the view in the mail client will differ from the Webmail as the Webmail use IMAP. Spam Learning is another feature that doesn't work from POP3 as it relies on folders for Detected Spams, and the Learn as spam and learn as no spam folders.

The only reason why POP3 is still available is that migration from old mailservers to the Mailserver would be difficult as many mail clients may already be configured for POP3.

As listed on the http://wiki.dovecot.org/POP3Server page as well, Dovecot is primarily an IMAP server.
