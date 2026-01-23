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

# Day 2: Interfaces and Cables
- RJ-45 Connecter: used for copper coiled Ethernet cable

- Ethernet is a collection of network protocols and standards
- Ethernet was originally defined in the IEEE 802.3 standard in 1983
    - 10Base-T: 10 Mbps Speed: Ethernet: IEEE 802.3i
    - 100Base-T: 100 Mbps speed: Fast Ethernet: IEEE 802.3u 
    - 1000Base-T: 1 Gbps speed: Giga Ethernet: IEEE 802.3ab
    - 10GBase-T: 10 Gbps speed: 10 gig Ethernet: IEEE 802.3an
- UTP Cables: Unshielded twisted pairs
  - Twisted pairs protect against EMI interference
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





