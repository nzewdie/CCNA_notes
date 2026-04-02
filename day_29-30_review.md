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
   

# Day 30: TCP & UDP
- Functions of Layer 4 (Transport Layer):
  - Provides transparent transfer of data between end hosts. (end hosts dont 'worry' about layers 1-3)
  - Provides (or doesn't provide) various services to applications:
    - reliable data transfer
    - error recovery
    - data sequencing
    - flow control
  - Provides Layer 4 addressing (port numbers)
    - identify the Application Layer Protocol
    - Proviedes session multiplexing
      - a session : is an exchange of data between two or more communicationg devices
    - The following ranges have been designated by IANA (Internet Assigned Numbers Authority):
      - Well-known port numbers: 0 - 1023 (ex. 80 = HTTP , 21 = FTP)
      - Reginsterd port numbers: 1024 - 49151
      - Ephemeral/private/dynamic port numbers: 49152 - 65535
- TCP (Transmission Control Protocol):
  - TCP is connection-oriented
    - before actually sending data to the destination host, the two hosts communicate to establish a connection. Once the connection si established, the data exchange begins.
    - to establish connection, TCP uses TCP Three-way Handshake
      - 1.SYN Flag -> 2. Syn flag, ACK Flag sent back <- 3. Ack Flag ->
    - Terminate connetion:
      - 1.FIN flag -> 2. ACK flag <- 3. FIN flag <- 4. ACK flag ->  
  - TCP provieds reliable communication
    - The destination host must acknowledge that it received each TCP segment
    - if a segment isn't acknowledged, it is sent again
      - TCP Retransmission:
        - if end host does not recive an ACK when it was supposed to, it will resend the segment  
  - TCP provides sequencing
    - sequence numbers in the TCP header allow destination hosts to put segments in the correct order even if they arrive out of order.
    - Sequencing/ acknowledgement process:
      - Hosts set a random initial sequence number
      - Forward acknowledgement is used to indicate the sequnece number of the next segment the host expects to recive (ex seq:10 -> seq:50,ack11 -<  seq:11,ack51 -> seq:51,ack12 ...)   
  - TCP provides flow control
    - the destination host can tell the source host to increase/decrease to rate that data is sent
      - Since acknowleging every single segment is inefficnet, the TCP header's Window Size field is used
        - The window size field allows more data to be sent before an acknowledgment is required
        - A 'sliding window' can be used to dynamically adjust how large the window size is.
- UDP (User Datagram Protocol):
  - UDP is not connection-oriented
    - does not esteablish connection before sending data, it just sends it
  - UDP does not provide reliable communicatoin
    - Segments are sent 'best-effort', if a segment is lost it can not be re-transmited
  - UDP does not provide sequencing
    - there is no sequnence number field in the UDP header
  - UDP does not provide flow control
    - there is no 'window size' field
- TCP vs UDP:
  - TCP provides more features than UDP, but at the cost of additonal overhead
  - For applications that require relaible communications (for example downloading a file), TCP is preferred.
  - For applicatoins like real-time voice and video, UDP is preferred.
  - There are some applicaoins that use UDP, but provide reliability etc within the applicaoin itself.
  - Some applications use both TCP & UDP, depending on the situation.
- Port Numbers :
  - TCP:
    - FTP data = 20
    - FTP control = 21
    - SSH = 22
    - TELENET = 23
    - SMTP = 25
    - HTTP = 80
    - POP3 = 110
    - HTTPS = 443
  - UDP:
    - DHCP server = 67
    - DHCP client = 68
    - TFTP = 69
    - SNMP agent = 161
    - SNMP manager = 162
    - Syslog = 514
  - TCP & UDP:
    - DNS (53)    


### CMD
#### Day 29 : FHRP (HSPR)


- #show standby:
  - to see the FHRP config
 
***Make sure to enter [interface vlan [vlan_#] to config HSRP***
- (config-if)#standby version 2:
  - to activate HSRP v2
- (config-if)#standby [group#] ip [ip_address of gateway]
  - to configure the virtual IP
- (config-if)#standby [group#] priority [value]:
  - to configure the priority value. // highest value (defualt 100) -> if priority tie : then highest IP address
- (config-if)#standby [group#] preempt:
  - causes the router to take the role of active router, even if another router already has the role.(If higher priority)      














    
