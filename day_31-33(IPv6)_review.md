# Day 31/32/33 : IPv6

### Day 31
- Hexadecimal Review
  - Binary Prefix = 0b , Decimal prefix = 0d, Hexadecimal prefix = 0x
  - Each hexadicimal digit = 4 binary bits (ex. 15 = 1111 = F) ***Hexadecimal is capital letters***
    - ***practice***
      - 0b11011011 = 0x?
      - First split it into groups of 4 binary bits : 0b11011011 -> 0b1101  & 0b1011
      - Then convert the groups to decimal : -> 0b1101 = 0d13  &  0b1011 = 0d11
      - Then convet to hexadecmial : 0d13 -> 0xD  & 0d11 -> 0xB
      - so .. 0b11011011 = 0xDB
- Why IPv6?
  - There simply arent enogh IPv4 address avalible
  - 2^32(bits) IPv4 addresses are not enough for the modern internet
 

- IPV6 :
  - An IPv6 address is 128 bits.
  - Every additional bit doubles the number of possible addresses
  - an IPv6 address has 8(16bit) quartets divided by (:)
    - ex. 2001:0db8:0a0b:12f0:0000:0000:0000:0001 /64 ***subnets are writen in '/' not subnet address***
  - Shortening (abbreviating) IPv6 address:
    - Leading 0s can be removed:
      - 2001:0db8:85a3:0000:0000:8a2e:0370:7334  -> 2001:db8:85a3:0:0:8a2e:370:7334
    - Consecutive quartets of all 0s can be replaced with a double colon (::)
      - 2001:0db8:85a3:0000:0000:8a2e:0370:7334 -> 2001:0db8:85a3::8a2e:0370:7334
      - Consecutive quartets of 0s can only be abbreviated once in an IPv6 address
    - So if you combine : 2001:0db8:85a3:0000:0000:8a2e:0370:7334 -> 2001:db8:85a3::8a2e:370:7334
  - Finding the IPv6 prefix(global unicast addresses)
    - Info
      - typically, an enterprise requesting IPv6 addresses form their ISP will recive a /48 block.
      - Typacally, IPv6 subnets use a /64 prefix length
      - That means an enterprse has 16 bits to use to make subnets.
      - The remaining 64 bits can be used for hosts.
    - Practice finding IPv6 addresses:
      - 300D:00F2:0B34:2100:0000:0000:1200:0001 /56
        - Since each hexidecimal charicter is 4 bits, each quartet has 16 bits. so you can count by quartets and charicters if prefix is a multiple of 4.
        - 300D:00F2:0B34:2100:0000:0000:1200:0001 /56 ->  300D = (16 bits) :00F2 = (32):0B34 = (48) :2 = (52 :since 4 bits) 1 = (56) 00:0000:0000:1200:0001 /56
          - so  300D:00F2:0B34:2100:0000:0000:1200:0001 /56 -> [300D:00F2:0B34:2100] = network portion:[0000:0000:0000:0000] = host portion /56 -> abrev. 300D:00F2:0B34:2100:: /56
      - 2001:0DB8:8B00:0001:FB89:017B:0020:0011 /93
        - Since 93 is not a prefix of 4, you would have to change the 'last' hex char to binary, then sepreate the network bit and host bits.
        - [2001:0DB8:8B00:0001:FB89] = /80 :[017] = /92 B:0020:0011 /93 .. the B (0xB) -> 0d11 -> 0b1011 , so the /93 means take 1 bit since we have /92 already. 0b1011 -> 0b100 -> 0x8
          - so to put it all together  [2001:0DB8:8B00:0001:FB89] = /80 :[017] = /92 ///B -> 8 :0020:0011 /93 - > 2001:0DB8:8B00:0001:FB89:0178:: /93
   

## Day 32 :
- EUI-64:
  - EUI stands for Extended Unique Identifier
  - (Modified) EUI-64 is a method of converting a MAC address (48 bits) into a 64-bit interface identifier.
  - This interface identifier can then become the 'host portion' of a /64 IPv6 address
  - how to convert the MAC address:
    - Divide the MAC address
      - ex. 1234 5678 90AB -> 1234 56  |  78 90AB
    - Insert FFFE in the middle
      - ex. 1234 56   78 90AB  ->  1234 56FF FE78 90AB
    - invert the 7th bit (from 1 -> 0 or 0 -> 1)
      - 7th bit is in the second hexadecimal . 1[2]34 56FF FE78 90AB
      - so 0x2 = 0b0010 ... and if we invert the 7th bit 00[1]0 -> 00[0]0 ... so 0b0000 -> 0x0 
        -  final result = 1034 56FF FE78 90AB
  - Basically it allows for an easy way to automaticaly and uniquly assign ipv6 addressess. So that seing the IPv6 address of a devices indicatees immediatly what hte mac address is...

