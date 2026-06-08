# Post Exam:
- STP Toolkit :
  - BPDU (Bridge protocol Data Unit) Guard(Protects the Edge): :
    - ***Internet***This feature stops any switch or unauthorized device from connecting to a user-facing port [1].
      How it works: If an interface receives any BPDU frame, the switch assumes someone plugged in an unauthorized switch or a hacker is running a tool [1].
      It immediately shuts down the port to prevent loops [1].
    - Self: BPDU Guard is applied towrds end devices, and turnes to err-disabled mode if it recives ANY BPDU's   
  - Root Guard:
    - Root Guard is applied within the network backbone (directed downstream away from the core devices towards the distribution). This feature goes into err-disbaled mode
      if the interface receives suprior bpdu's.
- AAA Authentication config:
  - aaa new-model = needed
  - You must contrast RADIUS vs. TACACS+
    - (RADIUS encrypts only the password and uses UDP; TACACS+ encrypts the entire packet and uses TCP).
- TCP & UDP Ports:
  - TCP:
    - FTP data = 20
    - FTP control = 21
    - SSH = 22
    - TELENET = 23
    - SMTP = 25
    - HTTP = 80
    - POP3 = 110
    - HTTPS = 443
  - UDP:
    - DHCP server = 67
    - DHCP client = 68
    - TFTP = 69
    - SNMP agent = 161
    - SNMP manager = 162
    - Syslog = 514
  - TCP & UDP:
    - DNS (53)
   
 - IP access-group vs access-class
  - access-group is used for intefaces config // (config-if)#ip access-group xx in
  - access-class is used for vty or conosle config // (config-line)#access-class xx in
    -  IPv4/IPv6 ACL config:
      - IPv4 :
        - Appliy acl to console = "access-class"
        - Apply ACL to interface = "ip access-group"
      - IPv6 :
        - Apply acl to conosle = "IPv6 access-class"
        - Apply ACL to interface = "Ipv6 traffic-filter"
       
- Persona vs Enterprise in WPA/2/3:
  - Personal always means a shared credential (PSK(WPA2) or SAE(WPA3)
  - Enterprise always means 802.1X/RADIUS. You must also know the core encryption protocol(TKIP for WPA, AES/CCMP for WPA2, GCMP for WPA3).

- DNS: UDP vs TCP Port 23
  - DNS will usually default to use UDP seeing as most DNS requests are less than 512 bytes.
  - DNS will use TCP if the request/response is more that 512 bytes or zone transfer( when secondary dns server copies the master database)
 
- 3 core languages:
  - JSON : Object based// uses {} [] : /// data stored in key : Vlaue pairs // used for northbound interfaces
  - YAML : uses  indentations(empty space) and dashes (-)/// used mailty by ansible playbok
  - XML : Uses HTML-like tags <>/// used mainly on southbound interfaces.

- Northbound vs Southbound interfaces on Controler (Cisoc DNA Controller)
  - Northbound (REST/JSON): Speaks "Software" to software programs. It values universal web compatibility, simplicity, and ease of programming.
  - Southbound (NETCONF/XML, etc.): Speaks "Hardware" to network devices. It values strict network transactions, raw speed, device configurations, and backward compatibility with older gear.

- OSPF ASBR (Autonomous System Boundary Router) Connects the OSPF Network to the outside network
- OSPF ABR (Area Border Router) Is just a router in the network.

- Single Mode vs Multimode Fiber:
  - Single Mode : Uses a 9 micron core :: Can use wavelength of 1550 nm ::: Typicaly used for 80km
  - Multimode : Uses a 62.25 micron core :: Can use wavelength of 850 nm ::: Typicaly used for 2km
- EIGRP is represented with "D" in show ip route output/// O = OSPF

- ip nat inside source list [acl] interface [interface] overload


# Pt.2
- IPv6 Link-Local Unicast address always
  - start with FE (11111110)
  - Are only unique within an organization
 
- Every non-root switch has one root port

- - WLC Physical Ports
  - Service Port
    - Out-of-band management port
    - Cannot be assigned a default gateway
    - Used for:
      - Initial setup
      - Disaster recovery
  - Distribution System Ports
    - Physical data ports
    - Trunk links into switches
    - Carry:
      - CAPWAP traffic
      - User data traffic
  - LAG (Link Aggregation Group)
    - Bundles multiple physical distribution ports into one logical link
- WLC Logical Interfaces
  - Management Interface
    - Static IP address
    - Used to access:
      - WLC GUI
      - WLC CLI
    - Target IP for APs building CAPWAP tunnels
  - AP-Manager Interface
    - Terminates Layer 3 CAPWAP tunnels
    - Often combined with the Management Interface
  - Virtual Interface
    - Dummy IP address
      - Example: `1.1.1.1`
    - Supports:
      - Guest portals
      - Layer 3 mobility
      - DHCP relay
  - Dynamic Interfaces
    - User-created interfaces
    - Maps:
      - Wireless SSID
      - To a specific wired VLAN ID

- WLC GUI Tabs
  - MONITOR
    - Landing dashboard
    - Displays:
      - AP inventory
      - Client counts
      - System alerts

  - WLANs
    - Creates wireless networks (SSIDs)
    - Edits wireless networks
    - Deletes wireless networks
    - Configures security settings

  - CONTROLLER
    - Configures:
      - Management IPs
      - Logical interfaces
      - Internal DHCP settings

  - WIRELESS
    - Manages:
      - Physical APs
      - 2.4 GHz radio settings
      - 5 GHz radio settings
      - Global RF settings

- WPA2-PSK GUI Deployment Steps
  1. Go to:
     - WLANs
     - Create New
     - Go

  2. Enter:
     - Profile Name
     - SSID (Wi-Fi broadcast name)

  3. Under General:
     - Check Enabled
     - Map to a Dynamic Interface (VLAN)

  4. Under Security > Layer 2:
     - Select WPA + WPA2

  5. Under WPA + WPA2 Parameters:
     - Check:
       - WPA2 Policy
       - AES

  6. Under Auth Key Management:
     - Check PSK
     - Enter the Wi-Fi password
    
  
## Repeat Mistakes/Erros
- Dont forget to do the "no Shut" CMD on routers which you are configuring.

- Common Network Protocols and Ports
  - FTP (File Transfer Protocol): TCP 20 (Data), TCP 21 (Control)
  - SSH (Secure Shell): TCP 22
  - Telnet: TCP 23
  - DNS (Domain Name System): UDP 53, TCP 53
  - DHCP (Dynamic Host Configuration Protocol): UDP 67 (Server), UDP 68 (Client)
  - TFTP (Trivial File Transfer Protocol): UDP 69
  - HTTP (Hypertext Transfer Protocol): TCP 80
  - NTP (Network Time Protocol): UDP 123
  - SNMP (Simple Network Management Protocol): UDP 161 (Queries), UDP 162 (Traps)
  - HTTPS (Hypertext Transfer Protocol Secure): TCP 443
  - Syslog: UDP 514

### CONSOLE PORTS AND VTY
- Make sure to make a user first ( User [user] password [password]
