# Day 19: DTP/VTP:
- DTP(Dynamic Trunking Protocol)
  - DTP is a Cisco proprietray(ONLY on Cisco switches) protocol that allows Cisco switches to dynamicaly determine their interface status (access or trunk) without manual config
  - DTP is enabled by default on all Cisco switch interfaces
  - For security purposes, DTP shoudl be disabled on all switchports
    - manual config is recommended :
      - "switchport mode access" or "switchport mode trunk"
  - Auto vs desirable:
    - Dynamic desirable mode : will activley try to form a trunk with other cisco switches.
      - Form a trunk if other swich is in : trunk mode , dynamic desirable mode, or dynamic auto mode
      - Form a static access if other switch : access(static access) mode
    - Dynamic auto mode: will NOT activly try to form a trunk, however it will form a trunk if other switch want to.
      - Form a trunk if other swtich: sw mode trunk, sw mode dynamic desirable
      - Form a static access if other sw: sw mode dynamcic auto, sw mode access
  - If miss-match modes (static access vs trunk), this will lead to error and no netwok traffic
  - DTP will not form a trunk with a router, pc, etc.
  - Older switches are set to "swi mode dynamic desirable" by default, newer switches are set to "swi mode dynamic auto" by defualt.
  - to disable DTP negotiation CMD: "switchport nonnegotiate"
    - also configuring an access port with "swi mode acc" also disables DTP negotiatin
  - Switches that support both 802.1Q and ISL trunk encapsulatoins can use DTP to negotiate the encapsulation they will use.
    - This negotiation is enabled by default CMD: "swi trunk encapsulation negotiate"
    - ISL is favored over 802.1Q, so if both switches support ISL it will be selected.
    - DTP frames areve sent in VLAN1 when usint ISL, or native VLAN when using 802.1Q
