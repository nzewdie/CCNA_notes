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
  - 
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
-  ***HINT** A faster was to figure out the subnets is to find the last bit in the borrwed bits of network portion and just add that to how many subnets there are
  - ex. for a 192.168.255.0 /27 network there are 3 borrowed bits ( . 0 0 0 | 0 0 0 0 0)  so last borrwed bit set to 1 would mean ( . 0 0 1 | 0 0 0 0 0) = 32
    - so the rest of the subnets would be sub1 .0 , sub2 .32 , sub3 .64 , sub4 .96 , sub5 .128 , sub6  .160 , sub7 .192, sub8 .224

- VLSM (Variable-Length Subnet Masks)
  - unlike regular FLSM(fixed lenth Subnet masks), VLSM allows for variaying subnet lengths
  - VLSM is the process of creating subnets of diffrent sizes, to make your use of netwokrk addresses more efficient
  - VLSM Steps:
    - Assign the Largest subnet at the start of the address space.
    - Assign the second-largest subent after
      - use the previous subnet's broadcast add as a refretnce to the next subnets add... ex. 192.168.1.126/24 (sub 1 broad) -> 192.168.1.127 /? (net add of next subnet)
    - Repleat the process untill all subnets have been assigned.
   

  - Example :
    - - Day 15 practice
  - 192.168.1.0 /24  need 5 LANs with vareying host needs //
    - LAN 1(110 hosts):  Work :   ... so 2 ^7 (-2) = 128 -2 = 126 > 110 ... so 7 host = 1 borrewd bit= /25.
      - so for LAN 1 =  net add = 192.168.1.0/25, broad= 192.168.1.127/25, first use = 192.168.1.1/25, last use 192.168.1.126 /25, total uaable host = 126
    - LAN 2(45) : Work : ... since LAN 1 broadcast = 192.168.1.127/25 ... LAN 2 net add = 192.168.1.128 / ?.....2^6 = 64-2 = 62 > 45 ... so 6 host = 2 borred bit = /26.
      - so for LAN 2 =  net add = 192.168.1.128/26, broad= 192.168.1.191/26, first use = 192.168.1.129/26, last use 192.168.1.190 /26, total uaable host = 62
    - LAN 3(29) : Work : ... since LAN 2 broadcast = 192.168.1.191/26 ... LAN 3 net add = 192.168.1.192 / ?.....2^5 = 32-2 =  30 > 29 ... so 5 host = 3 borred bit = /27.
      - so for LAN 3 =  net add = 192.168.1.192/27, broad= 192.168.1.223/27, first use = 192.168.1.193/27, last use 192.168.1.222/27, total uaable host = 30
    - LAN 4(8) : WOrk : ... lan 3 broad =  192.168.1.223/27 .. lan 4 net = 192.168.1.224/? .... 2^3 -2 = 8 -2 =6 X  2^4-2= 16-2 = 14 > 8 .. so 4 host = 4 borred = /28
      - so for LAN 4 =  net add = 192.168.1.224/28, broad= 192.168.1.239/28, first use = 192.168.1.225/28, last use 192.168.1.238/28, total uaable host = 14
    - LAN 5(2) : work : lan 3 broad = 192.168.1.239/28 .. so 192.168.1.240/? ... 2^2 -2 = 4-2 = 2 host bits = 6 borrowed = /30
     - so for LAN 5 =  net add = 192.168.1.240/30, broad= 192.168.1.243/30, first use = 192.168.1.241/30, last use 192.168.1.242/30, total uaable host = 2  

## Update Explination
- 2^n(n=number of borrwed bits) = number of subnets
  - EX. /27 :: /27 = 3 borrwed bits( 0 0 0 | 0 0 0 0 0) ..so 2 ^ 3 = 8 ... 8 subnets
- (2^n)-2 (n= number of host bits) = number of hosts in a subnet
  - EX. /27 :: /27 = 3 borrwed bits == 5 host bits... so (2^5) - 2 = 32 - 2 = 30... 30 hosts but 32 addresses.
 



