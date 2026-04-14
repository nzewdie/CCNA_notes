# Day 59 Network Automation
### Part 1 & 2

## Part 1
- Network AUthomation Benifits:
  - Human error is reduced
  - Netowrks become more scalable
  - Network-wide policy compliance can be assured
  - The imporved efficency of network operates reduces the opex (operating expenses)
- There are various tools/methods that can be sued to automate tasks in the network:
  - SDN (Software-Defined Networking)
  - Ansible
  - Puppet
  - Python Scripts

- Routers vs. Switches(layer2):
  - Routers:
    - it forwards messages betowrk networks by examining info in the Layer 3 header
    - It uses a routing protocol like OSPF to share route info with other routers and build a routing table
    - It uses ARP to build an ARP table, mapping IP addresses to MAC addresses
    - It uses Syslog to keep logs of events that occur
    - It allows a user to connect to it via SSH and manage it
  - Switch:
    - It forward messages within a LAN by examining info in the layer 2 header
    - it uses STP to ensure there are no layer 2 loops in the network
    - it builds a MAC address table by examining the source MAC address of frames
    - it uses Syslog to keep logs of events that occur
    - it allows a user to connect to it via SSH and manage it

- The various functions of network devices can be logicaly divided up (categorized) into planes:
  - Data Plane:
    - All tasks involved in forwarding user data/traffic from one interface to another are part of the data plane
    - A router receives a message, looks for the most specific matching route in its routing table, and forwards it out of the apporoprate interaface to the next hop.
      - it also de-encapsulates the original layer 2 header, and re-encapsulates with a new header destined for the next hops MAC address.
    - A switch receives a messge, looks at the destination MAC address, and forwards it out of the appropriate interface (or floods it).
      - This includes functions like adding or removing 802.1q VLAN tags.
    - NAT (changing the src/dst addresses before forwarding) is part of the data plane
    - Deciding to forward or discard messages due to ACLs, port security, etc. is part of the data plane.
    - The data plane is also called the 'forwarding plane'
  - Control Plane:   
    - How does a device's datga plane make its forwarding decisions?
      - routing table, MAC address table, ARP table, STP, etc.
    - Functions that build these tables (and other functions that influence the data plane) are part of the control plane
    - The control plane controls what the data plane does, for example by building the router's routing table.
    - The control plane performs overhead work. ex:
      - OSPF itself doesn't forward user data packets, but it informas the data plane about how packets should be forwarded.
      - STP itself isn't directly involved in the process of forwarding frames, but it informs the data plane about which interfaces should and shouldn't be used to forward frames
      - ARP messages aren't user data, but they are used to build an ARP table which is used in the process of forwarding data.
    - In traditional networking, the data plane and control plane are both distributed. Each device has its own data plnae and its own control plane. The planes are 'distributed' throught the network. 
  - Management Plane:
    - Like the control plane, the management plane performs overhead work.
      - However, the management plane doesn't direclty affect the forwarding of messages in the data plane.
    - The management plane consists of protocols that are used to manage devices.
      - SSH/Telnet, used to connect to the CLI of a device to configure/manage it
      - Syslog, used to keep logs of events that occur on the device
      - SNMP, used to monitor the operates of the device
      - NTP, used to manage accurate time on the device.
     
  - Specialized Hardware:
    - The operations of the Management and contorl plane are usually manged by the CPU.
    - However, this is not desireable for data plane operations because CPU processing is slow (relitivley speaking)
    - Instead, a specialiezed hardware ASIC (Application-Specific integrated Circuit) is used. ASICs are chips built for specific purposes.
    - Using a switch as an example:
      - When a frame is received, the ASIC is resposibel for the switching logic.
      - The MAC address table is stored in a kind of memeory called TCAM (Ternary Content-Addressabel Memory)
        - MAC address table is also called the CAM table
      - The ASIC feeds the destination MAC address of the frame into the TCAM, which returns the matching MAC address table entry.
        - The frame is then forwarded out of the approptirate interface
    - Modern rotuers also use a similar hardware data plane: an ASIC designaed for forwarding logic, and tables sotred in TCAM
    - Simplified summary:
      - When a device receives control/management traffic (destined for itself), it will be processed in the CPU.
      - When a device shoudl pass through the device, it is process by the ASIC for maximum speed.
 
- Software-Defined Networking(SDN):
  - Software-Defined Networking (SDN) is an approach to networking that centrilizes the control plane into an applicaotin called a controller.
    - simmilar to a Wireless LAN Controler in a WLAN.
  - SDN is also called Software-defined architecture (SDA) or Controler-Based Networking
  - Traditional control planes use a distributed architecture.
    - For example, each router in the network runs OSPF and the routers share routing informatoin and then calculate their preferred routes to each destinatoin.
  - an SDN controller centrilizes control plane functions like calculating routes.
    - That is just an example, and how much of the control plane is centrilized varies greatly
  - The controller can interact programmaticlaly with the network devices useing APIs (Application programming interface).

- Southbound Interface (SBI)            
  - The SBI is used for communications between the controller and the network devices it controls.
  - It typically consists of a communication protocol and API (Application Programming Interface)
  - APIs facilitate data exchanges between programs.
    - Data is exchanged between the controller and the network devices.
    - An API on the network devices allows the controller to access information on the devices, control thier data plane tables, etc.
  - Examples of SBIs:
    - OpenFlow
    - Cisco OpFlex
    - Cisco onePK (Open Network Environment Platform Kit)
    - NETCONF
  - Using the SBI, the controller communicates with teh managed devices and gathers information about them:
    - The devices in teh network
    - The topology (how the devices are connected together)
    - The avalible interfaces on each device
    - Their configuratoins 

- Northbound Interface (NBI)
  - The northbound interface (NBI) is what allows us to interact with the controller, access the data it gathers about the network, program it, and make changes in the network via the SBI.
  - A REST API is used on the controller as an interface for apps to interact with it.
    - REST = Representational State Transfer
  - Data is sent in a structured (serialized) format such as JSON or XML.
    - This makes it much easier for programs to use the data.

- Automatoin in Traditional Networks vs SDN
  - Networking tasks can be automated in traditional networks:
    - Scripts can be written (ie. using Python) to push commands to many devices at once.
    - Python with good use of regular expressions can parse thorugh show commands to gather information about the network devices
  - However, the robust and centrilized data collected by SDN controllers greatly facilitates these functions.
    - The controller collects information about all devices in the network
    - Northbound APIs allow apps to access informatoin in a format that is easy for programs to understand (ie. JSON, XML).
    - The centrilized data facilitates network-wide analytics.
  - SDN tools can provide the benifits of automation without the requirement of third-party scripts & apps.
    - You don't need expertise in automation to make use of SDN tools.
    - However, APIs allow third-party applications to interact with the controller, which can be very powerful.
  - EXTRA:
    - Although SDN and automation aren't the same thing, the SDN architecture greatly facilitates the automation of various tasks in the network via the SDN controller and APIs         


## Part 2
### AI and Machine Learning
- Types of ML (Machine Learning)
  - Supervised learning
    - The model is trained on labeled data, where the correct anser are provided, to make predictions or classifications on new data
  - Unsupervised learnign:
    - The model is given unlabeld data and tasked with finding patterns, relationships, or grouping within the data.
  - Reinforced learning
    - The model learns by interacting with an environment, reciving rewards or penerlite4s based on its actions to maximize its preformaionce over time
  - Deep learning
    - A speciliezed subset of ML that uses mulit-layered neural networks to handle large datasets and perform complex tasts like image recognition and natural languge proccessing.     
