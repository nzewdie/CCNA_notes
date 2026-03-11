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

#### Day 27:
- OSPF's metric is called cost
  - it is automatically calculated by dividing a reference bandwidth value by the interface's bandidth.
  - the default reference bandwidth is 100 mbps, but can be and should be changed.
    - should be changed because since there is no cost value below 1, it would assume a fastethernet, gigabet, and 10Gig ethernet are equal.
    - use cmd: auto-cost referecne-bandwidth [#_mbps] . Make sure the #mbps is much greater than the fastest connection can hold so 100000 is usulaly good. Do to all routers.
  -  loopback interfaces have a cost of 1
  -  You can change the ospf cost of an interface, which will take priority over the auto calculated cost.
    - you can also change the interface bandwidth, which would impact the auto-cost calc, but this is not recommended since it would affect more then just OSPF cacl.
- OSPF neighbors:
  - When OSPF is activated on an interface, the router starts sending OSPF hello mesages out of the interface at regualr intervales(hello timer). These are used to introduce the router to potential OSPF neighbors.
  - The default hello timer is 10 sec on an Ethernet connection
  - Hello messages are multicast to 224.0.0.5(multicast add for all ospf routers)
  - OSPF messages are encapsulated in an IP header, with a value of 89 in the protocol field.
  - OSPF Hello messages include : Source Router ID, and destination router id 
### OSPF Neighbor States:
- Down state: Once OSPF is activated on a routers(R1) interface, it will send an OSPF hello message to 224.0.0.5. Dest router ID : 0.0.0.0 because it doesnt know it yet.
  - It doesnt know about any OSPF neighboers yet, so the current neighbor state is down.
- Init State: when the R2(second router) recjives teh Hello packet, it will add an entry for R1 to its OSPF neighbor table.
  - In R2's neighbor table, the relationship with R1 is now in the init state. Init state = Hello packet recived, but own router ID is not in the Hello packet.
- 2-way State: R2 will send a Hello Packet containt the RID of both routers. R1 will insert R2 into its OSPF neighbor table in the 2-way state.
  - R1 will send another Hello message, this time containg R2's RID. now both routers are in the 2-way state. Both routers recive a paket with its own RID in it.
  - If both routers reach teh 2-way state, it means that all of the conditions have been met for them to become OSPF neighbors. They can now share LSAs to buld a common LSDB
  - In some networks **DR(Designated Router) and BDR(Backup Designated Router)** will be elected.
- Extrart state: The router with the higher RID wil become the Master and initiate the exchange. The router with the lower RID will become the slave. (2.2.2.2 > 1.1.1.1) R2 = master, R1= slave
  - to decide the Master and Slave, they exchange **DBD(Database Description)** packets
- Exchange State: the routers exchange DBDs which caontaion a list of the LSAs in thier LSDB.
  - these DBDs do not include detailded info about the LSAs, just basic info. The reciveing routers use this to determine which LSAs they must recive form they nighbor that they dont have
- Loading State: routers send **Link State Request(LSR)** messages to request that thier neighbors send them any LSAs they dont have.
  - LSAs are sent in **Link State Update(LSU)** messages. The routers send **LSAck(link-state acknowledgement)** messages to acknowledge that they received the LSAs
- Full State: the routers have full OSPF adjacency and identical LSDBs.
  - they continue to send and listen for Hello packets(every 10 sec by default) to maintain the neifhbor adjacency. Every time a hello packet is recieved, the 'dead'timer reserts(40 sec)
  - if dead timer = 0, then neighbor is removed.
  - the routers will continue to share LSAs as the network chagnes to make sure each router has the complte and accurate map of the network (LSDB)      
 
#### Day 28 Part 3:
- Loopback Interfaces:
  - A loopback interface is a virtual interface in the router, that is not dependent on a physical interface.
  - It provides a consistent IP address that can be used to reach/identify the router.
  - Loopback ip address becomes the router id (ex. 4.4.4.4 255.255.255.255) -> router id = 4.4.4.4
- OSPF Network Types:
  - The OSPF 'network type' refers to the type of connection between OSPF neighbors(Ethernet,etc)
  - Three main OSPF network types:
    - Broadcast: Enabled by default on Ethernet and FDDI(Fiber Distributed Data Interfaces) interfaces
    - Point-to-point: enabled by defualt on PPP(point-to-point Protocol) and HDLC (High-level data link control) interfaces
    - Non-brodcast: enabled by default on Frame Relay and x.25 interfaces
  - Boradcast network:
    - enabled on Ethernet and FDDI interfaces by defualt
    - routers dynamically discover neighbores by sending/listening for OSPF Heelo messages using multicast address 224.0.0.5
    - A DR(Designated router) and BDR(backup designated router) must be elected on each subnet( only DR if there are no OSPF neighbors)
      - routers wich aren't the DR or BDR become a DROther
      - DR/BDR election order of priority:
          1) Highest OSPF interface priority (all interfaces have a value of 1 by default)
          2) Highest OSPF Router ID
      - First place becomes the DR for the subnet, second places becomes the BDR
      - If you set the OSPF interface priority to 0, that router cannnot be the DR/BDR
      - ***The DR/BDR election is 'non-preemptive'. Once the DR/BDR are selected they will keep their role until OSPF is reset, ther interface fails/is shut down, etc.***
      - When the DR goes down, the BDR becomes the new DR(even if it is not newly the highest priority). Then an election is held for the next BDR.
      - DROthers will only move to the FULL state with the DR and BDR. The neighbor state with other DROthers will be 2-way.
        - Therefore, routers only exchange LSAs with the DR and BDR. DROthers will not exchange LSAs with each other. ALL routers will still have ths same LSDB
      - DR/BDR messages are multicast using address 224.0.0.6
  - Point-to-point network:
    - enabled on serial interfaces using the PPP or HDLC encapsulations by default
    - OSPF hello messages using multicast address 224.0.0.5
    - a DR and BDR are not elected
    - These encapsulations are used for 'point-to-point' connections, therefore there is no point in election a DR and BDR
    - The two routeres will form a Full adjacency with eachother
    - Serial Interfaces:
      - the default encapsulation is HDLC
      - You can configure PPP encapsulation with this command : (config-if)# encapsulation PPP
      - one side is DCE, one side DTE
      - Identify which side is DCE/DTE: #show controllers [interface_id]
      - you must configure the clock rate on the DCE side: (config-if)# clock rate [bps_value]
