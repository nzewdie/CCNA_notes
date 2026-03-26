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




