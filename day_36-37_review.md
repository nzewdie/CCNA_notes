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


# Day 37 NTP 
- The importanced of time:
  - All devices have and internal clock
  - In Cisco IOS, you can view the time with the '#show clock' cmd
    - the default time zone is UTC (Coordinated Universal Time)
  - '#show clock detail' cmd will show the time source
    - '*' = time is not considered authoriitatice/// the hardware calendar is the default time source
  -  For networking, the most importance reason to have accurate time on a device is to have accurate logs for troubleshooting.
    - ex. Syslog
  - You can configure the hardware clock (calendar) and the software clock. Althouh they are sperate, you will want to synchoronize the two times        

- Network Time Protocol (NTP):
  - Since manually configuring time on a devices is not scalable, NTP was created.
  - NTP allows automatic syncing of time over a network
  - NTP clinets request the time from NTP servers.
    - A device can be an NTP server and NTP clinet at the same time.
  - NTP allows accuracy of time within -1 milisec if NTP server is in the same LAN, or within -50 milisec if server is outside of LAN.
  - The 'distance' of an NTP server from the original referance clock is called startum
    - The lower the stratum, the 'better' the NTP server
  - NTP uses UDP port 123 to communicate
 
  - Reference Clocks:
    - a refernce clock is usually a very accurate time device like an atomic clck or a GPS clock.
    - refernce lcocks are stratum 0 within the NTP hierachy.
 
  - NTP Hierarchy:
    - Referce cloks are stratum 0
    - Stratum 1 NTP servers get thier time from referenc clocks /// ***Primary servers***
    - Stratum 2 NTP servers get their time from stratum 1 NTP servers ////***secondary servers(inlcuding all below****
    - Stratum 3 NTP servers get thier time from stratum 2 NTP servers
    - Stratum 15 is the Max. Anything after is unrealiable
    - Devices can also 'peer' with devices at the same stratum to provide more accurate time. This is called 'Symmetric active' mode
    - An NTP client can sync to multiple NTP servers    

  - NTP config :
    - NTP master default stratum = 8  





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

### NTP CMD
#### Manual Time config
- #show clock {optional: detial}:
  - to see software clock
- #show calendar :
  - to see hardware clock (calendar)
     
- #clock set [hh:mm:ss {optionaly [day]  [month] ] [year]
  - to set the software clock
- #calendar set [hh:mm:ss {optionaly [day]  [month] ] [year]
  - to set the hardware clock (calendar)

- (config)# clock timezone [name_of_timezone] [hours-offset] {opt: min-offset}
  - to config the time zone
- (config)# clock summer-time recurring [name_of_daylight_savings] [start] [end] {opt: offset}
  - to configure the 'auto' daylight saving update
 
 
- #clock read-calendar:
  - to adjust the routers software clock to match the hardware clock
- #clock update-calendar:
  - to adjust the routes hardware clock to match the software clock  

#### NTP config:
- #show ntp associations:
  - to see addresses, ref clock, statum level, etc ...
- #show ntp status:
  - clock synch, stratum of router, refrence   

- (config)#ntp sever [server_ip] {opt: prefer}:
  - to assign/sync an ntp server to the router. There can be more than one. {prefer: if you want to manually set a prefered ntp server}
 
- (config)# ntp update-calendar:
  - used to set the hardware clock using ntp

- (config)#ntp source [loopback# or interface]:
  - to specify the source of ntp packets

- (config)#ntp master {opt: stratum}:
  - to act as an NTP master clock
 
- (config)#ntp peer [peer_ip_add]:
  - to sync with peer

- To configure NTP authenticatoin:
  - NTP authenticate : :: to enable NTP authtication
  - NTP authentication-key [key-number] md5 [key] : :: create the NTP authenication key(s)
  - NTP trusted-key [key-number]: :: specify the trusted key(s)
  - NTP server [ip-add] key [key-number]: :: to specify which key to use for the server. Command not needed on the server  

















