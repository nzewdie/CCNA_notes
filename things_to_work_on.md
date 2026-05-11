# topics missed + need review
- OSI model
- DAI (dynamic arp inspection)
- IPv6 mulitcast, global cast
- routing protocol diffrences
  - OSPF
  - Link state ? 
- TCP/UDP port numbers
- Attack types
  - Smurfing?
  - Ping of death?
  - rerouting ?
- RADIUS
- Syslog
- IPv4 Header
  - DSCP
- CABLES
- VPN
  - Site-to-site vpn
- Wired network Design
  - WLC & WLP
- PVST
- SNMP vs Netconf
- Authentication mode
- QoS
  - Policing vs
- Cisco IOS
- Root Bridge
- SSH Pasword 
- How to enable ssh server on a switch/router? genrate rsa keys ? using domain name ?
- DMZ
- PAT vs NAT



### During mega lab or Test

- for enable secret on a router ... type 5 hashing vs type 9
  - Algorithm: Type 5 uses salted MD5 (\(1,000\) iterations), while Type 9 uses scrypt. Type 9 is more secure
  - Type 5 can be enabled on both routers and any switches
    - cmd: enable secret [line] 
  - Type 9 can only be used on layer 3 switches (or modern devices)
    - cmd: enable algorithm-type scrypt secret [line] 
- entering line console config
- syncrons logging ??
  - Google result : the logging synchronous command in Cisco IOS prevents unsolicited console messages (like interface status changes or debug output) from interrupting the command you are currently typing. It forces these messages to appear on a new line, allowing you to finish typing without having your command broken up
- LWAP : Flexmode vs local mode.
- SVI and Inter-VLAN routing
- FHRP -> HSRP
- Rapid stp vs stp
- floating static routes
- CAM table
- IP ARP inspections
- OSPF unequal(or equal) cost load balancing
- CIDR ?
- MIB?
- LLDP


### Notes/hints/tips
- "show cdp neighbors" to identify connected devices on specific interfaces.
- 'untagged vlan' = make it native vlan. {{ex untagged management(99) vlan = native vlan 99
-  google : The no switchport command is necessary for Layer 3 (L3) EtherChannel because it converts physical switch ports from Layer 2 (switching/VLANs) to Layer 3 (routing/IP) mode. By default, switch ports are Layer 2; this command allows the resulting Port-Channel interface to act as a single routed interface with an IP address.
-  ***Dont forget to do the no SW command before applying ip add to a layer 3 switch port***
-  On layer 3 switches, you can create a virtual interface for each VLAN, and assign an IP address to those interfaces.
-  If using HSRP switches, if using OSPF, use the vlan int ip (not the shared VIP)
-  "show int status" shows which ports are connected and using what swichport mode
-  router interfaces are disabled by default, unlike switches
-  "do show ip int bri | exclude un" to filter only int that are up (not unassigned)
-  when assigning a network in ospf make sure to use "0.0.0.0" as the wildcard mask
-  next-hop address (also for a default route) must be the ip add of the device/interface on the "outside" device. if R1 is connected to the internet and is acting as an OSPF ASBR, the default route must be the ip add of the interface connected to r1 (not r1's interface IP)
-  for OSPF instead of doing 192.168.2.4 0.0.0.0 (for a 192.168.2.4 /30) , you can do 192.168.2.0(net add) 0.0.0.3 (true wildcard)
-  try "show run | section line " cmd







