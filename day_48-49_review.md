# Day 48 Security Fundamentals
- The principles of CIA Triad form the foundation of security:
  - Confidentiality:
    - Only authorized users should be able to access data
  - Integrity:
    - Data should not be tampered with (modified) by unauthorized users
  - Avalibility:
    - The network/systems should be operational and accessible to authorized users.

- Key concepts:
  - a vulnerability: is any potential weakness that can compromise the CIA of a system/info.
    - a potential weakness isnt a problem on its own. ex. window of a house
  - an Explit: is something that can potentially be used to exploit the vulnerablity
    - Something that can potentially be used as an exploit isnt a problem on its own. ex. a rock could be used to break a window
  - A threat: is the potential of a vulnerablity to be exploited.
    - A hacker exploting a vulnerablity in your system is a threat. ex. a robber breaking your window with a rock
  - A Mitigatoin technique: is something that can protect agains threates.
    - should be implemented everywhere a vulnerablity can be exploited: client devices, servers, switches, routers, firewalls, etc.
   
- Common Attacks:
  - DoS (Denial-of-service) Attack: Targets the A in CIA
    - DoS attacks threaten the avaliblity of a system:
      - ex. TCP SYN flood : where an attacker sends many TCP SYN messages, and when the target sends the syn-ack messges, the attacker never responds. This will cause the target to wait for a response and in that time cause the TCP connectoin table to fill up (stoping any future tcp connections)
    - DDos (Distributed Denial-of-service) attack: the attacker infects many target computers with malware and uses them all to initiate a DoS attack.
      - The group of infected computers is called a botnet
  - Spoofing attacks : Can Target any part of the CIA
    - To spoof an address is to use a fake source address(IP or MAC address)
      - numerous attacks involve spoofing, its not a single attack. EX. DHCP exhaustion & DDoS TCP SYN flood
  - Reflection/Amplificatoin Attacks: mainly Avalibity attack
    - In a reflection attck, the attacker sends traffic to a reflector, and spoofs the source address of its packets using the target's IP address. Basicly pretends to be the target to gather traffic.
    - The reflecter(ie. a DNS server) sends the reply to the target's IP address.
      - can cause a DoS.
      
    - A reflection attack becomes an amplificatoin attack when the amount of traffic sent by the attacker is small, but it triggers a large amount of traffic to be sent from the reflector to the target.
  - Man-in-the-middle attacks :  attcks the C & I
    - The attaker places himself between the source and destination to eavesdrop on communicatoins, or to modify traffic before it reaches the destination.
    - ARP spoofing (ARP poisoning)
      - A host sends an ARP request, asking for the MAC address of another device. The target of the request sends an arp reply, informing the requesete of its MAC address.
      - The attaker waits and send another ARP reply after the legitimate replier. This causes the host to override the real ARP entry with the attacker ARP entry.
      - Then the attacker can recive the communicatoin and forward it  to its intented destinatoin after reading and/or modifying it.
  - Reconnaissance attacks: not real attacks themselves
    - Recon attacks aren't attacks themselves, but they are used to gather info about a target which can be used for future attack.
    - Often public informatoin : ex. nslookup to learn ip address of a site //// ex. WHOIS query to learn email add, phone number , etc .
  - Malware Attacks: CIA
    - Malware (malicious software) refers to a variety of harmful programs that can infect a computer.
    - Viruses: infect other software (a 'host program'). The virus spreads as the software is shared by users. Typically they corrupt or modify on the target computer.
    - Worms: do not require a host program. They are standalone malware and they are able to spread on their own, without user interactoin. The spread of worms can congest the network, by the 'payload' of a worm can cause additional harm to arget devices.
    - Trojan Horses: are harmful software that is desguised as legitimate software. They are spread through user interaction such as opening email attachments, or downloading a file from the internet.
    - The above malware types can exploit various vulnerablities to threaten any of the CIA of the target device.
  - Social Engineering attacks: The people rather than the network
    - Social engineering attacks target the most vulnerable part of any system - people.
    - Phishing:
      - typically invoves fradulent emails that appear to come form a legitimate business and contain a link to a frodulent website in witch the target might put login credentails accedently.
      - Spear phising: a more targetd form of phising , ie. aimd to a employess of a certin company
      - Whaling: is phishing targeted at high-profile individuals, ie. a company president
      - smishing : is phishing using SMS text messages
      - Vishing: voice phishing
    - Watering hole attacks: compromises sites that the target victim frequently vists. If a malicious link is placed on a 'trusted' website, the taret might not hesitate to click it.
    - Tailgating attacks: attackers enter restricted areas simply by just walking in behind an authorized person as they enter.
  - Password-related attacks:
    - Most systems use a username/password combinatoin to authenticate users.
    - The username is often simple/easy to guess, and the strength and secrecy of the password is relied on to provide the necessary security.
    - Attakers can learn a user's password via multiple methods:
      - Guessing
      - dictionary attack: a program runs through a 'dictionary' or list of common words/passwords to find the target's password.
      - Brute force attack: a program tries every possible combination of letters, numbers and special characters to find the target's password.
      - Strong passwords should contain:
        - atleast 8 char
        - mix of upper and lowercase letters
        - mix of letters and numbers
        - one or more special char
        - should be changed regularly
       
