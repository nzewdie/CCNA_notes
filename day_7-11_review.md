# Day 7 & 8 : IPv4 Addressing (pt.1 & 2)
  - Layer 3: Network Layer
  - IP address are 32 bits(4 bytes)
  - Binary is base 2
  - Each 8 bits ( xxx.xxx.xxx.xxx = 4 octets) = 1 octet
  - IPv4 Address Classes
    -  Class : First Octet : Numeric range : Netmask : Prefix length
      - A : 0xxxxxxx : 0-127 (ie. 0.0.0.0 -> 127.255.255.225) : 255.0.0.0 : /8 (basicly only 126) -> (127 is a Loopback address) (0 is also reserved) // Less networks but more addresses per network
      - B : 10xxxxxx : 128-191 : 255.255.0.0 : /16
      - C : 110xxxxx : 192-223 :  255.255.255.0 : /24 -> Multicast Address /// More netwokrs but less address per network
      - D : 1111xxxx : 240-255 -> reserved ( Experemental)
  - Lopback Address
     - 127.0.0.0/8
     - Used to test the "network stack"( think OSI, TCP/IP model) on the local device
  - Unusable Addresses
     - Network address: Host porttion all "0"s: ex =  192.168.1.0/24   ->  192.168.1.0 can not be used /// also  192.168.0.0/16  192.168.0.0 can not be used 
     - Broadcast Adderes: Host portion all "1"s: ex  192.168.1.0/24 - >  192.168.1.255 can not be used /// also 192.168.0.0/16  192.168.255.255 can not be used
     - Maximum number of usable host formula : **(2^n) - 2** ( n= number of host bits)
 - Router interfaces are in an administratively disabled state(on CLI it shows " administrivley down " for status) by default (Shutdown command applied by default)
   - Switches will **not** be "administivley down" by default. If nothing is connected it will just be down, but if something is connected it will show up even without the "no shutdown" command.  
    
## CLI cmds IPv4 addressing
   - #Show ip interface brief
     - shows the interfaces and the ip-addresses attached to them.
     - status column:  represent Layer 1 status = such as interfaces shutdown, cable attached
     - protocol column: represetns layer 2 status = such as is the ethernet working properly
   - To configure interface: R1(config-if)# 
     - cmd =  (config)#interface [interface ]   /// ex R1(config)# interface gigabitehernet 0/0
   - To set ip address :
     - cmd =  (config-if)#ip address [ip address] [subnet] // ex R1(config-if)#ip address 10.255.255.254 255.0.0.0
   - To enable interface :
     - cmd = (config-if)#no shutdown
   - To see inferface's details
     - #show interfaces [interface_id] {optional}
       - **Shows errors**  
     - #show interfaces descripton
   - To set description :
     - cmd = (config-if)#descriton [descrtiopion]


# Day 9 : Switch Interfaces
  - For security you should administively shutdown any interfaces that are not being used.
  - full/half duplex
    - half : the devive can not send and receive data at the same time. if it is receive a frame, it must wait to send a frame
      - devices attached to a hub 
    - full: the device can send and recive data at the same time. no wait time.
      - Devices attached to a switch 
  - LAN Hubs (**Layer 1**) Half dupex
    - simmilar to switches but is much simpler and is basicly a **repeater**
    - it will broadcast anything it recives.
    - suseptive to collison
      - when 2 host try to send out frames at same time and they collide with eachother. neither will get to desired target.
      - any devices connected to hub (and hub) are in a colliosn domain
    - CSMA/CD (Carrier Sense Multiple Access with Collision Detection)
      - Created to deal with collisoin
      - How it works:
        - before sending frames, Devices "listen" to the collion domain until they detect that no other device is sending anything
        - If a collision does occur, the device send a jamming signal to inform other devices that collion occured
        - Each device then waits a **random** period of time before sending frames again
        - Then repeat
  - Speed and Duplex autonegotiation
    - For best connection both the switch and connected devices should have autonegotittion active. 
    -  interfaces that can run at diffrent speeds have deafult speed auto and dupelex auto
    -  interfaces 'advertise' to negiboring device(end hosts usualy) and they negortiate the best speed and duplex setting
    -  if the device connected to switch does not have autonegotiation
      - Speed: the switch will try to sense the speed that other device is operating at. If it can not sense speed it will use the slower supported speed
      - Duplex: if speed is 10 or 100 Mpbs = half duplex.  if speed is 1000 Mbps or greater = full duplex
        - even if device has manualy set duplex. If they do not match it will cause a collision
  - Interface errors
    - Runts: Frames that are smaller than min frame size (64 bytes)
    - Giants: Frames that are larger than the maximum frame size(1518 bytes)
    - CRC: Frames that failed the CRC check( in the Ehternet FCS trailer)
    - Frame: Frames that have an incorrect format( due to an error)
    - input Errors: Total of Various couters, such as the above 4
    - Output errors: frames that switch tried to send, but failed due to an error.  
       
