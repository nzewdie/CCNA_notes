# Day 42 SSH Secure Shell
- Console Port Sequrity:
  - Login :
    - By default , no passwork is needed to access the CLI of a Cisco IOS device via the console port.
    - You can configure a passwork on the console line :
    - CMD:
      - r1(config)#line console 0 :: To enter line console config
      - (config-line)#password [passwork] :: to config a line password
      - (config-line)#login :: to tell device to require passworkd to access the CLI. Basicly to activate the password sequrity.
  - login local:
    - alternatively, you can configure the console line to requrie users to login using one of the configured usernames on the device.
    - CMD:
      - (config)username [username] secret [password]
      - (config)#line console 0 :: To enter line console config
      - (config-line)#login local :: Tell the device to require a user to login using one of the configured usernames on the device
    - exec-timeout cmd is a good config to add, it logs the user out after some time on inactivity

- Layer 2 Switch - Management IP:
  - Layer 2 switches dont'preform packet routing an dont build a routing table. However you can assign an IP to an SVI to allow remote connections to the CLI of the switch (Using telnet or ssh)
  - CMD:
    - sw1(config)#interface vlan1 : set a svi
    - (config-if)#ip add [ip add] [subnet mask] : set an ip add to the svi
    - (confi-if)#no shutdown
   
    - (config)#ip default-gateway [default_gateway_ip_add] configure the switches default gateway

- Telnet:
  - Telnet (Teletype Network) is a protocol used to remotely access the CLI of a remote host.
  - It was develope in 1969, but was largely replaced by SSH, which is more secure.
    - Telenet send data as plain text. No Encryption!
  - ***Telenet TCP port 23***
  - CMD:
    - sw1(config)#enable secret [password] : to set/enable a password on switch. Required to access previleged exec mode when connectd via Telenet.
    - (config)#username [user] secret [password] : to set a user and pass
    - (config)#access-list [ACL_#] permit host [device_that_connects_ip_add] :Optional / Configure an ACL to limit which devices can connect to the VTY lines
    - (config)#line vty [first/only_line] [last_line]: there are 16 VTY lines, so this configures one or multiple VTY lines at once.
    
    - (config-line)#transport input [telnet/ssh/...etc] : Specifies what connects are allowed telenet and/or ssh , or none

 - SSH:
   - SSH (Secure Shell) was developed in 1995 to replace telnet.
   - If a device supports both SSHv2 and v1, it is said to run 'version 1.99'
   - Provides security features such as data encryptoin and athentication
   - RSA keys :
     - to enable and use ssh, you must generate4 an RSA public and private key pair. The keys are used for data encryptoin/decryptoin, authenticatoin,etc. 
   - ***SSH TCP port 22**
   - SSH Config:
     - Configure Host name
     - Configure DNS domian name
     - Generate RSA key pair
     - Configure enable password, username/Password
     - Enable SSHv2 (only)
     - Configure VTY lines
    
   - ON PC: To connect : 'ssh -l [username] [ip-add] or ssh [username]@[ip-add] 
   - CMD:
     - #show ip ssh : to see version of ssh and to check it it is disabled
    RSA Keys
     - (config)#ip domain name [domain_name.com] : to set a DNS domain name/// the FQDN of the device is used to name the RSA keys. FQDN - Fully qualified Domain Name (Host name + domain name)
     - (config)#crypto key generate rsa : to generate the RSA key.// ***when prompted to enterthe module size, make sure >768 for SSHv2***
    VTY Lines
     -  First: enable secret [password] ;; then username [user] sec [pass] ;; access-list [acl#] permit host [allowed_host_ip]
     -  (config)# ipssh version 2 : to restrict SSh to version 2
     -  (config)#line vty 0 15 : to configure all VTY lines
     -  (config-line)#login local: enable local user authentication
     -  (config-line)#exec-timeout [min] [sec]: configure exec timout. How much time before logout due to inactivity
     -  (config-line)#transport input ssh : to limit VTY line to SSH only
     -  (config-line)#access-class [acl#] [in/out] : apply the ACL to restrict VTY line connections
     -        
