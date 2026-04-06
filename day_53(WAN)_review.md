# Day 53 WAN Architectures
- WAN (Wide area network) is a network that extends over a large geographic area.
  - WANs are used to connect geographically seperate LANs
- Over public/shared networks like the internet, VPNs (Virtual Private Networks) can be used to create private WAN connections.

- Hub-and-spoke topology: One 'hub'(LAN) connects to muliple 'spoke's(LANs). (basiclay star topology but for WAN)

- Leased Lines:
  - A leased line is a dedicatged physical link, typically connecting two sites.
  - Leased liens use serial connections (PPP or HDLC encapsulatoin) NOT ETHERNET.
  - Due to the higher cost, higher instillaition lead time, and slower speeds of leasd lines, Ethernet WAN technologies are becoming more popular.
 
- MPLS ( Multi Protocol Label Switching) :
  - Similar to the internet, service providers' MPLS networks are shared infrastructure becasue many customer entrprises connect to and share the same infrusatructere to WAN connections.
  - However , the Label swithcing in the name of MPLS allows VPNs to be created over the MPLS infrastrucutre through the use of labels
  - Some important terms:
    - CE router = Customer Edge router
    - PE router = provider edge router
    - P router = provider core router
  - When the PE routers receive frames from the CE routers, they add a label to the frame.
  - These labels are used to make forwarding decisions within the service provider network, not the destinatoin IP
  - The CE routers do not use/run MPLS, it is only used by the PE/P routers
  - If a routing protocol is used, the two CE routers will peer directly with each other.   
  - Many different technologies can be used to connect to a service provider's MPLS network for WAN service.
    - One office could use ethernet, one office serial, one office 4G/5G wireless...etc 
 
  - Layer 3 MPLS (service provider acting like a router):
    - When using a Layer 3 MPLS VPN, the CE an PE routers peer using OSPF, for example, to share routing.
    - For example, Office A's CE will peer with one PE, and Office B's CE will peeer with the other PE.
      - Office A's CE will learn about Office B's routes via the OSPF peering, and Office B's CE will learn about Office A's routes too.
 
  - Layer 2 MPLS (service provider acting like a switch):
    - When using a layer 2 MPLS VPN, the CE and PE routers do not form peerings
    - The service provider network is entierly transparent to the CE rotuers.
    - IN effect, it is like the two CE routers are directly connected.
   
- Internet connections:
  - There are countless ways for enterprised to connect to the internet
  - For example, private WAN technologies such as leased lines and MPLS VPNs can be used to connect to a service provider's internt infrastructure,
  - In addition, technology such as CATV and DSL can be used by an Etneriprise (commonly used of home internet)
 
  - DSL (Digital Subscirber Line):
    - DSL provides internet connectivity to customers over phone lines, and can share the same phone line that is already installed in most homes.
    - A DSL modem (modulator-demodulater) is required to convert data into a format suitible to be sent over the phone lines.
      - Modem can be a seperate device or incorpaeted in to a 'home router'
  - CATV (Cable internet):
    - Basicly same concept as DSL; It uses existing cable tv lines for the internet.
    - Requires a modem ( sperate or part of 'home router')
   
  - Redundent internet connections:
    - Single Homed = 1 connectoin to 1 ISP (mainly home internet) :: Least reduendet
    - Dual Homed = 2 connections to 1 ISP (same ISP) :: slightly redudnet
    - Mulithomed = 1 connection to 2 ISP (diffretn iSP) :: more redundent
    - Duel Multihomed = 2 connections to each of 2 ISPs :: Most redundeant
 
- Internet VPNs:
  - Private WAN services such as leased lines and MPLS provide security because each customer's traffic is seperated by using dedicated physical connections(leased line) or by MPLS tags
  - When using the internet as a WAN to connect sites together, there is no built-in security by default
  - To provide secure communications over the Internet, VPNs (Virtual Private Networks) are used
  - There are two kinds:
    - Site-to-site VPNs Using IPsec:
      - The proccess:
        - The sending device combines the orginal packet and session key (encryptoin key) and runs them through an encryption formaula = encrypting the orginal packet
        - the sending device encapsulates teh encrypted packet with a VPN header and a new IP header
        - The sending device sends the new pakcet to the device on the other side of the tunnel
        - The reciving device decrypts the data to get the original pakcet, and then forwards the original packet to its destinatoin.
      - In a 'site-to-site'VPN, a tunnel is formed only between two tunnel endpoints (for example, the two routers connetd to the internet)
      - Limitatoins:
        - IPsec doesnt support broadcast and multicast traffic, only unicast = routing protocls like OSPF cant be used over th tunnels
          - GRE over IPsec is the solutoin
        - Configuring a full mesh of tunnels between many sites is a labor-intesnive task
          - Cisco's DMVPN is the solution
            - DMVPN (Dynamic multipoint VPN) is a Cisco-developed solution that allows routers to dynamically create a full mesh of IPsec tunnels without having to manulayy config every tunnel.
              - Each router spoke will config IPsec tunnels to a hub site
              - Then, Th ehub router gives each router info about how to form an IPsec tunnel with the other routers.        

    - Remote-access VPNs using TLS:       
      - Their WAN interfaces will be in the same subnet.
      - Remote-access VPNs are used to allow end devices (PCs, mobile phones) to access teh company's internal resources securely over the internet
      - Remote-access VPNs typically use TLS (Transport Layer Security)
        - TLS is also what provides security for HHTPS
        - TLS was formely known as SSL(Secure Socets Layer)
      - VPN client software (ex. Cisco AnyConnect) is installed on end devices
      - These end devices then form secure tunnels to one of the company's routers/firewalls acting as a TLS server.
      - This allows the end users to securely access resources on the company's internal network without being directly connected to the company network. 

  - Site-to-Site (sts) vs Remote-Access(RA) VPN:
    - Sts= VPNs typically use IPsec
    - RA = VPNs typically use TLS
   
    - Sts = vpn provide service to many devices within the site they are connecting
    - RA = vpns provide to the one end device to vpn clinet software is installed on
   
    - sts = vpns are typically used to permanently connect two sites over the internet
    - ra = vpn are typically used to provide on-demand access for end devices that want to securely access company resources while connected to a network which is not secure.
      
