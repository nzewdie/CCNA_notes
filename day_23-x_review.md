# Day 23 : EtherChannel:
  - Access Layer Switch : a switch that end hosts connect to.
  - Distribution layer switch : a switch that access layer switches connect to.
  - EtherChannel groups mulitiple interfaces together to act as a single interface.
  - STP will treat this group as a single interface.
    - Solving an issue that spanning treee causes, since multiple interfaces connect 2 switches, EtherChannel will treat all as a single rather than one active and the rest non-des/disabled
  - some other names for an EtherChannel are:
    - Port Channel & LAG (Link Aggregation Group)
  - EtherChannel load balances based on 'flows'.
    - a flow is a commmunicatoin between two nobes in the network
    - frames in teh same flow will be forwarding using the same physical interfaces
      - if frames for same flow were forwarded using diffrent physical interfaces, some frames may arrive at disticnation out of order, which casuse problemse
    - Load-balancing is done based on an algorithm:
      -  You can change th inputs used in the interface selectoin calculatoin. Inputs used:
        - source Mac and/or Destination Mac , source IP and/or destinatnoin IP
  - There are three methods of EtherChannel config on Cisco switch:
    - PAgP(Port Aggregation Protocol)
      - Cisco proprietary protocol
      - Dynamically negotiates the creation/maintance of the EtherChannel (like DTP does for trunks)
    - LACP(Link Aggregation Control Protocol):
      - Industry standard protocol (IEEE 802.3ad)
      - Same as PAgP ( dynamiccly negotionates the EtherChannel)
    - Static EtherChannel
      - ***not reccommended***
      - a protocol isint used to determine if an EtherChannel shoud be formed.
      - interfaces are statically configure to form an EtherChanel
    - ***up to 8 interfaces can be formed into a single Etherchannel (LACP allows up to 16, but only 8 active, other 8 only acive if an interface fails)***
    - Member interfaces must have matching configurations
      - same duplex (full/half)
      - same speed
      - same switchport mode (access/trunk)
      - same allowed VLANs/native VLAN (for trunk interfaces)
    - if an interface's configurations do not match the others , it will be excluded from the EtherChannel
    - Can be used for both layer 2 and layer 3:
      - for layer 3:, use no switchport cmd before the channel-gourp mode cmd, then assign an ip address to the etherchannle port.
      - ***MAKE SURE TO ENABLE IP ROUTING ON LAYER 3 SWITCHES***  
         
     



## CMD : 
### Load Balance :
- #show etherchannel summary:
  - to check summary for etherchannel ports. also gives definition for the flags{ flag p : bundeled in a the port-channel (good connection)}
- #show etherchannel port-channel :
  - to see channel group mode 
- #show etherchannel load-balance:
  - to see current load-balance method
- (config)#port-channel load-balance [method] {src-dst-mac /// src-dst-ip // ?}
  - to change the load-balance method
- (config-if-range)#channel-group [group_#] mode ? {active(LACP desitable), auto(does not mind formaing etherchannle), desirable(wants to form etherchannel), on,  passive(LACP desirable) }
  - to config a EtherChannel
- (config-if-range)#channel-protocol ? {lacp // pagp}
  - to configure the protocol. Not technacly neccesary if already done by config the group ^.
 



