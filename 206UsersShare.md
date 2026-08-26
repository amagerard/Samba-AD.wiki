[HOME](../../TemplateVM/wiki/home)  
  
[Return to the list of private](./home)  
  
### RedHat10/RodcServer.  
  
|[01- Network](./201Network)|[02- RodcServer](./202RodcServer)|[03- Settings](./203Settings)|[04- Skms](./204Skms)|  
|:---|:---|:---|:---|  
|[05- Software](./205Software)|06- UsersShare|[07- TeacherShare](./207TeacherShare)|[08 -UsbStorage](./208UsbStorage)|  
 |[09- GPO](./209GPO)|[10- GnomeShell](./210GnomeShell)|[11- TroubleShoots](./211Troubleshoots)|[12- Selinux](./212Selinux) |  
  
# 6. UsersShare.  
This disk contains :  
- Personal  sharing  for each  users.  
- Brother (printer model)  sharing  for each users.  
- Exchange  sharing  for each users.  
  
  
Each user will see his personal, Brother,Exchange share folders.  
Users will not see the personal, Brother,Exchange share folders of other users.  
  
  
This disk will be used to store user data.  
The format of the disc will be ext4  
His name is users.  
Users Share  need a 20G disk space.  
Users Share is installed on another disk.  
In the setting  of the aoles  VM, you will have 3 discs.  
- Disk1 40G ( aoles.dw.learn.lan)  Provisonned.  
- Disk2 50G (software share ) Preallocated.  
- Disk3 20G (users share) Preallocated.  
  
## 6.1  Install Disk 20G.  
Reminder: Gnome is installed.  
This hypervisor is Proxmox.  
  
Go to Apps - Utilities and run  Disk.  
Format the new 20GB disk as EXT4 and name it "users".  
```  
Partition: GPT  
Format: Ext4  
Name and label: users  
Information: Note Uuid  
Example Uuid = 5d26de1c-67db-4fa2-a632-888cf6d3f675  
```  
`blkid`  
```  
/dev/vdc1: LABEL="users" UUID="5d26de1c-67db-4fa2-a632-888cf6d3f675" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="9b83887e-eb1b-4d4d-81b6-03f3714bbf85"  
```  
Mount and fstab.  
Need `/home/users`  
`mkdir  /home/users`  
Fstab.  
`vi /etc/fstab`  
Add these lines.  
```  
## external users  
UUID=5d26de1c-67db-4fa2-a632-888cf6d3f675  /home/users  ext4   defaults,acl,user_xattr,barrier=1   1 2  
```  
`systemctl daemon-reload`  
`mount /dev/vdc1`  
` mount`  
```  
/dev/vdc1 on /home/users type ext4 (rw,relatime,seclabel)  
```  
Restart the server.  
`reboot` or `init 6`  
## 6.2 Create a samba sharing.  
 Add privileges for "Domain Admins".  
 `net rpc rights grant "DW.LEARN\Domain Admins" SeDiskOperatorPrivilege -U "DW.LEARN\administrator"`  
  
 Give good right for `/home/users`  
 Change share folder  permissions.  
`chown root:"BUILTIN\administrators" /home/users`  
`chmod 710 /home/users`  
Add ACLs on /home/users  
`setfacl -m g:"NT Authority\authenticated users":x /home/users`  
  
Add Personal folder.  
`mkdir /home/users/Personal`  
Give good right for `/home/users/Personal`  
`chown root:"BUILTIN\administrators" /home/users/Personal`  
  
Add Brother folder.  
`mkdir /home/users/Brother`  
Give good right for `/home/users/Brother`  
`chown root:"BUILTIN\administrators" /home/users/Brother`  
  
Edit smb.conf.  
`vi /etc/samba/smb.conf`  
Add these line before `[sysvol]`.  
```  
# Sharing name  
[Personal]  
        # Sharing commentary  
        comment = Personal Sharing folder  
        # Sharing path  
        path = /home/users/Personal  
        #  
        #inherit. With this setting enabled, newly created files in this share inherit the permissions  
        #(creator/owner) from the shared-folder.  
        #So it behaves on a similiar way like it does under a windows-based environtment.  
        inherit owner = no  
        inherit permissions = no  
        #  
        # Reading alone  
        read only = no  
        # Browser  
        browseable = no  
        # Guest  
        guest ok = no  
  
[Brother]  
        comment = Brother Sharing folder  
        # Sharing path  
        path = /home/users/Brother  
        inherit owner = no  
        inherit permissions = no  
        read only = no  
        browseable = no  
        guest ok = no  
```  
Restart samba service.  
`systemctl  restart samba`  
  
