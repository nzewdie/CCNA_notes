# Day 56 Wireless Architectures
- 802.11 (Wireless LAN) Frame Format:
  - Frame control(2 bytes): provides information such as the message type and subtype
  - Duration/ID(2 bytes): Depending on the message type, this field can indicate:
    - the time (in microseconds) the channel will be dedicated for transmissoin of the frame.
    - and identifier for the associaion (connection)
  - Addresses(6 bytes each): Up to four address can be present in an 802.11 frame.
     - Destination Address (DA): Final recipient of the frame
     - Source Address (SA): Original sender of the frame
     - Receiver Address (RA): Immediate recipient of the frame
     - Transmitter Address (TA): immediate sender of the frame
   - Sequence Control(2 Bytes): Used to reassemble fragments and eliminate duplicate frames
   - QoS Control(2 bytes): Used in QoS to prioritize certain traffic
   - HT (High Throughput)(4 bytes) Conrol: Added in 802.11n to enable High Throughput operations
   - FCS(Frame check sequecne)(4bytes) same as ethernet frame, used to check for errors.

 - 802.11 Association Process:
   - For a station(client) to send traffic through the AP, it must be associated with AP.
   - There are three 802.11 connection states:
     - not authenticated, not associated /// authenticated, not associated /// Authenticated and Associated.
     - Station must be authenticated and associated with the AP to send traffic through it.
   - Usual proccess:
     - Probe request is sent to AP
     - Probe response is sent by AP
       
     - Authenticatoin request is sent to AP
     - Athenticatoin response is sent by AP
    
     - Asociatoin request is sent to AP
     - Associatoin response is sent by AP
   - Two ways a station can scan for a BSS:
     - Active scanning : The station sends probe requests and listends for a probe response from an AP.
     - Passive scanning: the station listens for beacon(advertisement of BSS) messages from an AP
  
 - 802.11 Message Types:
   - Management: Used to manage the BSS
     - Beacon, probe request/response, authentication, association request/response ...etc
   - Control: Used to control access to the medium(redio frequency). Assists with delivery of managment and data frames.
     - RTS(Request to send), CTS(Clear to send), ACK
   - Data: used to send actual data packets
  


  - There are three main wireless AP demplyement methods:
    - Autonomus APs
      - Autonomus APs are self-containded systems that don't rely on a WLC
      - Autonomus APs are configured individually
        - Can be configured by console cable (CLI), telnet/SSH (CLI), or HTTP/s web connectoin (GUI)
        - An IP address for remote managemtn should be configured
        - The RF paraments , security policies, QoS rules, etc. are configured individually on each AP.
      - Autonomus APs connect to the wired network with a trunk link
      - Data traffic from wireless client has a very direct path to the wired network or to other wireless clients.
      - Each VLAN has to streatch acorss the entire netowrk. This is bad becaseu:
        - Large broadcast domains, Spanning tree will disable links, adding/deleting VLANs is very labor-intensive
      - Autonomous APs can be used in small network , but not viable in medium or large networks
           
    - Lightweight APs
      - The functions of an AP can be split between the AP and a Wireless LAN Controller (WLC)
      - Lightweight APs handle 'real-time' operations like transmitting/receiving RF traffic, ecriptoin/decripoin of traffic, sending out becons/probes, etc
        - Other functions are carried out by a WLC, for example RF managemtn, security/QoS management, client authenticaion, client assosciation/roaming managemtn, etc.
      - This is called spit-MAC architecure
        - the WLC is also used to centrilly configure the lightweight Ps
        - the WLC can be located in the same vlan/subnet or a diffrent one
        - the WLC and lightweight APs authenticate each other using digital certficatoins installed on each device
      - The WLC and lightweight APs use a protocol called CAPWAP (Control And Provisioning of wireless accces points) to communicate
        - Two tunnels are created between each AP and the WLC:
          - Control tunenr (UDP port 5246). This tunnel is used to configure the APs, and control/mangae the operations. All traffic is the tunnel is encrypted by default
          - Data tunnel (UDP port 5247). All traffic from wireless clients is sent throguht the tunnel to the WLC. Not directly to teh wired netowrk. Traffic not encrypted by default.
          - Since all traffic from wireless clients is tunneled to the WLC with CAPWAP, APs connect to switch access ports, not trunk ports
        - Benefits: Scalablity, dunamic channel assignemtn, trasmit power optimisaion, self-healing wireless coverage, semless roaming, client load balancing, secukrty/QoS management
        - Lightwigth AP operations:
           - Local default mode , Flexconnect : local + if WLC is down, traffic becomes wired ( baicly becomes Autonomus ap), sniffer :doenst offer BSS , just moniters mesasages...etc     
    - Cloud-based APs
      - Cloud-based AP architecture is in between autonomus AP and split-MAC archetcure.
        - Autonomus APs that are centrally managed in the cloud.
      - Cisco Meraki si a popular cloud-based Wi-Fi solution.
      - Data traffic is not sent to the cloud. it is sent directly to the wired network like when using autonomous APs. Only managment/control traffic is sent to the cloud.
     

  - WLC Deployments
    - In a split-MAC architecture, there are four main WLC deployment models
      - Unifed: The WLC is a hardware appliance in a central locatoin of the network :: Most APs on one WLC
      - Cloud-Based: The WLC is a VM running on a server, usually in a private cloud in a data center. NOT SAME AS CLOUD-BASED AP ARCHITECURE 
      - Embeded: The WLC is integrated within the switch
      - Mobility Express: The WLC is integrated within an AP ::: Least APs on one WLC


# Day 57 Wireless Security
- 
















 
