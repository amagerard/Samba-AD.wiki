[HOME](../../TemplateVM/wiki/home)  
  
[Return to the list of private](./home)  
  
### RedHat10/sambaAD.  
|[01- Network](./01Network)|[02- SambaAD ](./02SambaAD)|[03- PdnsRecursor](./03PdnsRecursor)|[04- Settings](./04Settings)|05- Maintenance|  
|:---|:---|:---|:---|:---|  
|[06- SecondaryAD](./06SecondaryAD)|[07- Samba-tool](./07Samba-tool)|[08- Selinux](./08Selinux)|[09- GnomeShell](./09GnomeShell)|[10- Troubleshoots](./10Troubleshoots)|  
|[11- Antivirus](./11Antivirus)|||||  
  
  
# 5. Maintenance  
  
## 5.1 Update.  
`https://samba.tranquil.it/doc/en/samba_config_server/redhat8/server_upgrade_samba_redhat.html`  
Download last version.  
Example Redhat 10  
`wget -O /etc/pki/rpm-gpg/RPM-GPG-KEY-TISSAMBA-10 https://samba.tranquil.it/RPM-GPG-KEY-TISSAMBA-10`  
`rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-TISSAMBA-10`  
Make a backup before update.  
```  
samba -V  
systemctl stop samba  
  
samba-tool dbcheck  
If you have errors.  
samba-tool dbcheck --cross-ncs --fix --yes  
  
samba-tool ntacl sysvolcheck  
If you have errors.  
samba-tool ntacl sysvolreset  
  
samba-tool dbcheck  
samba-tool ntacl sysvolcheck  
```  
`rsync  -avAX  /var/lib/samba /root/backup_samba_20250321/`  
  
`systemctl start samba`  
  
`dnf update`  
  
Re-check Samba-AD  
```  
systemctl start samba  
samba -V  
systemctl stop samba  
  
samba-tool dbcheck  
If you have errors.  
samba-tool dbcheck --cross-ncs --fix --yes  
  
samba-tool ntacl sysvolcheck  
If you have errors.  
samba-tool ntacl sysvolreset  
  
samba-tool dbcheck  
samba-tool ntacl sysvolcheck  
systemctl start samba  
```  
  
## 5.2 Backup and restore with tar.  
Backup.  
`cd /var/lib`  
`tar --acls -cvzf /home/teacher/my-samba-backup.tar samba`  
Restore.  
`cd /var/lib`  
`mv samba samba_ori`  
`tar --acls -xvzf /home/teacher/my-samba-backup.tar`  
  
The tar --acls command keeps the ACLS if the restore is on the server  
but does not keep the ACLS if the restore is on another server.  
  
The tar --acls command keeps the ACLS for another server  if  the server is stopped .  
You must start the server from a Live CD Almalinux.  
Then mount the server partitions and use the tar --acls command for backups.  
  
## 5.3 Maintenance user.  
This maintenance user will be used for:  
- Services (start|stop).  
- Fail2ban.  
- Stop or restart of the server.  
  
Add maint user.  
`useradd maint`  
Give a password.  
`passwd maint`  
Allow maint for sshd.  
`vi /etc/ssh/sshd_config`  
```  
AllowUsers <your user> maint`  
```  
`systemctl restart sshd`  
allow sudo maint user.  
`visudo`  
```  
## User Aliases  
User_Alias   SUPER_ADMIN = maint  
#  
## Command Aliases  
## Maint  
Cmnd_Alias MAINT  = /usr/bin/systemctl, /usr/sbin/init, /usr/bin/fail2ban-client  
# systemctl commands or others will start with sudo  
#  
## Allow root to run any commands anywhere  
SUPER_ADMIN ALL=(root)NOPASSWD: MAINT  
#  
```  
Add SSH access with passphrase.  
Creation of Keys.  
Open a terminal on educpedia6 (not from the remote server).  
Your session is maint user (no root , no sudo).  
`su - maint`  
`mkdir .ssh`  
`ssh-keygen -t ed25519 -b 521  -C maint@thot`  
```  
Enter file in which to save the key (/home/teacher/.ssh/id_rsa):  
Enter passphrase (empty for no passphrase): Mag6@ndm&re  
```  
`ls –la .ssh`  
```  
id_ed25519 —> private  
id_ed25519.pub —> public  
```  
Update `/home/maint/.ssh/authorized_keys`.  
`cat /home/maint/.ssh/id_ed25519.pub >> /home/maint/.ssh/authorized_keys`  
`chmod 400  /home/maint/.ssh/authorized_keys`  
  
Export your private id_ed25519  to Windows computer.  
  
Ssh access from a windows machine.  
Sign in with user belonging to teacher group.  
The easiest solution...  
  
-  You have downloaded only  private (id_rsa)  create by the user maint.  
-  On Windows, download PUTTY from `https://www.putty.org/`.  
- After installing Putty, run  Puttygen in putty programs.  
-  Open PUTTYgen —> conversion —> import your private key.  
-  Save the private key in ppk format.  
-  Launch Putty. Go to Connection, SSH, Auth and Credentials.  
- Put only the private key in ppk format.  
- Go to Session, enter `maint@<Ip Samba AD Server>`  in SSH , give name  and save.  
  
Add an SSH rule for access to thot server.  
`ufw allow from <IP of your computer> to any port 22`  
  
User maint  
Example to stop the Samba service.  
`sudo systemctl stop samba`  