Add ACLs  on /home/users/Personal.  
`cd /home/users`  
```  
myfolder=Personal  
setfacl -m u::---  $myfolder  
setfacl -m u:root:rwx $myfolder  
setfacl -m u:"BUILTIN\administrators":rwx  $myfolder  
setfacl -m g::---  $myfolder  
setfacl -m g:"BUILTIN\administrators":rwx $myfolder  
setfacl -m g:"DW.LEARN\Domain Admins":rwx $myfolder  
setfacl -m g:"NT Authority\system":rwx $myfolder  
setfacl -m g:"NT Authority\authenticated users":rwx $myfolder  
setfacl -m mask::rwx $myfolder  
setfacl -m o::---  $myfolder  
setfacl -d -m u::rwx  $myfolder  
setfacl -d -m g::--- $myfolder  
setfacl -d -m g:"users":---  $myfolder  
setfacl -d -m g:"DW.LEARN\Domain Admins":rwx $myfolder  
setfacl -d -m mask::rwx $myfolder  
setfacl -d -m o::--- $myfolder  
```  
  
Add ACLs  on /home/users/Brother.  
`cd /home/users`  
```  
myfolder=Brother  
setfacl -m u::---  $myfolder  
setfacl -m u:root:rwx $myfolder  
setfacl -m u:"BUILTIN\administrators":rwx  $myfolder  
setfacl -m g::---  $myfolder  
setfacl -m g:"BUILTIN\administrators":rwx $myfolder  
setfacl -m g:"DW.LEARN\Domain Admins":rwx $myfolder  
setfacl -m g:"NT Authority\system":rwx $myfolder  
setfacl -m g:"NT Authority\authenticated users":rwx $myfolder  
setfacl -m mask::rwx $myfolder  
setfacl -m o::---  $myfolder  
setfacl -d -m u::rwx  $myfolder  
setfacl -d -m g::--- $myfolder  
setfacl -d -m g:"users":---  $myfolder  
setfacl -d -m g:"DW.LEARN\Domain Admins":rwx $myfolder  
setfacl -d -m mask::rwx $myfolder  
setfacl -d -m o::--- $myfolder  
```  
Restart samba service.  
`systemctl restart samba`  
  
  ## 6.3  Give good right on Personal and Brother share.  
  
Check users share.  
From a computer joined to dw.learn.lan domain.  
On the Windows Administrator computer.  
Open administrator console.  
 `net use U: \\aoles.dw.learn.lan\Personal`  
` net use T: \\aoles.dw.learn.lan\Brother`  
  
Open File Explorer.  
Right click on the network with letter U.  
  
  ```   
 Properties  
 Security  
 do not edit to change permission.  
 Advanced  
 Disable the inheritance  (You should see "Enable inheritance").  
 Change owner to "Authenticated Users"  
 Apply  
 Add  
 Select a principal  
 Allow  "Authenticated Users"  "Write"        "This folder only"  
 Allow   "System"             "Full control"  "This folder,subfolders and files "  
 Allow   "Creator Owner"      "Full control"   "subfolders and files only"  
 Allow   "Domain Admins (DW.LEARN\Domain Admins) "Full control" "This folder,subfolders and files "  
 ```  
 Don't forget to have "APPLY" and "OK"  before leaving.  
 Return several to Security to check that authenticated user permissions have not changed.  
  
  Right click on the network with letter T.  
  
  ```   
 Properties  
 Security  
 do not edit to change permission.  
 Advanced  
 Disable the inheritance  (You should see "Enable inheritance").  
 Change owner to "Authenticated Users"  
 Add  
 Select a principal  
 Allow  "Authenticated Users"  "Write"        "This folder only"  
 Allow   "System"             "Full control"  "This folder,subfolders and files "  
 Allow   "Creator Owner"      "Full control"   "subfolders and files only"  
 Allow   "Domain Admins (DW.LEARN\Domain Admins) "Full control" "This folder,subfolders and files "  
 ```  
 Don't forget to have "APPLY" and "OK"  before leaving.  
 Return several to Security to check that authenticated user permissions have not changed.  
  
  
 ## 6.4  Create a new GPO.  
 You must install the RSAT on your computer.  
 Open a session with administrator.  
  
Start button.  
Windows administrative tools  
Group Policy Management  
Forest.dw.learn.lan  
Domains  
dw.learn.lan  
  
