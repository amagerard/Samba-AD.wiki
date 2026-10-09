[HOME](../../TemplateVM/wiki/home)  
  
[Return to the Samba-AD](./home)  
  
### RedHat10/RodcServer.  
  
|[01- Network](./201Network)|[02- RodcServer](./202RodcServer)|[03- Settings](./203Settings)||  
|:---|:---|:---|:---|  
|05- Software|[06- UsersShare](./206UsersShare)||[08 -UsbStorage](./208UsbStorage)|  
 ||[10- GnomeShell](./210GnomeShell)|[11- TroubleShoots](./211Troubleshoots)|[12- Selinux](./212Selinux) |  
  
  
# 5. Software sharing folder.  

The purpose of this share is to:
- store the Java installation Powershell script,
- deploy Java to all computers via GPO.  

This offline software will be installed or updated when starting computers.  

Powershell scripts are created from a domain administrator session computer.  
Only the domain administrator can modify or delete the script.  
The others execute or read the script.  
  
This shared drive contains the offline sofware installations :  
The letter is (R).  
```   
(R)-software share  
        |- data  folder  
                 java64b.exe  
        |- java folder
                 install_java.ps1
                 uninstall_java.ps1
 install_logiciel.ps1
 variables.psm1
```  
Software share  is installed on another hard disk.  
The format of the disc will be ext4.  
Software share  need a 10G disk space.  
In the setting  of the Aoles VM, you will have 2 discs.  
- Disk1 40G ( Ex TemplateVM)  Provisonned.  
- Disk2 10G (software) Preallocated.  
  
## 5.1  Install Disk 10G.  
Reminder: Gnome is installed.  
This hypervisor is Proxmox.  
  
Server Aoles.  
Log in to a user session with Gnomeshell.  
Go to Utilities and run  Disk.  
Format the new 10GB disk as EXT4 and name it "software".  
```  
Partition: GPT  
Format: Ext4  
Name and label: software  
Information: Note Uuid  
Example Uuid = c673a272-c3fc-4e8d-b85c-532d333b3a0c  
```  
`blkid`  
```  
dev/vdb1: LABEL="software" UUID="c6b47006-d28c-411f-850a-83c865370eb7" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="d594d18d-8af4-4ea2-805e-3275ab22390c"  
```  
Mount and fstab.  
Need `/home/software`  
`mkdir  /home/software`  
Fstab.  
`vi /etc/fstab`  
Add these lines and modify your disk's UUID.   
```  
## external software  
UUID=c6b47006-d28c-411f-850a-83c865370eb7 /home/software  ext4   defaults,acl,user_xattr,barrier=1   1 2  
```  
`systemctl daemon-reload`  
`mount /dev/vdb1`  
` mount`  
```  
/dev/vdb1 on /home/software  type ext4 (rw,relatime,seclabel)  
```  
Restart the server.  
`reboot` or `init 6`  
## 5.2 Create a software sharing folder.  
Example: `/home/software`   for our sharing.  
  
Add privileges for « Domain Admins ».  
`net rpc rights grant "DW.LEARN\Domain Admins" SeDiskOperatorPrivilege -U "DW.LEARN\administrator"`  
  
Edit smb.conf.  
`vi /etc/samba/smb.conf`  
Add these line before `[sysvol]`.  
```  
[software]  
        path = /home/software  
        inherit owner = yes  
        inherit permissions = yes  
        read only = No  
        browseable = no  
        guest ok = no  
```  
  
The software will be installed when the computers start up.  
Permissions on the "software" share will be the same as those on the "sysvol" shares.  
  