- Mulit-factor authenticatoin:
  - something you know : username/password , a pin , etc.
  - something you have: pressing a noti on your phone, a badge that is scanned , etc.
  - something you are: biometrics

- Digital certificates
  - are a form of authenticatoin used to prove the identity of the holder of the certificate.
  - they are used for websites to verify that the website being accessed is leginimate ( the 'lock' icon on the left side of the url)
  - Entities that want a certificate to prove their identity send a CSR (certificate signing request) to a CA(Certificate authority), which will generate and sign the certificate.

- Controling and monitoritn users with AAA:
  - AAA(Triple-A) stands for Authentication, Authorizatoin, and Acounting.
    - Authenticatoin: is the process fo verifying a user's identity
    - Authorizatoin: is the process of granting the user the appropriate access and permissions
    - Accounting: is the process of recording the user's activity on the system
  -  Enterprises typically use a AAA server to provide AAA services.

-  Security Program Elements:
  - User awareness: programs are designed to make employees aware of potential securtiy thrests and risks
  - User trainig : programs are more formal than usr awarnetss programs
  - Physical access control: protects equipment and data from potential attackers by only allowing authorized users inot protected ares such as network closets or data center floors      

# Day 49 Port Security 
- Port(interface) security is a security feature of Cisco switches.
- It allows you to control which source MAC address(es) are allow to enter a switchport.
- If an unauthorized source MAC address enters the port, an action will be taken
  - ex. the default actoin is to place the interface in an 'err-disabled' state.

- when you enable port security on an interface with the default settings, one MAC address is allowed.
  - you can configure the allowed MAC address manually
  - If you dont configure it manually, the switch will allow the first source MAC address that enters the interface.
- You can change the maximum number of MAC addresses allowed.

- Why port security:
  - Port security allows network admins to control which devices are allowed to access the network.
    - However, MAC address spoofing is a simple task and can make waste of the specific MAC address resetrictoin
  - Rather port securtiy's ability to limit the number of MAC address allowed on an interface is more useful.
  - Limiting the number of MAC addresses on an interface can protect against attacks lieke DHCP startvation attacks
 
- Re-enabling an interface after it becomes 'err-disabled:
  - Manualy: shutdown and then no shutdown the interface
  - ErrDisable Recovery: set an 'errdisable recovery cause psecure-violation' cmd. after the recovery interval time is up, it will re-enable the interface.
    - This is useless if you don't remove the device that caused the interface to enter err-disbalesd state.
   
- Violatoin Modes:
  - Shutdown:
    - basically shutsdown the interface by puting it in err-disabeld state
    - Generates 1 syslog and/or SNMP message when the interface is disabled
    - Violaoitn couter is set to 1
  - Restrict:
    - Interfcae will not be disabled/shutdown, but will discard traffic from unauthorized MAC addresses
    - Generates a syslog and/or snmp message EACH time it dettectes an unauthrized MAC
    - Violatoin couter is incrementented by 1 each time
  - Protect:
    - basicly just a 'shell' : discards traffic form unaturhorized MAC address and nothing else.     



- Sticky secure MAC addresses:
  - basicly all MAC addresses dynamicly-learned and 'saved' in the running-config. It will not save to the startup-config unless you save the run-config.
  - cmd: sw port-sec mac-address sticky
 
- MAC address Table:
  - Secure MAC addresses will be addred to the MAC address table like any other MAC address.
    - Sticky and Static secure MAC address will have a type of STATIC
    - Dynamicly-learned secure mac address will have a type of Dynamic
    - You can view all secure MAC address with 'show mac address-table secure' cmd.  
 
- Port security CMD:
  - SW1(config-if)# switchport port-security : enables port security on a port/interface
    - Make sure the switchport mode is set to access or trunk (Staticly), not dynamic auto or desirable
   
  - SW1#show port-security interface [int_id]: shows port security data of interface ( port status, vialatoin mode, total mac address, security violatoin count ...etc)
 
  - (config-if)#switchport port-security mac-address [MAC_address] : set the mac address of the allowed traffic
  - (config-if)#switchport port-security violation [option : [protect][shutdown][restrict]]: to set the violation mode
 
  - (config-if)#sw port-sec aging time [min]: set the aging time
  - (config-if)#sw port-sec aging type [inactivity | absolute] : config abosolute, mac is rfemoved after certian time, or inactivity 
  - (config-if)#sw port-sec aging static : by default static mac config will not age out, this cmd wil allow even static MAC to age out


  - (config-if)#sw port-sec mac-address sticky : to activete sticky secure Mac addressing 

  
  - SW1#errdisable recovery cause psecure-violation : to activeate err-disable recovery on port security violations
  -     
