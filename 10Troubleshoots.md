[HOME](../../TemplateVM/wiki/home)  
[Return to FreeRadius](../../FreeRadius/wiki/407InstanceFreeRadiusAD)  
  
[Return to SambAD](./home)  
  
### RedHat/Educpedia/sambaAD.  
|[01- Network](./01Network)|[02- SambaAD ](./02SambaAD)|[03- PdnsRecursor](./03PdnsRecursor)|[04- Settings](./04Settings)|[05- Maintenance](./05Maintenance)|  
|:---|:---|:---|:---|:---|  
|[06- SecondaryAD](./06SecondaryAD)|[07- Samba-tool](./07Samba-tool)|[08- Selinux](./08Selinux)|[09- GnomeShell](./09GnomeShell)|10- Troubleshoots|  
  
  
  
  
# 10. Troubleshoots.  
   
## Dec 08,2026.  
Red Hat 10.  
  
- New installation Samba 4.25 without shares.  
- Add RODC File server with shares.  
- The OS on the computers is Windows 11 pro 26H2.  
  
1- View users, groups, and built-in accounts.  
Add to the `/etc/samba/smb.conf` file.  
```  
[global]  
 # allow users  and group  from trusted domains  
      winbind enum users = yes  
      winbind enum groups = yes  
```  
Restart samba.  
`systemctl restart samba`  
  
`getent passwd`  
`getent group`  
