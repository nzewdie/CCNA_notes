# Day 36 CDP & LLDP
- Layer 2 Discovery protocols such as CDP and LLDP share information with and discover information about neighboring (connected) devices.
- The shared information includes host name, IP address, device type, etc.
- CDP is a cisco proprietary protocol
- LLDP is a industry standard protocol (IEEE 802.1AB)
- ***Because they share information about the devices in the network, they can be considered a security rist and are often not used (disabled).***
- CDP (Cisco Discovery Protocol):
  - CDP is a cisco proprietary protocol
  - It is enabled on Cisco devices by default
  - CDP messages are periodically sent to multicast MAC address 0100.0ccc.cccc
  - When a device receives a CDP message, it processes and discared the messged. ***It does not forwared it to other devies***
  - by default, CDP messages are sent once every 60 sec, and the CDP hold time is 180 sec. (cdp hold time: amount of time given before removing a CDP neighbor)

- LLDP (Link Layer Discovery Protocol):
  - LLDP is an industry standard (IEEE 802.1AB)
  - it is usually disabled on cisco deveices by default
  - a device can run both CDP and LLDP at the same time(but often not)
  - LLDP messages are periodicy sent to multicast MAC address 0180.c200.000e
  - LLDP timer = 30 sec && LLDP holdtime = 120 sec  













 ## CMD:
 ### CDP CMDs
 - #show cdp{or lldp):
   - to see cdp/LLDP packet time interval, holdtime, and cdp version... also to veryfiy cdp is active
 - #show cdp{or lldp} traffic:
   - to see how many cdp/LLDP packets are sent and recived, etc
 - #show cdp{or lldp} interface:
   - gives basic cdp/LLDP info for all interfaces.
 - #show cdp{or LLDP} neighbors {optional : detail}:
   - to get see info on the cdp/LLDP neighbors. ie. local interface, device id, capability, holdtime..
 -  EXTRA: #show cdp/LLDP entry [hostname]  = to see cdp info for only one neighbor.
  
  #### CDP config:
  - (config)# {op: no} cdp run:
    - to enable/ disable CDP globally
  - (config-if)#{op: no} cdp enable:
    - to enable/disable cdp on spec. interface
  - (config)# cdp timer [sec_value]:
    - to configugere cdp timer
  - (config)# cdp holdtime [sec_val]:
    - to configure cdp holdtimer
  - (config)#{op: no} cdp advertise-v2:
    - to enable/disable cdpv2
   
  #### LLDP config:
  - (config)# {op: no} lldp run:
    - to enable/ disable LLDP globally
  - (config-if)#{op: no} LLDP transmit:
    - to enable/disable interface to send lldp messages
  - (config-if)#{op: no} LLDP recive:
    - to enable/disable interface to recive lldp messages 
  - (config)#lldp timer [sec_value]:
    - to configugere LLDP timer
  - (config)# lldp holdtime [sec_val]:
    - to configure LLDP holdtimer

   



















