# Day 54 Virtualizatoin & cloud 
- Servers Before Virtualizaoin:
  - There was a one-to-one relationship between physical server and an operating system
  - In the operating system, apps providing services (web server, email server, etc) would run.
  - One physical server would be used for each service.
    - this is inefficint for many reasons:
      - Each physical server is expensive and takes up space, power, etc.
      - The resources on each physical server (CPU, RAM, storage, NIC) are typically under-used    

 - Virtualizatoin
   - Virtullizatoin allows us to break the one-to-one relationship of hardware to OS, allowing mulitiple OS's to run a single physical server
   - Each instance is called a **VM (Virtual Machine)**
   - A ***hypervisor*** is used to manage and allocate the hardware resources (CPU, RAM, etc) to each VM
     - hypervisor's are also calle VMM (Virtual Machine Monitor)
     
   - Type 1 Hypervisor:
     - The type of hypervisro which runs diretly on top of the hardware .
       - ex. VMware ESXI, Microsoft Hyper-V
     - Type 1 is a also called bare-metal hypervisors because they run directly on the hardware (metal) [ aka native hypervisor]
     - This is the type of hypervisor used in data center environments, because the actual hypervisor itself requries less resources to operate/run. -> more avalible resources
  
   - Type 2 Hypervisor:
     - Type 2 hypervisor run as a program on an operating system like a regular computer program.
       - ex. VMware Workstation, Oracle VirtualBox, etc
     - The os running directly on the hardware is called the *Host OS*, and the OS runnin in the VM is called a *Guest OS*.
     - Type 2 is also clled hosted hypervisor
     - Type 2 is rarely used in data center environments, it is mainly used on personal devices
       - ex. if a mac/linux user needs to run an app that is only supported on windows, or vice versa.
    
   - Why Virtualizatoin? :
     - Partitioning:
       - Run multiple operatin systems on one physical machine
       - Divide system reources between virtual mahcines
     - Isolatoin:
       - Provide fault and security isolaoin at the hardware level
       - Preserve performaionce with advanced resource controls
     - Encapsulatoin:
       - Save the entire state of a virtual machine to files
       - Move and copy virtua machines as easily as moving and copying files
     - Hardware independence:
       - Provison or migrate any virtual machine to any physical server
    
  - Connecting VMs to the internet:
    - VMs are connecteed to each other and the external network via a virtual switch (vSwitch) running on the hypervisor
    - Just like a regular physical switch, the vSwitch's interface can operate as access or turnk ports and use VLANs to seperate the VMs at layer 2
    - interfaces on the vSwitch connec to the physical NIC (or NICs) of the server to communicate with the external network.
   


