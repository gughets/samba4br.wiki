Welcome to the samba4br wiki!
 
Atualizando 
wget https://download.samba.org/pub/samba/stable/samba-4.14.13.tar.gz
tar -xzvf samba-4.14.13.tar.gz
cd samba-4.14.13/
ls
./configure --prefix=/opt/samba
make
service samba-ad-dc top
service samba-ad-dc stop
service ntp stop
killall samba
make install -j 5
/opt/samba/bin/samba-tool dbcheck --cross-ncs --fix --yes
/opt/samba/bin/samba-tool dbcheck --reindex
/opt/samba/bin/samba-tool dbcheck --reset-well-known-acls --fix --yes
/opt/samba/bin/samba-tool dbcheck --force-modules
/opt/samba/bin/samba-tool ntacl sysvolreset
service samba-ad-dc status
service samba-ad-dc start
service samba-ad-dc status
service ntp start
  
