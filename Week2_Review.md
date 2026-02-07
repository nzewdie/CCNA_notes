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

    




