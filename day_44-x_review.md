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
# Day 45:
- Dynamic NAT
  - In Dynamic NAT, the router dynamically maps inside local addresses to inside global addresses as needed.
  - An ACL is used to identify which traffic should be translated
    - if the source ip is permited by the ACL, the source ip will be translated
    - if the source ip is denied by the ACL, the source ip will not be translated. ( the traffi will not be dropped due to this reason alone)
  - NAT pool is used to define the avalible inside global addresses tha can be used.
  - Although they are dynamically assigned, the mapping are still one-to-one (one inside local ip address per iside global ip address)
  - If there aren't enough inside global ip address avalaible, it is called 'NAT pool exhaustion'
    - the router will drop the packet.
    - Since Dynamic NAT entries will timeout if not used, a host can gain claim an address that was 'lost'
   
  - Dynamic NAT CMD:
    - [Must define inside and outside interfaces] [ check static NAT CMD]
   
    - (config)#access-list [acl_#] permit [ip_add_of_allowd_NAT_translation] [netmask]: create an acl for the ip addresses range that will be translated
   
    - (config)#ip nat pool [pool_name] [ip_add_range_low-end] [ip_add_range_high-end] prefix-length [prefix-length-value] : to define a pool of inside global ip addresses
   
    - (config)#ip nat inside source list [acl#] pool [pool_name] : Config dynamic Nat by mapping the ACL to the pool
 
- PAT (NAT Overload)
  - PAT (AKA NAT overload) translated both the ip address and the port number (if necessary)
  - By using a unique port number for each communicatoin flow, a single public IP address can be used by many diffrent internal hosts( port number are 16 bits = over 65,000 avalible port numbers)
  - The router will keep track of which inside local address is using which inside global address and port.
  - Because many inside hosts can share a single public IP, PAT is very useful for perserving public IP addresses, and it is used in network all over the world.

- PAT CMD:
  - [set the 'ip nat inside' and 'ip nat outside' on thier respected interfaces { in static NAT cmd}]
  - [make the ACL to define which traffic/address are permited to be translated {Dynamic NAT cmd}]
  - [make the nat pool. The prefix length can be broad and does not have to be specifc to the pool addresses. ex. /29 can be represented as /24 {Dyanamic NAT cmd}]
 
  - (config)#ip nat inside source list [acl#] pool [pool_name] overload : Configure PAT by mapping the ACL to the pool and using the overload keyword.
 
  - (config)#ip nat inside source list [acl#] interface [int_id] overload : Configure PAT to use the routers outside interface as the hosts inside global add {instead of making a pool of addresses}   
