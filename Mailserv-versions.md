Mailserv versions are divided from the OBSD versions and are stored in git branches. 
The names of branches are same as the versions of OBSD.

**Supported versions**

Mailserv is now supported for following versions of OBSD: **4.8**, **4.9**, **5.0**.
During Mailserv installation the suitable branch is selected automatically by the [install](https://github.com/mailserv/mailserv/wiki/Install-script-details) script.

Currently are available this Mailserv git branches

    * 4.8 - Mailserv48
    * 4.9 - Mailserv49
    * 5.0 - Mailserv50
    * devel - experimental branch for tests

  
**Editing Note**

In case you need to check or edit the code you have to switch to the suitable branch of your Mailserv.
f.e. if you have OBSD5.0 then you have to switch to the branch named 5.0

`#cd /var/mailserv`

`#git checkout -b 5.0 origin/5.0`

to list all branches use 

`#git branch -a` 
 