```  
    Group Policy objects.  
       New.  
```  
  
```  
 Name : Automatic creation folders for user .  
 Edit  
 User Configuration  
  Preferences  
        Windows Settings  
          Folder  
              New Folder  
              Action : Replace  
              Path : \\aoles.dw.learn.lan\Personal\%LogonUser%  
              Common:  
               Run in logged-on user's security context (user policy option)  
  
              New Folder  
              Action : Replace  
              Path : \\aoles.dw.learn.lan\Brother\%LogonUser%  
              Common:  
              Run in logged-on user's security context (user policy option)  
  
  
        Drive Maps  
              New Mapped Drive  
              Action: Replace  
              Path: \\aoles.dw.learn.lan\Personal\%LogonUser%  
              Reconnect: (yes)  
              Label as : PERSONAL_FOLDER  
              Use : (Letter U)  
              Show this drive: (yes)  
              Show all drives: (yes)  
              Common:  
               Run in logged-on user's security context (user policy option)  
  
              New Mapped Drive  
              Action: Replace  
              Path: \\aoles.dw.learn.lan\Brother\%LogonUser%  
              Reconnect: (yes)  
              Label as : PRINTER_FOLDER  
              Use : (Letter T)  
              Show this drive: (yes)  
              Show all drives: (yes)  
              Common:  
               Run in logged-on user's security context (user policy option)  
  
          ShortCuts  
              New Shortcut  
              Action: Update  
              Name : PERSONAL  
              Target style: File System Object  
              Location : Desktop  
              Target Path :\\aoles.dw.learn.lan\Personal\%LogonUser%  
              Icon File Path: %systemRoot%\System32\SHELL32.dll  
              Icon Index: 150  
              Common:  
               Run in logged-on user's security context (user policy option)  
  
             New Shortcut  
              Action: Update  
              Name : PRINTER  
              Target style: File System Object  
              Location : Desktop  
              Target Path :\\aoles.dw.learn.lan\Brother\%LogonUser%  
              Icon File Path: %systemRoot%\System32\SHELL32.dll  
              Icon Index: 106  
              Common:  
               Run in logged-on user's security context (user policy option)  
  
 ```  
 Open Active Directory Users and Computer.  
 I advise you to create one Organizational Unit to put your users there.  
  
 Group Policy Management.  
 Apply your GPO on Organizational Unit.  
  
Open a console in administrator mode.  
 `gpupdate /force `  
  
## 6.3 Add a teacher group to access sharing.  
Authorize a group that is not administrator to see sharing.  
Example: the group is teacher.  
```  
setfacl -d -m g:"DW.LEARN\teacher":rx  /home/users/Personal  
setfacl -d -m g:"DW.LEARN\teacher":rx  /home/users/Brother  
```  
Information.  
To see the ACLs.  
`getfacl /home/users/Personal`  
To write an acls again.  
`serfacl -m ...`  
To delete only one ACLs.  
`setfacl -x ....`  
For delete  all ACLs.  
`setfacl -b /home/users/Personal`  
  
 On the Windows Administrator computer.  
 Open administrator console.  
`net use U: \\aoles.dw.learn.lan\Personal `  
  
 Right click on the network with letter U.  
  
 ```   
 Properties  
 Security  
 Be careful, you forget forever "To change permissions click edit"  
 Advanced  
 Desactivate the inheritance  (You should see "Enable inheritance").  
 Change owner to "Authenticated Users"  
 Add                                                  Inherite from  
 Allow  "Authenticated Users"       "Write"               None            "This folder only"  
 Allow  "System"                    "Full control"        None            "This folder,subfolders and files "  
 Allow  "Creator Owner"             "Full control"        None            "subfolders and files only"  
 Allow  "Domain Admins (OL25MODK\.) "Full control"        None           "This folder,subfolders and files "  
 Allow  "teacher (OL25MODK\teacher) "Modify"              None           "This folder,subfolders and files "  
 ```  
 Don't forget to have "APPLY" and  "OK"  before leaving.  
  
  
