# Day 1: Network Devices
- Types of devices
  - Catalyst 9200: Switch
  - Isr 900: Router
  - ASA 5500x: firewall
- Firewalls
  - Host-based firewalls:
    - software applications that filter traffic coming in and out of the host device
  - Network-based firewalls:
    - are hardware devices that filter traffic between networks
  - ***"Next-Generation firewalls" are firewalls with more advanced and modern filtering capabilities***

# Day 2: Interfaces and Cables (basically explains layer 1 [Physical Layer])
- RJ-45 Connecter: used for copper coiled Ethernet cable

- Ethernet is a collection of network protocols and standards
- Ethernet was originally defined in the IEEE 802.3 standard in 1983
    - 10Base-T: 10 Mbps Speed: Ethernet: IEEE 802.3i
    - 100Base-T: 100 Mbps speed: Fast Ethernet: IEEE 802.3u 
    - 1000Base-T: 1 Gbps speed: Giga Ethernet: IEEE 802.3ab
    - 10GBase-T: 10 Gbps speed: 10 gig Ethernet: IEEE 802.3an
- UTP Cables: Unshielded twisted pairs
  - Twisted pairs protect against EMI interference
  - Does ***NOT*** support distances over 100 meters.
- A full-duplex connection allows both devices to send and receive data at the same time

- Data transfer pins(on ethernet + fast ethernet)
  - Router transfer on pins 1 and 2 /// Receive on 3 and 6
  - End Devices transfer on 1 and 2 /// receive on 3 and 6
  - firewall transfer on 1 and 2 /// receive on 3 and 6
  - Switches transfer on 3 and 6 /// receive on 1 and 2
- If connecting a non-switch with another non-switch, or a switch with a  switch, use crossover cables
  - If not, use straight-through copper cables

- Auto MDI-x allows a device to automatically adjust its pin pairs.

- Fiber-Optics
  - uses SFP(Small form factor pluggabe) connecter
  - Single Mode
    - Longer distance, more expensive, single angle of light beam
  - Multi Mode
    - up to 400 meters, less expensive, wider fiberglass core, and cheaper light transmitter, multi-angle of light beam
  - Fiber-optics cable standards
    - 1000Base-LX: 1 Gbps Speed: Ethernet: IEEE 802.3z (multimode: 550 M  or single-mode 5km) 
    - 10G Base-SR: 10 Gbps Speed: Ethernet: IEEE 802.3ae (multimode: 400 M) 
    - 10G Base-LR: 10 Gbps Speed: Ethernet: IEEE 802.3ae (single-mode 10km) 
    - 10G Base-ER: 10 Gbps Speed: Ethernet: IEEE 802.3ae (single-mode 30km) 
# Day 3: TCP/IP
  - IEEE develop most of tech for local netwokrs
    - Wifi: 802.11
    - Ethernet: 802.2
  - IETF : develops most of internet protocols.
  - TCP/IP Model
    - Applicaton Layer | Layer 5 or Layer 7: Create and internpret data Applicatoin // web browsing (HTTP/HTTPS),
    - Transport Layer | Layer 4: Port Numbers UDP vs TCP// Web browser: port 80
    - Internet/Network Layer | Layer 3: IP address and routing ICMP // 192.168.1.0
    - Local Network/Data Link Layer | Layer 2: Mac Address // 00:1A:2B:3C:4D:5E)
    - Physical Layer | Layer 1: Cables and NIC //Ethernet Cable: electrical signals.
  - Protcol Data Unit
    - Layer 4 + Data = Segmant/datagram or L4PDU
    - Layer 3 + Segmant = packet or L3PDU
    - Layer 2 Headder and trailer  + Packet = Frame or L2PDU
    - Packet = all data before adding header// Frame's Payload = packet
    - 
