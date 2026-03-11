# Day 29: First Hop Redundancy Protocols
- A first hop redundancy protocol(FHRP) is a computer networking protocol which is designed to ***protect the default gateway used on a subnetwork by allowing two or more routers to provide backup for that address***
  - If the acive router fails, the backup router will take over the address, usually within a few seconds
  - The two routres will share a VIP(Virtual ip), and the hosts will use the VIP as there default gateway
  - The two routers will discuss who is the active routers and the standby router by using muliticast 'hello' messages.
    - when the active router fails, the standby router becomes active and sends out a gratuitous ARP:
      - Gratuitios ARP: ARP replies sent without being requested(no arp request), and also the frames are broadcast to FFFF.FFFF.FFFF
  - FHRP are 'non-preemptive' by default. The current ative router will not automatically give up its role, even if the former active router returns.
  - SUMMARY:
    - A virtual IP is configured on the two routers , and a virtual MAC is generated for the virtual IP
    - An active router and a stndby router are elected
    - End hosts in the network are configured to use the viertual IP as their default gateway
    - The active router replies to ARP reques using the virtual MAC address, so traffic destined for other networks will be sent to it.
    - If the active router fails, the standby becomes the next active router. The new active router will send gratuitous ARP messages so that switches will update their MAC addrss tabels. it now funcionts as the default gateway
    - if the old active routers comes back online, by default it wont take back its role as the active router. it will become the standby router
      - you can configure 'preemption', so that the old active router does take back its old role
  - Three major FHRP:
    - HSRP (Hotel Standby Router Protocol):
      - Cisco proprietary
      - an active and standby router are elected.
      - There are two verisons: V1, and V2(v2 addes IPv6 support)
      - Multicast IPv4 address: v1 = 224.0.0.2
                                v2 = 224.0.0.102
      - Virtual MAC address v1 = 0000.0c07.ac[xx] (xx = HSRP group number)
                            v2 = 0000.0c9f.f[xxx] (xxx = HSRP group number)
      - In a situation with multiple subnets/VLANs, you can configure a diffrent active router in each subnet/VLAN to load balance.
    - VRRP (Virtual Router Redundancy Protocol):
      - open standard
      - a master and backup router are elected
      - multicast IPv4 address : 224.0.0.18
      - Virtual MAC address : 0000.5e00.01[xx] (xx = VRRP group number)
      - In a situation with multiple subnets/VLANs, you can configure a diffrent active router in each subnet/VLAN to load balance.
    - GLBP (Gateway Load Balancing Protocol):
      - cisco proprietary
      - Load balancing among multiple routers ***within a single subnet***
      - an AVG (Active Virtual Gateway) is elected
      - up to foure AVFs (Active Virtual Forwareders) are assigned by the AVG (the AVG itself can be an AVF, too)
      - each AVF actis as the default gateway for a porttion of the hosts in the subnet.
      - multicast IPV4 address: 224.0.0.102
      - Virtual MAC address: 0000.b400.xxyy (xx = GLBP group number, YY = AVF number)
   



    ### CMD
    #### Day 29 : FHRP (HSPR)
    - #show standby:
      - to see the FHRP config 
    - (config-if)#standby version 2:
      - to activate HSRP v2
    - (config-if)#standby [group#] ip [ip_address of gateway]
      - to configure the virtual IP
    - (config-if)#standby [group#] priority [value]:
      - to configure the priority value. // highest value (defualt 100) -> if priority tie : then highest IP address
    - (config-if)#standby [group#] preempt:
      - causes the router to take the role of active router, even if another router already has the role.(If higher priority)      














    