Give the right ACL for the Software folder.  
These ACLS come from  samba ad thot server  `/var/lib/samba/sysvol`.  
Read `getfacl /var/lib/samba/sysvol`  
  
  
`cd /home`  
```  
myfolder=software  
setfacl -m u:root:rwx $myfolder  
setfacl -m u:"BUILTIN\administrators":rwx  $myfolder  
setfacl -m g::rwx $myfolder  
setfacl -m g:"BUILTIN\administrators":rwx $myfolder  
setfacl -m g:"BUILTIN\server operators":rx $myfolder  
setfacl -m g:"NT Authority\system":rwx $myfolder  
setfacl -m g:"NT Authority\authenticated users":rx $myfolder  
setfacl -m mask::rx $myfolder  
setfacl -m o::rx  $myfolder  
setfacl -d -m u::rwx  $myfolder  
setfacl -d -m u:root:rwx $myfolder  
setfacl -d -m u:"BUILTIN\administrators":rwx $myfolder  
setfacl -d -m g::--- $myfolder  
setfacl -d -m g:"BUILTIN\administrators":rwx $myfolder  
setfacl -d -m g:"BUILTIN\server operators":rx $myfolder  
setfacl -d -m g:"NT Authority\system":rwx $myfolder  
setfacl -d -m g:"NT Authority\authenticated users":rx $myfolder  
setfacl -d -m mask::rwx $myfolder  
setfacl -d -m o::--- $myfolder  
```  
Information :  
- read ACLs,  
`getfacl software`  
- delete one ACLs,  
`setfacl -x  -m ....   <Folder or file> `  
- delete all ACLs.  
`setfacl -b <folder or file> `  
  
  
Give good right for `/home/software`  
`chown root /home/software`  
`chgrp  "BUILTIN\administrators" /home/software`  
`chmod 750  /home/software`  
  
  
Restart samba service.  
`systemctl  restart samba`  
  
  
 ### 5.2.3  Give good right on software sharing folder.  
 Be careful, you will make the parameters on RedHat and also on Windows.  
  
Log in to the Windows computer as dw.learn\administrator.  
  
Check share software.  
On the Windows Administrator computer.  
 Open administrator console.  
 `net use S: \\aoles.dw.learn.lan\software `  
  
  
 Open File Explorer.  
 Right click on the network with letter S.  
  
  ```   
 Properties  
 Security  
 Do not edit to change the permissions  
 Advanced  
 Desactivate the inheritance  (You should see "Enable inheritance").  
 Change owner to "Authenticated Users"  
 Apply  
  
Add  
  
 Allow	 "Administrator"             "Full control"       "This folder,subfolders and files"  
 Allow   "System"                    "Full control"       "This folder,subfolders and files"  
 Allow   "Authenticated Users"       "Read & execute"     "This folder,subfolders and files"  
  ```  
 Don't forget to have "APPLY" and  "OK" before leaving.  
 Return several to Security to check that authenticated user permissions have not changed.  
  
## 5.3 Software shared folder content.  
  
These  folders are.  
```  
--  
  |- data  folder  
        acrordrdc_fr.exe  
        filezilla64b.exe  
        firefox64b.exe  
        googlechrome64b.exe  
        java64b.exe  
        vlc64b.exe  
  |- data-save folder  
       AcroRdrDC2300320215_fr_FR.exe  
  |- java folder  
        install_java.ps1  
         uninstall_java.ps1  
   |- ms_office_pro_x64_2024  
         |- Office  
             |-Data  
                |-16.0.17932.20842  
                  v64b  
                  v64_16.0.17932.20842.cab  
       setup.exe  
       MSOffice_Pro_2024_FR.xml  
    |- ms_office_visio_pro_x64_2024  
         |- Office  
            |-Data  
               |- 16.0.17932.20842  
                  v64b  
                  v64_16.0.17932.20842.cab  
          setup.exe  
          Visio_FR.xml  
install_logiciel.ps1  
install-firefox64b.ps1  
install-googlechrome64b.ps1  
install-filezilla64b.ps1  
install-vlc64b.ps1  
install_office_pro_2024-64b.ps1  
variables.psm1  
```  
### 5.3.1 Data  
These are the offline files.  
```  
Acrordrdc  
https://get.adobe.com/fr/reader/enterprise/  
Filezilla  
https://filezilla-project.org/download.php?show_all=1  
Firefox  
https://www.mozilla.org/fr/firefox/all/#product-desktop-release  
GoogleChrome  
https://www.google.com/chrome/?system=true&standalone=1&platform=win64  
Java  
https://www.java.com/en/download/manual.jsp  
vlc  
https://www.videolan.org/vlc/index.fr.html  
```  
I move these files in data-save.  
I copy these files to data and rename them.  
### 5.3.2 Java.  
  
