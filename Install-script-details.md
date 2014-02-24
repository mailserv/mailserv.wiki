A script `/var/mailserv/install/install.sh` starts the installation of Mailserv

* If you call it simply `install.sh` without parameter script check compatibility with your operation [system version](https://github.com/mailserv/mailserv/wiki/Mailserv-versions) and install Mailserv from [suitable branch](https://github.com/mailserv/mailserv/wiki/Mailserv-versions).

* For installing specific devel branch of Mailserv use `install.sh --devel <devel-branch>`
f.e. to use devel Mailserv branch on OBSD v5.4 type `install.sh --devel devel-5.4` 

* For experimenting with upcoming betas or brand new OBSD's you can start it with parameter `install.sh --devel`. Installer will not check the operation system version. 