`net use T: \\thot.dw.learn.lan\Brother `  
  
 Right click on the network with letter T.  
  
 ```   
 Properties  
 Security  
 Be careful, you forget forever "To change permissions click edit"  
 Advanced  
 Desactivate the inheritance  
 Change owner to "Authenticated Users"  
 Add                                                  Inherite from  
 Allow  "Authenticated Users"       "Write"               None            "This folder only"  
 Allow  "System"                    "Full control"        None            "This folder,subfolders and files "  
 Allow  "Creator Owner"             "Full control"        None            "subfolders and files only"  
 Allow  "Domain Admins (OL25MODK\.) "Full control"        None           "This folder,subfolders and files "  
 Allow  "teacher (OL25MODK\teacher) "Modify"              None           "This folder,subfolders and files "  
 ```  
 Don't forget to have "APPLY" and  "OK"  before leaving.  
  
 Restart samba service.  
 `systemctl restart samba`  
 Return several to Security to check that authenticated user permissions have not changed.  
  
  
 ## 6.4 Create Exchange Sharing Folder.  
The teacher group and the user can send file on Exchange sharing folder.  
Please note, users will be able to see and run the files between them  
if they know exactly the path. Which is not really easy to find.  
My solution would be to remove the "exchange" shortcut on the desktop.  
  
The parameter of the Exchange sharing folder is the same as the personal sharing folder.  
I added the Domain Users group  in reading and execution on sub-folders and files.  
I added Exchange Sharing folder in the same GPO "Automatic creation folders for user"  
with new Folder, Drive Maps and no shortcuts.  
  
Users ACLS  is  different compared to Personal sharing folder.  
  
`mkdir /home/users/Exchange`  
`cd /home/users`  
Give good right for `/home/users/Exchange`  
`chown root:"BUILTIN\administrators" /home/users/Exchange`  
  
`vi /etc/samba/smb.conf`  
```  
[Exchange]  
        path = /home/users/Exchange  
        inherit owner = no  
        inherit permissions = no  
        read only = no  
        browseable = no  
        guest ok = no  
```  
  
```  
myfolder=Exchange  
setfacl -m u::---  $myfolder  
setfacl -m u:root:rwx $myfolder  
setfacl -m u:"BUILTIN\administrators":rwx  $myfolder  
setfacl -m g::---  $myfolder  
setfacl -m g:"BUILTIN\administrators":rwx $myfolder  
setfacl -m g:"DW.LEARN\Domain Admins":rwx $myfolder  
setfacl -m g:"NT Authority\system":rwx $myfolder  
setfacl -m g:"NT Authority\authenticated users":rwx $myfolder  
setfacl -m mask::rwx $myfolder  
setfacl -m o::---  $myfolder  
setfacl -d -m u::rwx  $myfolder  
setfacl -d -m g::--- $myfolder  
setfacl -d -m g:"users":rwx  $myfolder  
setfacl -d -m g:"DW.LEARN\Domain Admins":rwx $myfolder  
setfacl -d -m g:"DW.LEARN\teacher":rwx $myfolder  
setfacl -d -m mask::rwx $myfolder  
setfacl -d -m o::--- $myfolder  
```  
  
`systemctl restart samba`  
  
### On the Windows Administrator computer.  
 Open administrator console.  
`net use R: \\aoles.dw.learn.lan\Exchange `  
  
 ```   
 Properties  
 Security  
 Be careful, you forget forever "To change permissions click edit"  
 Advanced  
 Desactivate the inheritance  
 Change owner to "Authenticated Users"  
 Add  
 Select a principal  
                                                                Inherite from  
 Allow  "Authenticated Users"                 "Write"               None           "This folder only"  
 Allow  "System"                              "Full control"        None            "This folder,subfolders and files"  
 Allow  "Creator Owner"                       "Full control"        None            "subfolders and files only"  
 Allow  "Domain Admins (DW.LEARN\.)           "Full control"        None           "This folder,subfolders and files"  
 Allow  "teacher (DW.LEARN\teacher)           "Modify"              None           "This folder,subfolders and files"  
 Allow  "Domain Users(DW.LEARN\Domain...)     "Read & Execute"      None            "subfolders and files only"  
 ```  
 Don't forget to have "APPLY" and  "OK"  before leaving.  
  
 Restart samba service.  
 `systemctl restart samba`  
 Return several to Security to check that authenticated user permissions have not changed.  
  
### Edit GPO  `Automatic creation folders for user`.  
  
Open a session with administrator.  
  
Start button.  
Windows administrative tools  
Group Policy Management  
Forest.dw.learn.lan  
Domains  
dw.learn.lan  
  
```  
    Group Policy objects.  
```  
  