- OSPF neighbor requirements:
  - Area number must match
  - Interfaces must be in the same subnet
  - OSPF process must not be shutdown
  - OSPF router IDs must be unique
  - Hello and Dead timers must match
  - Authentication settings must match:
    - If one router has ospf authentication + authnetication-key, the other must also have ospf authentication and a matching key.
  - ***can become neighbors, but wont function propersly***
    - IP MTU settings must match: IP MTU is the maximum size of an IP packet that will be sent out of the interface. [default 1500 bits]
    - OSPF Network type must match
- OSPF LSA Types:
  - OSPF LSDB is made up of LSAs
  - There are 11 types of LSA, but there are only 3 you should be aware of for the CCNA.
    - Type 1(Router LSA)
      - Every OSPF router generates this type of LSA
      - it identifies the router using its router ID.
      - It also lists networks attached to the router's OSPF-activated interfaces 
    - Type 2(Network LSA)
      - Generated by the DR of each 'multi-access' network (ie. the broadcast network type).
      - Lists the routers which are attahced to the multi-access network. 
    - Type 5(AS External LSA)
      - Genrated by ASBRs to describe routes to destinations outside of the AS (OSPF domain)   
                  
  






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
    - simply tells the router which interfaces to activate the OSPF protocol on 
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
 
### Day 27: OSPF part 2:
- #show ip ospf interface brief:
  - shows the interface, ip add/mask, cost
- #show ip ospf neighbor:
  - shows neighbor id, state(full,loading ..etc), dead time, address, interface
- #show ip ospf interface [interface_id]:
  - show ospf detils about the interface
 
- (config-if)#ip ospf [proccess_id] area [area#]:
  - to active OSPF directly on an interface, without needing to do the network command.

- (config-router)#passive-interface default:
  - to configure all interfaces as OSPF passive
- (config-router)#no passive-interface [interface_id]:
  - to make a specific interface active
   
- (config-router)#auto-cost reference-bandwidth [mbps_value]:
  - used to change the refrence cost. make sure it is quite large (100000)
- (config-if)#ip ospf cost [value]:
  - to change the ospf cost of an interface  

### Day 28: part 3:
- (config-if)#ip ospf priority [value]:
  - to set ospf priority
 
- (config-if)#ip ospf authentication-key [password]:
  - to set an OSPF password/authenticaion-key
- (config-if)#ip ospf authentication:
  - to activate ospf authenticaion
 
- (config-if)#ip mtu [bytes_value]:
  - to set the ip mtu
  
 
- #show ip ospf database:
  - To examine the LSDB and see what LSAs are present. 