- IPv6 address types:
  - Global unicast addresses:
    - global unicast IPv6 addresses are public addresses which can be used over the internet
    - Must register to use them. Because they are public addresses, it is expected that they are globally unique.
    - All addresses which aren't reserved for other purposes. Originaly defined as the 2000::/3 block
    - ***global routing prefix is the first 48 bits**** 
  - Unique local Addresses:
    - unique local IPv6 address are private address which cannont be used over the internet
    - You do not need to register to use them, since ethey cant be routed over the internet.
    - uses the address block FD00::/7
    - the global id should be unique so that addresses don't overlap when companies merge
    - ***if FD is the first 2 char then the remaing 40 bits is the global id****
  - Link-Local Addresses:
    - Link-local ipv6 addresses are automatically generated on ipv6-enabled interfaces
    - uses the address block FE80::/10 , but standard is FE80::/16
    - the interface ID is genrated using EUI-64 rules
    - Link-local means that the addresses are used for communication within a single link(subnet).
      - routers will not route packets with a link-local destination ipv6 address
    - Common uses of link-local addresses:
      - routing protocol peerings (OSPFv3 uses it)
      - next-hop addresses for static routes
      - Neighbor Discorvery Protocol (NDP, ipv6 version of ARP)
  - Multicast addresses:
    - IPv6 uses range FF00::/8 for multicast
    - since IPv6 doesnt use broadcast, it will use multicast instead.
    - Multicast address purposes:
      - all nodes/host(broadcast): IPv6 = FF02::1 | IPV4 = 224.0.0.1
      - All routers              : IPv6 = FF02::2 | IPV4 = 224.0.0.2
      - all ospf routers         : IPv6 = FF02::5 | IPV4 = 224.0.0.5
      - all ospf DRs/BDRs        : IPv6 = FF02::6 | IPV4 = 224.0.0.6
      - all RIP routers          : IPv6 = FF02::9 | IPV4 = 224.0.0.9
      - all EIGRP routers        : IPv6 = FF02::A | IPV4 = 224.0.0.10
    - Multicast address scopes:
      - IPv6 defines multiple multicast 'scopes' which indicate how far the packet should be forwarded.
      - IPv6 multicast scopes:
        - interface-local(FF01): The paket doesnt leave the local device. Can be used to send traffic to a sercice within the local device.
        - Link-local(FF02): The packet remains in the local subnet. Routers will not route the packet between subnets
        - Site-local(FF05): The packet can be forwarded by routers. Should be limited to a single physical locataion.
        - orgainizatoin-local(FF08)
        - Global(FF0E)
    - Anycast is a new feature of IPv6
      - anycast is 'one-to-one-of-many'
      - multiple routers are configured with the same IPv6 address
        - they use routing protocol to advertise the address
        - when hosts send packets to the destinatoin address, rotuers will forward it to the nearest router configured with that ip address(based on routing metric)
- Other IPv6 addresses:
  - :: = the unspecified ipv6 address
    - ipv4 equivalent : 0.0.0.0
  - ::1 = the loopback address
    - ipv4 equivalent: 127.0.0.0/8 address range        

## Day 33 :
- IPV6 Header | fixed size = 40 bytes :
  -  Version : 4 bits in legth
    - indicate th version of IP and a fixed value of 6 (ob0110) = ipv6
  - Traffic Class : 8 bits in length
    - Used for Qos (Quality of Service), to indicate high-priority traffic
  - Flow label : 20 bits in length
    - Used to identify specific traffic 'flows'
  - Payload length : 16 bits
    - indicates the length of the payload(the encapsulated Layer 4 segment) ***in bytes***
  - Next Header  : 8 bits
    - indicates the type of the 'next header' (header of the encapsulated segment), for example TCP or UDP. Same function as ipv4 'protocol' field
  - Hop limit : 8 bits
    - the value in this filed is decrimented by 1 by each router that forward it. if it reaches 0, the packet is discarded. same as ipv4 'TTL' field
  - Source/destinatoin : 128 bits each (256 bits total)
    - contain the ipv6 address of the packet's source and intended destination.
- Solicited-Node Multicast Address:
  - An IPv6 solicited-node multicast address is calculated from a unicast address.
    - Set address = ff02::1:ff + last 6 hex digites of unicast address
      - ex. ff02::1:ff[a2:00b1] where a2:00b1 came from last 6 hex digit of a unicast address.