- VTP(VLAN Trunking Protocol):
  - VTP allows you to configure VLANs on a central VTP server switch, and other switches(VTP clients) will sunchronize their VLAN database to the server.
  - it is designed for large netwokrs with many VLANs, so that you don't have to configure each VLAN on every switch
  - it is rearely used, and is recommended thay you do not use it
    - One danger is: if you connect an old switch with a higher reviesoin number to your network(and has the same VTP domain name), all switches in teh domain will sync with the old VLAN database. Potentially making all host loose connection.
  - there are 3 VTP versions: 1,2,and 3
  - Cisco switches operate in VTP server mode by default.
  - to reset a swtiche's VTP revisoin number to 0:
    - change the VTP domain to an unused domain nume // or chage the switch to VTP  trasparent mode.    

  - There are 3 VTP modes: server, client, and transparent. (ie.. vtp mode [ser/cli/transp]
    - Servers:
      - can add/modify/delete VLANs
      - store the VLAN database in non-volatile RAM(NVRAM).
      - will increase the reviseoin number every time a VLAN is add/mod/del
      - will adveratise the latest verseon of the vlan databse on trunk interfaces
        - and the VTP clients will synchorize their VLAN database to it
      - VTP servsers also function as VTP clients
    - Clients:
      - CANNOT add/mod/delt VLANs
      - Do not store the VLAN database in NVRAM(except in VTPv3)
      - will sync their VLAN databse to there server with teh highest revisoin number in theri VTP domain
      - will advertise their VLAN database, and forward VTP advertisments to other clinets over thier trunk ports.
    - Transparent:
      - does not participate in the VTP domain(does not sunc its VLAN database)
      - maintains its own VLAN database in NVRAM. it can add/mod/del VLANs, but they wont be advertised to other switches
      - Will forward VTP advertisements that are in the same domain as it.
     


# Day 20-21: Spanning Tree protocol(STP):
- Network Redundancy:
  - Redundancy is an essential part of network design.
  - Modern etwokr s are expected to run 24/7/365. As much as possible, implement redundancy at every possible point in the network
  - redundacy  is possible at router and switch level but on host level it variesy. PC have 1 NIC so can only be connectted to 1 switch, servers have mulitiple NICs so redundacy is possible
- Broadcast Storms:
  - Since Ethernet headers dont have a TTL(time-to-live) field, wrongly configured networks can cause broadcast frame sto loop around a network indefinifly.If enough of these looped broadcast accumiltes, this causes a broadcast storm.
  - MAC address Flapping :
    - since swtiches 'learn' mac addresses from the sourece mac of a frame, each time it recies the same soure on a diffrent interface, it will update the MAC address table.
   

- STP(Spanning Tree Protocol):
  - Classing Spanning tree ptotocol = IEEE 802.1D
    - Switches from ALL vendors run STP by default
  - STP prevents Layer 2 loops by placing redundant ports in a blocking state, essentially disabling the interface
  - These interfaces act as backups that can enter a forwarding state if any active(forward) interface faiils
    - interfaces in a forwarding state behave normally.
    - interfaces in a blocking state only send or receive STP messages (Called DPDUs[Bridge Protocol Data Units])
  - By selecting witch pors are fowardin and which ports are bocking, stp creates a sing path to/from each point in the network. This prevents Layer 2 loops.
  - STP-enabled switches send/recive Hello BPDUs out of all interfaces, the default timmer is 2 seconds.
    - if a switch recives a hello BPDU on an interface, it know s that interface is connected to another swtich(only switchs do BPDU)
  - Switches use one filed in the STP BPDU, the ***Bridge ID*** filied , to elect a ***root bridge(bridge = ~ switch)*** for the network.
    - Bridge ID ***8 bytes (64 bits)***
      - Bridge Priority ***16 bits***
        - bridge priority ***4 bits*** : can only change the value in units of 4096(default is 32768)
        - Extended systems ID (VLAN ID) ***12 bits***: VLAN ID of Switch
      - MAC Address ***48 bits*** : mac address of switch. if all swithces have same bride priority, lowest mac address is the root bridge 
  - This switch with the lower Bridge ID becomes the root bridge
  - ALL ports on the root bridge are put into a forwarding state(designated ports), and other switches in the topology must have a path to reach the root bridge.
  - When a switch is powered on, it assumes it is the root bridge.
    - it will only give up its position if it recieves a 'superior' BPDU(lower bridge ID).
  - Once the topology has convered an all swithes agree on the root bridge, only the root bridge send BPDUs
    - other switches in teh etwork will forward these BPDUs, but will not gernerate their own original BPDUs
   

- Spanning Tree Port States:
  -  Root/Designated ports remain stable in a Forwarding state (aslong as the net topology does not chage)
    - Port in forwarding state operate as normal. Sends/recives BPDUs, Sends/recives normal traffic, learns MAC address ...etc.  
  -  Non-Designated ports remain stable in a Blocking state(aslong as net topo does not change)
    - Interfaces are effectivly disabeld to prevent loops
    - Interfaces can not send/recive regular net traffic, learn MAC address. It will drop any regular traffic it recives
    - Interface ***DO*** recive STP BPDUs, but do not forward STP BPDUs
  -  Listening and Lerning are transitions states which are passed through when an interface is activeatd, or when a Blocking port must transition to a Forwarding state due to a change in the network topology.  
    - Listening state (transitional):
      - After the blocking state, interfaces with the Designated or Root role enter the Listening state.
      - ***ONLY*** Designated or Root ports enter teh Listending state(non-desgnated are always Blocking)
      - Listing state is 15 seconds long by dafult. Determined by the forward delay timer
      - Interface in Listening state ***ONLY*** forwards/receives STP BPDUs
      - Interfaces still do ***NOT*** send/recive regualr trafffic , or learn MAC address from regular traffic
    - Learning State (transitional):
      - After listeing state, a desegnated/root port will enter the learnign state.
      - the learning state is 15 seconds logn by deffault. Also determined by the forward delay timer.
      - Interfaces ***DOES*** ONLY sends/recives STP BPDUs, and learns MAC address from regular traffic that arrives on the interface
      - Interfaces does ***NOT*** send/recive regualr traffic

- Spanning Tree Timers:
  - Hello: How long the root bridge sends hello BPDUs : default = 2 sec
    - Only root switch cretes BPDUs and switches will only forward BPDUs on their designated ports ( ***not root ports***)
  - Foward Delay: How long the switch will stay in the Listenign and learing states (each state is 15 sec= total 30 sec) : default 15 sec
  - Max Age: How long an interface will wait to change the STP topology after ceasing to recive Hello BPDUs. The timer is reset every tiem a BPDU is recieved : 20 sec (10 * Hello)
    - If max age timer gets to 0 (after 20 sec of not reciveding a Hello BPDU) it means there is an issue with root port and it should change its root port or find another solution.
    - IF the switch selectest to change its non-designated port to becomne a designated or root port, it will transition from the blocing state -> listeing state(15sec) ->learing state(15sec), and then finaly the forwaridn state. It could take a total of 50 sec for a blocking interface to transintoin to a forwarding.
   
- Spannig Tree BPDU:
  - Cisco's PVST+ Destination address = (01:00:0c:cc:cc:cd)


- Spanning Tree Optional Features (STP Toolkit):
  - Portfast :
    - allows a port to move immediately to the forwarding state, bypassing Listening and Learning.
    - if used, it ***Must be enabled only on ports connected to end hosts***, if connected to another swich it could cause a layer 2 loop.
    - Doing this can improve user performance because it limits the wait time (due to listeing and learing) [30 sec]
  - BPDU Guard:
    - if an interfaces with BPUD Guard enabled receives a BPDU from another  switch , the interface will be shut down to prevent loop from forming
    - protects the STP topology by preventing unauthorized devices from becoming part of the network.
      - if a BPDU Guard-enabled port recieves a BPDU it enters the error-disabled(err-disable) state. (a BPDU guard enabled port can still send BPDUs)
        - To recover an errDisable port, you can shutdown and then noshutdown the port or use errdiable recovery cmd 
  - BPDU filter:
    - Stops a port from sending BPDUs or processing received BPDUs
    - This helps reduce wasted bandwidth and processing paower (minimal), but more importanticly doesnt send out the LANs STP topolgy unnecsessaryly (security)
    - Can be enabled localy(per-port [ not recommended]  // no send and ignore receved) or globally (all portfast ports [recommended] //no send but does ***not*** ignore recived).
      - if gloably assigned BPDU filter is enabled, if port recieves a BPDU, PortFast and BPDU filter are disabled, becomes normal STP port
      - spanning-tree portfast [edge] bpdufilter default 
  - Root Guard:
    - to prevent from accepting superior BPDus from switches outside of your control.
    - this ensures that the root bridge remains in your LAN.
    - Configure root guard to ports connected to swithces outside of your control. Cannot be configured globaly   
  - Loop Guard :
    - Protects the network from loops by blocking a port if it unexpectidly stops receiving BPDUs
      - happes if a software bug preventig a switch from sending BPDUs or a hardware issue causing a unidirectional link.
    - if a loop guard enabled port sotps reciving BPDUs, it enters the Broken(loop inconsistent state) [disabled STP port]. if it starts reciving BPDU, it auto re-enables
    - ***Loop Guard and Root Guard are mutally exclusinve, the most recent configuratoin will override the older one.***      

## STP Process (summary) ***STUDY TOPOLGY***
1) One switch is elected as the root bridge. All ports on the root bridge are designeated ports(forwarding state). Root bridge slection:
  - Lowest bridge ID 
2) Each remaing switch will select ***ONE*** of its interfaces to be its ***root port***(forwarding state). Ports across from the root port are allways designated ports. Root port selection:
  - Lowest Root Cost:
    - Speed      :   STP Cost
      - 10 Mpbps :   100
      - 100 Mbps :   19
      - 1 Gbps   :   4
      - 10 Gbps  :   2
    - root bridge ports have a cost of 0
  - Lowest neighbor bridge ID
  - Lowest neighbor port ID ( f0/1 vs f0/2 = f0/1 has a lower port ID)
