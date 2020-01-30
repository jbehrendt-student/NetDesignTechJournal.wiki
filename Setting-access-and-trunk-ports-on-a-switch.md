You can configure a trunk port by entering the following commands:

Enter configuration mode - 

switch# _**configure terminal**_

Specifies which interface to configure and enters interface configuration mode - 

switch(config)# _**interface {{ type slot / port } | { port-channel number }}**_

Sets the interface as a non trunking single VLAN Ethernet interface. To set access ports to carry traffic for a different VLAN, use the _**switchport access vlan**_ command

switch(config-if)# _**switchport mode { access | trunk }**_

Specifies which VLAN this access port will carry traffic for. This command must be entered, or the access port will carry traffic for VLAN1 only.

switch(config-if)# _**switchport access vlan (vlan-id)**_





[Cisco's resource](https://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus5000/sw/configuration/guide/cli/CLIConfigurationGuide/AccessTrunk.html)
