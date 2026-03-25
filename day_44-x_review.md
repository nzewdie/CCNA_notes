# Day 44/45 NAT (Network Address Translation)
## Day 44:
- Private IPv4 Addresses (RFC 1918)
  - IPv4 private address ranges:
    - 10.0.0.0/8
    - 172.16.0.0/12 (172.16.0.0 to 172.31.255.255)
    - 192.168.0.0/16
  - Private IP address cannot be used over the internet.
    - If a rotuer recives packets from a private IP outside of network, it will drop it (without nat)
- NAT (Network Address Translation)
  - NAT is used to modify the source and/or destination ip address of packets.
  - it is mainly used to allow hosts with private ip address tko communicate with other hosts over the internet
 
  - Static NAT
    - Static nat involves statically configurint ***one-to-one*** mapping of private ip address to public ip addresss
    - An inside local IP address(ip add configured on the host) is mapped to an inside global ip address(ip add of host after NAT)
    - Static NAT allows devices with private ip address to communicate over the internet. However, because it requries a one-to-one ip address mapping, it doesnt help preserve ip addresses.
   
  - Static NAT CMD
    - (config-if)#ip nat inside : defines the 'inside' interface. The interface connected to the hosts/switches in the INTERNAL network.
    - (config-if)#ip nat outside: defines the 'outside' interface. The interface connectedt to the 'internet'/ External network.
   
    - (config)#ip nat inside source static [private-ip] [public_ip] : configure the one-to-one ip address mapping.
   
    - #show ip nat translations: to see nat translations
    - #show ip nat statistics: shows # of translatiosn, outside/inside interfaces ...etc.
   
    - #clear ip nat * : to clear dynamic entries not static entries 
## Day 45:
- Dynamic NAT
  - In Dynamic NAT, the router dynamically maps inside local addresses to inside global addresses as needed.
  - An ACL is used to identify which traffic should be translated
    - if the source ip is permited by the ACL, the source ip will be translated
    - if the source ip is denied by the ACL, the source ip will not be translated. ( the traffi will not be dropped due to this reason alone)
  - NAT pool is used to define the avalible inside global addresses tha can be used.
  - Although they are dynamically assigned, the mapping are still one-to-one (one inside local ip address per iside global ip address)
  - If there aren't enough inside global ip address avalaible, it is called 'NAT pool exhaustion'
    - the router will drop the packet.
    - Since Dynamic NAT entries will timeout if not used, a host can gain claim an address that was 'lost'
   
  - Dynamic NAT CMD:
    - [Must define inside and outside interfaces] [ check static NAT CMD]
   
    - (config)#access-list [acl_#] permit [ip_add_of_allowd_NAT_translation] [netmask]: create an acl for the ip addresses range that will be translated
   
    - (config)#ip nat pool [pool_name] [ip_add_range_low-end] [ip_add_range_high-end] prefix-length [prefix-length-value] : to define a pool of inside global ip addresses
   
    - (config)#ip nat inside source list [acl#] pool [pool_name] : Config dynamic Nat by mapping the ACL to the pool
 
- PAT (NAT Overload)
  - PAT (AKA NAT overload) translated both the ip address and the port number (if necessary)
  - By using a unique port number for each communicatoin flow, a single public IP address can be used by many diffrent internal hosts( port number are 16 bits = over 65,000 avalible port numbers)
  - The router will keep track of which inside local address is using which inside global address and port.
  - Because many inside hosts can share a single public IP, PAT is very useful for perserving public IP addresses, and it is used in network all over the world.

