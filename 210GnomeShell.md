[HOME](../../TemplateVM/wiki/home)  
  
[Return to the list of private](./home)  
  
### RedHat10/RodcServer.  
  
|[01- Network](./201Network)|[02- RodcServer](./202RodcServer)|[03- Settings](./203Settings)|[04- Skms](./204Skms)|  
|:---|:---|:---|:---|  
|[05- Software](./205Software)|[06- UsersShare](./206UsersShare)|[07- TeacherShare](./207TeacherShare)|[08 -UsbStorage](./208UsbStorage)|  
|[09- GPO](./209GPO)|10- GnomeShell|[11- TroubleShoots](./211Troubleshoots)|[12- Selinux](./212Selinux) |  
    
# 10. Gnome-Shell.  
If you have set up the Gnome PowerShell graphics interface.  
See  [TemplateVM-GnomeShell](../../TemplateVM/wiki/10GnomeShell).  
  
Uninstalling GnomeShell.  
Restart without the graphical interface.  
`systemctl set-default multi-user.target`  
`reboot`  
  
 Before removing GnomeShell  you must install.  
`dnf groupinstall  'Minimal Install'`  
`dnf groupinstall  'Server'`  
  
Remove GnomeShell.  
`dnf groupremove  "Server with GUI"`  
  
Remove Firewalld.  
`dnf remove firewalld`  
  
Reinstall the missing packages.  
`dnf install setroubleshoot wget open-vm-tools`  
