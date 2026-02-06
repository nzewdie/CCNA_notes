# Day 7 & 8 : IPv4 Addressing (pt.1 & 2)
  - Layer 3: Network Layer
  - IP address are 32 bits(4 bytes)
  - Binary is base 2
  - Each 8 bits ( xxx.xxx.xxx.xxx = 4 octets) = 1 octet
  - IPv4 Address Classes
  -  Class : First Octet : Numeric range : Netmask : Prefix length
    - A : 0xxxxxxx : 0-127 : 255.0.0.0 : /8 (basicly only 126) -> (127 is a Loopback address) (0 is also reserved) // Less networks but more addresses per network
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
    
### CLI cmds IPv4 addressing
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
     - #show interfaces {optionaly : [interface]}
     - #show interfaces descripton
   - To set description :
     - cmd = (config-if)#descriton [descrtiopion]
   - 

    