## CLI CMDS for switches
  - #show interfaces status
    - Displays port, name(descritption), status(connected vs not connected vs disabled[administrativly down]) , vlan, duplex[a-full vs half vs auto(default)], speed [a-[Mbps] vs auto[defualt], type.
  - #show interface
  - (config-if)#speed [speed Mbps]   // "auto" to enable auto speed conf
    - to configure speed of interface
  - (config-if)#duplex [full / half/ auto]
    - to configure duplex of intreface
  - (config-if)#interface range [first interface] - [last interface #] //// ex :  SW1(config-if)#interface range f0/5 - 12 //// also for non-consecutive:  SW1(config-if)#interface range f0/5 - 6, f0/9 -12 
    - to configure mulitiple interfaces at once.
   
# Day 10 IPv4 Header
  - Version Field **4 bits**
    - identifies the version of IP used
      - IPv4 = 4 (0100)
      - IPv6 = 6 (0110)
  - Internet Header Length (IHL) **4bits**
    - Due to the option filed vareing in size, the IHL is neccesassy to indicatre the total length
      - Options feild is rarily used
    - Identifies the length of the header in 4-byte increments
      - value of 5 = 5 * 4-bytes = 20 bytes
    - min value is 5 (20 bytes) [empty options feild]
    - Max value is 15 ( 60 bytes)  [max value becase "1 1 1 1" = 15 in binary]
  - Differentiated services code point (DSCP) Feild **6 bits**
    -  usesd for Qos (Quality of service)
    -  used to prioritize delay-sensitive data (streaming voice, video, etc).
      - used to identify which traffic should be prioritized
  - Explicit Congestoin Notificatoin (ECN) field **2 bits**
    - Provides end to end notification of network congestion without dropping packets.
    - optional feature that requires both endpoints and the infrastructure to support it
  - Total Length feild **16 bits**
    - indicates the total length of the packet ( L3 header + L4 segment)
    - Mesured in bytes
    - Min value of 20 (= IPv4 header with no encapsulated data)
    - Maximum value of 65,535( maximum 16-bit value = 16 '1's)
  - Identificatoin field **16 bits**
    - if a packet is fragmented due to being too large, this field is used to identify which packet the fragment belongs to.
    - all fragemtns of the same pakcet will have thier own IPv4 header with the same value in this feild
      - packets are fragmented if larger than the MTU ( Maximum Transmission Unit) [usualy 1500 bytes = maximum size of an Ethernet frame]
      - fragments are reassembled by the receiving host
  - Flags field **3 bits**
    - used to control/identify fragements
    - Bit 0: Reserved, always set to 0
    - Bit 1: Don't Fragment(DF bit), used to indicate a packet that should not be fragmented
    - Bit 2: More fragemtns(MF bit), set to 1 if there are more fragements in the packet, set to 0 for the last fragement
      - unfragemtned packets will always have their MF bit set to 0
  - Fragment Offset field **13 bits**
    - Used to indicate the position of the fragment within the original, unfragmented Ip packet
    - Allows fragemented packetes to be reassembled even if the fragemntns arrive out of order.
  - Time to Live field **8 bits**
    - A router will drop a packet with a TTL of 0
    - Recommended default TTL is 64 
    - Used to prevent infinite loops
    - In practice, indicates a 'hop count': each time the packet arrives at a router, the router decreses the TTl by 1
      - originally designed to indicate the packet's maximum lifetime in seconds
  - Protocol field **8 bits**
    - indicates the protocol of the encapsulated L4PDU
      - TCP = value of 6
      - UDP = 17
      - ICMP = 1
      - OSPF(dynamic routing) 89
  - Header Checksum Field **16 bits**
    - a calculated checksum used to check for error **only in the IPv4 header**
      - Ip relies on the encapsulated protocol to detect errors in the encapsulated data
      - Both TCP and UDP have thier own checksum fields to detect erros in teh encapsulated data 
    - when a router receives a packet, it calculates the checksum of the header and compares it to the one in this feild.
      - if they dont match, router drops packet
  - Source/Destinaion IP address fields **32 bits each [64 bits total]**
    - Source IP address = IPv4 address of the sender of the packet
    - Destination IP address = IPv4 address of teh intended recived of the packet
  - Optoins fields **0-320 bits**
    - Rarely used
    - if the IHL is greater than 5, it means that an options is present     

# Day 11 : Routing Fundamentals

- Routing : is the proccess that routers use to determine the4 path that IP packetes should take over a netwok to reach their destinianion
  - routers store routes to all known destination in a routing table and use the table to find the best route
- Routing methods
  - Dynamic Routing: routers use dynamic routing protoclols (ie. OSPF) to share routing info with each other automaticly and build thier routing tables
  - Static Routing: A netowk engineer/ admin manually configures routes on the router
- Route:
  - A route tells the router : to send a pakcet to destinision x, yous should send the packet ot next-hop(the next router in teh path) Y.
    - if the destination is directly conneceted to the router send, directly (Connected route)
    - if the destinaion is the routers own IP, recive the packet. (Local route)
- Routing table:
   - When you configure an IP address on an interface and enablke it with no shutdown, 2 routes( per interface) will automaticllay be added to the routing table:
     - Local and connected routes ( These are not dynamic or static routes; They are automaitic routes when interface is configured)
- Route selection is based on the most specific matching route
    -  ex. 192.168.1.1 -> 192.168.1.1/32 not 192.168.1.0/24
- Routeres never flood packets like switches, they will just drop if they dont have a route that matches.
- Default Gateway :
  -  To send pakcets to a destination outside of thier local network, they(end hosts) must send the packets to their default gateway
  -  a router in the home is usually the defualt gateway
- default route:
   -  it is a route to 0.0.0.0/0 = basicly all addressess / least specific route possible
   -  often used to direct trafic to the internet.
   

### CMD :
- #show ip route : to view routing table
   -  Codes:
      - L - Local : A route to the actual IP address configured on the interface. **(with a /32 netmast)**
        - Usually means the router will recive the packet for itself 
      - C - Connected : a route to the netwok that the interface is connected to ( with the actual netmask configured on the interface)
        - basicly just what network it is connected to. Network part of an ip address ( 192.168.1.1 /24) = 192.168.1.0/24
        - Means the router will not keep the packet for iteself, rather forward it through the interface
      - S - Static : A route created by manual input
      - S* - canidate default: defulat route to internet
- (config)# ip route [ip address] [netmask] [next-hop]
  - Used to set up an static route
  - ex. R1(config)# ip route 192.168.4.0 255.255.255.0 192.168.13.3 -> sets the route for 192.168.4.0 to fist go through 192.168.13.3
- (config)# ip route [ip-address] [netmask] [exit interface] { [next hop] optional}
   - static route configureation with exit-interface
- (config)# ip route 0.0.0.0 0.0.0.0 [default route gateway]
   - to configure the default route to internet
   - ex. R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.2








         
















    




