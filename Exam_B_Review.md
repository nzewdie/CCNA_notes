# Exam B
- DMZ :Demilitirized zones (outside = not protected by firewall[atleast not allways], inside = protected by firewalls)
  - Usually you would like to put the devices that recuire frequent use of the internet ( web servers..)on the outside. Then place the main configuring personal devices on the inside (behind the firewall)
 
## Missed questions/topics not perfected 
- " ip default-gateway ... " to set default gateway.

- How ospf router id's are determined:
  - First, if Manulay configured
  - second, the highest active loopback address
  - third, the highest active physical ip address on interface

- "ip helper-address [dhcp_server_ip_add]" is used to allow router in diffrent subnet to be able to forward dhcp request messages.

- Cisco devices do not offically support the use of third-party devices.

- The 5 OSPF network types and their timers:
  - Broadcast : 10 sec hello, 40 sec dead *
  - nonbroadcast: 30 sec hello, 120 sec dead
  - point-to-point: 10 sec hello, 40 sec dead *
  - point-to-multipoint broadcast: 30 sec hello, 120 sec dead
  - point-to-multipoint nonbroadcast: 30 sec hello, 120 sec dead 

- Network automation management tools:
  - Ansible : always supported by cisco
    - Agentless - Uses the push method
    - Ansible uses ssh to connect to devices
    - Text files required:
      - Playbook: Blueprint of automation tasks.outlines logic and tasks that ansible should do
      - Inventory: this lists the devices managed by Ansible. clinet devices host names and other info
      - Templates: these files represnt the devices config files, with specifc values represented as variables
      - Variable: these files list the variables and their values.

  - Puppet and Chef are the other 2 managemtn tools. Not allways supported by cisco
    - Need an agent and use the pull method.
 
  - the "NTP server [ip_add_of_ntp_server]" command make this device (device where the command is run) a static client (in static client mode)
 
  - Wireless integrity and security methods:
    - WEP : TKIP
    - WPA : TKIP
    - WPA2: CCMP with AES[encryption] and CBC-MAC [mic]
    - WPA3: GCMP with AES[encryptoin] and  GMAC [mic]
- embedded ap deployment typically connects an AP's to the Cisco WLC's that is housed within a switch stack.

<img width="624" height="423" alt="Screenshot 2026-05-18 at 7 16 39 PM" src="https://github.com/user-attachments/assets/53fac4ab-5e34-479f-91c5-c2fe570dea85" />



- only access ports are displayed under the "show vlan" cmd

- Unlike IPv4, IPv6 does not reserve the last address in a subnet for broadcast. So technically an address that ends in :FFFF is a valid host address.

- Access lists:
  - Standard 1-99: can not specify port number
  - extended 101-199: can specify port number and destination address

- AAA Authentication config:
  - "aaa authentication login [disable/default] [method: // none, local,enable,line]"
 
- Voice data is more sensitive than video data

- The 3 SDN Architecture Planes:
  - Application Plane
     Northbound API
    * Uses JSON/XML ::: REST API
  - Controller Plane
     Southbound API
    * Uses YAML(JSON/XML) ::: OpenFlow or NetCONF
  - Data Plane   


# Exam B pt2.
- when you can use " - " insetead of "," use it.///ex. 3-6,67    >  3,4,5,6,67

- REST APi's are encoded in either XML and JSON format

- Wireless client connectivity troublshoot:
  - Wireless clients would lose connectivty if :
    - AP's SSID was changed
    - AP's Encryption key was changed

- CMD: " AAA authenticatoin login disable none" will disable athentication for vty, console, or aux.  

## Repeated : 
- Cisco lightweight ap modes that allow client connectivity
    - Local
    - FlexConnect
    - ***Bridge***
  - Ciso LWAP that dont allow clinet connect
    - Sniffer
    - Moniter
    - Rogue detector

- Ansible Text files required:
  - Playbook: Blueprint of automation tasks.outlines logic and tasks that ansible should do
  - Inventory: this lists the devices managed by Ansible. clinet devices host names and other info
  - Templates: these files represnt the devices config files, with specifc values represented as variables
  - Variable: these files list the variables and their values.