```  
 Name : Automatic creation folders for user .  
 Edit  
 User Configuration  
  Preferences  
        Windows Settings  
        Folder  
              New Folder  
              Action : Replace  
              Path : \\aoles.dw.learn.lan\Exchange\%LogonUser%  
              Common:  
               Run in logged-on user's security context (user policy option)  
        Drive Maps  
              New Mapped Drive  
              Action: Replace  
              Path: \\aoles.dw.learn.lan\Exchange\%LogonUser%  
              Reconnect: (yes)  
              Label as : EXCHANGE_FOLDER  
              Use : (Letter R)  
              Show this drive: (yes)  
              Show all drives: (yes)  
              Common:  
               Run in logged-on user's security context (user policy option)  
  
          ShortCuts  
              New Shortcut  
              Action: Update  
              Name : EXCHANGE  
              Target style: File System Object  
              Location : Desktop  
              Target Path :\\aoles.dw.learn.lan\Exchange\%LogonUser%  
              Icon File Path: %systemRoot%\System32\SHELL32.dll  
              Icon Index: 158  
              Common:  
               Run in logged-on user's security context (user policy option)  
 ```  
  
## 6.5 Default GPO for users.  
```  
    Group Policy objects.  
       New.  
```  
```  
Name : Default for  users .  
Edit  
User Configuration  
Policies  
Administrative Templates  
         Control Panel  
         Prohibit access to Control Panel and PC settings  enabled  
   System  
         Prevent access to the command prompt enabled  
                        Disable the command prompt script processing  yes  
        Don't run specified windows applications  enabled  
                    show  
                        powershell.exe  
                        powershell_ise.exe  
                        pwsh.exe  
  
   Windows Compoments/file explorer  
       Remove Security tab  enabled  
  
  ```  
## 6.6 Default GPO for Computers.  
```  
    Group Policy objects.  
       New.  
```  
```  
Name : Default for  Computers .  
Edit  
Computer configuration  
Policies  
Windows settings  
  Security Settings  
  Account Policies/Password Policy  
  Enforce password history 24 passwords remembered  
  Maximum password age 31 days  
  Minimum password age 1 days  
  Minimum password length 8 characters  
  Password must meet complexity requirements Enabled  
  Local Policies/security Options  
      Accounts: Guest account status  disable  
      Accounts: Block Microsoft accounts       Users can't add Microsoft accounts  
      Network access: Do not allow anonymous enumeration of SAM accounts and shares   enabled  
  ```  
  
## 6.7 Deny access Group Policy Management.  
Only for users who are member group teacher.  
  
Start button.  
Windows administrative tools  
Group Policy Management  
  
```  
    Group Policy Objects.  
       New.  
           Name : Deny access Group Policy Management  
  ```  
  Edit  
```  
User Configuration  
   Policies  
     Administrative Templates  
       Windows Components  
          Microsoft Management Console  
             Restricted/permitted snap-ins  
                  Group Policy  
                      Group Policy Management  Disabled  
```  
  
## 6.8 Restore permissions on Sysvol.  
Every time you add or modify a GPO, the permissions on the sylvols folder change.  
This isn't a problem, but it's recommended to run these samba-tool commands.  
  
`systemctl stop samba`  
  
`samba-tool dbcheck`  
If you have any errors.  
`samba-tool dbcheck --cross-ncs --fix --yes`  
`samba-tool dbcheck`  
  
`samba-tool ntacl sysvolcheck`  
If you have any errors.  
`samba-tool ntacl sysvolreset`  
`samba-tool ntacl sysvolcheck`  
  
`systemctl start samba`  
  
  ## 6.9 Change disk to mount point.  
  
If you change disks to, for example, have more disk space, you will lose all Windows authorizations.  
Even if the acls have been returned to this new sharing.  
I advise you to note the Windows authorizations before changing the disk.  
For the moment I have not found any other solution to restore Windows authorizations to the share.  
  
  ## 6.10 Enable icon to shortcut network.  
  
  There is a bug when changing the icon for network drive shortcuts.  
  The icon is white.  
  
  The solution is to create a GPO for Windows computers.  
  
  Open a session with administrator.  
  
Start button.  
Windows administrative tools  
Group Policy Management  
Forest.dw.learn.lan  
Domains  
dw.learn.lan  
  
```  
    Group Policy objects.  
```  
  
```  
New  
Name : Enable icon to shortcut network .  
 ```  
  
 Edit "Enable icon to shortcut network".  
  
 ```  
 Computer Configuration.  
    Policies.  
      Administrive Templates.  
           Windows Components.  
                File explorer.  
                     Allow the use of remote paths in file shortcut icons.  
                           Enabled.  
```  
  
