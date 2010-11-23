

## Plugins

### sauserpref

The sauserpref plugin is available from here: [[http://www.tehinterweb.co.uk/roundcube]]. Except for the config, there's no additional changes.

### sieverules

The sieverules plugin is available form here: [[http://www.tehinterweb.co.uk/roundcube]]. It defaults to using CRAM-MD5 for authentication, which isn't supported on default in Dovecot. The 'lib/Net/Sieve.php' file needs to be updated to read:

    var $supportedSASLAuthMethods=array('PLAIN', 'LOGIN');
    var $supportedAuthMethods=array('PLAIN', 'LOGIN');

