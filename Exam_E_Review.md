# MISSED Questions
- LLDP Configurations:
  - You must enable LLDP gloabaly first (LLDP run)
    - Then you must disable it per interface (no lldp transmit/receive)

- NTP Configuration:
  - NTP MASTER (NTP Server):
    - NTP authentication-key [key#] md5 [key{the password}]
    - NTP authenticate
    - NTP Trusted-key [key#]
    - NTP Master [Stratum]
  - NTP Server (NTP Client):
    - NTP authentication-key [key#] md5 [key{the password}]
    - NTP authenticate
    - NTP Trusted-key [key#]
    - NTP Server [NTP Master_IP ADD]

- Switchport Port-Security Config:
  - You must enable switchport port-security, even if you have activated sw port-security maximum [#]

- Security programs:
  - Brute Force attack : can be mittigatd with: User awarness and traingn ::: creating long and complex passwords help fight brute force attacks
  - Tailgating : Can be mittiated with: Physical Access control ::: having one-man at a time rooms can fight this.

- When Enabling IP ARP Inspection, you do not have to config an interface, as long as you atleast config the vlans that need to be inspected.

- Routing Administrative Distance
  - <img width="235" height="209" alt="Screenshot 2026-06-17 at 8 46 00 AM" src="https://github.com/user-attachments/assets/0b507807-2688-41d7-8178-d24ab3566762" />


- Routers switch packets(IP address), Switches switch frames (no ip address)

- Users can acess the device using telnet by default (as long as a password is set on the VTY)

- Spine leaf arcitecture:
  - Each spine connectes to each leaf, and each leaf connectect to each spine

- VMM ( Virtual machine monitor is the same as a hypervisor)

- AAA Override allows a RADIUS server to dynamically push policy attributes (like VLAN assignment, ACLs, and QoS)
that supersede the local configurations on the WLC

- UDP Has the length header , TCP does not

- Long Cable segments may cause long colisions

- A router in the DROTHER state can only create adjasencsy with the DR and BDR.

- Mangement interface vs AP-Manger interface:
  - Mangemtn interface handles all layer 2 communication to and from the WLC
  - AP-Manger interfcae handlea all layer 3 communication to and from the WLC

## Repeated
 - HTTP Status code:
  - 1xx informational: the request was received, continuing process
  - 2xx successful: the request was sucessfully received, understood, and accepted
    - 200 ok : indicates the request succeded ( can be done in response to a GET message)
    - 201 created: indicates a new resource was created ( can be in response to POST messege) 
  - 3xx redirectoin: further action needs to be taken in order to complete the request (ex. URI was moved somewhere else)
    - 301 moved permanently 
  - 4xx client error: the request contains bad syntax of cannot be fulfilled
    - ***401 Wrong Password: Clinet sumbittend the wrong password***
    - 403 unauthorized : means the client must authenticate to get a response
    - 404 not found : means the requested resouce was not found 
  - 5xx server error: the server failed to fulfill an apparently valid request
    - 500 internal server error: means the server encountered something unexpected that it doesn't know how to handle 
