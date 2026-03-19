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
  - on the interface facing the client... This configures the router as a dhcp agent.

- (config-if)#ip address dhcp:
  - on the interface facing the dhcp server... This allows the router to act as a dhcp client.  
 