## subnetting quizes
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
- Day 14 quiz:
  - q1) given 172.30.0.0/16, make a 100 subnet and >500 host per subnet . what is prefix lenght?
    -  2^n(n = numbered of borrewd bits) >=100 ... 2^7 = 128. // so if the 16 avlaible bits (/16 = 16 avalible bits) 7 are borrowed, there will be 9 host bits.
    -  2^n - 2 (n = number of host bits) >= 500 ... 2^9 = 512. // so it works. and 7 borred bits would mean.. /16 + 7 =
      - Answer =  /23  and 255.255.254.0  in dotted decimal.
  - q2) what subnet does 172.21.111.201/20 belong to?
    -  /20 = 2 octets that have host bits. // . 0 0 0 0 0 0 0 0 . 0 0 0 0 0 0 0 0 - > .111 = . 0 1 1 0 1 1 1 1 (dont really need last octet since its a /20 network)
    - isolate the host bits /20 ///   . 0 1 1 0 1 1 1 1  - > . 0 1 1 0 | 0 0 0 0  == 96 so...  
      - Answer =  172.21.96.0 /20 255.255.240.0 
  - q3) what is bordcast add of network 192.168.91.78/26 belong to?
    -  /26 = 1 octet that has host bits. // . 0 0 0 0 0 0 0 0  - > .78 = . 0 1 0 0 1 1 1 0 
    - isolate the host bits (/26)  and set host to all 1s ///   . 0 1 0 0 1 1 1 0  - > . 0 1 | 1 1 1 1 1 1 == 127 so...  
      - Answer =  192.168.91.127/26 = broadcast add.
  - q4) divide the 172.16.0.0/16 network into 4 subnets of equal size. identify the netwokr and broadcast add of SECOND subnet
    -  2 ^ n (n = borrwed bits) = subnets ... 2 ^ 2 = 4 subnets == 2 borred bits  ===  /18 network.
    - first subnet net and boradcast=. 0 0 | 0 0 0 0 0 0 . 0 0 0 0 0 0 0 0  == .0.0 net and  . 0 0 | 1 1 1 1 1 1 . 1 1 1 1 1 1 1 1  = .63.255
    - so second subnet net and broad should be ///  .64.0 net and .127.255 broadcast ( since all i have to do is add the diffrence which is .64.0)
      - Answer =   172.16.64.0 net and 172.16.127.255 broadcast
  - q5) divide the 172.30.0.0/16 net into subents of 1000 hosts,how many subnets are you able to make
    -  2 ^ n - 2 (n = number of hosts) so (2 ^ n) - 2 =>1000 .... 2 ^ 10 = 1024 ... so there needs to be 10 host bits ... 
    - /16 has 16 bits avalible so if 10 are host then 6 are borrewd for the network... so 2 ^ n (n = number of borred bits) = number of subnets =  2 ^ 6 = 64 so ...
      - Answer =  64 subnets
- Day 15 practice
  - 192.168.1.0 /24  need 5 LANs with vareying host needs //
    - LAN 1(110 hosts):  Work :   ... so 2 ^7 (-2) = 128 -2 = 126 > 110 ... so 7 host = 1 borrewd bit= /25.
      - so for LAN 1 =  net add = 192.168.1.0/25, broad= 192.168.1.127/25, first use = 192.168.1.1/25, last use 192.168.1.126 /25, total uaable host = 126
    - LAN 2(45) : Work : ... since LAN 1 broadcast = 192.168.1.127/25 ... LAN 2 net add = 192.168.1.128 / ?.....2^6 = 64-2 = 62 > 45 ... so 6 host = 2 borred bit = /26.
      - so for LAN 2 =  net add = 192.168.1.128/26, broad= 192.168.1.191/26, first use = 192.168.1.129/26, last use 192.168.1.190 /26, total uaable host = 62
    - LAN 3(29) : Work : ... since LAN 2 broadcast = 192.168.1.191/26 ... LAN 3 net add = 192.168.1.192 / ?.....2^5 = 32-2 =  30 > 29 ... so 5 host = 3 borred bit = /27.
      - so for LAN 3 =  net add = 192.168.1.192/27, broad= 192.168.1.223/27, first use = 192.168.1.193/27, last use 192.168.1.222/27, total uaable host = 30
    - LAN 4(8) : WOrk : ... lan 3 broad =  192.168.1.223/27 .. lan 4 net = 192.168.1.224/? .... 2^3 -2 = 8 -2 =6 X  2^4-2= 16-2 = 14 > 8 .. so 4 host = 4 borred = /28
      - so for LAN 4 =  net add = 192.168.1.224/28, broad= 192.168.1.239/28, first use = 192.168.1.225/28, last use 192.168.1.238/28, total uaable host = 14
    - LAN 5(2) : work : lan 3 broad = 192.168.1.239/28 .. so 192.168.1.240/? ... 2^2 -2 = 4-2 = 2 host bits = 6 borrowed = /30
     - so for LAN 5 =  net add = 192.168.1.240/30, broad= 192.168.1.243/30, first use = 192.168.1.241/30, last use 192.168.1.242/30, total uaable host = 2


 
- 128   64   32   16   8   4   2   1
- .0    0    0    0    0   0   0   0
   
