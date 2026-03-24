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
    
# Day 43 FTP & TFTP 
- FTP (File  transfer protocol) and TFTP (trivial File Transfer Protocol) are industry standard protocols used to transfer files over a network.
- They both use clinet-server model.
  - clinets can used (ftp or tftp) to copy fiels to/from a server.
- Network engineers mainly used it in the process of upgrading the operating system of a network device.

- TFTP (Trivial File Transfer Protocol):
  - Named 'Trivial' because it is simple and has only basic features compared to FTP.
    - Only allows a client to copy and file to or from a server
  - No authentication, so servers will respond to all TFTP requests
  - No encription, so all data is in plain text
  - Best used in a controlled environment to transfer small files quickly.
  - ***TFTP servers listen on UDP port 69***.
    - however TFTP has a simillar built-in feature within the protocol itself to provied reliablity with retransmissions.
 
  - TFTP Rliabliuty:
    - Every TFTP data message is acknowledged.
      - if the client is transferrring a flie to the server, the server will send and ACK message
      - If the server is transferring a file to the client, the client will send an Ack messsage
    - Timers arfe used, and if an expeceted message isn't recived in time, the waiting device will resend its previous message.
    - TFTP used 'lock-step' communication. The client adn server alternately send a message and then wait for a reply.
  - TFTP Connection:
    - TFTP file transfer has three phases:
      - Connection: TFTP client sends a request to the server, and the server responds back , initiallizing the connection
      - Data Transfer: The client and server exchange TFTP messages. One sends data dn the other send ack messages.
      - Connectoin Termination: After the last data message has been sent, a final acknowledgment is sent to terminate the connection.
  - TFTP TID:
    - The clinet only uses port 69 when initiallizing the connecten (the tftp connection request message), after, both the clinet and the server will use its 'transfer identifier. This is a random tid they have selected and use during the data transfer.

- FTP (File Transfer Protocol):
  - ***FTP uses TCP ports 20 and 21***
  - usernames and passwords are used for authentication, however there is no encryption.
  - For greater securtiy, FTPS (ftp over ssly/tls) can be used. Upgrade to ftp
    - alterneativly SFTP (ssh file transfer prtocol) can be used for greater security. New protocol
  - FTP non only allows file transfer between client and server, but clients can also navigate file directories, add and remove directories, list files, etc.
  - The client send FTP commands to the server to proform these functions.
 
  - FTP Control Connections
    - FTP uses two types of connectoins:
      - An FTP control connection (TCP 21) is established and used to send FTP commands and replies.
      - When fiels and data are being transferred, sepreate FTP data (TCP 20) connection are esatablisehd and terminated as needed.
        - The FTP control connetion is used the whole time, including when the data connection is on. 
     
    - FTP Data connections:
      - Active mode (default mode): The server initiates the TCP Data connectoin.
      - Passive mode (if client has firewall): The client initiaties the data connectoin. This is often necessary when the clinet is behind a firewall, which could block the incoming connection from the server.
        - Firewalls usually don't permit 'outside' devices to initiate connections. In this case, FTP passive mode is used and the client (behind the firewall) initiates the TCP connection.
       
  - FTP vs TFTP:
    - FTP : Uses TCP (20 for data, 21 for control) for connectoin beased communicatoin. // TFTP: used UDP (69) for connectionless communicaiotn (althouh a basic form of 'connecion' is used )
    - FTP : Clinest can use FTP command to preform variaus actions, not just copy files. // TFTP: clients can only copy firels to or from the server
    - FTP : username/PW authentication. // TFTP: no authentication
    - FTP : more complex. // TFTP : simpler.     














### CMD 
#### SSH CMD
    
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


#### FTP & TFTP CMD:
- #show version: to see current version of IOS
- #show flash: to view contents of flash memeory

- (config)#ip ftp username [username] : to config the ftp username // make sure to do on both client and server
- (config)#ip ftp passworkd [password] : to config the ftp password  // make sure to do on both client and server

- #copy [source:]{op. ftp: or tftp:} [destination:] : to copy file; ex. R1#copy tftp: flash:   // this cmd will transfer fiels from tftp server to flash memmory

- (config)#boot system [filepath] : to use the file as the new IOS software ; ex. (config)#boot system flash:c2900-univarsalk9 ..... // this commmadn sets the file in flash memeory as the boot

- #reload : restart the device

- #delete [filepath] : to delete a file     
