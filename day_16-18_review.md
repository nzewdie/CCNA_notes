# Day 16/17/18 : VLANs 
- Lan ( more specificly ) is a single broadcast domain, inlcuding all devices in the domain.
  - Broadcast domin is the group of devices wheich will recieve a broadcast frame ( destination MAC FFFF.FFFF.FFFF) sent by any one of the memebers.
- VLANs
  - are configured on switches on a per-interface basis
  - logically seprated end hosts at Layer2 ( MAC address) 
  - Switches do not forward traffic directily between hosts in a diffrent VLANs
    - rather the host has to send to default gateway(router), since difrent VLANs is simmilar to havind diffrent LANs. Even though they are physically connected
  - Purpose : network preformace(reduce unnecessary broadcast traffic) and security
  - ***Threre are 4096 total VLANS.... VLANs 0 and 4095 are reserved ... actual range is 1 - 4094.***
    - Normal VLANs: 1-1005 .... Extended VLANs: 1006-4094(some older devices can not use exteded VLANs) 
- VLAN Configureation
  - VLANs 1(contains all interface ports by default) , 1002 - 1005 exits by default and cannot be deleted
  - Access port('untagged' ports): is a switchport which belongs to a single VLAN, and usually connects to end hosts like PCs.
    - A switch port connected to an end host should enter access mode by default. 
- Trunk ports('tagged' ports): can carry traffic from mulitple VLANs over a single interface
  - Switchs will 'tag' all frames that they send over a trunk link.
    - This allows the receiving switch to know which VLAN the frame belongs to.  
- VLAN Tagging
  - Two main trunking protocols :
    - ISL(inter-Switch Link) : proprietary protocol, will never use ISL in the real world
    - IEEE 802.1Q (dot1q) Industry standard protocol
  - 802.1Q ***4 bytes(32 bits)*** :
    - the 802.1Q tag is included in the Ethernet Header between the source and type/length feilds.
    - tag is 4 bytes(32 bits) bits in length
    - Consist of two main fields:
      - TPID (Tag Protocol Identifier) ***2 bytes(16 bits)*** :
        - always se to 0x8100. this indecates the frame is 802.1Q-tagged. 
      - TCI (Tag Control Information) ***2 bytes (16 bits)*** :
        - PCP(Priority Code Point) ***3 bits*** :
          - Used for COS(class of service), which prioritizes important traffic in congested networks
        - DEI(Drop Eligible Indicator) ***1 bit***:
          - used to indicate frames that can be dropped if the network is congested
        - VID(VLAN ID) ***12 bits***:
          -  identifes the VLAN the frame belongs to
          -  12 bits in length = 4096 total VLANS (2^12) , 0 and 4095 are reserved and can not be used.
-  Native VLAN:
  - 802.1Q has a feature called nateive VLAN
  - The native VLAN is VLAN1 by default on all trunk ports, however this can be namually configured on each trunk port
  - The switch does not add an 802.1Q tag to frames in the native VLAN
  - when a switch recives an untagged frame on a trunk port, it assumes the frame belongs to the native VLAN.
    - ***It's very important the nativce VLAN matches on most/all switches***
  - For security purposes, it is best to change the native VLAN to an unused VLAN.
- ROAS(Router on a stick):
  - ROAS is used to route between multiple VLANs using a single interface on teh router and switch
  - The router interface is configured usign subinterfaces. you configure the VLAN tag and IP address on each subinterface.
    - The switch interface is configured as a regular trunk
  - The router will behave as if frames arriving witha  certain VLAN tag have arrived on teh subinterface configured with eh VLAN tag.
  - The router will tag frames sent out of each subinterface with the VLAN tag configured on the subinterface.
- Native VLAN on a router(ROAS)
  - There are 2 methods to config a native VLAN on a router:
    -  use the command : "encapsulation dot1q [vlan id] native
    -  configure the ip address for the native VLAN on the routers physical interface( not the sub-interface) 


- Layer 3 (Muliilayer) Switches:
  - a multilayer switch is capable of both switching and routing.
  - it is 'Layer 3 aware'
  - you can assign ip addresses to its interfaces, like a router.
  - you can create virtual interfaces for each VLAN, and assign IP addresses to those interfaces
  - you can configure routes on it, just like a router
  - it can be used for inter-VLAN routing
- Inter-VLAN Routing via SVI
  - SVIs(Switch Virtual Interfaces) are the virtual interfaces you can assign IP address to in a multilayer switch
  - Configure each PC to use the SVI(NOT the router) as thier gateway address
  - to send traffic to a diffrent subnets/VLANs, the PCs will send traffic to the switch, and the switch will route the traffic
  - How to make sure SVI on switch is up/up
    - The VLAN must exist on the switch
    - The switch must have at least one access port in the VLAN in an up/up state, and/or one trunk port that allows the VLAN in an up/up
    - The VLAN must not be shutdown
    - The SVI must not be shutdwon(SVIs are disabled by default)  


 
 
### VLANs CLI CMD (DONE ON SWITCHES):
- #show vlan  brief:
  - Shows VLANs , their name,  their status, and the ports that are connected to each vlan.
  - shows the access ports for each vlan, not trunk ports  
- (config -if)#switchport mode [port type]{ex access ... or trunk}:
  - Sets the interface(s) as an access/trunk port.
- (config -if)#switchport access vlan [#]{ex 10}:
  - Assigns the vlan to the port. if VLAN # does not exist this will create it.
- (config)#vlan [#]:
  - creates vlan and/or to configure vlan [#]
- (config -if)# name [name]:
  - to set a name for the VLAN
 
#### Trunk Config CLI CMD
- #show intrerfaces trunk
  - displays mode(on/off), encapsulatoin, status , Native vlan, Vlans allowed on trunk, vlans allowed and active, vlan in spanning tree 
- (config-if)#switchport trunk encapsulatoin dot1q
  - set the encapsulatoin to 802.1q 
  - on switches tha only support 802.1Q, this step is not neccasry
- (config-if)#switchport mode trunk
  - manually configures the interface as a trunk port
- (config-if)#switchport turnk allowed vlan ?
  - [word] {ex 10,30} : set the specifc vlans allowed in the trunking, not just adding
  - add [id's] {add 20} : similar to work but this can add to current set up.
  - remove [id's] {remove 20} : removes the vlans from list
  - all : allows all vlans .. ie. 1-4094
  - except [id's] {except 1-7,10} : allows all except specific ones
  - none : allows none
- (config-if)#switchport trunk native vlan [vlan]
  - to configure native vlan
 

##### ROAS (router on stick) CLI CMD
- (config-if)# interface [sub interface] {ex. g0/0.10  .. or g0/0.20 : for the g0/0 interface}
  - to 'create a sub interface'
- (config-subif)#encapsulatoin dot1q [vlan]
  - sets the sub interface to the [vlan]. Set a VLAN tag.
- (config-subif)# ip add [ip add] [mask]
  - set ip and subnet mask
- (config-subif)#encapsulation dot1q [vlan-id] native
  - to configure the native VLAN on a router


#### Inter-VLAN routing via SVI(Layer 3 switch):
- (config)#ip routing
  - This enables Layer 3 routing on the switch
- (config-if)#no switchport
  - This configures the interface as a 'routed port' ; Layer 3 port, not a Layer 2/switchport
- (config)#interface vlan[vlanid] {ex. vlan10}
  - to set/create a vlan interface.
  - Then just assign the ip address( default gatway of vlan)   and subnet.( default gatway of vlan)   