3) Each remaing collisoin domain will select ONE interface to be a designated port (forwarding state). The other port in the collion domain will be non-designated(blocking). Designated port selectin:
  - interface on switch with lowest root cost
  - interface on switch with lowest bridge ID



# Day 22: Rapid Spanning Tree Protcol:
- Spanning tree versions:
  - Industry standards(IEEE):
    - Spanning Tree Protocol (802.1D):
      - The orignal STP
      - All VLANs share one STP instance, therefore cannot load balance
    - Rapid Spanning Tree Protocol : RSTP(802.1w):
      - much faster at converging/adapating to netwokrk changes than 802.1D
      - still all VLANs share one STP instance
      - The heart of teh protocol is a new bridge-bridge handshake mechanism, which allows ports to move difrecly to forwarding.
    - Mulitple Spanning Tree Protocol (802.1s):
      - uses modified RSTP mechanics.
      - Can group muliple VLANs into differnet instances (ie. VLANs 1-5 in instance 1, VLANs 6-10 in instance 2) to prefom load balancing
      - ***This is prefered for large networks***   
  - Cisco Versions:
    - per-VLAN Spanning Tree Plus (PVST+):
      - Cisco's upgrade to 802.1D
      - Each VLAN has its own STP instance. Thus can load balance by blocking diffrent ports in each VLAN
    - Rapid per-VLAN spanning Tree plus(Rapid PVST+):
      - Cisco's upgrade to 802.1w. Rapid With the PVSt+ capabilites
      - ***This is prefered/used for regual networks***
 
  - STP VS RSTP:
    - For RSTP , The heart of the protocol is a new bridge-bridge handshake mechanism, which allows ports to move difrecly to forwarding.
    - The port cost are also updated in RSTP, now includes 100 Gbps and 1 Tbps. ALso the cost of 10 Mbps went from 100 to 2,000,000.
    - RSTP Port states :
      - Discarded (disabled + blocking) : recive BPDU , no regulat traffic, no mac address learing , stable state
      - Learing (listening + learing +) : send and recive BPDU, no regular traffic, yes mac address learing, transition state
      - Forwarding : yes, yes, yes , stable
    - UplinkFast, BackboneFast, and PortFast are built into RSTP
      - to help blocking/discarding ports rapidly move to forwarding. 
    - RSTP Port Roles :
      - Root Port ( same as STP)
      - desgnated ( same as STP)
      - non-desgnated (split)
        - alternate port :
          - same as the blockign ports in STP
          - functions as a bakup to the root port
            - if root port fails, the swith can immediately move its best alternative port to forwarding (simmilare to STP feature UplinkFast) 
        - backup port :
          - a discarding port that recives a superior BPDU from another interface on the sme switch
          - This only happens whn two interfaces are connected to the same collison domain (hub)
          - function as a backup for a designated port
    - Rapid STP is compatible with Classic STP(the RSTP switch will adopt a listeing, learing, forwarding proces)
    - Protocol Versions: STP = version 0 , RSTP = Version 2
    - In RSTP all switches originate and send thier own BPDUs from their designated ports, unlike STP which has the root bridge originate and the rest forward.
    - All switches running RSTP send their own BPDUs every hello time(2 sec)
      - Switches 'age' the BPDU info much more quickly. STP waits 10 hello intervals(20 sec), while RSTP waits 3 hello BPDUs(6 sec) before it considers a neighbor lost.
        - it will 'flush' all MAC address learned on the interface
    - RSTP Link Types:
      - Edge: a port that is connected to an end host. Moves directly to a forwarding, without negotiation. Function like PortFast
      - Point-to-point: a direct connection between two switches.
      - Shared: a connection to a hub. Must opeerate in half-duplex mode.    