One might hope that it works.  
Well, no.  
You also need to update the Windows 11 version.  
As of July 7, 2026, it works with version 11 24H2 26100.8737.  
  
  
## 6.11 Delete APPX.  
Version 25H2 offers the option, via GPO, to remove Appx packages for new users.  
However, this does not work with Samba-AD.  
  
The delete-appx GPO runs when users log in.  
  
### 6.11.1 Edit a script to run powershell.  
  
Right click on start button  
and click on run.  
`\\thot.dw.learn.lan\netlogon `  
or  
`\\dw.learn.lan\netlogon`  
  
Right click.  
New Text Document. write this line.  
`powershell -executionpolicy bypass -file \\aoles.dw.learn.lan\software\other\delete-appx.ps1`  
Save as in this folder..  
`delete-appx.bat`  
  
Delete "New Text Document.txt".  
  
  
From a computer using the domain administrator account.  
Go to the "software" share.  
Create a folder named "other".  
Inside the "other" folder:  
Create a new file named "default-appx.ps1".  
The content of the "default-appx.ps1" file.  
```  
Get-AppxPackage -User  $Env:USERNAME    | where-object {$_.name -like "*Clipchamp.Clipchamp*"} | Remove-AppxPackage  
Get-AppxPackage -User  $Env:USERNAME    | where-object {$_.name -like "*Microsoft.BingNew*"} | Remove-AppxPackage  
Get-AppxPackage -User  $Env:USERNAME    | where-object {$_.name -like "*Microsoft.BingWeather*"} | Remove-AppxPackage  
Get-AppxPackage -User  $Env:USERNAME    | where-object {$_.name -like "*Microsoft.GamingApp*"} | Remove-AppxPackage  
Get-AppxPackage -User  $Env:USERNAME    | where-object {$_.name -like "*Microsoft.MicrosoftOfficeHub*"} | Remove-AppxPackage  
Get-AppxPackage -User  $Env:USERNAME    | where-object {$_.name -like "*Microsoft.MicrosoftSolitaireCollection*"} | Remove-AppxPackage  
Get-AppxPackage -User  $Env:USERNAME    | where-object {$_.name -like "*Microsoft.OutlookForWindows*"} | Remove-AppxPackage  
Get-AppxPackage -User  $Env:USERNAME    | where-object {$_.name -like "*Microsoft.ScreenSketch*"} | Remove-AppxPackage  
Get-AppxPackage -User  $Env:USERNAME    | where-object {$_.name -like "*Microsoft.Todos*"} | Remove-AppxPackage  
Get-AppxPackage -User  $Env:USERNAME    | where-object {$_.name -like "*Microsoft.WindowsCamera*"} | Remove-AppxPackage  
Get-AppxPackage -User  $Env:USERNAME    | where-object {$_.name -like "*Microsoft.WindowsFeedbackHub*"} | Remove-AppxPackage  
Get-AppxPackage -User  $Env:USERNAME    | where-object {$_.name -like "*Microsoft.Xbox.TCUI*"} | Remove-AppxPackage  
Get-AppxPackage -User  $Env:USERNAME    | where-object {$_.name -like "*Microsoft.XboxIdentityProvider*"} | Remove-AppxPackage  
Get-AppxPackage -User  $Env:USERNAME    | where-object {$_.name -like "*Microsoft.XboxSpeechToTextOverlay*"} | Remove-AppxPackage  
Get-AppxPackage -User  $Env:USERNAME    | where-object {$_.name -like "*Microsoft.ZuneMusic_*"} | Remove-AppxPackage  
Get-AppxPackage -User  $Env:USERNAME    | where-object {$_.name -like "*MicrosoftCorporationII.QuickAssist*"} | Remove-AppxPackage  
Get-AppxPackage -User  $Env:USERNAME    | where-object {$_.name -like "*MSTeams*"} | Remove-AppxPackage  
```  
  
### 6.11.2  Create the delete-appx GPO.  
  
Start button.  
Windows administrative tools  
Group Policy Management  
  
```  
    Group Policy Objects.  
       New.  
           Name : delete-appx  
  ```  
  Edit  
```  
  User configuration  
        Policies  
            Windows settings  
                 Scripts(logon/Logoff)  
                     Logon  
                        Add  
                        \\dw.learn.lan\netlogon\delete-appx.bat  
```  
## 6.12 Default Apps.  
  
Prerequisites:  
- configure __default applications__ from your user session,  
- generate  xml file from your user session,  
- create a GPO.  
  
### 9.12.1 Generate an xml file from your user session.  
  
