[HOME](../../TemplateVM/wiki/home)  
  
[Return to the Samba-AD](./home)  
  
### RedHat10/RodcServer.  
  
|[01- Network](./201Network)|[02- RodcServer](./202RodcServer)|03- Settings||  
|:---|:---|:---|:---|  
|[05- Software](./205Software)|[06- UsersShare](./206UsersShare)||[08 -UsbStorage](./208UsbStorage)|  
||[10- GnomeShell](./210GnomeShell)|[11- TroubleShoots](./211Troubleshoots)|[12- Selinux](./212Selinux) |  
# 4. Settings.  
  
## 4.2 Security.  
`https://samba.tranquil.it/doc/en/samba_advanced_methods/samba_active_directory_higher_security_tips.html`  
### 4.2.1 Disable null session connections.  
Add in smb.conf.  
`vi /etc/samba/smb.conf`  
```  
[global]  
# Restrict null session  
  restrict anonymous = 2  
```  
### 4.2.2 Disable netbios.  
Add in smb.conf.  
`vi /etc/samba/smb.conf`  
```  
[global]  
       # Disable Netbios  
        disable netbios = yes  
        smb ports = 445  
```  
### 4.2.3 Disable printer support.  
Add in smb.conf.  
`vi /etc/samba/smb.conf`  
```  
[global]  
# Disable printer support  
printcap name = /dev/null  
load printers = no  
disable spoolss = yes  
printing = bsd  
```  
### 4.2.4  Disable NTLMv1.  
Add in smb.conf.  
`vi /etc/samba/smb.conf`  
```  
[global]  
# Disable NTLMv1  
ntlm auth = mschapv2-and-ntlmv2-only  
```  
### 4.2.5 Replace the certificate with a certificate validated by your Organization.  
  
For this example:  
Samba server : `thot.dw.lean.lan` `192.168.40.47`  
File server  : `aoles.dw.learn.lan` `192.168.60.49`  
Dns name: `dns.dw.learn.lan`  cname  `thot.dw.learn.lan`  
Domain name: `dw.learn.lan`  
  
All servers in the domain have the same CA.  
You must download CA-ecc.crt and CA-ecc.key from the thot server to the aoles server.  

Thot server : 192.168.40.47  
Aoles server : 192.168.60.49   

Thot server :  
Disable firewall.  
`ufw disable`  

Aoles server :   
Permit root from thot server.  
Disable PubkeyAuthentication.  
`vi /etc/ssh/sshdconfig`   
```  
AllowUsers <your user>  root@192.168.40.47  
PubkeyAuthentication no
PasswordAuthentication yes
```  
Restart ssh.  
`systemctl restart sshd`  

Thot server :  
`scp /etc/pki/tls/certs/CA-ecc.crt  root@192.168.60.49:/etc/pki/tls/certs/CA-ecc.crt`  
`scp /etc/pki/tls/private/CA-ecc.key root@192.168.60.49:/etc/pki/tls/private/CA-ecc.crt`   
Enable firewall.  
`ufw enable`   

Aoles server:  
Disable root from thot server.   
Enable PubkeyAuthentication.  
`vi /etc/ssh/sshdconfig`   
```  
AllowUsers <your user>   
PubkeyAuthentication yes
PasswordAuthentication no
```  
Restart ssh.  
`systemctl restart sshd`  
  
I need:  
/etc/ssl/private/CA-ecc.key (already created from thot server).  
/etc/ssl/certs/CA-ecc.crt   (already created from thot server).  
/etc/ssl/private/aoles-ecc.key (to be created).  
/etc/ssl/certs/aoles-ecc.crt (to be created).  
  
__Server Self-signed certificate__.  
Generate private key.  
`openssl ecparam -genkey -name prime256v1 -noout -out /etc/ssl/private/aoles-ecc.key`  
Generate Certificate Signing Request.  
`openssl req -new  -days 365 -key /etc/ssl/private/aoles-ecc.key -out /etc/ssl/certs/aoles-ecc.csr`  
```  
Country Name (2 letter code) [XX]:FR  
State or Province Name (full name) []:France  
Locality Name (eg, city) [Default City]:Versailles  
Organization Name (eg, company) [Default Company Ltd]:dw.learn  
Organizational Unit Name (eg, section) []:office  
Common Name (eg, your name or your server's hostname) []:aoles.dw.learn.lan  
Email Address []:support@dw.learn.lan  
```  
__Generate SSL certificate with self signed CA__.  
[See chapter 6.2.2.2: Server configuration for future CSR requests for the settings of the openssl.cnf file.](../../TemplateVM/wiki/106Certificates)  

`cp /etc/pki/tls/openssl.cnf_ecc /etc/pki/tls/openssl.cnf`  
 
`openssl ca -config /etc/ssl/openssl.cnf -out /etc/ssl/certs/aoles-ecc.crt -in /etc/ssl/certs/aoles-ecc.csr`  
  
```  
chmod 600 /etc/ssl/private/aoles-ecc.key  
chmod 400 /etc/ssl/certs/aoles-ecc.crt  
```  
  
Add in smb.conf.  
`vi /etc/samba/smb.conf`  
```  
[global]  
# Certificats  
tls enabled = yes  
tls keyfile = /etc/pki/tls/private/aoles-ecc.key  
tls certfile = /etc/pki/tls/certs/aoles-ecc.crt  
tls cafile = /etc/pki/tls/certs/CA-ecc.crt  
```  
  
### 4.2.6 Generate additional password hashes.  
Add in smb.conf.  
`vi /etc/samba/smb.conf`  
```  
[global]  
# Generate additional password hashes  
password hash userPassword schemes = CryptSHA256 CryptSHA512  
```  
  
### 4.2.7 Limiting kerberos cipher suites.  
Edit krb5.conf.  
`vi /etc/krb5.conf`  
Add these lines in tle end.  
```  
[libdefaults]  
allow_weak_crypto = false  
permitted_enctypes = aes256-cts-hmac-sha1-96 aes128-cts-hmac-sha1-96 camellia256-cts-cmac camellia128-cts-cmac  
```  

  
### 4.2.8 Restart samba.  
`systemctl restart samba`  

Check administrator password.  
`kinit administrator`  
`klist`  
`kdestroy`  

