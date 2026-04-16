# Day 62 Software-Defined Networking (SDN)
- SDN Review :
  - SDN is an approach to networking that centrilizes the control plane into an applicatoin called a controller.
  - Traditional control planes use a distributed architecture
  - An SDN controller centrilizes control plane functions like calculating routes.
  - The controller can interact programmatically with the network devices using APIs
  - The SBI (southbound interface) is used for communications between the controller and the network devices it controls
  - The NBI (Northboung interface) is what allows us to interact with the controller with our scripts and applications.
 


- SDN Architecture:
  - Applicatoin Layer (not the same as Application layer in OSI model):
    - Contains scripts/applicatoins that tell the SDN controller what network behaviours are desired
  - Control Layer:
    - Contains the SDN controller that receives and processes instructions from the applicatoin layer.
  - Infrastructure layer:
    - Contains the network devices that are responsible for forwarding messages across the network.
 
- SD - Access:
  - Cisco SD-Access is Cisco's SDN solution for automating campus LANs.
    - ACI (Application Centric Infrastructure) is their SDN solutions for automating data center networks.
    - SD-WAN is their SDN solution for automating WANs
  - Cisco DNA (Digital Network Architecture) Center is the controller at the center of SD-Access.
 
  - The Fabric is the combination of the overlay and underlay; the physical and virtual network as a whole.
    - There are three different roles for switches in SD-Access:
      - Edge nodes: Connect to end hosts
      - Border nodes: connect to devices outside of the SD-Access domin, ie. WAN routers.
      - Control nodes: Use LISP(Locator ID Seperation Protocol) to preform various control plane functions.
    - Underlay: the underlying physical network of devices and connections which provide IP connectivity (ie. using  IS-IS // or OSPF) [Multilayer switches and their connections]
      - The underlays purpose is to support the VXLAN tunnels of the overlay.
        - You can add SD-Access on top of an existing network (brownfield deployment) if your network hardware and software supports it.
          - In this case DNA Center won't configure the underlay
        - A new deployement (greenfield deployment) will be configured by DNA Center to use the optimal SD-Access underlay:
          - All switches are layer 3 and use IS-IS as their routing protocol
          - All links between switches are routed ports (only layer 3). This means STP is not needed
          - Edge nodes (access switches) act as the default gateway of end hosts (routed access layer)     
    - Overlay: is the virtual network built on top of the physical underlay network. [SD-Access uses VXLAN (virtual Extensibel LAN) to build tunnels ]
      - LISP provides the control plane of SD-Acess.
        - A list of mappings of EIDs (endpoint identifiers) to RLOCs (routing locators) is kept.
        - EIDs identify end host connected to edge switches, and RLOCs identify the edge switch which can be used to reach the end host.
      - Cisco TrustSec(CTS) provides policy control (QoS, secuity policy, etc).
      - VXLAN provides the data plane of SD-Access     