# Day 4: Intro to CLI
  - Command Line Interface
    - CLI > GUI(Grapic User interface) for network engeniers
    - To access the CLI
      - You need a rollover cable
      - Need a Terminal Emulator (PuTTY)
        - Serial Configureation CISCO Defaults
        - Speed(baud): 9600
        - Data bits: 8
        - Stop bits: 1
        - Parity(Error check): None
        - Flow control: None
    - CLI Cheat sheet
      - ? : list of commands
      - Shortend words can apply : en = Enable // Conf t = configure terminal
      - <cr> : no further commands
      - exit: exit current mode or exit cli
      - #no "COMMMAND" : cancel command
      - #do "EXEX COMMAND": allows exec mode commands to be run
     



    - User EXEC Mode(user mode = router>):
      - How to: Router> 
      - very limited , Can look at things but cant change any configs
        
    - Privileged EXEC Mode(router#):
      - How to access : Router>Enable
      - Complete access to view the deviese config + restart the device, etc.
      - Cannot change the configurations, but can change time, save files, etc.
        
    - Global Configuration Mode( Router(config)# ):
      - How to (in priv exec mode) : Router# conf t
      - change the configurations
      - password commands
        - #enable password "PASSWORD" : not enncrypted
          - #service password-encryption : 7 encrypts the ***enable password(s)*** when looking at config file: not very secure
        - #enable secret "password": 5 Better password encryptoin enables MD5. dont need to
          -***enable secret will always take precidents over enable password. if asked for password, enter enable secret password*** 
     
      - Two seprate config
        - #show running-config = the current active config file
        - #show startup-config = the config file that will be loaded upon restart of  device


      - #run : executes a privileged-exec level command from global config mode
     
      - #write / #write memory / #copy runnig-conf startup-conf = saves confg



# Day 5: Ethernet LAN Switching (Pt.1)
  - Switches operate at layer 2 (Data Link)
  - Ethernet Frame **26 bytes**
    - Ethernet Header
      - Preamble & SFD(Start frame delimiter)
        - Preamble **7 Bytes long** 
          -  allows devices to synchrionize their reciver clocks
        - SFD  **1 byte**
          - marks the end of the preamble, and the begining of the rest of the frame
      - Destination & source **6 bytes EACH** 
        - Indicate the devices sending an recivg the frame
        - consists of MAC addresses 
      - Type/length field **2 bytes**
        - a value in this feild of 1500 of less = the lengh of the packet in bytes
        - a value in this field **Greater** than 1536 = TYPE of packets ( IPV4 or IPV6)
          - IPv4 = 0x0800 [2048 in decimal] / IPv6 = 0x86DD [34525 in decimal]
    - Ethernet Trailer
      - FCS (Frame Check Sequece ) **4 Bytes**
        - Detects corrupted data by running a 'CRC' algorithm over the recieved data
          - CRC = 'cyclic redundancy Check'
  - MAC Address **6 bytes**
    - first 3 bytes are the OUI(organizationallly unique identifier)
    - last 3 bytes are unique to the device iteslf
    - Hexadecimal in order
      - 0,1,2,3,4,5,6,7,8,9,A(10),B(11),C(12),D(13),E(14),F(15)
      - example, 16 = 10[hexadecimal] /// 26 = 1A[hex]
  - MAC Address Table
    - dynamiclay filles mac address table by gathering source mac address of the frame.
      - MAC address asigns MAC address to the source interface
      - the source interface is not going to be the same for a lan with multiple switches 
    - Unicast frame = sends frame to one singualr target
    - Unkown unicast frame = frame where switch does not have entry for destinathion in table -> leads to flooding
    - Known unicast frame = knows where destination is.
    - In Cisco swithces, after 5 min of inactivity, dynamic mac address table gets cleareed
    - to clear MAC adress manualy : # clear mac address-table dynamic
      - to clear only 1 MAC address manually: # clear mac address-table dynamic address (mac-address)
      - to clear all mac address from an interface manually: # clear mac address-table dynamic interface (inferface-id)
    - Cisco MAC addresss table info
      - includes : Vlan, MAC address, Type(dynamic/static), Ports(interface)
# Day 6: Ethernet LAN switching (pt.2)
  - The preamble + SFD usually not consided part of the ethernet header
    - so size of ehternet header + trailer is 18 bytes not 36 bytes
  - **Minimum size for an ethernet frame is 64 bytes**
    - minimm payload size is 46 bytes
      - if less than 46 bytes, padding bytes (0000) will be added


   - ARP : Address resolutin protocol
       - ARP is used to iscover the layer 2 address(MAC) of a known layer 3 address(IP)
     - Consist of 2 messages :
       - ARP Request
         - Is a broadcast(flood) - sent to all hosts on the network
         - Set the dst MAC : FFFF.FFFF.FFFF
       - ARP Reply
         - is unicast - sent only to one host (host that sent the request)
     - ARP Table: cmnd = [ arp -a]
       - Connects IP addresses to MAC adressess 

   - Ping Sends ICMP Echo request and recives ICMP Echo Reply bytes.

  
