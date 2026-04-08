# Day 55 Wireless Fundamentals
- Wireless Networks:
  - Wireless LANs stadard = IEEE 802.11
  - The term Wi-Fi is a trademark of the Wi-Fi alliance, not directly connected to IEEE.
 
  - Wireless networks have some issues that we need to deal with.
    - All devices within range receive all frames, like devices connected to an Ethernet hub
      - Privacy of data within the LAN is a great concern.
      - CSMA/CA is used in wireless networks to avoid collisions.
        - CSMA/CD = wired networks to detect and recover from collisoins
        - CSMA/CA = wireless networks to avoid collisions.
          - A device will wait for other devices to stop transmitting before it transmits data itself.
    - Wireless communications are regulated by various international and national bodies
    - Wireless signal coverage area must be considered.
      - Signal range.
      - Signal absorption
        - Happens when a wireless signal passes through a material and is coverted into heat, weakening the original signal
      - Signal reflection
        - happens when a signal bounces off of a materail, for example metal.
      - Signal refraction
        - happens when a wave is bent when entering a medium where the signal travles at a diffrent speed. ex. glass and water
      - Signal diffraction
        - happens when a wave encounters an obstacle and travels aroud it. can lead to 'blind spots' behind the obstacle
      - Signal scattering
        - happens when a materail causes a signal to scatter in all directions. Dust smog uneven surfaces, etc.
    - Other devices using the same channels can cause interference
      - ex. a wireless LAN in your neighbor's house/apartment

- Radio Frequency:
  - Electromagnetic waves can be measure in multiple ways for example amplitude and frequence
    - Amplitude is the maximum strenghth of the electric and magnetic fields
    - Frequency measures the number of up/down cycles per given time
      - Measure using hertz(Hz) = cycles per second, kHZ(kilohertz), MHz(megaherz), GHz(gigahertz)...
    - period is the amount of time on one cycle
      - ex. 4 Hz = period of 0.25 seconds.
  - Wi-Fi uses 2 main bands (frequency ranges)
    - 2.4 GHz band
      - typically provides further reach in open space and better penetratoin of obsticales such as walls 
    - 5 GHz band
      - more devices tend to use the 2.4 GHz band so interference an be a bigger problem compared to 5 GHz band
    - EXTRA: Wi-Fi 6 (802.11ax) can use 6 GHz.

  - Channels:
    - Each band is divided up into multiple 'channels'
      - Devices are configured to transmit and recive traffic on one (or more) of these channels
    - in a small LAN with only a single AP(access point), you can use any channel.
    - However, in larger WLANs with multiple APs, its important that adjacent APs don't use overlapping channels. This helps avoid interference.
    - In the 2.4 GHz band, it is recommened to use channels 1,6, and 11.
      - The 5 GHz band consists of non-overlapping channels, so it is much easeir to avoid interfernce between adjacent APs
 
  - Service sets:
    - 802.11 defines differnet kinds of service sets which are groups of wireless network devices.
    - There are three main types:
      - Independent 
      - Infrastructure
      - Mesh
    - All devices in a service set share the same SSID (Service set identifier).
      - The SSID is a human-readable name which identifies the service set.
   
    - IBSS (independent Basic Service Set) : is a wireless netowork in which 2 or more wireless devices connect directly withough an AP (Access point)
      - AKA 'ad hoc' /// ex. Airdrop.
      - Not scaleable beyond a few devices and mainly used for small tasks like file trasfer.
    - BSS (Basic Service Set): is a kind of infrastrucre service set in which clients connect to each other via an AP, but not dirrectly to each other
      - A BSSID (Basic service set ID) is used to uniquely identify the AP.
        - Other AP can have the same SSID but not the same BSSID
        - The BSSID is the MAC address of teh AP's radio
      - Wireless devices request to associate with the BSS.
        - Wireless devices that assocciate are called 'clients' or 'stations'
      - The area around an AP where its signal is usable is called a BSA (Basic Service Area).
    - ESS (Extended Service set): To create a wireless LAN's beyond the range of a single AP
      - APs with their own BSSs are connected by a wired network.
        - Each BSS uses the same SSID
        - Each BSS uses a unique BSSID
        - Each BSS uses a different channel to avoid interference.
      - Clients can pass between APs without having to reconnect, providing a seamless Wi-Fi experince when moving between APs
        - This is called roaming
      - BSAs should overlap about 10-15%, so that clients do not lose connection when roaming.
    - MBSS (Mesh Basic Service Set) can be used in situations where its difficult to run an ehternet connection to very ap.
      - Mesh APs use two radios: one to provide a BSS to wireless clients, and one to form a 'backhaul network' which is used to bridge traffic form AP to AP.
      - At least one AP is connected to the wired network, it si called the RAP(root access point)
        - The other APs are called MAPs (mesh access point)
      - A prtotocol is used to determine the best path through the mesh.

  - Distribution:
     - Most wireless networks are mainly used to connect wireless clients to the wired network infrastucture.
     - In 802.11, the upstream wired network is called the DS (Distribution System)
     - Each wireless BSS or ESS is mapped to a VLAN in the wired network
     - It is possible for an AP to provide multiple wireless LANs, each with a unique SSID.
     - Each WLAN is mapped to a seperate VLAN and connected to teh wired network via a trunk.
     - Each WLAN uses a unique BSSID, usually by incrementing the last digit of teh BSSID by one.
   
   - Aditinal AP operational Modes:
     - Repeater : An AP in repeater mode can be used to extend the range of a BSS.
       - The repeater will simply retruansmit any signal it recieves form the AP.
       - A repeater with a single radio must operate on the same channel as the AP , but this can drastically reduce the overall throughput on the channel.
       - A repeater with two radios can receive on one channel, and then retrasmit on another channel.
     - Workgroup bridge (WGB): Ooperates as a wireless client of another AP, and can be used to connect wired devices to the wireless network.
       - in the example below, PC1 does not have wireless capabilites, and also does not have access to a wired connectoin to SW1.
       - PC1 has a wired connection to the WGB, which has a wireless connectoin to the AP.
     - Outdoor Bridge: can be used to connect networks over long distances without a physical cable connecting them.
       - The APs will use sepcialiezed antennas that focus most of the signal power in one direciton, wich allows the wireless connection to be made over longer distances than normal.
       - The connection can be point-to-point as in the diagram below, or point-to-multipoint in which muliple sites connect to one central site.            
   
 












                 
