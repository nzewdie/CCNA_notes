# Day 12: Life of a packet
-  example: to send packet form pc1 in one lan to PC2 in a remote lan
  - First: ARP (so that pc1 can find the default gatways mac address)
    - ARP request: pc1 Src IP / default gatway(R1) dst ip/ broadcast dst Mac [ffff.ffff.ffff]/ pc1 src MAC
    - ARP replay: R1 Src IP / PC1 dst ip/ UNICAST pc1 dst Mac/ R1 src MAC
    - The switch will fill out the ARP table with the source MAC of each request/reply
    - PC1 will encapsalate the frame with R1 dst MAC and PC1 src MAc
  - Second: Decapsalate ethernet header - >ARP from R1 to R2 -> encapsalate with updated Mac addresses
  - Third: Decapsalate ethernet header - >ARP from R2 to R4 -> encapsalate with updated Mac addresses
  - Last : Decapsalate ethernet header - >ARP from R4 to PC2 -> encapsalate with updated Mac addresses
- IP address does not change throught the processs. The original paket does not change, only the ethernet header
- ARP request/reply only needed if they do not know the address.


### Binary Shortcut : 
  - 128   64   32   16   8   4   2   1
  - .0    0    0    0    0   0   0   0

 
# Day 13/14/15: Subnetting
-  Subnetting was introduced due to the vast amount of wasted IP addressing because of the IPv4 address classes.
-  The IETF inroduced CIDR to replace the classfull addressing system
-  CIDR ( Classless Inter-Domain Routing)
  - removes the requirements for classess to have only Class A = /8, class B = /16, class C=/24. Now /27 , /27,... are avalible.
    - These smaller networks are called subnet
  - Each subnet must have 2 ip addresss(.0 for network address and .255 for broadcast address) + n host addresses
    - for Point-to-Point networks(router only connected to one router) /31 is allowed since there is technically no need for network address or broadcast address
      - .0 can be one router , .1 can be the other
  - Class C CIDR Notatoin ex.
 Dotted Decimal | CIDR Notation | number of subnets networks available ( number of "available" hosts) | 
    - 255.255.255.128  | /25  |  2    | 256 - 128 = 128(126)
    - 255.255.255.192  | /26  |  4    | 256 - 192 = 64(62)
    - 255.255.255.224  | /27  |  8    | 256 - 224 = 32(30)
    - 255.255.255.240  | /28  |  16   | 256 - 240 = 16(14)
    - 255.255.255.248  | /29  |  32   | 256 - 248 = 8(6)
    - 255.255.255.252  | /30  |  64   | 256 - 252 = 4(2)
    - 255.255.255.254  | /31  |  128  | 256 - 254 = 2(0)
    - 255.255.255.255  | /32  |  256  | 256 - 255 = 1(0)
-  ***Number of subnet formula*** = 2^x (x= number of 'borrowed bits'). each octet (xxx.xxx.xxx.xxx) has 8 bits. so borrwing 1 bit is simmilar to borrwing xxx.xxx.xxx.0ooooooo (0 = borrwed bit) 
  - ex. 2 ^1 = 2 subnets = /25(in a class C net) = .0 subnet and a .128 subnet
- ***Quiz Question***
  - What subnet does host 192.168.5.57 /27 belong?
  - A )  last octet binary would look like in a /27  = . 0 0 1 | 1 1 0 0 1  ( "|" was placed where the borred bits are sperated) so if your change the host portion to 0's you would get
    - A cont.) . 0 0 1 | 0 0 0 0 0 = which equals 32
  - Final A) = 192.168.5.32 /27
- ***Quiz Question***
  - What subnet does host 192.168.29.219 /29 belong?
  - 128(1) + 64(1) =  192 + 32(0) + 16(1) =  208 + 8 (1) = 216 + 4(0) + 2(1) = 218 + 1(1) = 219
  - A )  last octet binary would look like in a /27  = . 1 1 0 1 1 0 | 1 1 ( "|" was placed where the borred bits are sperated) so if your change the host portion to 0's you would get
    - A cont.) . 1 1 0 1 1 0 | 0 0  = which equals 216
  - Final A) = 192.168.29.216 /27
- ***Quiz Question***
  - The first subnet(sub 1) is 192.168.1.0/26 what are the remaing 4 subnets?
  - **hint** to find next subnet address, find the first subnets broadcast adresss and add 1.
  - a )
    - sub2}  last oct. of sub 1 net add = .0 0 | 0 0 0 0 0 0 so broadcast would be = . 0 0 | 1 1 1 1 1 1 = 63
      - so if the broadcast add is .63 then sub 2 net add is 192.168.1.64 /26
    - sub3} last oct. of sub 2 net add = .  0 1 | 0 0 0 0 0 0 so broadcast would be = . 0 1 | 1 1 1 1 1 1 = 127
      - so sub 3 net add is 192.168.1.128 /26
    - sub4} **hint*** if you have determined that the difrece between the first 2 net addressess, then the remaing address should also have a diffrence that is equal
      - so if sub 3 net add is .128 then just add 64 ( the diff between sub2(64) and sub1(0) net add) 128 + 64 = 192 .... sub4 net add = 192.168.1.192 /26
- ***HINT** A faster was to figure out the subnets is to find the last bit in the borrwed bits of network portion and just add that to how many subnets there are
  - ex. for a 192.168.255.0 /27 network there are 3 borrowed bits ( . 0 0 0 | 0 0 0 0 0)  so last borrwed bit set to 1 would mean ( . 0 0 1 | 0 0 0 0 0) = 32
    - so the rest of the subnets would be sub1 .0 , sub2 .32 , sub3 .64 , sub4 .96 , sub5 .128 , sub6  .160 , sub7 .192, sub8 .224
- ***Quiz Quest***
  - given a 172.16.0.0/16 network create 80 subnets. what prefix length should you use.
    - Knowledge ) since /16 we are working with 2 octets./// to find subnets, formula is 2^n = subnets; n = number of borred bits
    - work ) 2^n >= 80 so 2 ^ 7 = 128 ( 2^6 = 64 < 80) ... so we need to borrow 7 bits
    - work cont. ) 2 octets with 7 borrwed bits =  . 0 0 0 0 0 0 0 | 0 . 0 0 0 0 0 0 0 0  = /23
    - ***observation*** if you just add number of borred bits(7) to the current prefix length(/16), you would get the needed prefix length (/23)
- ***Quiz Q***
  - given a 172.22.0.0/16,  divide into 500 subnets, what is the prefix length.
    - knowledge from previous quiz quest.
    - work) 2^n >=500 2^9 = 512 (2^8 = 256)
    - answer } /16 + 9 = /25
- ***Quiz Q***
  - what subnet does host 172.25.217.192/21 belong to ?
  - work ) /21 = 2 octet ( /24>/21>/16) ...    . 1 1 0 1 1 | 0 0 1 . 1 1 0 0 0 0 0 0 ........(128+64 = 192 +16= 208 + 8 = 216 +1)
  - . 1 1 0 1 1 | 0 0 0 . 0 0 0 0 0 0 0 0 = 172.25.216.0 /21
 
- 128   64   32   16   8   4   2   1
- .0    0    0    0    0   0   0   0
   

128+64 = 192 +16= 208 + 8 = 216 +1
