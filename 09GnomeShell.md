[HOME](../../TemplateVM/wiki/home)  
  
[Return to the list of private](./home)  
  
### RedHat10/sambaAD.  
|[01- Network](./01Network)|[02- SambaAD ](./02SambaAD)|[03- PdnsRecursor](./03PdnsRecursor)|[04- Settings](./04Settings)|[05- Maintenance](./05Maintenance)|  
|:---|:---|:---|:---|:---|  
|[06- SecondaryAD](./06SecondaryAD)|[07- Samba-tool](./07Samba-tool)|[08- Selinux](./08Selinux)|09- GnomeShell|[10- Troubleshoots](./10Troubleshoots)|  
|[11- Antivirus](./11Antivirus)|||||  
  
  
  
# 09. Gnome-Shell.  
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