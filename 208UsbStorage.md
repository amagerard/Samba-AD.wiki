[HOME](../../TemplateVM/wiki/home)  
  
[Return to the list of private](./home)  
  
### RedHat10/RodcServer.  
  
|[01- Network](./201Network)|[02- RodcServer](./202RodcServer)|[03- Settings](./203Settings)|[04- Skms](./204Skms)|  
|:---|:---|:---|:---|  
|[05- Software](./205Software)|[06- UsersShare](./206UsersShare)|[07- TeacherShare](./207TeacherShare)|08 -UsbStorage|  
|[09- GPO](./209GPO)|[10- GnomeShell](./210GnomeShell)|[11- TroubleShoots](./211Troubleshoots)| [12- Selinux](./212Selinux)|  
  
# 8 UsbStorage.  
  
## 8.1 Find the device of the Usb key.  
  
You only authorize your Usb  keys to access the computers that are in the Domain.  
  
Microsoft has a GPO that filters new Usb key installations.  
  
Please note, if the USB keys are already installed on computer,  
it will be necessary to remove all  drivers of Usb keys.  
  
I propose this software usboblivion.  
usboblivion will delete all drivers of Usb keys.  
`https://kumisystems.dl.sourceforge.net/project/usboblivion/1.17.0.0/usboblivion-1.17.0.0.zip`  
Extract file usboblivion-1.17.0.0.zip  on `S(software):\usboblivion`.  
run `USBOblivion64.exe`.  
Select `Do real clean`.  
The computer will restart after finishing removing all usb drivers.  
  
  
## 8.2 Create GPO.  
### 8.2.1 Enable only your Usb keys.  
Open Group Policy.  
```  
Group strategy objects.  
   New.  
```  
```  
Name : Enable only your Usb keys .  
Edit .  
   Computer Configuration  
     Policies  
        Administrative Templates  
          System  
            Device Installation  
               Device Installation Restrictions  
                  Apply layered order of evaluation for Allow and Prevent device ....  
                      Enabled  
                 Allow installation of devices that macth any of these devices instances IDs  
                       Enabled  
                          Show  
                           Value  
                                 USB\VID_152D&PID_2329\506B0FFFFFFF  
                 Prevent installation  of removal devices  
                      Enabled  
```  
  
Do not enter a value that does not exist.  
  
  
  
Group Policy Management.  
Apply your  GPO at the beginning of the forest dw.learn.lan  
  
Open a console in administrator mode.  
`gpupdate /force`  
  
Restart all the computers in the domain to apply the GPO.  
  
  
To find the devices instances IDs of your usb key.  
The GPO "Enable only your usb keys" is applied on your computer.  
Open Device Manager.  
Find your USB key with a yellow triangle.  
Right click on and choose properties.  
Details and select Property "Device instance path".  
Right Click on Item and copy the value and  paste  "Allow installation of devices that macth any of these devices instances IDs"  
of your GPO "Enable only your usb keys".  
  
### 8.2.2 Disable all  Usb keys.  
Please note, this usb key is only reserved for domain computers.  
It is very easy to copy the Vid,Pid  and Serial number on another usb  key.  
I prefer to deactivate all the USB keys on all computers in the Domain with a GPO.  
  
Open Group Policy.  
```  
Group strategy objects.  
   New.  
```  
```  
Name : Disable all  Usb keys .  
Edit .  
   Computer Configuration  
     Policies  
        Administrative Templates  
          System  
                 Removal Storage Access  
                     All Removable Storage Classes: Deny all access  
                         enabled  
```  
If I need a usb key, I move computers in "Active Directory Users & Computers" in an organizational unit which does not have this GPO "Disable all  usb keys "  
