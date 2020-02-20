Summary: 
1. Enable
2. Configure terminal
3. ip nat inside source static _local-ip global-ip_
4. interface _type number_
5. ip address _ip address mask_
6. ip nat inside
7. exit
8. interface _type number_
9. ip address _ip address mask_
10. ip nat outside
11. end

**Syntax example from lab 5-1:**

enable

configure terminal

Router(config)#hostname R1

R1(config)#interface fastethernet 0/0

R1(config-if)#ip address 10.0.0.1 255.0.0.0

R1(config-if)#no shutdown

R1(config-if)#exit

R1(config)#interface serial 0/0/0

R1(config-if)#ip address 20.0.0.2 255.0.0.0

R1(config-if)#no shutdown

R1(config-if)#exit


R1(config)#interface fastEthernet 0/0

R1(config-if)#ip nat inside

R1(config-if)#exit

R1(config)#interface serial 0/0/0

R1(config-if)#ip nat outside

R1(config-if)#exit