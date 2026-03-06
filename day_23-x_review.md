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
         
     
# Day 24: Dynamic Routing :
- recap:
  - network route: a route to a netwokr/subnet (mask length </32)
  - Host route: a route to a specific host (/32 mask)
- Routers can use dynamic routing protocols to advertise informatoin about the routes they know to other routers (ie. you can reach 1192.196.3.0/24 via me(router 4))
- They form 'adjacencies' / 'neighbor relationships' / 'neighborships' with adjacent routers to echange this informatoin.
- if mulitple routes to a destianion are learned, the router determines which route is superior and adds it to the routing table. It uses the 'metric' of the route to decide which is superior (lower metric = superior) { this is simmlar to root cost in STP}
  - IGP   :  Metric             ::: explain
  - RIP   : Hop count           ::: each rotuer in the path counts as hop. link of all speeds are equal
  - EIGRP : bandwidth and delay ::: complex forumla but the bandwidth of the slowes link in the route is used
  - OSPF   : Cost                ::: the cost of each link is calc by bandwidth. total metric = total cost of each link in route
  - IS-IS : cost                ::: total metric = total cost  of each link , but ***each link not auto calculated*** all links default cost = 10 
- Dynamic routing protocols can be divided into two main categories:
  - IGP(interior Gateway protocol):
    - IGP = used to share routes within a single autonomus system(AS), which is a single organizatoin(ie. a company)
      - Algorithm Type :
        - Distance Vector: Routing infromation Protocol((RIP) /&/ Enhanced interior Gateway routing protocol(EIGRP)
          - Distance vetor protocol were invented before link state protocols
          - Distance vector protocols operate by sending the following to their directly connected neighbors:
            - their known destination networks
            - thier metric to reach their known destination networks
          - This method of sharing route info is often called 'routing by rumer'
            - becaue the router doesn't knowabout the network beyond its neighbors. It only knowns the information that its neighbors tell it.
          - Called 'distance vector' because the routers only learn the 'distance'(metric) and 'vector'(direction, the next-hop router) of each route.   
        - Link State : Open Shortest Path First(OSPF) /&/ Intermediate system to intermediate system(IS-IS):
          - When using a link state routing protocol, every router creates a 'connectivity map' of the network
          - to allow this, each router advertises info about its interfaces(connected networks) to its neighbors. THese adertisementsa are passed along to other routers, untill all routers in the ntwork develop the same map of the network
          - each router independently uses this map to calculate the best routes to each destination
          - Link state protocals user more resources(CPU) on the router, because more information is shared.
          - Link state tends to be faster in reacting to changes in the network than distance vector protocols. 
  - EGP(exterior gateway protocol):
    - EGP = used to share routes between different autonomous systems
      - Algoritm type : only Path Vector ->  Only EGP used in modern networks Border Gateway Protocol(BGP)
- ECMP(Equal cost multi-path) : If a router learns two(or more) routes via the ***same routing protocol*** to the ***same destination***(same address and subnet mask) with the ***same metric***(root cost equiveleant [minus eth id .. etc]), both wil be added to routing table. Traffic will be ***load-balanced*** over both routes.
-  Administrative Distance(AD):
  - if a company uses more than one IGP (example OSPF and EIGRP), two diffrent routing procalls might be used
  - Diffrent routing protocalls = diffrnet metric values = cann not be comapred
  - AD is used to detrime which routing protocol is preferred. A lower AD is perferred and is thought to be more 'trustworthy'.
    - AD Values :
      - Direct = 0 , static =1, EIGRP = 90 , IGRP = 100 , OSPF = 110 , IS-IS = 115 , RIP = 120 , Unuseable route = 255
      - Example an OSPF with metric value of 30 is perferred to a RIP with metric value of 3
  - You can change the AD of a routing protocol:
    - Floating static routes:
      - by changing the AD of a static route, you can make it less preferred than routes learned by dynamic routing protocol to the same destianiotn( make sure AD is greater than rotuing prtocols AD)
      - The route will be inactive(not in the routing table) unless the route learned by the dynamic routing protocol is removed.
- ***IF multiple routing protocals have a path to same ip net (but diffrent subnets), the longest subnet prefix will be used***  




# Day 25 : RIP & EIGRP :
- RIP : Routing information Protocol (industry standard)
  - Distance Vector IGP
  - Uses hop cout as its metric(bandwidth is irrelevant). Max hop count 15
  - Has three versions: RIPv1 and RIPv2(used for IPv4) and RIPng(used for IPv6)
    - RIPv1: only classfull address and does not suppport VLSM,CIDr. Messages are sent = 255.255.255.255. // RIPv2: supports VLSM, CIDR, multicast to 224.0.0.9 
  - uses two message types:
    - request : To ask RIP-enabled neighbor routers to send thier routing table
    - Response: to send the local routers routing table to neighboring routers
  - Default: 30 secons to share routing table
  - To advertise a default route to the internet with other routers in AS, use cmd: (config-router)#default-information originate

- EIGRP: Enhanced Interior gateway Routing Protocol
  - considered an 'advanced' / 'hybrid' distance vector routing protocol.
  - Much faster than RIP in reacting to changes in network, and can use more than 15 hops
  - Messages sent using multicast 224.0.0.10
  - is the only IGP that can preform unequal-cost load-balancing (by defaultit prefoms ECMP load-balancing over 4 paths like RIP)
  - EIGRP uses a wildcard mask instead of a regular sbnet mask
  - To determine the EIGRP router id priorty order:
    - Manual config, highest loopback interface address, highest physical interface address  

- Other:
  - Wildcard mask: is like a sub mask but instead of '1' as on and '0' as off, it s the opposite. 
    - Example : 172.16.1.14/24 : submask = 255.255.255.0 // wildcard mask = 0.0.0.255  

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
 
### Dynamic Routing: 
- #show ip protocols:
  - shows routing protocol and AS,
-  
 



