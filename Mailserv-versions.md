Mailserv versions are divided from the OBSD versions and are stored in git branches. 
The names of branches are same as the versions of OBSD.

**Supported versions**

Mailserv supports following versions of OBSD: **5.4**, **5.3** and **4.8** (for upgrade from v4.7.6 only),
During Mailserv installation the suitable branch is selected automatically by the [install](https://github.com/mailserv/mailserv/wiki/Install-script-details) script.

Currently are available following Mailserv git branches:

Latest Stable branches:
* 5.4   (Mailserv54 OBSD5.4) 
* 5.3   (Mailserv53 OBSD5.3)

Development branches: 
* devel-5.4 
* devel  (experimental branch for testing upcoming OBSD-x.x-beta's)

Old branches:
* 5.2   (Mailserv52 OBSD5.2)
* 5.1   (Mailserv51 OBSD5.1)
* 5.0   (Mailserv50 OBSD5.0)
* 4.9   (Mailserv49 OBSD4.9)
* 4.8   (Mailserv48 OBSD4.8) 


**Editing Note**

In case you need to check or edit the code you have to switch to the suitable branch of your Mailserv.
f.e. if you have OBSD5.4 then you have to switch to the branch named 5.4

`#cd /var/mailserv`

`#git checkout -b 5.4 origin/5.4`

to list all branches use 

`#git branch -a` 
 

