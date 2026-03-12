# Day 31/32/33 : IPv6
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
   




### CMD :
- #show ipv6 interface brief :
  - show ipv6 interface info 
- R1(config)#ipv6 unicast-routing :
  - allows the router to preform IPv6 routing
- R1(config-if)#ipv6 address [ipv6_address_ with prefix]
  - to assign an ipv6 address to the interface  
       












 
