## Creating and Configuring vlans on switches - 

>     en 
>     config t
>     vlan (Number you are assigning to vlan)
>     name (Name of Vlan) 
>     no shutdown 

## Enabling Routing and Assigning IP addresses to created Vlans

>     en
>     config t
>     ip routing
>     interface (What vlan interface you want to change eg. vlan 1)
>     ip address (Vlan Ipaddress) (Vlan Subnet mask) 
>     no shutdown

## Changing ports to trunk / access

>     en
>     config t
>     interface (Interface you want to change eg. gigabitEthernet 1/0/1)
>     Description (Description of where this port is going)
>     switchport mode trunk (Use access instead of trunk depending on goals)

## Issues Encountered 

For the most part I didn't run into a large amount of issues, everything went decently well, the only issue I did run into was the fact that I forgot to assign some of the VLANs IP addresses. Since the multilayer switch never ended up having IP addresses assigned to each of the VLANs whenever I tried to ping out the current switches network it would always fail, so it took me some time to realize which configuration file was correct and not. After a little bit of troubleshooting however I ended up understanding where I went wrong and once fixed everything worked the way it was supposed to.