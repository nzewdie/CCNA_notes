# Day 50 DHCP Snooping
  - DHCP snooping is a securtity feature of switches that is used to filter DHCP messages received on untrusted ports.
  - DHCP snooping only filters DHCP Messages
  - All ports are untrusted by default:
    - Usually, uplink ports (ports facing away from end-hosts; towards the internet[router]) are trusted, and downlink ports(ports facing the end-hosts) remain untrusted.


  - DHCP snopping can help defend against attacks like :
    - DHCP starvatoin: attacker sends large quanity of DHCP discover messages with various false MAC address -> leads to DHCP server to be full of false requestes and cant do its job
    - DHCP poisoning (Man-in-the-middle) : attacker acts as a DHCP server and when a client sends a request, it will send an IP address and use its own(attacker) IP address as the default gateway -> leads to attacker being able to see any/all messages being sent to the internet.
   
  - DHCP messages:
    - Messages sent by DHCP servers (DHCP snooping discards any messages recived from untreseted servers):
      - OFFER
      - ACK
      - NAK = Opposite of ACK, used to decline a client's REQUEST
    - Messages sent by DHCP Clients (DHCP snooing filters untrusted messages from clients):
      - DISCOVER
      - REQUEST
      - RELEASE = Used to tell the server that the client no longer needs its IP address
      - DECLINE = Used to decline the IP address offered by a DHCP server.

  - DHCP Snooping Operations:
    - If a DHCP messages is recived on a trusted port, forward it as normal without ispection.
    - If a DHCP message is received on an untrusted port, itspect it and act as follows:
      - If it is a DHCP server message, discard it
      - IF it is a DHCP clineet message, inspect it furtuer and act as follows:
        - Discover/Request messages: Check if frames'source MAC address adn DHCP messsage's CHADDR fields match. Match = forward, mismatch , discard
        - Release/Decline messages: Check if the packet's source IP address and the receiving interface match the entry in the DHCP snooping binding table. Match = forward, mismatch = discard
          - ***when a client succesfully leases an IP address from a server, create a new enry in the DHCP snooping Binding Table.***

  - DHCP snooping rate-limiting:
    - DHCP snooping can limit the rate at which DHCP messages are allowed to enter an interface.
    - IF the rate of DHCP messages cross the configured limit, the interface is err-disbaled
    - Like port security, the interface can be manually re-enabled, or automatically re-enabled with errdisable recovery  

  - DHCP Snooping CMD :
    - basic:
      -  #show ip dhcp snooping binding: to see DHCP connected devices 
      
      - SW1(config)#ip dhcp snooping: Globaly activate dhcp snooping
      - (config)#no ip dhcp snooping information option: doesnt allow switches to add option 82 on DHCP messages (deafult: Optoin 82 is activated and causes messged to be discarded)
      - (config)#ip dhcp snooping vlan [vlan_#] : Activates DHCP snooping on a specific vlan
      - (config-if)#ip dhcp snooping trust : configures an interface/port to be trusted
    - DHCP Snooping Rate-Limiting:
      - (config-if)#ip dhcp snooping limit rate [messages_per_sec_value]: to set the dhcp rate limiti     




# Day 51 Dynamic ARP Inspection:
- Dynamic ARP Inspectoin (DAI) is a security fearure of switches that is used to filter ARP messages received on untrusted ports.
- DAI only filters ARP messages.
- All ports are untrusted by default:
  - Typically, all ports connected to other network devices (switches, routers) should be config as trusted, while ports connected to end host remain untrusted.

- DAI can protect against these ARP attacks:
  - ARP Poisoning (Man-in-the-middle): The attacker will send a gratuitous ARP message using the targets IP address, thus all devices think the attacker is the target.
 
- DAI Operations:
  - DAI inspects the sender MAC and sender IP fields of ARP messages received on untrusted ports and checks that there is a matching entry in the DHCP snooping binding table
    - if there is a matching entry, the ARP message is forwarded normally
    - IF there isn't a matching entry, the ARP message is discarded.
  - ARP ACLs can be manulally configured to map IP address/MAC addresss for DAI to check
    - Useful for hosts that dont use DHCP
  - DAI also supports rate-limiting.

