# During exam : topics missed / questins not known
- What is LLDP?

## Post Exam Reviw:
- When doing subnetting for IPv6 make sure to break up the hexidecimal into 4 bits each hex bit.
  - EX. IPv6 add 2001:db8:B::0/126 : first subnet  2001:db8:B::0/126 second subnet =
    - Last octet (::0000) since /126 ... /126 means last 2 bits .... last 2 bits means :: 0 0 0 [0] since each hex is 4 bits
      - so. 0 0 0 0 = 1 hex wich = 4 bits.... so 2 bits would mean 0 0 | 0 0... so next subnet = 0 1 | 0 0 = ::4 . ==  2001:db8:B::4/126

- IPv6 default route address = ::/0
- ***unless specificy specified to use interface for routing, use the actual IPv4 / v6 address***
- When configuring IP helper address or other routes, make sure to use the ip add of the interface connected to the device you are configuring
  - ex. if RouterA is configuering an IP Helper-address use the ip add of the interface who is the DHCP server [RouterB] for example.

- Spanning-tree root guard = prevents new switch from being elected root. prevents the election of the root bridge to be outside the LAN.

- CRUD & HTTP methods:
  - <img width="295" height="156" alt="Screenshot 2026-05-24 at 8 31 27 AM" src="https://github.com/user-attachments/assets/a95033a5-f741-46d8-a994-e93e30dd9ea1" />

- <img width="396" height="132" alt="Screenshot 2026-05-24 at 8 49 54 AM" src="https://github.com/user-attachments/assets/7f6fc4a3-2ee4-4694-bf90-f84416df25ad" />

- FTP uses TCP ports 20 and 21
  - TFTP uses UDP port 69

- FE80::/10 is not routable because it is a link-local unicast address.

- FHRP Mac Addresses:
  - <img width="661" height="237" alt="Screenshot 2026-05-24 at 8 47 27 AM" src="https://github.com/user-attachments/assets/f626996c-98a0-458b-91d0-e5ea10d404c8" />

- Passwords :
  - <img width="660" height="461" alt="Screenshot 2026-05-24 at 8 52 17 AM" src="https://github.com/user-attachments/assets/5345c934-abba-410c-bd01-4c8e1ba8f622" />
  - The number 5 is an execution parameter that tells the router: "The text following this number is already an MD5 hash, so do not try to hash it again."Entering a plain-text password after the number 5 will cause login failures, as the router will treat your plain text as the target hash.
 
  
- NGFW & NGIPS ( Firewalls and network security)
  - NGFW (Next Generation Firewall) inspects not only layer 3 and 4, but also layer 7 ( the application layer).
  - NGIPS (Next Generation Intrusion Prevention System) inspects the internal network. It blocks traffic based on applications and user behavior.

- Malware(malicious software) and cyberattacks:
  - Rootkit: malware that can modify the kernel of an OS and can be used by an attacker to access the computer in the future.
  - Worm: is a hidden software that can replicate itself over a network.
  - Spyware: is malware that collects data and reports back to a third-party without the owner's knowledge or permission.
  - backdoor: an unauthorized user can gain access to a network without being noticed. This is diffrent than rootkit because it doesn't modify the kernel of an OS.

- HTTP Status code:
    - 1xx informational: the request was received, continuing process
    - 2xx successful: the request was sucessfully received, understood, and accepted
      - 200 ok : indicates the request succeded ( can be done in response to a GET message)
      - 201 created: indicates a new resource was created ( can be in response to POST messege) 
    - 3xx redirectoin: further action needs to be taken in order to complete the request (ex. URI was moved somewhere else)
      - 301 moved permanently 
    - 4xx client error: the request contains bad syntax of cannot be fulfilled
      - 401 Wrong Password: Clinet sumbittend the wrong password 
      - 403 unauthorized : means the client must authenticate to get a response
      - 404 not found : means the requested resouce was not found 
    - 5xx server error: the server failed to fulfill an apparently valid request
      - 500 internal server error: means the server encountered something unexpected that it doesn't know how to handle
 
- <img width="736" height="387" alt="Screenshot 2026-05-25 at 5 59 21 PM" src="https://github.com/user-attachments/assets/a9dd323e-d4b8-4070-8911-9306c2ab02a2" />

- IPv4/IPv6 ACL config:
  - IPv4 :
    - Appliy acl to console = "access-class"
    - Apply ACL to interface = "ip access-group"
  - IPv6 :
    - Apply acl to conosle = "IPv6 access-class"
    - Apply ACL to interface = "Ipv6 traffic-filter"
 
### WLC Interfaces (Condensed Notes)
  Management Interface
  - CAPWAP termination
  - WLC-to-AP communication
  - Administrative access (GUI/CLI)
  - Central control plane
  
  Virtual Interface
  - Mobility management
  - Web authentication
  - Captive portals
  - Guest login redirection
  - Dummy IP address:
    - `1.1.1.1`
  Dynamic Interface
  - WLAN-to-VLAN mapping
  - User data traffic forwarding
  - Client DHCP relay agent
  - 802.1Q tagged traffic
  
  Service Port Interface
  - Out-of-band management
  - System recovery
  - Boot configuration
  - Isolated physical port
  
  AP-Manager Interface
  - Legacy Layer 3 CAPWAP discovery
  - Standalone AP endpoint
  - Now integrated into the Management Interface

- In a show ip route cmd: The '[xxx/yy]' is
  - xxx = AD ex. [110/66] = AD of 110 = OSPF
  - yy = Metric(cost) ex [110/66] = Metric of 66

- Any host configured with a native vlan can communicate with another host in a native vlan, even if the native vlans are completly different.
  - HostA[vlan11] [native vlan 11], HostB[vlan12] [native vlan 12] can ping each other.

- CDP Config:
  - CDP can be disabled globally and at the interface level.It can be enabled along with LLDP
  - CDP can not be config to recive and not send, or vise-versa.

- 
# Exam C Pt2. 
- Things that might effect OSPF neighbor adjacentsys
  - Forgettable:
    - Mismatch MTU values
    - A passive interface configuration
    - Mismatch hello and dead timer
    - authentication password
  - Easy:
    - Same router id
    - Diffrent OSPF area

- SMTP uses ***TCP*** port 25   

- Data plane vs control plane:
  - ***Control plane handles routing but does not handle accutal traffic. Controler Plane is ofton centrilized in a centrilized controler***
  - Data plane handles acctual traffic and sends the packet based on the control planes instructions. 
## Repeated Errors
***IPV6 SUBNETTING****
- Each Hexidecimal can be replrested by 4 bits. USE THE BITS RATHER THAN THE HEXIDECIMALS... 0000  VS 0-F

- IP helper address:
  - When configuring helper-address make sure to use interface ip of the other device, not the interface of this device 

- IPv4 conosle ACL configuration:
  - "access class" not "ipv4 access class" 

- NGFW & NGIPS ( Firewalls and network security)
  - NGFW (Next Generation Firewall) inspects not only layer 3 and 4, but also layer 7 ( the application layer).
  - NGIPS (Next Generation Intrusion Prevention System) inspects the internal network. It blocks traffic based on applications and user behavior.

- Agent: A software process that runs on a managed device
- Probe: Standalone Device


- CRUD & HTTP methods:
  - <img width="295" height="156" alt="Screenshot 2026-05-24 at 8 31 27 AM" src="https://github.com/user-attachments/assets/a95033a5-f741-46d8-a994-e93e30dd9ea1" />