Content of PowerShell scripts.  
This file is located in `S:\java`.  
uninstall_java.ps1  
```  
#uninstall Java  
# Folder locate java  
# Version version to keep  
$versionjava1 = '8.0.1520.16'  
$versionjava2 = '6.0.450'  
$dir_reseau="\\aoles.dw.learn.lan\software"  
# Uninstalling all Java versions except the versions to keep  
gwmi Win32_Product -filter "name like 'Java%' AND vendor like 'Oracle%' AND not version = '$versionjava1'  AND not version = '$versionjava2' " | % { $_.Uninstall() }  
#  
```  
This file is located in `S:\java`.  
```  
#Folder locate java  
# Add Network \\aoles.dw.learn.lan\software\ in the  path  
$app_ini = $env:path  
$app_ori = $env:path + ";"  
$app_data = "\\aoles.dw.learn.lan\software\data;"  
$env:path = $app_ori + $app_data  
#Installing  java  
#$command1 = @'  
#cmd.exe /C  java-32.exe  /s  
#'@  
#Invoke-Expression -Command:$command1  
Start-Sleep -s 10  
start-process -FilePath  java64b.exe -ArgumentList /s  -wait  
$env:path = $app_ini  
```  
## 5.4 Powershell Scripts.  
These files are located in `S:\`.  
  
install-acrobat_reader64b.ps1  
```  
# Add Network  \\aoles.dw.learn.lan\software\data\ dans le path  
$app_ini = $env:path  
$app_ori = $env:path + ";"  
$app_data = "\\aoles.dw.learn.lan\software\data;"  
$env:path = $app_ori + $app_data  
#installation  
gwmi Win32_Product  -filter "Name like 'Adobe Acrobat Reader%'" | % { $_.Uninstall() }  
Start-Sleep -s 10  
start-process -FilePath acrordrdc_fr.exe -ArgumentList "/qn /sAll /rs /l /msi /qb- /norestart EULA_ACCEPT=YES REMOVE_PREVIOUS=YES DISABLE_ARM_SERVICE_INSTALL=1 UPDATE_MODE=0" -wait  
$env:path = $app_ini  
```  
install-firefox64b.ps1  
```  
# Add network  \\aoles.dw.learn.lan\software\data\ in the path  
$app_ini = $env:path  
$app_ori = $env:path + ";"  
$app_data = "\\aoles.dw.learn.lan\software\data;"  
$env:path = $app_ori + $app_data  
#Firefox install  
start-process  -FilePath   firefox64b.exe  -ArgumentList   "/s  /TaskbarShortcut=false  /PrivateBrowsingShortcut=false  /MaintenanceService=false /OptionalExtensions=false /RegisterDefaultAgent=false"   -wait  
$env:path = $app_ini  
```  
install-googlechrome64b.ps1  
```  
# Add network  \\aoles.dw.learn.lan\software\data\ in the path  
$app_ini = $env:path  
$app_ori = $env:path + ";"  
$app_data = "\\aoles.dw.learn.lan\software\data;"  
$env:path = $app_ori + $app_data  
#GoogleChrome install  
start-process  -FilePath   googlechrome64b.exe  -ArgumentList   "/silent  /install"   -wait  
$env:path = $app_ini  
```  
install-filezilla64b.ps1  
```  
#run  remove installation 32B  
If ((Test-Path "C:\Program Files (x86)\FileZilla FTP Client\uninstall.exe") -eq $True) {  
Start-Process -FilePath "C:\Program Files (x86)\FileZilla FTP Client\uninstall.exe" -ArgumentList "/S" -wait } else { }  
#  
#run  remove installation 64B  
If ((Test-Path "C:\Program Files\FileZilla FTP Client\uninstall.exe") -eq $True) {  
Start-Process -FilePath "C:\Program Files\FileZilla FTP Client\uninstall.exe" -ArgumentList "/S" -wait } else { }  
#  
# add network  \\aoles.dw.learn.lan\software\data in the path  
$app_ini = $env:path  
$app_ori = $env:path + ";"  
$app_data = "\\aoles.dw.learn.lan\software\data;"  
$env:path = $app_ori + $app_data  
#  
#run installer  
Start-Process -FilePath  filezilla64b.exe -ArgumentList "/S"  
$env:path = $app_ini  
Start-Sleep -s 10  
```  
install-vlc64b.ps1  
```  
# Add network  \\aoles.dw.learn.lan\software\data\ in the  path  
#  
#  
#  
$app_ini = $env:path  
$app_ori = $env:path + ";"  
$app_data = "\\aoles.dw.learn.lan\software\data;"  
$env:path = $app_ori + $app_data  
$command = @'  
cmd.exe /C   "vlc64b.exe" "/S" "--no-qt-privacy-ask" "--no-qt-updates-notif"  
'@  
Invoke-Expression -Command:$command  
Start-Sleep -s 10  
$env:path = $app_ini  
```  
variables.psm1  
```  
#### ----------- Declaration variables -----------------------  
#### ----------- Declaration variables -----------------------  
#  
# Date july 2, 2026  
#  
#  
#### acrobat reader DC -    to update in data and data-save  
#Acrobat reader last update  
$Global:currentversionacrobat = '26.001.21662'  
#  
#### Chrome - to update in data and data-save  
# Chrome last update  
$Global:var_chrome = '149.0.7827.201'  
#  
#### Filezilla  - to update in data and data-save  
# Filezilla last update  
$Global:var_filezilla = '3.66.5'  
#  
#### Firefox  - to update in data and data-save  
# Firefox last update  
$Global:var_firefox = '152.0.4'  
#  
#### vlc - to update in data and data-save  
# vlc last update  
$Global:var_vlc = '3.0.23'  
#  
### Java - to update in data and data-save  
# java last update  
$Global:currentversionjava = '8.0.4910.10'  
##  
```  
install_office_pro_2024-64b.ps1  
```  
# october 20, 2024  
#  
# Download office Pro plus 2024  
# Download from Microsoft officedeploymenttool_<version>.exe  
# install  officedeploymenttool_<version>.exe to \\aoles.dw.learn.lan\software\ms_office_pro_x64_2024  
# Open msdos console :  
# net use S: \\aoles.dw.learn.lan\software  
# S:  
# cd ms_office_pro_x64_2024  
# Install (french) files and folder : setup /download MSOffice_Pro_2024_FR.xml  
#  
# Download office Visio Pro plus 2024  
# install  officedeploymenttool_<version>.exe to \\aoles.dw.learn.lan\software\ms_office_visio_pro_x64_2024  
# Open msdos console :  
# net use S: \\aoles.dw.learn.lan\software  
# S:  
# cd  ms_office_visio_pro_x64_2024  
# Install (french) files and folder : setup /download Visio_FR.xml  
#installation  office pro plus LTSC 2024  
# prerequisites - HAVE COMPLETELY UNINSTALLED the OLD OFFICE INSTALLATION  
#  
#check if office 2016 is already installed if yes I exit the program  
if((Get-ItemProperty  HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*, HKLM:\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\* | ? {![string]::IsNullOrWhiteSpace($_.DisplayName) } | where-object {$_.DisplayName -match "Microsoft Office Standard 2016"} ) -eq $NULL  ) { } else {  
msg *  "An Office 2016 version is already installed! "  
exit  
}  
# check if office 2019 or 202x is already installed - if yes I exit the program  
if((Get-ItemProperty  HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*, HKLM:\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\* | ? {![string]::IsNullOrWhiteSpace($_.DisplayName) } | where-object {$_.DisplayName -match "Office 16 Click-to-Run Licensing Component"} ) -eq $NULL  ) {  
#  
#It is not possible to use the path, you must mount a network drive  
#  
#---------------------- installation office pro  2024 -----------------------------  
New-PSDrive -Name M -Root \\aoles.dw.learn.lan\software  -PSProvider FileSystem -Persist  
#  
Start-Sleep -s 60  
#  
# Locate here  
set-location -path m:\ms_office_pro_x64_2024  
#  
# run installation  
start-process -FilePath setup.exe  -ArgumentList "/configure  MSOffice_Pro_2024_FR.xml"  -wait  
#  
### ----  This is the command from ms dos -------  
# You can use this command to run programs as long as Microsoft allows this command  
# It starts with $command = @' and ends with  Invoke-Expression -Command:$command  
#  
# $command = @'  
#c:\windows\system32\cmd.exe  /C  setup /configure "MSOffice_Pro_2024_FR.xml"  
#'@  
#Invoke-Expression -Command:$command  
### -------------------------------------------------  
#  
# Installation visio pro 2024  
# Locate here  
set-location -path m:\ms_office_visio_pro_x64_2024  
#  
# run installation  
start-process -FilePath setup.exe  -ArgumentList "/configure  Visio_FR.xml"  -wait  
#  
### ----  This is the command from ms dos -------  
# You can use this command to run programs as long as Microsoft allows this command  
# It starts with $command = @' and ends with  Invoke-Expression -Command:$command  
#  
# $command = @'  
#c:\windows\system32\cmd.exe  /C  setup /configure "Visio_FR.xml"  
#'@  
#Invoke-Expression -Command:$command  
#### ---------------------------------------------------  
#  
#Validation of licenses for 180 days  
#You will need a kms server  
#  
#locate here  
set-location "C:\Program Files\Microsoft Office\Office16"  
# Run installation  
# --  be careful I did not use start-process as command to install -------  
# This is the command from ms dos.  
# You can use this command to run programs as long as Microsoft allows this command  
# It starts with $command = @' and ends with  Invoke-Expression -Command:$command  
#  
# Office will only be activated if the KMS server is recorded in the DNS of Samba Ad  
$command = @'  
c:\windows\system32\cmd.exe  /C cscript ospp.vbs /inpkey:XJ2XN-FW8RK-P4HMP-DKDBV-GCVGB  
c:\windows\system32\cmd.exe  /C cscript ospp.vbs /inpkey:B7TN8-FJ8V3-7QYCP-HQPMV-YY89G  
c:\windows\system32\cmd.exe  /C cscript ospp.vbs /act  
'@  
# Manually activate the Office license  
# cd "C:\Program Files\Microsoft Office\Office16"  
# cscript ospp.vbs /sethst:<IP SKMS>  
#  
Invoke-Expression -Command:$command  
#### --------------------------------------------------------------------  
#  
#Removing the network drive and resetting  
#  
set-location "c:\windows\system32"  
Remove-PSDrive M  
Remove-Variable * -ErrorAction SilentlyContinue  
 } else {  
msg * "An Office 2019 or 202x version is already installed! "  
exit}  
```  
MSOffice_Pro_2024_FR.xml  
This file is in `S:\ms_office_pro_x64_2021`.  
It is french version.  
```  
<!-- Office 2024 enterprise client configuration file sample. To be used for Office 2024  
     enterprise volume licensed products only, including Office 2024 Professional Plus,  
     Visio 2024, and Project 2024.  
  
     Do not use this sample to install Office 365 products.  
  
     For detailed information regarding configuration options visit: http://aka.ms/ODT.  
     To use the configuration file be sure to remove the comments  
  
     The following sample allows you to download and install Office 2024 Professional Plus,  
     Visio 2024 Professional, and Project 2024 Professional directly from the Office CDN.  
  
     This configuration file will remove all other Click-to-Run products in order to avoid  
     product conflicts and ensure successful setup.  
 -->  
  