- DAI CMD:
  - #show ip arp inspection {op: interfaces }: show arp inspection info
  - SW1(config)#ip arp inspectoin vlan [vlan_#]: To enable DAI on a vlan
  - (config-if)#ip arp inspection trust: to eneable a trusted port(no DAI needed)
 
  - DAI Rate limiting:
    - (config-if)#ip arp inspection limit rate [pps_value] {op: [burst interval [seconds]]}: to enable a rate limit
 
  - DAI Optional Checks:
    - (config)#ip arp inspectoin validate [dst-mac /&|/ ip /&|/ src-mac ] : to inspect other aspects of ARP message like destinaion mac and/or ip and/or source mac
      - ***you must enter all of the validatoin checks you want in a single command***  


# Day 52 LAN Architectures:
- Common Terminologies:
  - Star: when several devices all connect to one central device we can draw them in a 'star' shape like below, so this is often called a 'star topology'.
  - Full Mesh: When each device is connected to each other device.
  - Partial Mesh: when some devices are connected to each other, but not all

- Two-Tier Campus LAN Design:
  - The two-tier LAN design consists of two hierarchical layers:
    - Access Layer(layer 2 switches):
      - The layer that end hosts connect to
      - Typically access layer switches have lots of ports
      - Qos marking is typically done here
      - Security services like port security, DAI, etc are typically performed here
      - switchports might be PoE-enabled for wireless APs, IP phones, etc 
    - Distribution Layer (multilayer swithces) [sometimes called aggregation layer]:
      - Aggregrates connectes from the Access Layer switches
      - typically is the border between Layer 2 and Layer 3
      - connects to services such as internet, wan, etc. ***in a two-tier design***
  - It is also called a 'collapsed core' design because it omits the Core layer found in the 3 tier design
 
- Three-Tier Campus LAN Design:
  - In large LAN networkk with many distrubutan layers, the number of connectes between distriiubual layers grow rapidly.
  - To help scale large LAN networks, you can add a Core layer.
    - Cisco recommends adding a core layer if more than 3 distribution layers in a single location.
 
  - The three tier LAN design consits of three hierarchical layers:
    - Access Layer
    - Distributan Layer
    - Core Layer:
      - Connects Distribution Layers together in large LAN networks
      - The focus is speed ('fast transport')
      - CPU-intensive operations such as security, QoS marking/classification, etc. should be avoided at this Layer.
      - Connects are all layer 3. No spanning-tree.
      - shoud maintain connnectivity throughout the LAN even if devices fail. More redundancy
 
- Spine-leaf Architecture:
  - Data centers used to use a three-tier archeteictier when most traffic in the data center was North-South(traffic moves from end hosts -> internet, and vise versa)
  - With the precedence of virtual servers, applicatoins are often deployed in a distributed manner (across multiple physical servers), which inreases East-West traffic
  - Three tier arch led to bottlenecks in bandwids and variable latency in East-west traffic
  - Spine-leaf Archeticture (aka: Clos archetecture) has become prominent in data centers)
 
  - Spine-leaf arc:
    - rules:
      - Every leaf switch(layer2) is connected to every spine switch(layer 2/3).
      - Evhery spine switch is connected to every leaf switch
      - leaf switches do not connect to other leaf switches
      - spine switches do not connect to other spne switches
      - End hosts only connect to leaf switches
    - The path taken by traffic is randomly chosen to balance the traffic load among the Spine switches
    - Every server is seperated by the same number of 'hops'(except those connnected to the same leaf), providing consistent latency for East-West traffic.
   
- SOHO Networks:
  - Small office/Home office (SOHO) refers to the office of a small company, or a small home office with few devices.
  - Usually a single devie will handle all of the networking needs ; called a home rotuer or wireless router
    - The one device can serve as a :
      - router, switch, firewall, wireless access point, and modem 












  