- PAT CMD:
  - [set the 'ip nat inside' and 'ip nat outside' on thier respected interfaces { in static NAT cmd}]
  - [make the ACL to define which traffic/address are permited to be translated {Dynamic NAT cmd}]
  - [make the nat pool. The prefix length can be broad and does not have to be specifc to the pool addresses. ex. /29 can be represented as /24 {Dyanamic NAT cmd}]
 
  - (config)#ip nat inside source list [acl#] pool [pool_name] overload : Configure PAT by mapping the ACL to the pool and using the overload keyword.
 
  - (config)#ip nat inside source list [acl#] interface [int_id] overload : Configure PAT to use the routers outside interface as the hosts inside global add {instead of making a pool of addresses}
 




 # Day 46/47 QoS (Quality of Service)
 ## Day 46
 - IP phones
   - IP phones use VoIP (Voice over IP) technologies to enable phone calls over an IP network, such as the internet
   - IP phones have an internal 3-port switch
     - 1 port is the 'uplink' to the external switch
     - 1 port is the 'downlink' to the pc
     - 1 port connects internally to the phone itself
   - This allwos the pc and the IP phone to share a single switch port. Traffic from the PC passes through the IP phone to the switch.
   - It is recommened to seperate 'voice' traffic(VoIP) and 'data' traffic by placing them in seprate VLANs
     - This can be accomplished using voice VLAN
     - Traffic from the PC will be untagged, but traffic form teh phone will be tagged with VLAN ID
    
 - IP Phones/ Voice VLAN cmd:
   - sw1(config-if)#switchport mode access: make interface an access port
   - (config-if)#switchport access vlan [vlan#] : set a vlan for traffic on the interface
   - (config-if)#switchport voice vlan [vlan#]: set a seperate vlan for VoIP traffic.
  
   - {even though there are 2 vlans on this interface, it is still an access port because one of them is a voice vlan.
  
  - Power over Ethernet (PoE)
    - PoE allows Power Sourcing Equipment (PSE) to provide power to Powered Devices (PD) over an Ethernet cable.
    - Typically the PSE is a switch and the PDs are IP phones, IP cameras, wireless access points, etc.
    - The PSE receives AC power from the outlet, converts it to DC power, and supples that DC power to the PDs.
    - Since too much electrical current can damage electrical devices, PoE has a process to determine if a connected device needs power, and how much power it needs.
   
- QoS (Quality of Service)
  - QoS is a set of tools used by network devices to apply diffrent treatment to different packets
  - QoS is used to manage the followind characteristecs of network traffic:
    - bandwidth
      - The overall capacity of the link, measured in bits per second
      - QoS tools allow you to reserve a certain amount of a link's bandwidth for specific kinds of traffic
        - ex. 20% voice traffic, 30% specific kind of data traffic, 50% all other traffic
    - Delay
      - The amount of time it takes traffic to go form source to destination = one-way delay
      - The amount of time it takes traffic to go form source to destination and return = two-way delay
    - Jitter
      - The variatoin in one-way delay between packets sent by the same appliatoin
      - IP phones have a 'jitter buffer' to provide a fixed delay to audio packets
    - Loss
      - The % of packets sent that do not reach their destination
  - The following standards are recommended for acceptible interactive audio (ie. phone call) quality:
    - one-way delay : 150 ms or less
    - jitter : 30 ms or less
    - Loss : 1% or less
 
  - QoS - Queuing :
    - If a network device receives messages faster than it can forward them out of the appropriate interface, the messages are placed in a queue.
    - By default, queued messages will be forwarded in a First In First Out (FIFO) manner.
      - messages will be sent in the order they are received
    - if the queue is full, new packtes wil be dropped. This is called tail drop.
      - Tail drop is harmful because it can lead to TCP global synchronizatoin
      - When the queue fills up and tail drop occures, all TCP hosts sending traffic will slow down the rate at which they send traffic.
      - They will all then increase the rate at which they send traffic, which causes congestind , dropped packets, and the proccess repeates itself.
   
    - RED (Random Early Detection)
      - A solution to prevent tail drop and TCP global synchronizatoin.
      - When the amount of traffic in the queue reaches a certain threshold, the device will start reandomly dropping packets form select TCP flows.
        - by dropping packets randomly, this avoids global TCP synchronizatoin.
      - In standard RED, all kinds of traffic are treated the same
      - An imporved version, Weighted Random Early Detectoin (WRED), allows you to control which packets are dropped depending on the traffic class.            
 
 
## Day 47 
- Classifiatoin:
  - The purpose of QoS is to give certain kinds of network traffic priority over others during congestions.
  - Classification organizes network traffic (packets) into traffic classes (categories)
    - Since the only way to give priorty to certian types of traffic, is to actually idntify which types of traffic to give priority to, classificaion is fundemental to QoS.
  - There are many methods of classifying traffic. some examples:
    - An ACL. Traffic which is permitted by the ACL will be given certian treatment, other traffic will not.
    - NBAR (Network based applicaotion recognitoin) preforms a deep packet inspectoin, looking beyond the Layer 3 and 4 info, up to layer 7 to identify the specific kind of trAFFIC.
      - In the layer 2 and 3 headers there are specific fields used for this purpose.
   
  - The PCP (Priority Code Point) field of the 802.1Q tag (in the ethernet header) can be used to identiify high/low priority traffic.
    - only with VLAN (802.1q tag)
   
    - PCP/COS : ***3 bits***
      - PCP is also known as CoS (Class of Service). Its use is defined by IEEE 802.1p.
      - it is part of the 802.1q sectoin of the ethernet header
        - PCP can only be used in trunk links or access links with a voice VLAN 
     
    
      - PCP value meanings : 0-7 (8 bits = 8 values)
        - 0 = best effort(default) == all regulat traffic; there is no guarnetee that data is delevered or that it meets QoS standard
        - 3 = critical applicatoins == more important/higher priority; IP phones MARK call signaling traffic as PCP3
        - 4 = video
        - 5 = voice == IP phones MARK the actual voice traffic as pcp5
     
  - The DSCP (Differentiated services code point) field of the IP header can be used to identify high/low traffic. ***6 bits***
    - With IPP update4d to DSCP, new standard markings had to be decided upon.
    - Some of the commoon standard markings:
      - Default Forawarding (DF) - best effort traffic
        - The DSCP Marking = 0 
      - Expedited Forwarding (EF) - low loss/latency/jitter traffic (usually voice)
        - The DSCP Marking = 46 ; binary = 101 110
          
      - Assured Forwaring (AF) - A set of 12 standard values
        - AF defines 4 traffic classes. All packets in a class have the same priority.
        - Within each class, there are three levels of drop precedence.
          - Higher drop precednece = more likely to drop the packets during congestions.
       
        - AF Splits the DHCP 6 bits into : first 3 bits for class , next 2 bits for drop precedence , last bit allways = 0
          - 0 0 0 0 0 0 - > [0 0 0] 0 0 0 = class bits -> 0 0 0 [0 0] 0 =  drop precednece -> 0 0 0 0 0 [0] = allways '0'
            - With the bits broken up like this, to put classificatoin on a packet you can use AFXY ( x = class value) (y = drop prec value)
              - EX. : 0 1 0 1 1 0 = AF23 = DSCP 22
              - Formula to convert from AF value to decimal DSCP value: 8X + 2Y
            - The highest priority + lowest drop precience (best classificatoin) = AF41 (34)
            - Lowest priority + Highest drop precience (worst classificaoin) = AF13 (14)
            - ***highest priority = 4***
     
 
      - Class Selector (CS) - A set of 8 standard values, provieeds backward compatibiity with IPP
        - CS is basicly IPP (3bit = 8 values) and PCP valuation. it only uses the first 3 bits of DSCP last 3 set to 0
       
    - RFC 4954 : Marking recommendations
      - Voice traffic: EF
      - Interactive Video: AF4x
      - Streaming Video : AF3x
      - High priority data: AF2x
      - Best effort: DF
     
  - Trust Boundaries
    - The trust boundary of a network defines where devices trust/don't trust the QoS markings of received messages.
    - If the markings are trusted, the device will forward the message without changing the markings.
      - If the markings aren't trusted, the device will change the markings according to the configured policy
    - If an IP phone is connected to the switchport, it is recommended to move the trust boutdary to the IP phones.
      - This is done via config on the switch port connnected to the IP phone




- Queuing/ Congestion Management:
  - An essential part of QoS is the use of muliple queues.
    - This is where classificaoin plays a role. The device can match traffic based on various factors(DSCP for example) and then place it in the appropriate queue.
  - However, the device is only able to forward one frame out of an interface at once, so a scheduler is used to decide which queue traffic is forwarded from netxt.
    - Prioritization allows the scheduler to give certain queues more priority than others
   
  - Scheduling:
    - A common schedualing method is weighted round-robin (CBWFQ).
      - round-robin = packets are taken form each queue in order, cyclically
      - Weighted = more data is taken from high priority queues each time the scheuler reaches the queue
    - CBWFQ (Class-Based weighted FArir Queuing) is a popular method of schduling.
    - Round-robin scheduling is not ideal for voice/video traffic. round-robin adds delay and jitter because even teh high priority ques have to wait heir turn in the schedulaer
    
    -  LLQ (Low latency queuing) designates one (or more) queues as strict priority queues.
      - This means that if there is traffic in the queue, the scheduler will always take the next packet from that queue until it is empty.
   
    - This is very effective for reducing the delay and jitter of voice/video traffic.
    - However , it has the downside of potentilly starving other queues if there is always traffic in the designated strict priority queue. Policing can help with this.


- Shaping and Policing
  - Traffic shaping and policing are both used to control the rate of traffic.
  - Shaping buffers traffic in a queue if the traffic rate goes over the configure rate. (nice way)
 
  - Policing drops traffic if the traffic rate goes over the configured rate.
    - 'burst' traffic over the configured rate is allowed for a short period of time, but this is also policed
 
  - Example: ISP router might place a policing inbound config on the interface connected to the customer router, to only allow for 300mbps connection. The customer could then place a 300mbps shaping outbound config on the same connectoin.   
     











   
