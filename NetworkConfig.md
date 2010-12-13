General Network and Firewall setup 
=========================

This is an example network diagram for deploying the Mailserver.

[[images/network_diagram.png]]

To configure the firewall, you need the following rules in the firewall

<table class="inline">
	<tr class="row0">
		<th class="col0 leftalign">         </th><th class="col1 centeralign">  source     </th><th class="col2 centeralign">  destination         </th><th class="col3 centeralign">  port    </th><th class="col4 leftalign"> description  </th>
	</tr>
	<tr class="row1">
		<th class="col0 rightalign">     smtp</th><td class="col1 centeralign">  any        </td><td class="col2 centeralign">  10.0.2.11           </td><td class="col3 centeralign">  25      </td><td class="col4 leftalign">smtp for incoming mail delivery  </td>
	</tr>
	<tr class="row2">
		<th class="col0 rightalign">    https</th><td class="col1 centeralign">  any        </td><td class="col2 centeralign">  10.0.2.11           </td><td class="col3 centeralign">  443     </td><td class="col4 leftalign">https (for the webmail) is allowed from anywhere  </td>
	</tr>
	<tr class="row3">
		<th class="col0 rightalign">     pop3</th><td class="col1 centeralign">  any        </td><td class="col2 centeralign">  10.0.2.11           </td><td class="col3 centeralign">  110     </td><td class="col4 leftalign">pop3 (if required)  </td>
	</tr>
	<tr class="row4">
		<th class="col0 rightalign">     imap</th><td class="col1 centeralign">  any        </td><td class="col2 centeralign">  10.0.2.11           </td><td class="col3 centeralign">  143     </td><td class="col4 leftalign">imap (if required)  </td>
	</tr>
	<tr class="row5">
		<th class="col0 rightalign">    smtps</th><td class="col1 centeralign">  any        </td><td class="col2 centeralign">  10.0.2.11           </td><td class="col3 centeralign">  465     </td><td class="col4 leftalign">smtps for authenticated email relay (submission is preferred for authenticated email relay and both are supported)  </td>
	</tr>
	<tr class="row6">
		<th class="col0 rightalign">  submission</th><td class="col1 centeralign">  any     </td><td class="col2 centeralign">  10.0.2.11           </td><td class="col3 centeralign">  587     </td><td class="col4 leftalign">submission for authenticated email relay  </td>
	</tr>
	<tr class="row7">
		<th class="col0 rightalign">    pop3s</th><td class="col1 centeralign">  any        </td><td class="col2 centeralign">  10.0.2.11           </td><td class="col3 centeralign">  993     </td><td class="col4 leftalign">pop3s (pop3 with <acronym title="Secure Sockets Layer">SSL</acronym>, if required)  </td>
	</tr>
	<tr class="row8">
		<th class="col0 rightalign">    imaps</th><td class="col1 centeralign">  any        </td><td class="col2 centeralign">  10.0.2.11           </td><td class="col3 centeralign">  995     </td><td class="col4 leftalign">imaps (imap with <acronym title="Secure Sockets Layer">SSL</acronym>, if required)  </td>
	</tr>
	<tr class="row9">
		<th class="col0 rightalign">      <acronym title="Domain Name System">DNS</acronym></th><td class="col1 centeralign">  10.0.2.11  </td><td class="col2 centeralign">  <acronym title="Domain Name System">DNS</acronym> server          </td><td class="col3 centeralign">  53      </td><td class="col4 leftalign">The appliance needs <acronym title="Domain Name System">DNS</acronym>          </td>
	</tr>
	<tr class="row10">
		<th class="col0 rightalign">      NTP</th><td class="col1 centeralign">  10.0.2.11  </td><td class="col2 centeralign">  NTP server(s)/any   </td><td class="col3 centeralign">  123(udp)  </td><td class="col4 leftalign">It&#039;s nice to keep the clock automatically synchronized  </td>
	</tr>
	<tr class="row11">
		<th class="col0 rightalign">    email</th><td class="col1 centeralign">  10.0.2.11  </td><td class="col2 centeralign">  any / email server  </td><td class="col3 centeralign">  25      </td><td class="col4 leftalign">The appliance needs to send emails, either via an email server or directly  </td>
	</tr>
	<tr class="row12">
		<th class="col0 rightalign">  updates</th><td class="col1 centeralign">  10.0.2.11  </td><td class="col2 centeralign">  any                 </td><td class="col3 centeralign">  80  </td><td class="col4 leftalign">The appliance downloads SpamAssassin and ClamAV updates over http  </td>
	</tr>
	<tr class="row13">
		<th class="col0 rightalign">   admin </th><td class="col1 centeralign">  10.0.1.0/24  </td><td class="col2 centeralign">  10.0.2.11        </td><td class="col3 centeralign">  22        </td><td class="col4 leftalign">Use specific management ip&#039;s if you can for ssh access to the appliance  </td>
	</tr>
	<tr class="row14">
		<th class="col0 rightalign">  webadmin</th><td class="col1 centeralign">  10.0.1.0/24  </td><td class="col2 centeralign">  10.0.2.11       </td><td class="col3 centeralign">  4200      </td><td class="col4 leftalign">Use specific management ip&#039;s if you can for webadmin access to the appliance  </td>
	</tr>
</table>

In this example you will also need to configure the firewall for address translation - translating a public address to the private 10.0.2.11 address.

DNS
=====

DNS is what determines where email should be delivered, specifically the MX record for your domain is what's determining where to send emails for a particular domain.

Using tools like nslookup and dig, it is possible to view the DNS settings, online versions are available for instance at http://www.iptools.com/. And the following is an example output for the MX records for example.com.


    ;; <<>> DiG 9.3.4-P1.1 <<>> -t MX example.com
    ;; global options: printcmd
    ;; Got answer:
    ;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 11962
    ;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 2, ADDITIONAL: 2
    
    ;; QUESTION SECTION:
    ;example.com.	 IN	MX
    
    ;; ANSWER SECTION:
    example.com.	 21451	IN	MX	1 mail.example.com.
    
    ;; AUTHORITY SECTION:
    example.com.	 21451	IN	NS	ns1.example.com.
    example.com.	 21451	IN	NS	ns2.example.com.
    
    ;; ADDITIONAL SECTION:
    ns1.example.com. 21451	IN	A	192.1.1.1
    ns2.example.com. 21451	IN	A	192.1.1.2
    
    ;; Query time: 1 msec
    ;; SERVER: 69.56.222.10#53(69.56.222.10)
    ;; WHEN: Mon Jan 19 22:21:33 2009
    ;; MSG SIZE rcvd: 150

Looking at this example we can see that email for example.com should be delivered to mail.example.com. This needs to match the configuration for each domain that the mailserver is supposed to receive mail for, and the DNS server needs to be configured first with the MX record, and then the A record for the mailserver (mail.example.com in the example above). Please refer to the documentation for the DNS server how to do this.

Using Mailserv with Dynamic DNS
=========================

This definitely possible and following on from the example above - it's possible to configure the MX record for ''example.com'' to point to ''myname.homeip.net'' and then using the Dynamic DNS configuration set ''myname.homeip.net'' to the current ip address of the Mailserver.

A slight warning with this setup. A lot of mailservers on the Internet lists home ip ranges as a likely source of spam. If you're using the mailserver on your home network - it might be better to relay outgoing emails via the ISP's mailserver to avoid being blocked as a potential spammer.
