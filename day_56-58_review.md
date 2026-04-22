# Day 56 Wireless Architectures
- 802.11 (Wireless LAN) Frame Format:
  - Frame control(2 bytes): provides information such as the message type and subtype
  - Duration/ID(2 bytes): Depending on the message type, this field can indicate:
    - the time (in microseconds) the channel will be dedicated for transmissoin of the frame.
    - and identifier for the associaion (connection)
  - Addresses(6 bytes each): Up to four address can be present in an 802.11 frame.
     - Destination Address (DA): Final recipient of the frame
     - Source Address (SA): Original sender of the frame
     - Receiver Address (RA): Immediate recipient of the frame
     - Transmitter Address (TA): immediate sender of the frame
   - Sequence Control(2 Bytes): Used to reassemble fragments and eliminate duplicate frames
   - QoS Control(2 bytes): Used in QoS to prioritize certain traffic
   - HT (High Throughput)(4 bytes) Conrol: Added in 802.11n to enable High Throughput operations
   - FCS(Frame check sequecne)(4bytes) same as ethernet frame, used to check for errors.

 - 802.11 Association Process:
   - For a station(client) to send traffic through the AP, it must be associated with AP.
   - There are three 802.11 connection states:
     - not authenticated, not associated /// authenticated, not associated /// Authenticated and Associated.
     - Station must be authenticated and associated with the AP to send traffic through it.
   - Usual proccess:
     - Probe request is sent to AP
     - Probe response is sent by AP
       
     - Authenticatoin request is sent to AP
     - Athenticatoin response is sent by AP
    
     - Asociatoin request is sent to AP
     - Associatoin response is sent by AP
   - Two ways a station can scan for a BSS:
     - Active scanning : The station sends probe requests and listends for a probe response from an AP.
     - Passive scanning: the station listens for beacon(advertisement of BSS) messages from an AP
  
 - 802.11 Message Types:
   - Management: Used to manage the BSS
     - Beacon, probe request/response, authentication, association request/response ...etc
   - Control: Used to control access to the medium(redio frequency). Assists with delivery of managment and data frames.
     - RTS(Request to send), CTS(Clear to send), ACK
   - Data: used to send actual data packets
  


  - There are three main wireless AP demplyement methods:
    - Autonomus APs
      - Autonomus APs are self-containded systems that don't rely on a WLC
      - Autonomus APs are configured individually
        - Can be configured by console cable (CLI), telnet/SSH (CLI), or HTTP/s web connectoin (GUI)
        - An IP address for remote managemtn should be configured
        - The RF paraments , security policies, QoS rules, etc. are configured individually on each AP.
      - Autonomus APs connect to the wired network with a trunk link
      - Data traffic from wireless client has a very direct path to the wired network or to other wireless clients.
      - Each VLAN has to streatch acorss the entire netowrk. This is bad becaseu:
        - Large broadcast domains, Spanning tree will disable links, adding/deleting VLANs is very labor-intensive
      - Autonomous APs can be used in small network , but not viable in medium or large networks
           
    - Lightweight APs (LWAPs)
      - The functions of an AP can be split between the AP and a Wireless LAN Controller (WLC)
      - Lightweight APs handle 'real-time' operations like transmitting/receiving RF traffic, ecriptoin/decripoin of traffic, sending out becons/probes, etc
        - Other functions are carried out by a WLC, for example RF managemtn, security/QoS management, client authenticaion, client assosciation/roaming managemtn, etc.
      - This is called spit-MAC architecure
        - the WLC is also used to centrilly configure the lightweight Ps
        - the WLC can be located in the same vlan/subnet or a diffrent one
        - the WLC and lightweight APs authenticate each other using digital certficatoins installed on each device
      - The WLC and lightweight APs use a protocol called CAPWAP (Control And Provisioning of wireless accces points) to communicate
        - Two tunnels are created between each AP and the WLC:
          - Control tunenr (UDP port 5246). This tunnel is used to configure the APs, and control/mangae the operations. All traffic is the tunnel is encrypted by default
          - Data tunnel (UDP port 5247). All traffic from wireless clients is sent throguht the tunnel to the WLC. Not directly to teh wired netowrk. Traffic not encrypted by default.
          - Since all traffic from wireless clients is tunneled to the WLC with CAPWAP, APs connect to switch access ports, not trunk ports
        - Benefits: Scalablity, dunamic channel assignemtn, trasmit power optimisaion, self-healing wireless coverage, semless roaming, client load balancing, secukrty/QoS management
        - Lightwigth AP operations:
           - Local default mode , Flexconnect : local + if WLC is down, traffic becomes wired ( baicly becomes Autonomus ap), sniffer :doenst offer BSS , just moniters mesasages...etc     
    - Cloud-based APs
      - Cloud-based AP architecture is in between autonomus AP and split-MAC archetcure.
        - Autonomus APs that are centrally managed in the cloud.
      - Cisco Meraki si a popular cloud-based Wi-Fi solution.
      - Data traffic is not sent to the cloud. it is sent directly to the wired network like when using autonomous APs. Only managment/control traffic is sent to the cloud.
     

  - WLC Deployments
    - In a split-MAC architecture, there are four main WLC deployment models
      - Unifed: The WLC is a hardware appliance in a central locatoin of the network :: Most APs on one WLC
      - Cloud-Based: The WLC is a VM running on a server, usually in a private cloud in a data center. NOT SAME AS CLOUD-BASED AP ARCHITECURE 
      - Embeded: The WLC is integrated within the switch
      - Mobility Express: The WLC is integrated within an AP ::: Least APs on one WLC


