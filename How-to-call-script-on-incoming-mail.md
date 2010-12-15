*Is it possible to call a script on the Mailserv, bash or php when an email arrives for a specific mailbox? I would like to process the incoming mail with the script afterwards for example post it to another webservice or simply write it to disk.*

### Description

The easiest way is to deliver the email to the local hostname, the Mailserv delivers @hostname locally
(I.e. @mail.example.com not @example.com). Then it's possible to call a script from `/etc/mail/aliases` like

      in_user:  "|/usr/local/bin/mailscript"

and mail to in_user@mail.example.com will be delivered to that script as stdin. It's probably a good idea to create an alias from in_user@example.com to in_user@mail.example.com as well.

### Shell script example

A following simple example show how to use pipe with shell script on defined incoming mail. Suppose we have an local email address info@mail.domain.com. In this example when we send a message to this address with defined subject We will receive simply system information from server to our mailbox from which we have sent the task. So when we send a mail to info@mail.domain.com with **HD** in subject the server return us a list with disk space and when in the subject is written **ps** server return us running processes on the server.
Nonetheless you can use this principle in many other ways.

We can start with editing `/etc/mail/aliases` where we put on the end a row like this with the path to the script.

      info:  "|/usr/local/bin/info.sh"

After update the aliases file it is necessary to run the command `newaliases` from command line which refresh a DB of aliases (aliases.db).
Finally we create and place the script `info.sh` to the `/usr/local/bin/` folder and don't forget set the permission for execute.

      chmod a+x /usr/local/bin/info.sh

Please download and see the structure of the script info.sh with description in the attachment bellow.
[[info.sh|http://mailserver.allardsoft.com/assets/e49d0a22037c18332c8719cb68e4dded094f125b/info.sh]]

### Hint for PHP users

When you need to process information through PHP script it is possible as well. Here is a small hint how to read mail from pipe in to a php script. To be able run the PHP script like a normal shell script its necessary to put a row with php interpret `#!/usr/local/bin/php` before initial PHP header. Finally you can save f.e. `script.php` in the folder `/usr/local/bin/` and call it trough `/etc/mail/aliases` like the shell script in the first example.

     #!/usr/local/bin/php
       <?php
           $data=print_r($_SERVER,1);
           $fd = fopen("php://stdin", "r");
           $email = "";
             while (!feof($fd))
                     {
                       $email .= fread($fd, 1024);
                     }
            fclose($fd);   
             //Mail is in the $email variable and you can save it 
             //to a database or put to some log file  etc.
            file_put_contents('/var/log/php-mail.log',$data.$email);
         ?>
