# Day 38 DNS (Dynamic Name System)
- DNS is used to resolve human-readable names (google.com) to IP addresses.
- DNS server(s) your device uses can be manually configured or learned via DHCP.
- In most cases the routers in the LAN dont act as a DNS server or client, they just simply forward the packets
  - however, a cisco router can be configured as a DNS server and/or DNS client. This is rare. 
- DNS record types:
  - DNS 'A' record = Used to map names to IPv4 addressess
  - DNS 'AAAA' record = Used to map names to IPv6 addresses
- Standard DNS quires/responses typically use UDP. TCP is used for DNS messages greater than 512 bytes.
- Devices will save the DNS server's responses to a local DNS cache. This way they dont have to query the server every time they want a destinaiton.


# Day 39 DHCP (Dynamic Host Configuratoin Protocol)
- DHCP is used to allow hosts to automatically/dynamically learn various aspects of their network config (ip add, subnet, default gateway, DNS server..etc), without maunal config
- Typically used for 'client devices' such as workstations (PCs), phones, etc.
- Devies such as routers, servers, etc, are usually manually config. This is because they will need to have a stable/consistint ip address
- In small networks the router typaccaly acts as the DHCP server for hosts in the LAN
  - In large networks, the DHCP server is usually a Windows/Linus server.

- In ipconfig /all reading:
  - preferred next to IPv4 address = This pc was previously assigned this IP address by the DHCP erver, so it asked to recive the same address again this time.
  - Lease obtained/expires = DHCP server 'lease' IP address to clients. These leases are usually not permininat, and the clinet msut give up the address at the end of lease
    - This is good for more public networks, which require many new usuers often.
  - cmd: ipconfig /release : to relase the ip address back to the DHCP server
  - cmd: ipconfig /renew : to request a new ip add
  - ***DHCP servers use UDP 67 // DHCP clients use UDP 68***   
- DHCP Messages: D-O-R-A
  - DHCP Discover: Broadcast Message
    - DHCP Client : To check if there are any DHCP servers in the network. To say they need an IP add.
  - DCHP Offer: Unicast/Broadcast
    - DHCP server: Offers an IP address, DNS server, Default gatweay, to the client. DHCP offer messages can be either broadcast or unicast (specified by the DHCP bootp flag)
  - DHCP Request: Broadcast 
    - DHCP Client: tells sever it wants to use the IP address it was offered. Since the client could have gotten an offer from multiple servers, it will also speciy which in the 'DHCP server id' option.
  - DHCP Ack: Unicast/Broadcast
    - DHCP Server: tells clinet it is ok to use.

- DHCP relay:
  - Although you can configure each router to act as a DHCP server for its connected LANs, Large enterprises often choose to use a centrilized DHCP server
    - if a server is centrilized, it wont receive teh DHCP clients' broadcast DHCP messages. (broadcast mess cant leave local subnet)
  - To fix this, you can config a router to act as a DHCP relay agent
    - The router will forward the clients' broadcast DHCP messages to the remote DHCP server as unicast messages.


# Day 40 SNMP (Simple Network Management Protocol)
- SNMP can be used to monitor the status of devices, make configuration changes, etc.
- There are two main types of devices in SNMP:
  - Managed devices:
    - Devices being managed using SNMP//ex. network devices like routers and switches
  - Network Management Station (NMS):
    - The device/devices managing the managed devices// THE SNMP 'server'

- SNMP Operations:
  - Managed devices can notify the NMS of events
  - The NMS can ask the managed devices for infromtaion about their current status
  - The NMS can tell the managed devices to change aspects of thier configuratoin
 
- SNMP Components:
  - NMS:
    - The SNMP Manger : is the software on the NMS that interacts with the managed devices
      - receives notificatoin, send requests for info, send config changes, etc.
    - The SNMP Applicatoin: provides an interface for the network admin to interact with.
      - Displays alerts, statistics, charts, etc.
  - Managed Device:
    - SNMP Agent: is the SNMP software running on the managed devices that interacts with the SNMP manager on the NMS
      - it sends notificatoins to/recive messages from teh NMS
    - The Management Informatoin Base (MIB) : the structure that contians the variables that are managed by SNMP
      - each variable is identified with an Object ID (OID)
      - Example variables: Interface status, traffic throughput , cpu usage, temp , etc.
 
  - SNMP Versions :
    - SNMP v1 : Original verstoin of SNMP
    - SNMP v2c: Allows the NMS to tetrive large amounts of infromation in a single request, more efficinet.
    - SNMPv3: A much more secure version of SNMP that supports strong encryption and authenticatoin. This is the 'best' version.
 
  - SNMP Messages:
    - Read : messages sent by NMS to read info from Managed Devices : 'Get' message
    - Write: messages sent by NMS to change information on the Managed devcies : 'set' message
    - Notification: messages sent by the managed devices to alert the NMS of a particular event : 'Trap' (unrealible) 'inform' (relaible)
    - Response: Messages sent in resonse to a previous message/request : 'response' messages
 
  - SNMP Agent = UDP 161 // SNMP Manager = UDP 162        


# Day 41 Syslog
- Syslog is an industry standard protocol for message logging
- on network devices, syslog can be used to log events such as changes in interface status, changes in OSPF neighbour status, system restarts, etc
- The messages can be displayed in the CLI, saved in the device's RAM, or sent to an external Syslog server
- Logs are essential in all aspects of network motitering and troubleshooting.

