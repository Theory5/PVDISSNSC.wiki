Notes: Winbind conflicts with PBIS. Remove winbind by typing in apt-get remove winbind

1. 1st change log - initial configuration and settings (some numbers are messed up, see edit for proper numbering and formatting)

1. Install Ubuntu 13.10 64-bit Edition

1.1 setup hostname PVDISSNS

1.2 setup "ubuntu" account password ce, lower.

2. Install git and additional packages: git libcurl4-gnutls-dev libexpat1-dev gettext libz-dev libssl-dev

3. wget http://download.beyondtrust.com/PBISO/8.0.0.2016/linux.deb.x64/pbis-open-8.0.0.2016.linux.x86_64.deb.sh

4. Alter permissions: chmod +x pbis-open-8.0.0.2016.linux.x86_64.deb.sh

5. Run package via sh: sudo ./pbis-open-8.0.0.2016.linux.x86_64.deb.sh

5.1 Answering questions: 
          a)yes
          b)yes

6. restart server 

7. Join Domain: sudo domainjoin-cli join <domain name> <domain admin user>

8. restart server

9. Set Domain as default: sudo /opt/pbis/bin/config AssumeDefaultDomain true

10. Delete Cache sudo /opt/pbis/bin/ad-cache --delete-all


Install/Configure Samba:

1. sudo apt-get install samba smbfs smbclient (smbfs is replaced by cifs-utils)

2. rename smb.conf: sudo mv smb.conf smb.bak

3. create new smb.conf, enter information below:
---------------------------
!# Custom samba config file for domain integration for drivers

[global]
workgroup = JWU
realm = JWU.EDU
preferred master = no
server string = ISS Storage Server
security = ADS
encrypt passwords = yes
log level = 3
log file = /var/log/samba/%m
max log size = 50
printcap name = cups
printing = cups
idmap uid = 50-9999999999
idmap gid = 50-9999999999
;template primary group = "Domain Users"
template shell = /bin/bash

!#requred for pbis:
machine password timeout = 0

[Drivers]
comment = drivers share for ISS
path = /drivers
valid users = JWU.EDU\domain^users
read only = no
create mote = 0777
directory mode = 0777
writeable = yes
guest ok = no
-----------------------

4. Run this to patch things up between PBIS and Samba: sudo /opt/pbis/bin/samba-interop-install --install

5. sudo service smbd restart



