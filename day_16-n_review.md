# Day 16/17/18 : VLANs 
- Lan ( more specificly ) is a single broadcast domain, inlcuding all devices in the domain.
  - Broadcast domin is the group of devices wheich will recieve a broadcast frame ( destination MAC FFFF.FFFF.FFFF) sent by any one of the memebers.
- VLANs
  - are configured on switches on a per-interface basis
  - logically seprated end hosts at Layer2 ( MAC address) 
  - Switches do not forward traffic directily between hosts in a diffrent VLANs
    - rather the host has to send to default gateway(router), since difrent VLANs is simmilar to havind diffrent LANs. Even though they are physically connected
  - Purpose : network preformace(reduce unnecessary broadcast traffic) and security 
- VLAN Configureation
  - VLANs 1(contains all interface ports by default) , 1002 - 1005 exits by default and cannot be deleted
  - Access port: is a switchport which belongs to a single VLAN, and usually connects to end hosts like PCs.
    - A switch port connected to an end host should enter access mode by default. 
  - trunk ports: Switchports which carry mulitple VLANs 
 
### VLANs CLI CMD (DONE ON SWITCHES):
- #show vlan  brief:
  - Shows VLANs , their name,  their status, and the ports that are connected to each vlan.  
- (config -if)#switchport mode access:
  - Sets the interface(s) as an access port.
- (config -if)#switchport access vlan [#]{ex 10}:
  - Assigns the vlan to the port. if VLAN # does not exist this will create it.
- (config)#vlan [#]:
  - creates vlan and/or to configure vlan [#]
- (config -if)# name [name]:
  - to set a name for the VLAN  
