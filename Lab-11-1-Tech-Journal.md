Manchester, Cole 
4/6/2023
Lab 11-1 Tech Journal 

Entry for creating VLANs on a switch
In this lab, I set up VLANs on each of the three switches by defining the number and the name of the VLAN in the VLAN database in the switch settings. By doing this I was able to assign the numbers to fast ethernet ports that were connected to the PCs, which allowed me to separate the VLANS by name and number. 

Entry for configuring an interface as an Access port
An access port configuration is a type of port on a switch that is used to connect a device to a specific VLAN. Unlike trunk ports, which can carry traffic for multiple VLANs, an access port can only carry traffic for a single VLAN. This is demonstrated in the lab because each of the faster ethernet ports that are connected to a PC is configured as an access port. VLAN. When a device is connected to an access port, it is automatically assigned to the VLAN that is associated with the port. Access ports are necessary for constructing a LAN or a VLAN in this situation. 

Entry for configuring an interface as a Trunk port
A trunk port configuration is a type of port on a switch that can carry traffic for multiple VLANs at the same time. When a port is configured as a trunk port, it is capable of transmitting and receiving traffic for all VLANs that are allowed to cross the trunk. This is what allows the packets to move from the PCs on different switches and VLANs to communicate with each other. Each one of the switches had gigabit ports that were configured as trunk ports. 