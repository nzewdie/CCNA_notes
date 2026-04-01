# Day 50 DHCP Snooping
  - DHCP snooping is a securtity feature of switches that is used to filter DHCP messages received on untrusted ports.
  - DHCP snooping only filters DHCP Messages
  - All ports are untrusted by default:
    - Usually, uplink ports (ports facing away from end-hosts; towards the internet[router]) are trusted, and downlink ports(ports facing the end-hosts) remain untrusted.


  - DHCP snopping can help defend against attacks like :
    - DHCP starvatoin: attacker sends large quanity of DHCP discover messages with various false MAC address -> leads to DHCP server to be full of false requestes and cant do its job
    - DHCP poisoning (Man-in-the-middle) : attacker acts as a DHCP server and when a client sends a request, it will send an IP address and use its own(attacker) IP address as the default gateway -> leads to attacker being able to see any/all messages being sent to the internet.
   
  - DHCP messages:
    - Messages sent by DHCP servers (DHCP snooping discards any messages recived from untreseted servers):
      - OFFER
      - ACK
      - NAK = Opposite of ACK, used to decline a client's REQUEST
    - Messages sent by DHCP Clients (DHCP snooing filters untrusted messages from clients):
      - DISCOVER
      - REQUEST
      - RELEASE = Used to tell the server that the client no longer needs its IP address
      - DECLINE = Used to decline the IP address offered by a DHCP server.

  - DHCP Snooping Operations:
    - If a DHCP messages is recived on a trusted port, forward it as normal without ispection.
    - If a DHCP message is received on an untrusted port, itspect it and act as follows:
      - If it is a DHCP server message, discard it
      - IF it is a DHCP clineet message, inspect it furtuer and act as follows:
        - Discover/Request messages: Check if frames'source MAC address adn DHCP messsage's CHADDR fields match. Match = forward, mismatch , discard
        - Release/Decline messages: Check if the packet's source IP address and the receiving interface match the entry in the DHCP snooping binding table. Match = forward, mismatch = discard
          - ***when a client succesfully leases an IP address from a server, create a new enry in the DHCP snooping Binding Table.***

  - DHCP snooping rate-limiting:
    - DHCP snooping can limit the rate at which DHCP messages are allowed to enter an interface.
    - IF the rate of DHCP messages cross the configured limit, the interface is err-disbaled
    - Like port security, the interface can be manually re-enabled, or automatically re-enabled with errdisable recovery  

  - DHCP Snooping CMD :
    - basic:
      -  #show ip dhcp snooping binding: to see DHCP connected devices 
      
      - SW1(config)#ip dhcp snooping: Globaly activate dhcp snooping
      - (config)#no ip dhcp snooping information option: doesnt allow switches to add option 82 on DHCP messages (deafult: Optoin 82 is activated and causes messged to be discarded)
      - (config)#ip dhcp snooping vlan [vlan_#] : Activates DHCP snooping on a specific vlan
      - (config-if)#ip dhcp snooping trust : configures an interface/port to be trusted
    - DHCP Snooping Rate-Limiting:
      - (config-if)#ip dhcp snooping limit rate [messages_per_sec_value]: to set the dhcp rate limiti     
