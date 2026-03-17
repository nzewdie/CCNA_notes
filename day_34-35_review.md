# Day 34 Standard ACLs (Access Control List)
- ACLs(Access control Lists) have multiple uses
- ACLs function as a packet filter, instructing the router to permit or discard specific traffic.
- ACLs can filter traffic based on source/destination IP addresses, source/destination Layer 4 ports, etc.
- How ACLs work:
  - ACLs are configureed globally on the router.
  - ACL will only take into effect if applied to an interface.
    - ACLs are applied ether inbound or outbound
  - They are an orderd sequence of ACEs (Access Control Entries)
  - When the router checkes a packet against the ACL, it processes the ACEs in order, from top to bottom.
  - If the packet matches one of the ACEs in the ACL, the router takes the action and stops processing the ACL. All entries below the matching entry will be ignored.
  - A maximum of one ACL can be applied to a single interface ***per direction***
    - Inbound: Maximum one ACL
    - Outbound: Maximum one ACL 
  - There is an 'implicit deny' at the end of all ACLs
    - The implicit deny tells the router to deny all traffic that doesn't match any of the configured entries in the ACL. If there are no matches, the packet will be dropped.
- ACL Types:
  - Standard ACLs : Match based on sourece IP addresses ***only***
    - Standard numberd ACLs
      - Standard ACLs can use 1-99 and 1300-1999 
    - Standard named ACLs
      - Standard named ACLs are identified with a name
    - Standard ACL info:
      - ***Standard ACLs should be applied as close to the destination as possible***
      - Router reordering 
        - The router may re-order the /32 entries.
        - this imporoves the efficinecy of processing the ACL
        - it does not change the effec of the ACL
        - this applies to both standard name and standard number ACLs
        - packet tracer does not do this  

  - Extended ACLs: Match based on sourece/destinatoin IP, source/destination port, etc.
    - Extended numbered ACLs
      - Extended ACLs can use 100-199, 2000-2699 
    - Extended named ACLs
   
# Day 35 Extended ACLs
- Advantages of named ACL config mode
  - you can use named ACL config mode for numberd ACLs
  - you can easily delete individual entries in the ACL with 'no [entry-number]
    - when config/editing numbered ACLs from global config mode, you cant delete individeual entries, only the entiere ACL.
  - you can insert new entries in between other entries by specifying the sequeince number
- Resequencing ACLs are possoible with the ip access-list resequince cmnd

- Extended ACLs
  - They can be numbered or named, just like stnadard ACLs
    - numbered = 100-199, 2000-2699
  - They can match traffic based on more prameters, so they are more precise (and more complex) than standard ACLs
  - We will focus on matching based on these main parameters: Layer 4 protocol/port, source address, and destination address
    - when matching TCP/UDP, you can optionally specify the source and/or destination port numebrs to match
      - r1(config-ext-nac1)deny tcp src-ip eq  [src-port-num] dest-ip [dest-port-num]
  - Extended ACLs shoud be applied as close to the source as possible, to limit how far the packets travel in the network before being denied.   






## CMD :
#### Standard ACLs
- #show access-list:
  - to show standard access list(s)
 - (config)#access-list [acl_#] remark [description]:
  - to write a remark/description of the ACL. Only shows in running config

--------

- (config)#access-list [acl_#] {deny | permit} [ip_add] [wildcard-mask] {{{also could use 'any' insead of ip/wildcard}}}:
  - to configure a standard numbered ACL + add a 'rule'/ ace to it 

- (config)#ip access-list standard [acl-name]:
  - to create a named ACL + enter 'standard named ACL config mode'
- (config-std-nacl)# {deny | permit} [ip_add] [wildcard-mask] //// optional [entry_#] {deny|permit} [ip_add  && wildcard-mask]
  - to assign a 'rule'/ace to a Standard named acl

- (config-if)#ip access-group [acl_#] {in | out }
  - to attach an ACL group/list to an interface
 
- (config)#access-list [ACL_# (100-199)]  [ permit | deny] [Layer_4_protocol] [src_ip] [dest_ip]:
  - to configure an extended numberd ACL + add a 'rule' ACE to it
  - ***always use the dest port instead of soruce port*** 


- (config)#ip access-list extended {name | number}
  - to create a named Extended ACL + enter 'extened named ACL config mode'
- (config-ext-nacl)# [seq-num ((optional))] [permit | deny] [layer4_protocol] [src_ip] [dest_ip]:
  - to assign a 'rule'/ ACE to an extened ACL
  -   - ***always use the dest port instead of soruce port*** 

 
- (config-ext-nac1){permit | deny} [tcp/udp/layer4proto] [src-ip] [eq/gt/lt/range/neq]  [src-port-num] [dest-ip] [eq/gt/lt/range/neq] [dest-port-num] 
  - speciffic extened ACL
  - ***always use the dest port instead of the source port, since source port basicaly random*** 
  
 -----------
- (config-std-nacl)#no [entry#]:
  - to delete a specific entry/rule in an ACL. This must be done in acl config mode.
 
- (config)#ip access-list reqequnce [acl#/name] [staring_sequence_number] [incrimient_by_value]:
  - to resequence the ACL. 






