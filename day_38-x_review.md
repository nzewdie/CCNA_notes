# Day 38 DNS
- DNS is used to resolve human-readable names (google.com) to IP addresses.
- DNS server(s) your device uses can be manually configured or learned via DHCP.
- In most cases the routers in the LAN dont act as a DNS server or client, they just simply forward the packets
  - however, a cisco router can be configured as a DNS server and/or DNS client. This is rare. 
- DNS record types:
  - DNS 'A' record = Used to map names to IPv4 addressess
  - DNS 'AAAA' record = Used to map names to IPv6 addresses
- Standard DNS quires/responses typically use UDP. TCP is used for DNS messages greater than 512 bytes.
- Devices will save the DNS server's responses to a local DNS cache. This way they dont have to query the server every time they want a destinaiton.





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


 
