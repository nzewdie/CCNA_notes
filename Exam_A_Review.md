Exam A: 
Exam errors/unconfident answers:
- txLoad vs rxLoad vs reliablity 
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

- Switchport trunk enacapsulation... isl = cisco devices , dot1q = ieee standard ( all devices)

- FHRP :
  - HSRP : Cisco proprietary + elects 1 active and 1 standby router
  - VRRP : Industry standard + elects 1 master and 1 backup router /// Preeemptive enabled by default
  - GLBP : Cisco propriertary + Multiple routers in same subnet, 1 active virtual gateway(AVG) and up to 4 active virtual forwarders (AVF)

- To enable SSH on VTY (virtual terminal lines) :
  - config hostname
  - config domain-name
  - crypto key generate rsa
  - transport input ssh

- in the "#show interface" output the following show:
  - reliablity: how helthy is the link, measueres error-free packets vs total frame. Good output = 255/255
  - txload(transmit load): how much of avalible bandwidth is being used for outgoing traffic . Good output= low ( around 1/255)
  - rxload(recive load): how much of avalible bandwidth is being used for incoming traffic . Good output= low ( around 1/255)

- (config)#cdp run = enable cdp gloably /// (config)#no cdp run = disable cdp globaly

- RFC 1918 Gloaball unique range :
  - 10.0.0.0 /8
  - 172.16.0.0 /12
  - 192.168.0.0 /16

- Cisco severity levels:
- "Every  Alley  Cat  Eats When  Nobody's inside Dunkin"
  - 0 : emergency
  - 1 : alert
  - 2 : critical
  - 3 : error
  - 4 : warning
  - 5 : notification
  - 6 : information
  - 7 : debugging

- Conection bandwidth ranking:
  - 1)t3 (us/jap) 45mbps , 2)e3 (europe + rest) 34mbps, 3)e1 (euro/rest) 2mbps, 4)t1(us/jap) 1.5mbps  


- 802.11 (Wireless LAN) Frame Format:
  - Frame control(2 bytes): provides information such as the message type and subtype
  - Duration/ID(2 bytes): Depending on the message type, this field can indicate:
    - the time (in microseconds) the channel will be dedicated for transmissoin of the frame.
    - and identifier for the associaion (connection)
  - Addresses(6 bytes each): Up to four address can be present in an 802.11 frame.
     - Destination Address (DA): Final recipient of the frame
     - Source Address (SA): Original sender of the frame
     - Receiver Address (RA): Immediate recipient of the frame
     - Transmitter Address (TA): immediate sender of the frame
   - Sequence Control(2 Bytes): Used to reassemble fragments and eliminate duplicate frames
   - QoS Control(2 bytes): Used in QoS to prioritize certain traffic
   - HT (High Throughput)(4 bytes) Conrol: Added in 802.11n to enable High Throughput operations
   - FCS(Frame check sequecne)(4bytes) same as ethernet frame, used to check for errors.

 - SNMP actions
   - SNMPv1 actions 
     - initiated by manager:
       - Get
       - GetNext
       - Set
     - Initeated by agent(device being managed):
       - Response
       - Trap ( basicly an alert of an event) ie. interface went down
   - SNMPv2c actions are same os v1 but added:
     -  GetBulk : recive large data all at once and not one line at a time
     -  INform: simer to set, but this requires manger to send an acknolegment 
      

- How Data Flows (The CAPWAP Connection)
  1. A wireless client sends data into the airwaves.
  
  2. The Access Point (AP) encapsulates this wireless data inside a:
     - **CAPWAP** (Control and Provisioning of Wireless Access Points) tunnel
  
  3. The AP routes the CAPWAP packet across the wired network directly to:
     - The WLC's Management IP address
  
  4. The Wireless LAN Controller (WLC):
     - Terminates the CAPWAP tunnel
     - Strips the encapsulation
     - Drops the raw data payload directly into the designated Dynamic Interface
    
       - Dynamic Interfaces are used for client data  + are user-defined/made
  
  5. The data exits the WLC's physical port into the network switch:
     - Tagged with the correct wired VLAN ID


