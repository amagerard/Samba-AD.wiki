[HOME](../../TemplateVM/wiki/home)  
[Return to FreeRadius](../../FreeRadius/wiki/407InstanceFreeRadiusAD)  
  
[Return to SambAD](./home)  
  
### RedHat10/sambaAD.  
|[01- Network](./01Network)|[02- SambaAD ](./02SambaAD)|[03- PdnsRecursor](./03PdnsRecursor)|[04- Settings](./04Settings)|[05- Maintenance](./05Maintenance)|  
|:---|:---|:---|:---|:---|  
|[06- SecondaryAD](./06SecondaryAD)|[07- Samba-tool](./07Samba-tool)|[08- Selinux](./08Selinux)|09- GnomeShell|[10- Troubleshoots](./10Troubleshoots)|  
  
  
# 09. Gnome-Shell.  
If you have set up the Gnome PowerShell graphics interface.  
See  [TemplateVM-GnomeShell](../../TemplateVM/wiki/10GnomeShell).  
  
Instead of uninstalling Gnome Shell you can only stop the GUI from launching.  
  
`systemctl set-default multi-user.target`  
`reboot`  
  
  
Disable web console.  
`systemctl stop cockpit`  
`systemctl disable --now  cockpit.socket`  
`dnf remove  cockpit  cockpit-system cockpit-ws cockpit-storaged cockpit-podman `  
  
  
If you want to remove Gnome Shell.  
 `dnf groupremove  'Server with GUI'`  
  
Before rebooting, check if the Minimal Install  and Server  groups are installed.  
  
`dnf group list --installed`  
If the groups are not installed, you must reinstall them.  
`dnf groupinstall  "Minimal Install"`  
`dnf groupinstall "Server"`  