- Neighbor discovery Protocol:
  - Neighbor Discovery Protocl (NDP) is a protocol used with IPv6.
  - It has various funciton, and one of those functions is to replace ARP, which no longer used in IPv6.
  - The ARP-like function of NDP used ICMPv6 and solicited-node multicast addresses to learn the MAC address of other hosts.(ARP in ipv4 uses boradcast messages.
    - Neighbor Solicitation(NS) = ICMPv6 Type 135 == Basically ipv6 equiv of ARP request
    - Neighbor Advertisement(NA) = ICMPv6 Type 136 == basically ipv6 equiv of ARP reply
  - Another function of NDP allows host to automatically discover routers on the local network.
    - Two messages are used for this process:
      - Rotuer Solicitatoin (RS) = ICMPv6 Type 133
        - sent to multicast address FF02::2 (all routers)
        - Asks all routers on the local link to identify themselves.
        - Sent when an interface is enabled/host is connected to the network.
        - Simplified.... when a interface is activated/connected it will ask if there are any rotuers on the connected to identify themselves
      - Router Advertisement (RA) = ICMPv6 Type 134
        - sent to multicast address FF02::1 (all nodes)
        - the router annonces its prfesence, as well as other info about the link.
        - these messages are sent in response to the RS messages but are also sent periodically even without an RS.
- SLAAC:
  - Stands for stateless address auto-configuratoin
  - Host use the RS/RA messages to learn the IPv6 prefix of the local link (ie. 2001:db8::/64), and then automatically generate an IPv6 address
  - Using the IPv6 address [prefix/prefix lenght] eui-64 command, requres mainual entry of the prefix
  - using the ipv6 address autoconfig command, you dont need to enter the prefix. The device uses NDP to learn teh prefix used on the local link.
    - The decice will use EUI-64 to generate the interface id, or it will be randomy generated
- Duplicate Address Detectoin (DAD):
  - Duplicate address detection(DAD) allows host to check if other devices on the local link are using the same IPv6 address.
  - anytime an ipv6-enabled interface initilizez or gets assigned an ipv6 address, it will prefor DAD
  - DAD process : the host devices will send an NS to its own IPv6 addres, if it doenst get a rwepply, it know the address is unique.

- IPv6 static routing:
  - CMD:' IPv6 route destination/prefix-length {next-hop | exit-interface [next-hop]} [ad]
  - Names for static routes config :
    - Directly attached static route: only the exit interface is specified :  ipv6 route destination/prefix-length {exit-interface}
      - in IPv6, you cannot use this with an Ethernet interface
    - Recursive static rotue : only the next hop is specified : IPv6 route destination/prefix-length {next-hop}
    - Fully specified static route: Both the exit interface and next hop are specified :  IPv6 route destination/prefix-length {exit-interface [next-hop]}
      - To use Link-local next-hop address, you must use a fully specified static route.  
  - IPv6 IPv6 Route:
    - Network route: ipv6 route [dest] [prefix-length] [next hop]
    - host route: ipv6 route [dest] /128 [next_hop]
    - default rotue : ipv6 route ::/0 [next_hop]
    - flooting route : ipv6 [dest] [prefix-length] [next_hop] [ad > current routing protocol]
      - a backup static route.
        




### CMD :
- #show ipv6 interface brief :
  - show ipv6 interface info
- #show IPv6 neighbor:
  - to see the IPv6 neighbor table (ipv6 addresss, age...) 

- R1(config)#ipv6 unicast-routing :
  - allows the router to preform IPv6 routing

- R1(config-if)#ipv6 address [ipv6_address_ with prefix]:
  - to assign an ipv6 address to the interface
- (config-if)#ipv6 address [ipv6_just_net_add] [prefix] eui-64:
  - to configure an interface using EUI-64
- (config-it)#ipv6 address autoconfig :
  - to use SLAAC to auto config ipv6 address on interface
  - ***known as configuring a modified EUI-64 IPv6 address.***

- R1(config-if)#ipv6 enable:
  - to eneable ipv6 on an interface (and enable link-local address)
- (config)#ipv6 route [ipv6_net_add_of_dest][prefix] [interface_of_hop][link_address_of_next_hop]:
  - to congure a static ipv6 route without configuring an ipv6 address on the interface. Using only the link-address 

- (config-if)#ipv6 address [ipv6_address] /128 anycast:
  - to configure an anycast address to the interface













 