- Password encryption ( type 0,5,7,9): [0 = least secure, 7 ,5,9 = most secure and will overide/perfer over all others]
  - Type 0 : plain text :: username admin password cisco123
  - Type 7 : global type 0 encryption :: service password-encryption /// username admin passowrd 7 cisco123
  - Type 5 : MD5 hashing :: username admin secret cisco123
  - Type 9 : scrypt hashing algorithm :: enable algorithm-type scrypt secret cisco123
 
- To connect to WLC remotely over the internet.
  - HTTPS: yo must config the following : config network secureweb enable/disable ( usally enabled by default)
  - HTTP : config network webmode enable/disable  ( usually disabled by default) 
  -
  - Switchport port-security violation [protect/restrit/shutdown] : to config the consiequnce of too many address learned on a switchport
    - <img width="535" height="159" alt="Screenshot 2026-05-13 at 6 09 43 PM" src="https://github.com/user-attachments/assets/36d61fa7-9cd1-4682-81f9-bfa6851cbcda" />


- LACP vs PAGP:
  - LACP = Active and Passive
  - PAGP = Desireable and auto
  - ON = On and the other ports must be on aswell not desirable or active 

- OSPF :
  - To set OSPF priorty 255, it must be placed on the interface facing the other routerers in the ospf proceses (away for the end devices)
  - to set network address for OSPF use network id ( not ip add) and the exact wildcard mask
    - ex. 192.168.1.1 255.255.255.248 ->  192.168.1.0 0.0.0.7 area 0  


--------------------

# Exam A pt2.
- LLDP interface can be configured to transmit and/or recive LLDP messages

- Switchport Voice Vlan Modes:
  - sw voice vlan [vlan_id]: voice traffic will go go thorugh the vlan_id
  - sw voice vlan dot1p : Used if you want your voice traffic to use a specific Layer 2 priority speed boost (Class of Service), but you want it to remain on the standard Data VLAN (VLAN 0 mapping).
  - sw voice vlan untagged: Forces both voice and data traffic to flow withouth tagging. no recommended due to lack of sequrity 

- Best practice when expanding an existing 802.11 wireless network:
  - Use the same SSID for the APs, but use unique non overlapping channels
    - to avoid collisions
---
- Wireless AP Architectures
  - Autonomous
    - Decentralized architecture
    - Independent "Fat" APs
    - Manual per-device configuration
    - Poor scalability
  - Lightweight
    - Centralized physical WLC
    - Split-MAC architecture
    - Uses CAPWAP tunnels
    - Highly scalable
  - Cloud-Based
    - Distributed APs managed by a cloud server
    - Control plane hosted in the cloud
    - Data traffic stays local
    Example
    - Cisco Meraki
  - Embedded
    - Software controller running inside:
      - An access switch **or**
      - A master AP
    - No separate WLC hardware required
    Example
    - Cisco EWC (Embedded Wireless Controller)
  ---

- EIGRP is the only routing protocol that allows for unequal-cost load balancing
  - OSPF and RIP only support equal-cost load balancing. 

### Repeated:
- How ospf router id's are determined:
  - First, if Manulay configured
  - second, the highest active loopback address
  - third, the highest active physical ip address on interface

- IPv4/IPv6 ACL config:
  - IPv4 :
    - Appliy acl to console = "access-class"
    - Apply ACL to interface = "ip access-group"
  - IPv6 :
    - Apply acl to conosle = "IPv6 access-class"
    - Apply ACL to interface = "Ipv6 traffic-filter"

- 802.11 (Wireless LAN) Frame Format:
  - ***Frame control(2 bytes): provides information such as the message type and subtype***
  - Duration/ID(2 bytes): Depending on the message type, this field can indicate:
    - the time (in microseconds) the channel will be dedicated for transmissoin of the frame.
    - and identifier for the associaion (connection)
# Exam A pt3.
- Spanning Tree Port Roles
  - Root Port (RP): The single port on a non-root switch with the lowest cumulative path cost to reach the Root Bridge; remains in a Forwarding state.
  
  - Designated Port (DP): The port on a network segment closest to the Root Bridge; selected to forward traffic for that specific link.

  - Alternate Port (AP): A blocked backup port on a non-root switch that prevents loops while standing by to forward traffic if the primary path fails.
