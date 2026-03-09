# Day 26/27/28 - OSPF :
- OSPF is a Link State Dynamic Routing Protocols.
  - Link State : All routers creates a 'connectivity map' of the network. Each router advertises info about its interfaces to its neightbors.
- OSPF (Open Shortest Path First) uses the Shortest Path First algorith (aka Dijkstra's algorithm)
- There are 3 versions of OSPF :
  - V1 = old not used anymore, v2 = used for IPv4(what the ccna is on), v3 = used for IPv6(can be used for ipv4, but v2 is usualy used).
- Routers store info about the network in LSAs (Link state advertisements)
  - Which are organized in a strunture called LSDB (Link State database)
- Routers will ***Flood*** LSAs until all routers in teh OSPF area develop the same map of the network (LSDB)
- OSPF has three main steps in the process of shareing LSAs and determining the best route to each destination in the network.
  - 1) Become neighbors with other routers connected to the same segment
    2) Exchange LSAs with neigboer routers.
    3) Calculate the best routes to each destination, and insert them into the routing table.
- OSPF uses areas to divide up the network
  - an Area is a set of routers and links that share the same LSDB
  - The backbone area(area 0) is an area tha all other area must connect to.
  - Internal routers : routers with all interfaces in the same area
  - Area Border Routers(ABRs) : routers with interfaces in muliple areas.
  - Backbone routers : routers connected to the backbone area(area 0)
    - all routers in area 0 and ABRS connected to them are backbone routers
  - Intra-area route: is a route to a destination inside the same OSPF area
  - Interarea route : is a route to a destination in a diffrent OSPF area
  - OSPF Area rules:
    - OSPF ares should be continguous. All routers and links in the same area must be directly connected.
    - All OSPF area must have at least one ABR conneceted to the backbone area
    - OSPF interfaces in teh same subnet must be in the same area   
- In large networs, a single-area design can have negative effect:
  - SPF algorith take more time to calculate, takes more processing power, and larger LSDB take up more memory on the routers. Any changes will cause a new flood.
- OSPF router ID order of priority:
  - 1) Manual Configuration
  - 2) Higest IP address on a loopback interface
  - 3) Highest IP address on a physical interface
- ASBR (autonomous system boundary router): is an OSPF router that connects the OSPF network to an external network.
  - If the router is connected to the internet, after using the 'default-information originate' command, the router becomes the ASBR 
 








## CMD:
- OSPF config:
  - Typicly you will only use one OSPF procces id. The OSPF process ID is locally significant. Routers with diffrent process IDs can become OSPF neighbores
  - network command:
    - tells OSPF to look for any interfaces with an IP address contained in teh range specified in the network command.
    - active OSPF on the interface in teh specified area
    - the router will then try to become OSPF neighbors with other OSPF-activated neighbor routers.
  - passive-interface command:
    - to tell the router to stop sending OSPF 'hello' messges out of the interface.
    - Should always use this command on interfaces which don't have any RIP neighbors.
    - Howerver, the router will continue to send LSAs informing it's neighbors about the subnet config on the interfaces
  - Maximum-paths command:
    - to tell how many ECMP paths one can have to load-balance    
 
### Day 26: basic OSPF config:
- #show ip protocols:
  - shows routing protocol, router id, if ASBR router, number of areas in the router, maximum pahts, routing for networks, passive interfaces, routing ingo sources(router neighbors), distance

- (config)#router ospf [router_id]
  - Enter OSPF config mode
- (config-router)#network [network_address of interface] [wildcard_mask] area [area_#] {#net 10.0.12.1 0.0.0.0 area 0}:
  - to assign what network the router is apart of and what area. Must be done for each network it is connected to (basicly per interface). Basiclaly /32 add of the interface but with a 0.0.0.0 subnetmask.
- (config-router)#passive-interface [interface_id]:
  - to tell the router to stop sending OSPF 'hello' messges out of the interface.
- (config)#ip route 0.0.0.0 0.0.0.0 [ip_add of the next hop to the internet]:
  - to make a default route. A route to the 'internet'
- (config-router)#default-information originate:
  - to advertise default route info to its neighbors
- (config-router)#router-id [router id]:
  - to set the router ID. You will most likely have to clear OSPF proccess or restart the router for the ne id to set.
- (config-router)#maximum-paths [number of paths]:
  - to change how many ECMP path the router can choose to loadbalance to same destination
- (config-router)#distance [distance]
  - to configure the preffered routing protocol, the lower distance number the more prefered. AD
- (config)#interface loopback [#]{0}:
  - to create a loopback interface. Then assign it a loopback address.