<Configuration>  
  
  <Add OfficeClientEdition="64" Channel="PerpetualVL2024">  
    <Product ID="ProPlus2024Volume">  
      <Language ID="fr-fr" />  
      <ExcludeApp ID="Lync" />  
      <ExcludeApp ID="Teams" />  
      <ExcludeApp ID="OneDrive" />  
     </Product>  
     </Add>  
  
  <Remove All="True" />  
  
  <!--  <RemoveMSI All="True" /> -->  
  
  <!--  <Display Level="None" AcceptEULA="TRUE" />  -->  
  
  <!--  <Property Name="AUTOACTIVATE" Value="1" />  -->  
  
</Configuration>  
```  
  
Visio_FR.xml  
This file is in  `S:\ms_office_visio_pro_x64_2021`.  
It is french version.  
```  
<!-- Office 2024 enterprise client configuration file sample. To be used for Office 2024  
     enterprise volume licensed products only, including Office 2024 Professional Plus,  
     Visio 2024, and Project 2024.  
  
     Do not use this sample to install Office 365 products.  
  
     For detailed information regarding configuration options visit: http://aka.ms/ODT.  
     To use the configuration file be sure to remove the comments  
  
     The following sample allows you to download and install Office 2024 Professional Plus,  
     Visio 2024 Professional, and Project 2024 Professional directly from the Office CDN.  
  
     This configuration file will remove all other Click-to-Run products in order to avoid  
     product conflicts and ensure successful setup.  
 -->  
  
