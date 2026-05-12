Day 1: 
Exam errors/unconfident answers:
- txLoad vs rxLoad
- 192.168.0.0/16 and 172.16.0.0/12 for RFC 1918 reserved private addresses
- ACL config
- Syslog Sequirty levels
- T3 vs E3 bandwidth t1e1
- OSPF : 2way DRother state meaning
- IP Nat translation config
- AD routers cost/order: static = 1, ospf = ..,
- Type 5 vs 7 vs 9 password type encryption
- WLC gui
  - WPA vs WPA2
  - Auth key managment
- IP arp inspection trust ?

Answers/FYI's:
- When you configure an IPv6 address using eui-64, you usually see two IPv6 addresses on the interface because:
  - You configured a global unicast address
  - The interface automatically creates a link-local address

- In HSRP only one virtual ip address and one virtual mac address is used
- AD Values :
  - Direct = 0 , static =1, EIGRP = 90 , IGRP = 100 , OSPF = 110 , IS-IS = 115 , RIP = 120 , Unuseable route = 255

- Names for static routes config :
  - Directly attached static route: only the exit interface is specified :  ipv6 route destination/prefix-length {exit-interface}
    - in IPv6, you cannot use this with an Ethernet interface
  - Recursive static rotue : only the next hop is specified : IPv6 route destination/prefix-length {next-hop}
  - **Fully specified static route**: Both the exit interface and next hop are specified :  IPv6 route destination/prefix-length {exit-interface [next-hop]}
    - To use Link-local next-hop address, you must use a fully specified static route.

- Privilege levels in Cisco IOS are security levels that control what commands a user is allowed to run on a device like a router or switch.
  - They range from 0 to 15, with higher numbers giving more control.
  - level 1 = user exec mode [ router>]
  - level 15 = enable mode [router# ]
  - level 2-14 = custom sequrty level mode
    - To set a password with a security level : enable secret/password {security level [level]} {[encryption_level //ex. 0 5 or 7]} password
 
- An ipv6 address has only 8 hextets (could be less if there is a " :: " )

- 
