# BGP (Border Gateway Protocol) 

BGP is the routing protocol used to exchange routes between different networks and is the protocol that holds the Internet together. Where OSPF finds the best path to every destination inside one company's network, BGP is how separate companies and ISPs tell each other which networks they can reach. Each router running BGP is manually told who its neighbors are, and then the two sides trade the list of networks they know about.

## Terminology

| Term | What it is |
| --- | --- |
| Autonomous System (AS) | A group of routers under the control of one organization, ex. Foster 202 Co. is AS 3033 and Vermont ISP is AS 1010 |
| AS Number (ASN) | The number that identifies an Autonomous System, it is used in the router bgp command and when naming a neighbor |
| eBGP | BGP between routers in different Autonomous Systems. Every peering in Lab 9-2 is eBGP |

## Configuring BGP on Routers 

In order to configure a router to use BGP you need its AS number, the IP address of each neighbor with that neighbor's AS number, and the networks that router needs to advertise.

>     enable
>     config t
>     router bgp (Your AS Number)
>     neighbor (IP of Peer) remote-as (AS Number of Peer)
>     network (Network Address) mask (Subnet Mask)
>     end

## Examples for Lab 9-2 

### BTV-Router (AS 3033)

>     enable
>     configure terminal
>     interface FastEthernet0/1
>     ip address 192.168.2.2 255.255.255.252
>     no shutdown
>     exit
>     ip route 0.0.0.0 0.0.0.0 192.168.2.1
>     router ospf 1
>     default-information originate
>     exit
>     router bgp 3033
>     neighbor 192.168.2.1 remote-as 1010
>     redistribute ospf 1
>     end
>     write memory

### Vermont-ISP (AS 1010)

>     enable
>     configure terminal
>     interface FastEthernet0/1
>     ip address 192.168.2.1 255.255.255.252
>     no shutdown
>     exit
>     interface FastEthernet0/0
>     ip address 192.168.1.1 255.255.255.252
>     no shutdown
>     exit
>     router bgp 1010
>     neighbor 192.168.2.2 remote-as 3033
>     neighbor 192.168.1.2 remote-as 2054
>     network 192.168.1.0 mask 255.255.255.252
>     network 192.168.2.0 mask 255.255.255.252
>     end
>     write memory

### Pacific-ISP (AS2054)

>     enable
>     configure terminal
>     interface FastEthernet0/0
>     ip address 192.168.1.2 255.255.255.252
>     no shutdown
>     exit
>     interface FastEthernet0/1
>     ip address 192.168.3.1 255.255.255.252
>     no shutdown
>     exit
>     interface Serial0/1/0
>     ip address 192.168.4.1 255.255.255.252
>     clock rate 64000
>     no shutdown
>     exit
>     router bgp 2054
>     neighbor 192.168.1.1 remote-as 1010
>     neighbor 192.168.3.2 remote-as 34908
>     neighbor 192.168.4.2 remote-as 5132
>     network 192.168.3.0 mask 255.255.255.252
>     network 192.168.4.0 mask 255.255.255.252
>     end
>     write memory

### Partner-CO (AS 34908)

>     enable
>     configure terminal
>     interface FastEthernet0/1
>     ip address 192.168.3.2 255.255.255.252
>     no shutdown
>     exit
>     interface FastEthernet0/0
>     ip address 10.15.6.1 255.255.255.0
>     no shutdown
>     exit
>     router bgp 34908
>     neighbor 192.168.3.1 remote-as 2054
>     network 10.15.6.0 mask 255.255.255.0
>     end
>     write memory

### Customer-Co (AS 5132)

>     enable
>     configure terminal
>     interface Serial0/1/0
>     ip address 192.168.4.2 255.255.255.252
>     no shutdown
>     exit
>     interface FastEthernet0/0
>     ip address 10.200.24.1 255.255.255.0
>     no shutdown
>     exit
>     router bgp 5132
>     neighbor 192.168.4.1 remote-as 2054
>     network 10.200.24.0 mask 255.255.255.0
>     end
>     write memory