<Configuration>  
<Info Description="Visio Professional 2024 (64-bit)"/>  
<Add OfficeClientEdition="64" Channel="PerpetualVL2024">  
<Product ID="VisioPro2024Volume" >  
<Language ID="fr-fr"/>  
<ExcludeApp ID="Groove"/>  
</Product>  
</Add>  
<RemoveMSI/>  
<Display Level="Full" AcceptEULA="TRUE"/>  
</Configuration>  
  
```  
  
 This file is located in `S:\`  
 install_logiciel.ps1  
```  
# february 22, 2024  
# This script checks if the application exists  
# If application exists, depending on the declaration of variables, I update or not  
#if application does not exist, I install the application  
#  
####- Start of the program --  
#  
#  
#  
#  
#  
#### -- Declaration variables ---  
#  
# where the files are located  
$dir_reseau="\\aoles.dw.learn.lan\software"  
#  
####- Importing variables --  
#  
set-executionPolicy -ExecutionPolicy Bypass -scope Process -Force  
Import-Module -Name $dir_reseau\variables.psm1  
#  
#  
####- Installing french  acrobat Reader 64bit --  
#  
# Change the language depending on your country  
#  
if ((Get-WmiObject -Query "SELECT * FROM Win32_Product Where Name = 'Adobe Acrobat Reader - Français'"|foreach-object { $_.Version}) -ge "$currentversionacrobat" ) { } else {(powershell.exe -executionpolicy bypass -file $dir_reseau\install-acrobat_reader64b.ps1)}  
#  
####-Acrobat reader installation DONE --  
#  
#  
####- Installing GoogleChrome 64 bit --  
#  GoogleChrome value to be set by the administrator  
# The GoogleChrome path in the registry is different if it is 32bit or 64bit  
if ([intptr]:: size -eq 4)  
{  
if (((Get-ItemProperty  -path  'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\Google Chrome' -name 'Version' ).Version) -ge $var_chrome) { } else {(powershell.exe -executionpolicy bypass -file  $dir_reseau\install-googlechrome64b.ps1)}  
}  
else  
{  
if (((Get-ItemProperty  -path  'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\Google Chrome' -name 'Version' ).Version) -ge $var_chrome ) { } else {(powershell.exe -executionpolicy bypass -file  $dir_reseau\install-googlechrome64b.ps1) }  
}  
#  
####- GoogleChrome installation DONE--  
#  
#  
#  
####- Installing Filezilla 64 bit --  
#  Filezilla value to be set by the administrator  
# The Filezilla path in the registry is different if it is 32bit or 64bit  
if ([intptr]:: size -eq 4)  
{  
if (((Get-ItemProperty  -path  'HKLM:\software\FileZilla Client' -name 'Version' ).Version) -ge $var_filezilla) { } else {(powershell.exe -executionpolicy bypass -file  $dir_reseau\install-filezilla64b.ps1)}  
}  
else  
{  
if (((Get-ItemProperty  -path  'HKLM:\software\Wow6432Node\FileZilla Client' -name 'Version' ).Version) -ge $var_filezilla ) { } else {(powershell.exe -executionpolicy bypass -file  $dir_reseau\install-filezilla64b.ps1) }  
}  
  