- Syslog Message Format: ***{seq : time stamp : facility-severity-MNEOMIC: description}***
  - Seq : a sequence number indication the order/sequece of the messages :: often times not used
  - timestamp : a timestamp indication the time the message was generated :: may or may not be displayed, BUT SHOULD BE 
  - facility: a value that indicates which process on teh device generated the message
  - Sevirty: a number that indicates the severity of logged event.
    - Level :: keyword ::: descritoin
      - 0 : Emergency ::: system is unsable
      - 1 : Alert ::: action must be taken immediately
      - 2 : Critical ::: critical conditions
      - 3 : Error ::: Error conditions
      - 4 : Warning ::: warning conditions
      - 5 : Notice/Notificatoin ::: Normal but significant condition
      - 6 : Informational ::: Informal Messages
      - 7 : Debugging ::: Debug-level messages 
         
  - MNEMONIC: a short code for the message, indicating what happened
  - descriptoin: detailed informatoin about the even being reported  

- Syslog Logging Locatoins:
  - Console Line : Syslog Messages will be displayed in the CLI when connected to the device via the console port. By default, all messages are displayed
  - VTY lines: Syslog messages will be displayed in teh CLI when connected to the device via Telnet/SSH. Disabled by default
  - Buffer: Syslog messages will be saved to RAM. By default all messages are displayed. // cmd: #show logging
  - External server: You can configure teh device to send Syslog messages to an external server.
    - Syslog Messages = UDP port 514
   
- Syslog vs SNMP:
  - Syslog and SNMP are both used for monitoring and troubleshooting of devices. They are complementry, but ther functinalities are diffrent
  - Syslog is used for message logging:
    -  Events that occur within the system are categorized based on facitly/sevierti;y and logged
    -  Used for system management, analysis, and tryoubleshooting
    -  Messages are sent form teh devices to the server. The server can't actively pull info from the devices(like SNMP Get) or modify (SNMP Set)
  - SNMP is used to retrive and organize information about the SNMP managed devices.
    - IP addresses, current interface status, tempreture, CPU usage, etc.
    - SNMP servers can use Get to query the clients and Set to modify variables on teh clients.     





## CMD 
#### DNS CMD
- (config)#ip dns server :
  - configure rotuer to act as a DNS server
- (config)#ip host [hostname] [host_ip_add]:
  - configure a hostname to an ip add
- (config)#ip name-server [ip_add_of_dns_server]:
  - configure as a DNS client && configure a DNS server that the router will query if the requested record isnt in its host table
- (config)#ip domain lookup:
  - to enable router/host to preform DNS queries
- #show hosts:
  - to see dns addresses
 
##### DNS Windows CMD
- ipconfig /all:
  - to see device conection info like ( dns server, ip add , etc ...)
- nslookup [domain_name]:
  - to find ip add of a domain name + see the dns servers
- ipconfig /displaydns:
  - to see dns cache info
- ipconfig /flushdns:
  - to clear dns cache
- ping [ip-add] -n [number_of_pings/packets]:
  - ping a certian number of packets/pings

#### DHCP CMD:


##### DHCP server on router cmd
- #show ip dhcp binding:
  - On a router as a dhcp sever: it shows all the dhcp clients and info  

- (config)#ip dhcp excluded-address [lower_level_IP_add] [upper_level_IP_add] : //ex. ip dhcp exclud 192.168.1.1 192.168.1.10
  - specifys a range of addresses that wont be given to DHCP clients
- (config)#ip dhcp pool [name]:
  - creates a DHCP pool (list of adds avalible to use)./// also enters dhcp config mode
- (dhcp-config)#network [ip_add] [subnet/or prefix leng] :
  - to speciy which addresses are avalible to use
- (dhcp-config)#dns-server [dns_server_ip_add]:
  - to set a dns-server for dhcp clients
- (dhcp-config)#domain-name [domain_name_for_network]:
  - to specify the domin name for network.//ex. domain-name dog -> r1.dog.com
- (dhcp-config)#default-router [ip_add_of_default_gateway]:
  - to set the default gateway for the dhcp clients
- (dhcp-config)#lease [days] [hours] [min]:
  - to set the lease expiration window.
 
##### DHCP realy agent / client agent :
- (config-if)#ip helper-address [ip_add_of_dhcp_server]:
  - on the interface facing the client[OR SVI of access switches[layer2]]... This configures the router as a dhcp relay agent.

- (config-if)#ip address dhcp:
  - on the interface facing the dhcp server... This allows the router to act as a dhcp client.
 
### Syslog Config:

- (config)#logging console [max_level # or name ///ex.6 = 123456] : config logging to the consle line
- (config)#logging monitor [max_level # or name ///ex.6 = 123456] : config logging to the VTY lines
- (config)#logging buffered [size] [max_level # or name ///ex.6 = 123456] : config logging to the buffer
- (config)#logging [ip_add]: config logging to an external server
  - (config)#logging trap [max_level # or name ///ex.6 = 123456] : config max level on the external server


 - (config)#line console [# /// 0]
   - (config-line)#logging synchoronouss : This will cause a new line to be printed if your typeing is interrupted by a message 
