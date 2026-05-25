# During exam : topics missed / questins not known
- What is LLDP?

## Post Exam Reviw:
- When doing subnetting for IPv6 make sure to break up the hexidecimal into 4 bits each hex bit.
  - EX. IPv6 add 2001:db8:B::0/126 : first subnet  2001:db8:B::0/126 second subnet =
    - Last octet (::0000) since /126 ... /126 means last 2 bits .... last 2 bits means :: 0 0 0 [0] since each hex is 4 bits
      - so. 0 0 0 0 = 1 hex wich = 4 bits.... so 2 bits would mean 0 0 | 0 0... so next subnet = 0 1 | 0 0 = ::4 . ==  2001:db8:B::4/126

- IPv6 default route address = ::/0
- ***unless specificy specified to use interface for routing, use the actual IPv4 / v6 address***
- When configuring IP helper address or other routes, make sure to use the ip add of the interface connected to the device you are configuring
  - ex. if RouterA is configuering an IP Helper-address use the ip add of the interface who is the DHCP server [RouterB] for example.

- Spanning-tree root guard = prevents new switch from being elected root. prevents the election of the root bridge to be outside the LAN.

- CRUD & HTTP methods:
  - <img width="295" height="156" alt="Screenshot 2026-05-24 at 8 31 27 AM" src="https://github.com/user-attachments/assets/a95033a5-f741-46d8-a994-e93e30dd9ea1" />

- <img width="396" height="132" alt="Screenshot 2026-05-24 at 8 49 54 AM" src="https://github.com/user-attachments/assets/7f6fc4a3-2ee4-4694-bf90-f84416df25ad" />

- FTP uses TCP ports 20 and 21
  - TFTP uses UDP port 69

- FE80::/10 is not routable because it is a link-local unicast address.

- FHRP Mac Addresses:
  - <img width="661" height="237" alt="Screenshot 2026-05-24 at 8 47 27 AM" src="https://github.com/user-attachments/assets/f626996c-98a0-458b-91d0-e5ea10d404c8" />

- Passwords :
  - <img width="660" height="461" alt="Screenshot 2026-05-24 at 8 52 17 AM" src="https://github.com/user-attachments/assets/5345c934-abba-410c-bd01-4c8e1ba8f622" />

- NGFW & NGIPS ( Firewalls and network security)
  - NGFW (Next Generation Firewall) inspects not only layer 3 and 4, but also layer 7 ( the application layer).
  - NGIPS (Next Generation Intrusion Prevention System) inspects the internal network. It blocks traffic based on applications and user behavior.

- 


  
 
 
