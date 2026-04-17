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

- Cisco DNA Center:
  - Cisco DNA Center has two main roles:
    - The SDN controller in SD-Access
    - A network manager in a traditional network(non-SD-Access)
  - DNA Center is an applicatoin installed on Cisco UCS server hardware.
  - It has a REST API which can be used to interact with DNA center.
  - The SBI supports protocols such as NETCONF and RESTCONF (as well as traditional protocols like Telnet, SSH, SNMP)
  - DNA Center enables intent-based networking (IBN)
    - The goal is to allow the engineer to communicate their intent for network behavior to DNA Center, and then DNA Center will take care of the details of the actual configurations and policies.
  - DNA Center allows engineer to specify the intent of the policy ( this gorup cant communicate with this gorup, this group only has acces to this server ..etc) an DNA center will take care of the exact details of implelmenting the policy.
 



- DNA center vs Traditional Network Managment
  - Traditional :
    - Devices are confiugred one-by-one via ssh or console
    - Devices are manually configure via console connection before beign deployed
    - Configureateoins and polices are manges per-devcice ( distributed)
    - new netowrk deplyements can take a long time due to manual labor requried
    - errors and failtures are more likely due to increased manual effort
  - DNA Center-based network managemtn:
    - devices are centreally managed and monitered form teh DNA Center GUI or other applicatoins using its REST API
    - The administorator communicates thier intended netowrk behaviour to DNA cneter, which then changes conf basd on that on each device
    - Confi and policy are centeraly mangeed
    - software versions are also centreally managed
    - new network deployemnt are much quicker.   
  

# Day 63 Ansible, Pupper & Chef -  Part 1
- Configuration Drift:
  - Configuration drift is when individual changes made over time cause a device's configuration to deviate from the standard/correct configurations as defined by the company
    - Althogh each device will have unique parts of its config(ip add, hostname ,etc), most of the device's config is usually defined in standard templetes designed by architrects/engin/
    - As individual enginers make changes to devices( troubleshot, test config, etc) the config of a device can drift away from teh standard
  - Even without automation tools, it si best to have standard configuration management practices

- Configuratoin Provisioning
  - Configuration provisioning refers to how configuration changes are applied to devices
    - This includes configuring new devices, too
  - Traditionally, configuration provisioning is done by connecting to devices one-by-one via SSH
    - This is not practical in large networks
  - Configuratoin management tools like Ansible, Puppet, Chef allow us to make changes to devices on a mass scale with a fractoin of the time/effort
  - Two essential components: templates and variables
    - Template: shared by all devices
    - Variabels: specific to each devices
 

- Configuratoin Management Tools:
  - Configuratoin managemtn tools are network automation tools that facilitate the centralized control of large numbers of network devices
  - Tools like Ansible, Puppet, and Chef, were origninally developed to enable server system admins to automate the process of creating, configuring, and removing VMs
  - These tools can be used to perform taks such as:
    - Generate config for new devices on a large scale
    - Perform configuratoin changes on devices (all devices , or certain subset of devices0
    - Check device config for compiance with defined standards
    - Compare config between devices, and between diffrent versions of config on the same device
 
- Ansible  



















