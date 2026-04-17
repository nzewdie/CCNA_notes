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
 
- Ansible :
  - Ansible is a config managmetn tool owned by Red Hat
  - Ansible itself is written in Python.
  - Ansible is agentless
    - It doesn't requrie any special software to run on the managed devices
  - Ansible uses SSH to connect to devices, make config changes, extract info, etc.
  - Ansible uses a push model. The ansible server (control node) uses SSH to connect to managed devices and push config changes to them.
    - Puppet and Chef use pull model.
  - After installing Ansible itself, you must create several text files:
    - Playbooks: These are files that are  'blueprints of automatoin tasks'. They outline the logic and actions of the tasks that Ansible should do. Witten in YAML
    - Inventory: These files list the devices that will be managed by Ansible, as well as characteristics of each device sush as thier device role (access switch, WAN router ...etc). Written in YAML, etc.
    - Templates: These files represent a device's config file, but specific values for variables are not provided. witten in Jinja2 format
    - Variables: These files list varibles and their values. These values are substituted into the templates to create complete config files. Written in YAML
 
- Puppet :
  - Puppet is a config managment tool written in Ruby
  - Puppet is typically agent-based.
    - Specific software must be installed on the manged devies.
    - Not all Cisco devices support puppet agent
  - it can run agentless, in which a proxy agent runs on an external host, and the proxy agent uses SSH to connect to the managed devices and communicate with them.
  - The puppet server is called the 'puppet master'
  - Puppet uses a pull model (clients 'pull config from the Puppet master).
    - Clinets use TCP 8140 to communicate with the Puppet master
  - Instead of YAML, it uses a proprietrary language for files.
  - Text files required on the Puppet master include:
    - Manifest: This fiel defines the desired config state of a network device
    - Templates: Similar to Ansible templates. Used to generate Manifests
 
- Chef :
  - Che is a config managemtn tool written in Ruby
  - Chef is agent-based
    - not all cisco devices support chef agent
  - Communicaotin protocl - HTTPS (Via REST API)
  - Pull model
    - Uses port 10002 TCP
  - Key files:
    - Recipe, Cookbook, Run-list, resources              

## Terraform
- Infrastucutre as Code (IaC)
  - Is the practice of provisioning and managing infrastucre (Severs, networks, cloud resources) using machine-readable configuration files (code) instead of manual config (e.g., CLI/GUI)
  - Ansible, Puppet, and Chef are examples of IaC config manametn toos.
    - Ansible manages device config using several files
  - Terraform is an IaC-based provisioning tools that automate the creation of infrastructre resources.
  - IaC automates infrastructure deployment and management, ensuring consistency, scalablity, and repeatablity

- Provisioning vs management:
  - Configuratoin management(e.g., Ansible, puppet)
    - manages existing infrastrucrure by installing software, configuring settings, and maintaining system state
    - Ensures consistency by applying and enforcing configuratoins across mulitiple devices.
  - Infrastructure provisioning( e.g., Terraform)
    - Create, modifies, and delets infrastucture resources such as servers and network infrastcure
    - Focuses on initial setup rather than ongoing config management
  - Configuratoin managemtn tools work on already existing systems, whereas provisioning tools build infrastructure from scratch.
  - Terrafrom (provisioning) and Ansible(config managment) can work together:
    - Terraform providsons infrastruture (VMs, networks, storage, etc.), and Ansible provides ongoing config and management

- Mutable vs immutable infrastructure:
  - Configuratoin managment tools typically use a mutable infrasticure approach.
    - Infrastrucrue can be modified after deployment
    - Changes are mad in place, meanding existing resources are updated rather than replaced
  - Provisoing tools emply an immutable infrastrucre approach.
    - infrastrucre cannot be changed after deployment.
      - 'changes' invovle replacing the prevous resource with a new version
      - No config drift, since each deployment starts from a fresh, predefined state
        - Terraform 

- Procedural vs declaritive
  - Procedural approach(aka imperative)
    - Follows explicit steps in a specific order to achieve the desired outcome
    - The user must define each action to configure the infrastrucre
    - Provides greater control compared to a declarative approach
    - tools:
      - Ansible, Chef 
  - Declaritive approach
    - Defines the desired end state
    - The tool (e.g., Terraform) figures out the steps needed to achieve the goal
    - Easier to maintain and ensures consistency accross deployemtns
    - Terraform, Puppet 
 

- Terraform
  - Is an open-source IaC tool developed by HashiCorp
    - it is primarlily a provisiong tool used for deploying infrastrcure on providers like AWS, Azure, GCP, Kubernetters, etc.
      - It interacs with these providers via their APIs
    - Like Ansible, it uses a push model and is agentless
    - Main components: Terraform Core, Configuration files, state files, providers
    - The basic Terraform workflow consists of three main steps:
      - Write: Define the desired state of your infrastrucre resources in configuration files
      - Plan: verify the changes that will be executed before applying them
      - Apply: Execute the plan to provision and manage the infrastrcure resources
    - Terraform core is writen in Go, and configuratoin fiels are written in Hashicorp Configuration Languge(HCL) a DSL
    - Terraform is declaritve
    - Terraform is immutable infrastrucure  
















