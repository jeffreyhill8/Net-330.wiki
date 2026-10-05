
| VLAN | Name | Network Address | Subnet Mask | Host Range | Broadcast | Default Gateway | DHCP Pool |
| --- | --- | --- | --- | --- | --- | --- | --- | 
| 1 | Default | 10.20.0.0/24 | 255.255.255.0 | 10.20.0.1-10.20.0.254 | 10.20.0.255 | 10.20.0.1 | 10.20.0.11 - 10.20.0.250 |
| 10 | Counseling | 10.20.1.0/24 | 255.255.255.0 | 10.20.1.1-10.20.1.254 | 10.20.1.255 | 10.20.1.1 | 10.20.1.11 - 10.20.1.250 |
| 20 | Clinic | 10.20.2.0/23 | 255.255.254.0 | 10.20.2.1 - 10.20.3.254 | 10.20.3.255 | 10.20.2.1 | 10.20.2.11 - 10.20.3.250 |
| 30 | Visitor | 10.20.4.0/23 | 255.255.254.0 | 10.20.4.1 - 10.20.5.254 | 10.20.5.255 | 10.20.4.1 | 10.20.4.11 - 10.20.5.250 |
| 40 | Office | 10.20.6.0/23 | 255.255.254.0 | 10.20.6.1 - 10.20.7.254 | 10.20.7.255 | 10.20.6.1 | 10.20.6.11 - 10.20.7.250 |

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

## Assigning IP helper Addresses 

>     en
>     config t 
>     interface (vlan you want to assign a helper address to)
>     ip helper-address (IP of DHCP server) 

## Making DHCP Pools 

| VLAN | Name | Network Address | Subnet Mask | Host Range | Broadcast | Default Gateway | DHCP Pool |
| --- | --- | --- | --- | --- | --- | --- | --- | 
| 1 | Default | 10.20.0.0/24 | 255.255.255.0 | 10.20.0.1-10.20.0.254 | 10.20.0.255 | 10.20.0.1 | 10.20.0.11 - 10.20.0.250 |
| 10 | Counseling | 10.20.1.0/24 | 255.255.255.0 | 10.20.1.1-10.20.1.254 | 10.20.1.255 | 10.20.1.1 | 10.20.1.11 - 10.20.1.250 |
| 20 | Clinic | 10.20.2.0/23 | 255.255.254.0 | 10.20.2.1 - 10.20.3.254 | 10.20.3.255 | 10.20.2.1 | 10.20.2.11 - 10.20.3.250 |
| 30 | Visitor | 10.20.4.0/23 | 255.255.254.0 | 10.20.4.1 - 10.20.5.254 | 10.20.5.255 | 10.20.4.1 | 10.20.4.11 - 10.20.5.250 |
| 40 | Office | 10.20.6.0/23 | 255.255.254.0 | 10.20.6.1 - 10.20.7.254 | 10.20.7.255 | 10.20.6.1 | 10.20.6.11 - 10.20.7.250 |

| Pool Name | Default Gateway | DNS | Start IP | Mask | Max Users | 
| --- | --- | --- | --- | --- | --- | --- |
| Counseling | 10.20.1.1 | 10.20.0.2 | 10.20.1.11 | 255.255.255.0 | 240 |
| Clinic | 10.20.2.1 | 10.20.0.2 | 10.20.2.11 | 255.255.254.0 | 496 |
| Visitor | 10.20.4.1 | 10.20.0.2 | 10.20.4.11 | 255.255.254.0 | 496 |
| Office | 10.20.6.1 | 10.20.0.2 | 10.20.6.11 | 255.255.254.0 | 496 |

