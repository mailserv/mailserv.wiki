*How can I copy the entire Mailserv production?
And later, how can I synchronize the both? (mails and accounts modifications)*

The easiest way is start with install the same version of Mailserv  (as  your main server is) to your cold standby machine. After installation you have to restore your fresh data from your main server. Basically this initial procedure is same like **The Move sever FAQ**. (Follow steps in this link: [[https://github.com/mailserv/mailserv/wiki/Move-Server]])

When you have successfully created new system and restored your data from your main server then is necessary  data periodically synchronize with main server. In this case is suitable a tool `rsync`. Unfortunately `rsync` is not installed in basic system so we add it from a repo. in **cold standby server** f.e.

      #export PKG_PATH=http://ftp.openbsd.org/pub/OpenBSD/`uname -r`/packages/`uname -m`
      #pkg_add rsync

To be able synchronize data with `rsync` automatically it is good to enable password-less login in sshd config file. This method described bellow use RSA  authentication. Following steps allowing us to run `rsync` on **cold standby server** and sync data from main server to cold standby server without password.

On **cold standby server** generate an id_rsa key which public part (`id_rsa.pub`) copy to main server to file `/root/.ssh/authorized_keys`.

       #ssh-keygen -t rsa
       #scp /root/.ssh/id_rsa.pub root@main.mailserver:/root/.ssh/authorized_keys


Following part show an example how to manage synchronization with bash scripts. This scripts are used syncing data and for switching between cold standby and live mode. Booth are placed on **cold standby server** in `/root` folder. 

First script `sync.main.mailserver.sh` use `rsync` and copy data additionally from main server keeps user's attributes and access rights. The syncing procedure is started only in case when cold standby server is not live (a file indicator `/root/live` file exist).

 `/root/sync.main.mailserver.sh`

     #!/usr/local/bin/bash
     MAINSERVER_IP="main.mailserver.IP"
     LOG="/var/log/sync.cold.log"

      if [ -f /root/live ];
          then
           echo "`date`: no sync done server considered to be LIVE" >> $LOG
        else
          RESTORE=`ps ax | grep rsync | wc -l`
             if [ $RESTORE -gt 1 ];
                 then
                   echo "`date`: FOUND ACTIVE RSYNC PROCESS" >> $LOG
              else
                echo "`date`: start syncing backups" >> $LOG
                rsync -av $MAINSERVER_IP:/var/mailserver /var >> $LOG
            fi 
       fi
   
This script can be run periodically every 60 minutes from cron. Type   `#crontab -e` in  the console and add this row.

        */60     *       *       *       *  /root/sync.main.mailserver.sh


The second script `standby.sh` is used for switching between cold standby mode and live mode. if you start `standby.sh` with parameter `live` the script check if `rsync` is running and if yes wait until synchronization is finished then update mysql database from last backup and create the file indicator `/root/live`.    
If you start `standby.sh` with parameter `cold` the script  delete live status indicator file `/root/live`. 
Booth full scripts are in the attachment bellow.

 `standby.sh` 

     #!/usr/local/bin/bash
     case $1 in
 
     "status")
       if [ -f /root/live ];
          then
            echo " server is in Live mode  "
       else
           echo " server is Cold standby mode "
      fi
     ;;

     "cold")
       echo "  switching into cold mode "
       echo "  activate sync"
           if [ -f /root/live ];
               then
                 rm /root/live
           fi
       echo "... done"
     ;;

     "live")
      echo " * switching into live mode"
      echo " * this is info file about server is running in LIVE mode" > /root/live
      echo " * check if a sync is running"
      RESTORE=`ps ax | grep rsync | wc -l`
        if [ $RESTORE -gt 1 ];
          then
             while [ $RESTORE -gt 1 ]; 
                 do
                   echo "!!! FOUND ACTIVE RSYNC PROCESS PLEASE WAIT UNTIL FINISHED !!!"
                   echo "... waiting for 1 min, and will check again"
                   sleep 60
                   RESTORE=`ps ax | grep rsync | wc -l`
            done
        fi

       echo " * no restore running any more ... going live now"

       #restore last DB from backup
       MYSQLPATH="/var/mailserver/backup"
       MYSQLFILE=$(ls -t $MYSQLPATH | head -1)
       echo " * updating from load db backup: $MYSQLFILE "
       gzip -cd $MYSQLPATH/$MYSQLFILE | mysql
       ;;
  
      *)
      echo " Help "
      echo " " 
      echo "  Switch to hot mode: ./standby.sh live"
      echo "  Switch to cold modus: ./standby.sh cold" 
      echo "  Query status: ./standby.sh status"
     ;;
     esac

Finally when you set the server to the live mode then is necessary redirect the traffic to this cold standby server. You can do it when replace IP address of main server with IP of cold standby server in A record in your zone record in local DNS server. 

Before use scripts set rights `#chmod  755 /root/sync.main.mailserver.sh  /root/standby.sh` 

[[standby.sh|http://s3.amazonaws.com/entp-tender-production/assets/663884abb1e617fffae8d6389a52593c6af52e92/standby.sh]]

[[sync.main.mailserver.sh|http://s3.amazonaws.com/entp-tender-production/assets/62f52371e0ab76c010d34a9cedc0325fce7f38ec/sync.main.mailserver.sh]]

