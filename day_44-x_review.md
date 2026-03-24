# Day 44/45 NAT (Network Address Translation)
## Day 44:
- Private IPv4 Addresses (RFC 1918)
  - IPv4 private address ranges:
    - 10.0.0.0/8
    - 172.16.0.0/12 (172.16.0.0 to 172.31.255.255)
    - 192.168.0.0/16
  - Private IP address cannot be used over the internet.
    - If a rotuer recives packets from a private IP outside of network, it will drop it (without nat)
- NAT (Network Address Translation)
  - NAT is used to modify the source and/or destination ip address of packets.
  - it is mainly used to allow hosts with private ip address tko communicate with other hosts over the internet
 
  - Static NAT
    - Static nat involves statically configurint ***one-to-one*** mapping of private ip address to public ip addresss
    - An inside local IP address(ip add configured on the host) is mapped to an inside global ip address(ip add of host after NAT)
    - Static NAT allows devices with private ip address to communicate over the internet. However, because it requries a one-to-one ip address mapping, it doesnt help preserve ip addresses.
   
  - Static NAT CMD
    - (config-if)#ip nat inside : defines the 'inside' interface. The interface connected to the hosts/switches in the INTERNAL network.
    - (config-if)#ip nat outside: defines the 'outside' interface. The interface connectedt to the 'internet'/ External network.
   
    - (config)#ip nat inside source static [private-ip] [public_ip] : configure the one-to-one ip address mapping.
   
    - #show ip nat translations: to see nat translations
    - #show ip nat statistics: shows # of translatiosn, outside/inside interfaces ...etc.
   
    - #clear ip nat * : to clear dynamic entries not static entries 