## CMD:
- #show interface [int_id] switchport:
  - to see admistative and operational mode of interface(trunking vs static access).
- #show spanning-tree
  - to see spanning tree info on a switch.
- (config-if)#spanning-tree portfast: 
  - to set an interface into portfast mode. Also to set as edge link-type.
  - /// (config)# spanning-tree portfast defualt : to enable portfast on all access ports(not trunk ports)
- (config-if)# spanning-tree bpduguard enable
  - to enable BPDU guard
  -  /// (config)# spanning-tree portfast bpduguard default : to enable BPDU guard on all ***portfast-enabled*** interfaces
- (config)#spanning-tree mode ? {mst // pvst// rapid-pvst}
  - set the spanning-tree mode
- (config)#spanning-tree vlan [vlan_id] root primary:
  - makes this switch as the root bridge. sets the STP priority of the switch to 24576 or 4096 less than the lowest STP priority assigned to a switch. (lowest stp priority = root bridge)
- (config)#spanning-tree vlan [vlan_id] root secondary:
  - makes this switch as the secondary root bridge. sets the STP priority of the switch to 28672 or 4096 less than the second lowest STP priority assigned to a switch. (lowest stp priority = root bridge)
- (config)#spanning-tree vlan [vlan_id] priortiy [priority_vlaue]:
  - sets the STP priorty. Incriments of 4096.
- (config-if)#spanning-tree vlan [vlan_id] ? { cost [value] /// port-priority [value] }
  - to set a cost and port priority of an interface in a specific vlan
- #show spanning-tree interface [interface] detail:
  - to see the interfaces spanning tree info (ie. portfast mode bpdu sent path cost...)
- (config-if)#spanning-tree portfast disable:
  - to disable portfast on a specific ports
- (config-if)#spanning-tree portfast trunk :
  - to enable portfast on a trunk port. ***Only needed when handling server vertualization or router on a stick ROS***
 
- (config)# errdisable recovery cause [cause {bpduguard}]:
  - to enable errdisable recovery on a cause{bpduguard]
- (config-if)#spanning-tree guard root :
  - to enable root guard on a port
- (config-if)#spanning-tree guard loop :
  - to enable root guard on a port
 
- (config-if)#spanning-tree link-type point-to-point :
  - to manually config int conection as a point to point link
-  
  