- Cloud :
  - Traditional IT infrastructere deployments were some combination of the following:
    - On-premisies:
      - all servers, network devices, and other infrastucure are located on compnay property
      - all equipment is purchasd and owned by the company useing it
      - the company is responsibel for the necessary space, power, and cooling
    - Colocation:
      - Data centers that rent out space for customers to put thier ifrastrucere (servers, network devices)
      - The Data center provides the space, electricy , and cooing
      - The servers, network device, etc are still the responsiblity of the end customer.
    - Cloud : Hugely populare and is continuaing to grow
 
  - The five Essintial Characteristics of cloud computing are:
    - on-demand self-service
      - A customer can unilaterally provisoin computing capablities, such as server time and network storage, as needed automatically wihout human interaction with each service provider. 
    - broad network access
      - The service is avalible through standard network connections (ie. the internet or private WAN connections), and can be access through many kinds of devices 
    - resource pooling
      - A pool of resources is provided by the service provider, and when a cutomer requests a service, the resources to fultil the request are allocated from the shared pool. 
    - rapid elasticity
      - Customers can quickly wpand the services they use in the cloud from a pool of resources that appear to be infinite. Likewise, the can quickly reduce theier services when not needed. 
    - mesuared service:
      - The cloud service provieder measures the cutomer's usage of cloud resources, and the customer can measuer their own use aswel. Customer sare charged based on usage.
 
  - The three service models of cloud:
    - Software as a Service (SaaS):
      - The capablity provided to the consumer is to use the provider's app running on a cloud infrastructure.
      - Basicly it means the consumer is using the providers app. ex. When you use Microsoft Office 365 or Google Docs it is SaaS.
      - Consumer just uses the app/website, they dont manage or control anything 'behind the surface'. No apps, No OS, NO networking.
    - Platform as a Service (PaaS):
      - The capability provided to the consumer is to deply onto the cloud infrastrucre consumer-created or acquired applicatoins created using programming languge.
      - Basicly you upload your code (and it environment [librearier,services, etc]) and run it on the platform that the cloud provides. They(cloud) provide running your app as a service
      - ex. AWS Lambda and Google App Engine 
    - Infrastructure as a Service (Iaas):
      - The capablitiy provided to the consumer is to provision processing, storage, networks , and other fundemental computing resrouces.
      - Basicly a virtual data center. Launch a virtual server, ssh into it, install anything ... etc
      - ex. Amazon EC2 and Google Compute Engine
     
  - The four Deployment Models of Cloud:
    - Private Cloud:
      - Private clouds are generaly only used by large enterprises
      - Although the cloud is private, it may be owned by a third party
        - For example, AWS provides private cloud services for the American DoD.
      - Private clouds may be on or off premises.
      - Same kind of services offered on public clouds are avalible for private clouds, but the infrastrucure is reserved for a single organizatoin.
    - Community cloud:
      - The least common cloud deployment
      - Similiar to private cloud, but the infrastructer is reserved for use by only a specific gorup of organizaions
    - Public Cloud:
      - Most common deployment : AWS, Microsoft Azure, Google cloud platform ...etc
      - It exist ONLY on the premisies of the cloud provider.
    - Hybrid cloud:
      - This is basicly any combonation of the other 3 deployment types
      - ex. a privite cloud which can offload to a public cloud when necessary.  

- Containers:
  - Containers are software packages that contain an App and all dependencies for the contained App to run.
    - Multiple Apps can be run in a single container, but this is not how many containers are usually used
  - Containers run on a Container Engine(ie. Docker Engine)
    - The contianer engine is run on a host OS (usually Linux)
  - Containers are lightweight(small in size) and include only dependinceis required to run the specific App.
  - A Container Orchestrator is a software platform for automating the deployment, managemtn, scalling etc. of container.
    - Kubernetes (origninally designed by Google) is the most popular contianer orchestratoer
    - Docker Swarm is a Docker's container orchestriaon tool
  - in small numbers manual operaion is possible, but large-scale systems (ie. with Micorservices) can require thousandof contianers.
 
  - VMs vs Containers:
    - VMs: can take minutes to boot up as each VM runs its own OS
    - containers: cna boot up in milisecons
   
    - VMs take up more disk space and use more CPU/RAM resources
    - Contianers use very little disk space and sue much fewer CPU/ RAM
   
    - VMs: are portable and can move between physical systmes
    - Contianers: are more protable
   
    - VM are isolaged because each VM runs its own OS (Better security and more fault tolerant)
    - Contians are less isolated because they all run on the same OS. 


- VRF (Virtual Routing & Forwarding):
  - VRF is used to devide a single router into multiple virtual routers. Similar to how VLANS work on switches
  - It does this by allowing a router to build muliple seperate routing tabels.
    - Interfaces(Layer 3 only)& routes are configured to be in a specific VRF (aka VRF instance)
    - Router interfaces, SVIs & routed ports on a multilayer switches can be configured in a VRF
  - Traffic in one VRF cannon be forwarded out of an interface in another VRF
  - VRF is commonly used to facilite MPLS.
    - the kind of VRF we are taling about is VRF-lite (VRF without MPLS)
  - VRF is commonly used by service providers to allow one device to carry traffic from mulitiple customers.
    - Each customer's traffic is isolated from the others
    - Customer IP addresses can overlap without issues.  





      