`dism /Online /Export-DefaultAppAssociations:"C:\Users\<your login>\Documents\default-apps.xml"`  
  
You need to copy and paste the default-apps.xml file to :  
`\\dw.learn.lan\netlogon\default-apps.xml`  
  
Content of default-apps.xml.  
```  
<?xml version="1.0" encoding="UTF-8"?>  
<DefaultAssociations>  
  <Association Identifier=".3g2" ProgId="VLC.3g2" ApplicationName="VLC media player" />  
  <Association Identifier=".3gp" ProgId="VLC.3gp" ApplicationName="VLC media player" />  
  <Association Identifier=".3gp2" ProgId="VLC.3gp2" ApplicationName="VLC media player" />  
  <Association Identifier=".3gpp" ProgId="VLC.3gpp" ApplicationName="VLC media player" />  
  <Association Identifier=".aac" ProgId="VLC.aac" ApplicationName="VLC media player" />  
  <Association Identifier=".ac3" ProgId="VLC.adt" ApplicationName="VLC media player" />  
  <Association Identifier=".adt" ProgId="VLC.adt" ApplicationName="VLC media player" />  
  <Association Identifier=".adts" ProgId="VLC.adts" ApplicationName="VLC media player" />  
  <Association Identifier=".avi" ProgId="VLC.avi" ApplicationName="VLC media player" />  
  <Association Identifier=".bmp" ProgId="PBrush" ApplicationName="Paint" />  
  <Association Identifier=".cab" ProgId="CABFolder" ApplicationName="Explorateur Windows" />  
  <Association Identifier=".dib" ProgId="PBrush" ApplicationName="Paint" />  
  <Association Identifier=".flac" ProgId="WMP11.AssocFile.FLAC" ApplicationName="Windows Media Player Legacy" />  
  <Association Identifier=".gif" ProgId="PBrush" ApplicationName="Paint" />  
  <Association Identifier=".htm" ProgId="FirefoxHTML-308046B0AF4A39CB" ApplicationName="Firefox" />  
  <Association Identifier=".html" ProgId="FirefoxHTML-308046B0AF4A39CB" ApplicationName="Firefox" />  
  <Association Identifier=".jfif" ProgId="PBrush" ApplicationName="Paint" />  
  <Association Identifier=".jpe" ProgId="PBrush" ApplicationName="Paint" />  
  <Association Identifier=".jpeg" ProgId="PBrush" ApplicationName="Paint" />  
  <Association Identifier=".jpg" ProgId="PBrush" ApplicationName="Paint" />  
  <Association Identifier=".m2t" ProgId="WMP11.AssocFile.M2TS" ApplicationName="Windows Media Player Legacy" />  
  <Association Identifier=".m2ts" ProgId="WMP11.AssocFile.M2TS" ApplicationName="Windows Media Player Legacy" />  
  <Association Identifier=".m3u" ProgId="VLC.m3u" ApplicationName="VLC media player" />  
  <Association Identifier=".m4a" ProgId="VLC.m4a" ApplicationName="VLC media player" />  
  <Association Identifier=".m4v" ProgId="VLC.m4v" ApplicationName="VLC media player" />  
  <Association Identifier=".mht" ProgId="Applications\firefox.exe" ApplicationName="Firefox" />  
  <Association Identifier=".mhtml" ProgId="Applications\firefox.exe" ApplicationName="Firefox" />  
  <Association Identifier=".mkv" ProgId="VLC.mkv" ApplicationName="VLC media player" />  
  <Association Identifier=".mod" ProgId="VLC.mod" ApplicationName="VLC media player" />  
  <Association Identifier=".mov" ProgId="WMP11.AssocFile.MOV" ApplicationName="Windows Media Player Legacy" />  
  <Association Identifier=".MP2" ProgId="WMP11.AssocFile.MP3" ApplicationName="Windows Media Player Legacy" />  
  <Association Identifier=".mp3" ProgId="WMP11.AssocFile.MP3" ApplicationName="Windows Media Player Legacy" />  
  <Association Identifier=".mp4" ProgId="VLC.mp4" ApplicationName="VLC media player" />  
  <Association Identifier=".mp4v" ProgId="WMP11.AssocFile.MP4" ApplicationName="Windows Media Player Legacy" />  
  <Association Identifier=".mpa" ProgId="WMP11.AssocFile.MPEG" ApplicationName="Windows Media Player Legacy" />  
  <Association Identifier=".MPE" ProgId="WMP11.AssocFile.MPEG" ApplicationName="Windows Media Player Legacy" />  
  <Association Identifier=".mpeg" ProgId="WMP11.AssocFile.MPEG" ApplicationName="Windows Media Player Legacy" />  
  <Association Identifier=".mpg" ProgId="WMP11.AssocFile.MPEG" ApplicationName="Windows Media Player Legacy" />  
  <Association Identifier=".mpv2" ProgId="WMP11.AssocFile.MPEG" ApplicationName="Windows Media Player Legacy" />  
  <Association Identifier=".mts" ProgId="VLC.mts" ApplicationName="VLC media player" />  
  <Association Identifier=".pdf" ProgId="AcroExch.Document.DC" ApplicationName="Adobe Acrobat Reader" />  
  <Association Identifier=".png" ProgId="PBrush" ApplicationName="Paint" />  
  <Association Identifier=".shtml" ProgId="FirefoxHTML-308046B0AF4A39CB" ApplicationName="Firefox" />  
  <Association Identifier=".svg" ProgId="FirefoxHTML-308046B0AF4A39CB" ApplicationName="Firefox" />  
  <Association Identifier=".tif" ProgId="PhotoViewer.FileAssoc.Tiff" ApplicationName="Visionneuse de photos Windows" />  
  <Association Identifier=".tiff" ProgId="PhotoViewer.FileAssoc.Tiff" ApplicationName="Visionneuse de photos Windows" />  
  <Association Identifier=".TS" ProgId="WMP11.AssocFile.TTS" ApplicationName="Windows Media Player Legacy" />  
  <Association Identifier=".TTS" ProgId="WMP11.AssocFile.TTS" ApplicationName="Windows Media Player Legacy" />  
  <Association Identifier=".txt" ProgId="txtfile" ApplicationName="Bloc-notes" />  
  <Association Identifier=".url" ProgId="InternetShortcut" ApplicationName="Navigateur Internet" />  
  <Association Identifier=".wav" ProgId="VLC.wav" ApplicationName="VLC media player" />  
  <Association Identifier=".webp" ProgId="FirefoxHTML-308046B0AF4A39CB" ApplicationName="Firefox" />  
  <Association Identifier=".wm" ProgId="WMP11.AssocFile.ASF" ApplicationName="Windows Media Player Legacy" />  
  <Association Identifier=".wma" ProgId="WMP11.AssocFile.WMA" ApplicationName="Windows Media Player Legacy" />  
  <Association Identifier=".wmv" ProgId="WMP11.AssocFile.WMV" ApplicationName="Windows Media Player Legacy" />  
  <Association Identifier=".WPL" ProgId="WMP11.AssocFile.WPL" ApplicationName="Windows Media Player Legacy" />  
  <Association Identifier=".xht" ProgId="FirefoxHTML-308046B0AF4A39CB" ApplicationName="Firefox" />  
  <Association Identifier=".xhtml" ProgId="FirefoxHTML-308046B0AF4A39CB" ApplicationName="Firefox" />  
  <Association Identifier=".xml" ProgId="Applications\firefox.exe" ApplicationName="Firefox" />  
  <Association Identifier=".zip" ProgId="CompressedFolder" ApplicationName="Explorateur Windows" />  
  <Association Identifier="ftp" ProgId="MSEdgeHTM" ApplicationName="Microsoft Edge" />  
  <Association Identifier="http" ProgId="FirefoxURL-308046B0AF4A39CB" ApplicationName="Firefox" />  
  <Association Identifier="https" ProgId="FirefoxURL-308046B0AF4A39CB" ApplicationName="Firefox" />  
  <Association Identifier="microsoft-edge" ProgId="MSEdgeHTM" ApplicationName="Microsoft Edge" />  
  <Association Identifier="microsoft-edge-holographic" ProgId="MSEdgeHTM" ApplicationName="Microsoft Edge" />  
  <Association Identifier="ms-xbl-3d8b930f" ProgId="MSEdgeHTM" ApplicationName="Microsoft Edge" />  
</DefaultAssociations>  
```  
  
### 6.12.2 Create GPO.  
Start button.  
Windows administrative tools  
Group Policy Management  
  
```  
    Group Policy Objects.  
       New.  
           Name : Default Apps  
  ```  
  Edit  
  
  ```  
  Computer Configuration  
  Policies  
       Administrative Templates  
          Windows Components  
            File Explorer  
              Set a default associations configuration file  
                Enabled  
                Default Associations Configurations File  
                    \\dw.learn.lan\netlogon\default-apps.xml  
  
````  
