Summary:
1. Configure Router Interfaces
2. Configure Routing
3. Configure PAT on router

Examples: 

1. Configure Router Interfaces
-- On router, set FastEthernet  interface with IP/Netmask
-- Configure serial with IP and netmask (EX. 0/0/0 30.0.0.1/8)
2. Configure Routing
-- Set Default Route (or Gateway of Last Resort) (EX. ip route 0.0.0.0 0.0.0.0 30.0.0.2
3. Configure PAT on router
-- Define inside and outside interfaces
-- Create an access pool for clients on the internal network (EX. R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0)
-- Create and access list that defines which internal addresses can use the public pool (EX. R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255)
-- Assign pool and access rule to interface with nat statement - translates internal addresses when moving from inside to outside (EX. R1(config)#ip nat inside source list 1 pool test overload)

use the "show ip nat translations" command from 'router#' to show connections in nat table