# Day 57 Wireless Security
- Because wireless signals are not contained within a wire, any device within range of the signal can recive the traffic.
- In wired networks, traffic is often only encrypted when sent over an untrusted network such as the internet
  - In wireless networks, it is very important to encrypt trafic sent between the wireless clients and the AP.

- Authentication:
  - All clients must be authenticated before they can associate with an AP
  - In a corporate setting, only trusted users/devices should be given access to the network
    - a seperates SSID which does't have access to the corporate network can be provided for guest users
  - Ideally, clients hsoudl also authenticate the AP to avoid associating with a malicious AP.
  - Mulitiple ways to authenticate:
    - Password
    - Username/password
    - Certificates
      
  - Authenticatoin Methods (Varifying the identity of a device/user):
    - Open Authenticatoin:
      - 1/2 orginal 802.11 standard options. NOT SECURE
      - Client send an autetnicatoin request, and the PA accepts it. = no secure
      - Can be combines with other methods of authenticatoin (ex. starbucks wifi)
    - WEP (Wired Equivalent Privacy)
      - 2/2 orginal 802.11 standard optoins. NOT SECURE
      - for encrytpoin, WEP uses the RC4 algorithm, WEP is a 'shared-key' protocol , requries sender and recivevers to have the same key
      - Challenge phrases are sent only by the AP, which the client needs to encrypt using the shared key, then send it back to the AP to confirm/match

    - EAP (Extensible Authenticaion Protocol)
      - EAP is an authenticaoin framework
      - EAP is integrated with 802.1x, which provides port-based network access control
      -  Methods 
        - LEAP (Lightweight EAP)
          - Clients mus provide a username/password to authenticate
          - In addition, mutual authenticaoin is provided by both the client and server sending a challenge prhrase to each other.
          - Dynamic WEP keys are used, meanign that the WEP keys are changed frequently
          - Still vulnerabel and should not be used anymore 
        - EAP-FAST(EAP Flexiable authenticaoin via secure tunneling)
          - Consists of three phases:
            - A PAC (Protected access creditnal) is generated and passed form the server to the client
            - A secure TLS tunnel is established between the client and authenticaoin server
            - Inside of the secure TLS tunnel, the client and server communcate further to authticate/authorize the client.  
        - PEAP(Protected EAP)
          -  Instead of a PAC, PEAP uses a digital cetificate which the server provides the client to authenticate itself(server).
          -  It still requres the TLS tunnel to authenticate the client and to send traffic.
        - EAP-TLS(EAP Transport Layer Security)
          - Requres not only the Server to have a digital certificate, but also the AP and every single client
          - Although it is the most secure wireless authenticatoin method, it is more difficult to implement than PEAP because very client  device needs a certificate
          - Since client and server have athenticated each other, the TLS tunnel is only used to exchencage encryptoin key information. 
   
  - 802.1x:
    - Is used to limit network access for clients connected to a LAN or WLAN unitl they athenticate
    - There are three main entities in 802.1X:
      - Supplicant: The device that wants to connect to the network
      - Authenticator: The device that provides access to the network
      - Authenticatoin Server (AS) : The device that receives client credentials and permits/denies access.
    - Supplicant and Authentictor use an Open Authenticaoitn to communicate (ONLY EAP Authenticaotin messages)
    - EAP Authenticatoin is then done by the AS and Supplicant via Authenticator
   

     
- Encryption:
  - Traffic sent between clients and APs should be encrypted so that it can't be read by anyone except the AP and the client
  - There are many possible protocols that can be used to encrypt traffic
  - All devices on the WLAN will use the same protocol, but each client will use a unique encryption/decryption key so that other devices can't read its traffic.
  - A 'group key' is used by the AP to encrypt traffic that it want to send to all of its clients. All clients Keep this key onces associated.