#  
####- Filezilla installation DONE --  
#  
#  
####- Installing Firefox 64 bit --  
#  Firefox value to be set by the administrator  
#  The Mozilla Firefox path in the registry is different if it is 32bit or 64bit  
# The value of intptr is 8 (64bit)  and not 4(32bit)  because the 64bit Firefox installation is by default in the 32bit registry.  
if ([intptr]:: size -eq 8)  
{  
if (((Get-ItemProperty  -path  HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\'Mozilla Firefox'*).DisplayVersion ) -ge $var_firefox) { } else {(powershell.exe -executionpolicy bypass -file  $dir_reseau\install-firefox64b.ps1)}  
}  
else  
{  
if (((Get-ItemProperty  -path  HKLM:\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\'Mozilla Firefox'*).DisplayVersion ) -ge $var_firefox) { } else {(powershell.exe -executionpolicy bypass -file  $dir_reseau\install-firefox64b.ps1)}  
}  
#  
####- Firefox installation DONE --  
#  
#  
#  
####- Installing  VLC 64 bit  --  
# Vlc  value to be set by the administrator  
# The vlc path in the registry is different if it is 32bit or 64bit  
if ([intptr]:: size -eq 4)  
{  
if (((Get-ItemProperty  -path  HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\'VLC media player').DisplayVersion ) -ge $var_vlc) { } else {(powershell.exe -executionpolicy bypass -file  $dir_reseau\install-vlc64b.ps1)}  
}  
else  
{  
if (((Get-ItemProperty  -path  HKLM:\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\'VLC media player').DisplayVersion ) -ge $var_vlc) { } else {(powershell.exe -executionpolicy bypass -file  $dir_reseau\install-vlc64b.ps1)}  
}  
####- VLC installation DONE --  
#  
#  
#  
#  
#### - uninstall  java  --  
#  
##    Java  value to be set by the administrator  
if ((Get-WmiObject -Query "SELECT * FROM Win32_Product Where Name like '%Java 8%'"|foreach-object { $_.Version}) -ge "$currentversionjava" ) { } else {(powershell.exe -executionpolicy bypass -file  "$dir_reseau\java\uninstall_java.ps1")}  
  
