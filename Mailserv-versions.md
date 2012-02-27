Mailserv versions are divided from the OBSD versions and are stored in git branches. 
The names of branches are same as the versions of OBSD.

**Supported versions**

Mailserv is now supported for following versions of OBSD: **4.8**, **4.9**, **5.0**.
During Mailserv installation the suitable branch is selected automatically by the install script.
  
**Editing Note**

In case you need to check or edit the code you have to switch to the suitable branch of your Mailserv.
f.e. if you have OBSD5.0 then you have to switch to the branch named 5.0

`#cd /var/mailserv`

`#git checkout -b origin/5.0`

to list all branches use 

`#git branch -a` 
 