- Integrity:
  - Integrity ensures that a message is not modified by a third-party. The message that is sent by the source host should be the same as the message that is recived by the destinaton host.
  - A MIC (Message Integrity Check) is added to messages to help protect thier integrity
  - Process:
    - Sender calculates a MIC and attaches to message
    - Sender encryptes messages (including the MIC) and sends the frame
    - The recipeent decrytps the message, and independtly cacluates the MIC from the message
    - If MIC's match = keep frame/packet /// if they dont match = discard frame  


- Encryptoin & Integrity Methods:
  - TKIP (Temporal Key Integrity Protocol):
    - Was built as a temperary solutoin for WEP(After it was found to be vulnerabel) until new standard and new hardware were created.
  - CCMP (Counter/CBC-MAC Protocol)
    - It is used in WPA 2// old hardware might not be able to use CCMP
    - CCMP uses two diffrent alogrithms to provide encrypton an MIC
      - AES (Advanced Encrytpoin Standard)  Counter mode:  encryptoin
        - MOST secure encrypoin protocol currently avalible
      - CBC-MAC (Cipher Blcok chaining message authenticaotin code) : is used as a MIC to ensures integrity of messages
  - GCMP (Galois/Counter Mode Protocol):
    - Uses AES counter mode for encrypion
    - GMAC for MIC
    - Used for WPA3
   



 - WiFi Protected Access:
   - The Wifi alliance has developed three WPA certificatoins for wireless devices:
     - WPA:
       - TKIP (Based on WEP) Provides encryptoin/MIC
       - 802.1x Authtincatoin or PSK 
     - WPA2
       - CCMP provides encrytopion/MIC
       - 802.1x Authtincatoin or PSK  
     - WPA3
       - GCMP = encryptoin/MIC
       - 802.1x Authtincatoin or PSK
       - Also:
         - PMF (Protected Mangement Frames), protecting 802.11 managemtn frames form eavesdropping/frogging
         - SAE (Simultaneous Authenticatoin of Equals), protects the four-way handshake when using personal mode authenticaoin
         - Forward secrecy prevents data form being decrypted after it ahs been trasmitted over the air. So, an attacker can't capture wireless frames and then try to decrypt them later.  
   - To be WPA-certified, equipment must be tested in authorized testing labs
   - All of the above support two authenticatoin modes:
     - Personal Mode: A pre-shared key (PSK) is used for authenticatoin. When you connect to a home wifi network, enter the password an are authneticated, that is personl mode.
       - a four-way handshake is used for authenticatoin, and the PSK is used to generate encryptoin keys. PSK not sent over the air.
     - Enterprise mode: 802.1X is used with an authenticaoin server (RADIUS server)
       - Any EAP method can be used.      

# Day 58 Wireless Configuration
- Extra:
  - DHCP optoin 43 : can be used to tell the APs the IP address of their WLC. This is especailly neccessary if the APS and WLC are not in the same subnet
    - If in same subnet, WLC will hear the APs broadcast CAPWAP discorvery messages.
- WLC Ports/Interfaces :
  - WLC ports are the physical ports that cables connnect to.
  - WLC interfaces are the logical interfaces within the WLC (ie. SVIs on a switch)
  - WLCs have a few diffrent kids of ports:
    - Service Port: A dedicated management port. Used for out-of-band management. Must connect to a switch access port because it only supports one VLAN. This port can be used to connect to a the device while it is booting, preform system recovery, etc.
    - Distribution system port: These are the standard network ports that connect to the 'distributoin system' (wired network) and are used for data traffic. These ports usually connect to switch turnk ports, and if mulitiple distritubtion prots are used they can form a LAG.
    - Console port: This is a standard console port, either RJ45 or USB
    - Rdundeancy port: This port is used to connect to another WLC to form a high avalibility (HA) pair.
  - WLCs have a few diffrent kinds of interfaces:
    - Management interface: Used for managemtn traffic such as Telnet, SSH, HTTP , HTTPS, RADIUS authenticatoin, NTP, Syslog, etc. CAPWAP tunnels are also formed to/from the WLC's managemtn interface
    - Reducndancy managment interface: When two WLCs are connected by their redundancy ports, one WLC is 'acitve' and the other is 'standby'. This interface can be used to connect to and manage the 'standby' WLC.
    - Virtual interface: This interface is used when communication with wireless clients to relay DHCP request, perform client web authenticatoin, etc.
    - Service port interface : if the service port is sued, this interface is bout to it and used for out-of-band mangement
    - Dynamic Interface: These are the interfaces used to map a WLAN to a VLAN. For example, traffic form the 'internal' WLAN will be sent to the wired network from the WLC's internal dydnamci interface.
   
- QoS settings Optons:
  - Platinum (Voice), Gold (Video), Silver (Best Effort), Bronze (background)
- CPU ACLs are used to limit access to the CPU of the WLC. This limits which devices will be able to connect to the WLC via Telnet/SSH, HTTP/HTTPS, retrive SNMP info from the WLC, etc.












 