####- Uninstall java dONE --  
#  
#  
###-  Installing java 64 bit --  
if ((Get-WmiObject -Query "SELECT * FROM Win32_Product Where Name like '%Java 8%'"|foreach-object { $_.Version}) -ge "$currentversionjava" ) { } else {(powershell.exe -executionpolicy bypass -file "$dir_reseau\java\install_java.ps1")}  
set-location "c:\"  
#  
####- Install java DONE  --  
#  
#  
#  
#  
#  
#  
#  
####- end of program--  
remove-module variables  
Remove-Variable * -ErrorAction SilentlyContinue  
#  
```  
## 5.5 Create gpo for software installation.  
  
Reminder:  
The domain is `dw.learn.lan`.  
The Samba server is thot.  
From a computer and a domain administrator account.  
  
### 5.5.1 Edit a script to run powershell.  
  
Right click on start button  
and click on run.  
`\\thot.dw.learn.lan\netlogon `  
or  
`\\dw.learn.lan\netlogon`  
  
Right click.  
New Text Document.  
write this line.  
`powershell -executionpolicy bypass -file \\thot.dw.learn.lan\software\install_logiciel.ps1`  
Save as in this folder..  
`installing-or-updating-software.bat`  
Add  
Right click.  
New Text Document.  
write this line.  
`powershell -executionpolicy bypass -file \\thot.dw.learn.lan\software\install_office_pro_2024-64b.ps1`  
Save as in this folder.  
`installing-office-pro-2024-64b.bat`  
  
Delete "New Text Document.txt".  
  
  
### 5.5.2 Create 2 GPO.  
  
#### 5.5.2.1 Installing or updating software.  
  
Start button.  
Windows administrative tools  
Group Policy Management  
  
```  
    Group Policy Objects.  
       New.  
           Name : Installing or updating software  
  ```  
  Edit  
  ```  
  Computer configuration  
        Policies  
            Windows settings  
                 Scripts(Startup/Shudown)  
                     Startup  
                        Add  
                        \\dw.learn.lan\netlogon\installing-or-updating-software.bat  
            Administrative templates  
                     Network  
                           Lanman Workstation  
                               enable insecure guest logons       disabled  
                     System  
                           logon  
                                 Always wait for the network at computer startup and logon    enabled  
  ```  
  
#### 5.5.2.2 Installing or updating office.  
  
Start button.  
Windows administrative tools  
Group Policy Management  
  
```  
    Group Policy Objects.  
       New.  
           Name : Installing or updating office  
  ```  
  Edit  
  ```  
  Computer configuration  
        Policies  
            Windows settings  
                 Scripts(Startup/Shudown)  
                     Startup  
                        Add  
                        \\dw.learn.lan\netlogon\installing-office-pro-2024-64b.bat  
            Administrative templates  
                     Network  
                           Lanman Workstation  
                               enable insecure guest logons       disabled  
                     System  
                           logon  
                                 Always wait for the network at computer startup and logon    enabled  
  ```  
  
